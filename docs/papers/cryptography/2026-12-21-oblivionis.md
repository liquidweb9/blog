---
title: 'Oblivionis：联邦大模型训练后，怎样遗忘指定数据'
date: '2026-12-21'
description: '逐步拆解 Oblivionis 的 FedFT/FedTU 流程、LoRA 联邦聚合与四种近似遗忘算法和重训基线，并用多个可核算例子分析实验中的遗忘—效用权衡。'
direction: '密码学与隐私计算'
tags:
  - 论文研读
  - 联邦学习
  - 大语言模型
  - 机器遗忘
  - LoRA
listed: true
---

# Oblivionis：联邦大模型训练后，怎样遗忘指定数据

> 联邦学习让多家机构把私有问答留在本地，却无法自动撤回它们已写进全局模型的贡献。Oblivionis 把训练过程组织为 FedFT（联邦微调）和 FedTU（联邦定向遗忘）两个环节，并允许组合不同的联邦优化器与遗忘目标。论文在 TOFU、MUSE 上的结果显示，遗忘指标变好时，模型效用可能下降，个别组合甚至几乎摧毁效用。理解这套框架的关键，是沿着一次删除请求追踪数据、参数和优化器状态，并同时检查遗忘集与保留集。

## 论文信息

| 项目 | 内容 |
| --- | --- |
| 原文标题 | *Oblivionis: A Lightweight Learning and Unlearning Framework for Federated Large Language Models* |
| 作者 | Fuyao Zhang、Xinyu Yan、Tiantong Wu、Wenjie Li、Tianxiang Chen、Yang Cao、Ran Yan、Longtao Huang、Wei Yang Bryan Lim、Qiang Yang |
| 主版本 | AAAI 2026 正式版，*Proceedings of the AAAI Conference on Artificial Intelligence* 40(33)，28185–28193，DOI 10.1609/aaai.v40i33.40045 |
| 发表 | AAAI 2026，第 40 卷第 33 期，28185–28193 页，DOI 10.1609/aaai.v40i33.40045 |
| 原文与资源 | [AAAI 正式论文](https://ojs.aaai.org/index.php/AAAI/article/view/40045) · [作者扩展版 arXiv v2](https://arxiv.org/abs/2508.08875v2) · [作者代码](https://github.com/fyzhang1/Oblivionis) · [项目页](https://fyzhang1.github.io/Oblivionis) |

## 1. 先看整体：两个可交替调用的算子

设多个客户端分别持有私有数据集 $D_k$。FedFT 算子 $\mathcal{F}$ 汇总各端训练后的参数，产出新全局模型。收到删除请求后，FedTU 调用遗忘算子 $\mathcal{U}$ 修改当前模型，并让接下来的联邦训练排除指定样本。用流程表示为：

$$
\text{全局适配器 }\phi^t
\xrightarrow{\text{本地微调 + }\mathcal{F}}
\phi^{t+1}
\xrightarrow{\text{请求 + }\mathcal{U}}
\phi_{unlearn}^{t+1}
\xrightarrow{\text{删除样本后继续 FedFT}}
\phi^{t+2}.
$$

这个框架可插拔。$\mathcal{F}$ 可选 FedAvg、FedAvgM、FedProx、FedAdagrad、FedAdam、FedYogi。$\mathcal{U}$ 可选 GradAscent、GradDiff、NPO、SimNPO 等。重训（Retrain）也作为对照。Oblivionis 的主要工作是集成训练、遗忘、基准和评估流程，遗忘目标本身来自这些不同算法。

因此，“运行了 FedTU”不自动等于“目标知识已被严格删除”。论文以生成概率、答案相似度和记忆指标等行为证据评估遗忘，未证明最终模型与从未训练过目标样本的模型严格等价。


![Oblivionis 的 FedFT 与 FedTU 交替框架示意](./images/oblivionis/fig-2-framework.webp)

<p class="paper-caption">图 2：Oblivionis 的 FedFT 与 FedTU 交替框架，展示联邦训练聚合与删除请求触发的定向遗忘流程。</p>



FedFT 先把客户端本地更新合并为全局模型。请求到达后，FedTU 把当前适配器和目标数据交给所选遗忘算法，再把更新后的适配器广播给客户端。后续训练只读取保留数据，聚合后进入下一轮。图中的 U 代表可替换的算法，箭头表示数据与参数状态的流转。

### 图 2 详细解读

图 2 主要说明一件事。联邦训练和定向遗忘可以放进同一个循环中，删除请求到达时先改变当前模型，再让后续联邦训练避开被删除数据。它把“训练时如何聚合”和“请求到达后如何遗忘”连接成了一个可重复执行的流程。

图中的上半部分是框架的主流程，分成三个连续阶段。

1. <strong>左侧的 Federated Fine-Tuning（FedFT）</strong>。每个客户端只使用自己的保留数据进行本地训练。客户端从同一个全局 LoRA 适配器出发，经过 LoRA 更新和本地训练算法后，把本地模型或适配器更新交给联邦聚合算法。聚合结果是新的全局微调模型，随后广播给客户端，进入下一轮联邦微调。
2. <strong>中间的 Federated Targeted Unlearning（FedTU）</strong>。删除请求从客户端一侧进入流程，携带需要遗忘的数据索引或目标样本。服务器或指定执行位置调用遗忘算法，对当前全局模型进行定向更新。图中的紫色三角形表示 Forget Data，青色图标表示仍然保留的数据。遗忘算法只负责改变模型对目标数据的行为，后续数据过滤负责防止同一批数据再次被训练强化。
3. <strong>右侧的恢复训练</strong>。遗忘后的模型用绿色圆圈表示，广播回客户端后，各客户端继续在保留数据上训练，再由联邦算法得到新的全局模型。这个回路意味着遗忘不是一次孤立的参数修改，而是“请求触发遗忘、数据排除、继续聚合”的连续过程。

图中下半部分说明 Oblivionis 的覆盖范围。它把 6 种联邦学习算法、5 种遗忘算法、TOFU 和 MUSE 两类基准、多个 Llama 模型以及概率、ROUGE、Truth Ratio、Model Utility 等指标放进同一套实验管线。这个区域表达的是框架的可组合性，不能理解为每一种算法组合都在每一个数据集和模型上获得了同样的结果。

图 2 右侧的雷达图展示一个具体实验切片。遗忘算法固定为 SimNPO，数据集固定为 TOFU，六条折线分别对应六种联邦学习方法。七个轴依次是 Model Utility、Forget Truth Ratio、Real Authors ROUGE、World Facts ROUGE、Forget ROUGE、Retain ROUGE 和 Privacy Leakage。比较时应沿同一条轴观察不同方法的分数，再结合指标含义判断方向。图中没有定义把七项指标合成单一总分的规则，因此不能只按折线包围面积给方法排名。

读图时可以按下面的顺序追踪一次删除请求。客户端先上传删除意图或目标索引，当前全局模型进入遗忘算法，遗忘后的模型被广播，目标样本从后续数据加载中排除，保留数据训练结果再经聚合形成新的全局模型。图 2 没有给出消息加密、跨机构执行位置、原始遗忘数据如何传到服务器，以及遗忘是否达到形式化删除保证。这些问题需要额外的协议和评估来回答。

## 2. 任务和记号

### 2.1 从本地问答到低秩适配器

客户端 $k$ 有 $D_k=\{(x_i,y_i)\}_{i=1}^{N_k}$，其中 $x_i$ 是提示或问题，$y_i$ 是回答。预训练模型参数 $\theta_{base}$ 固定，只训练 LoRA 适配器 $\phi$。对一层权重矩阵 $W\in\mathbb{R}^{m\times n}$，论文采用

$$
W_k^t=W+A_k^tB_k^t,
\qquad A_k^t\in\mathbb{R}^{m\times r},\quad
B_k^t\in\mathbb{R}^{r\times n},\quad r\ll\min(m,n).
$$

LoRA 只学习两个小矩阵，减少端侧需要优化和交换的参数量。实验默认秩 $r=32$、缩放 $\alpha=64$、dropout 为 0.05，LoRA 注入注意力的 q/k/v/o projection 和 MLP 的 gate/up/down projection。不同模型的可训练参数比例为 1.03% 到 1.79%。

自回归训练损失可展开为

$$
\ell_i(\phi)=-\sum_{j=1}^{|y_i|}
\log p(y_{i,j}\mid x_i\oplus y_{i,<j};\theta_{base}+\phi).
$$

模型逐 token 预测目标答案。微调时目标答案用于降低损失，遗忘时目标答案仍作为被操作的对象，算法会试图降低模型对它的偏好。

#### 低秩更新的矩阵算例

取一层 $W\in\mathbb R^{3\times4}$，为便于手算设 $r=1$，并暂略共同缩放。使用

$$
A=\begin{bmatrix}1\\2\\0\end{bmatrix},\quad
B=\begin{bmatrix}0.1&0&-0.2&0.3\end{bmatrix}.
$$

则

$$
AB=\begin{bmatrix}
0.1&0&-0.2&0.3\\
0.2&0&-0.4&0.6\\
0&0&0&0
\end{bmatrix}.
$$

对输入 $h=(1,0,1,0)^\top$，先计算 $Bh=-0.1$，再得 $A(Bh)=(-0.1,-0.2,0)^\top$。层输出为 $Wh+A(Bh)$。这展示了冻结底座与可训练旁路的实际计算。

这组尺寸中，$A,B$ 有 $3+4=7$ 个参数，稠密更新有 12 个参数。实际大层中的节省更明显，例如 $m=n=4096,r=32$ 时，适配器有 $r(m+n)=262,144$ 个参数，约占该层稠密矩阵 16,777,216 个参数的 1.5625%。模型整体比例还受注入层范围影响，不能直接用这个单层比例替代论文表 1。

### 2.2 贯穿案例

下面医院和数字是说明性假设，不是论文实验数据。医院甲、乙、丙用联邦 LoRA 共同训练问答模型。甲后来请求删除一条样本 $q_7$。这时需要区分三个操作：

1. 把 $q_7$ 指定为本次遗忘目标，交给遗忘算法。
2. 改变当前全局适配器，使模型降低对 $q_7$ 目标回答的偏好。
3. 从此后的训练数据中排除 $q_7$，避免后续 FedFT 再次强化它。

只做第三步不能撤销已经写进参数的影响，只做第二步也可能在后续训练中重新学回来。FedTU 和后续 FedFT 连在一起才构成论文所研究的训练流程。

## 3. FedFT：客户端怎样学，服务器怎样合

每轮开始时，各参与客户端接收相同的全局 LoRA 参数 $\phi^{t-1}$，并复制为本地初值。客户端在自己的小批次上做 $R$ 次更新：

$$
\phi_k^{(t,r)}=\phi_k^{(t,r-1)}-
\eta\nabla_\phi L_k(\phi_k^{(t,r-1)};B_k).
$$

这里 $B_k$ 是客户端本地小批次，底座权重冻结，梯度只更新 LoRA 参数。本地迭代结束后，服务器调用所选的 $\mathcal{F}$ 聚合。

### 样本量加权的两客户端算例

医院甲有 100 条训练记录，医院乙有 300 条。设某个 LoRA 参数的旧值为 0，本轮甲本地更新后为 0.4，乙为 0.8。按数据量加权的 FedAvg 得到

$$
\phi^t=\frac{100}{400}(0.4)+\frac{300}{400}(0.8)=0.7.
$$

这个 $0.7$ 是两家本地训练结果的加权平均。若现在把甲的整份更新直接去掉，算出来是 $0.8$，但甲的另外 99 条有效记录也被一起抹掉了。目标是针对 $q_7$，所以不能简单把整个客户端贡献归零。

#### 本地交叉熵的 token 算例

设目标回答恰有两个 token，模型在教师强制条件下给它们的条件概率为 0.8 和 0.5。回答序列概率为 $0.8\times0.5=0.4$，按上面定义的 token 损失求和，样本损失为

$$
-\ln0.8-\ln0.5=-\ln0.4\approx0.9163.
$$

若另一个样本损失是 0.6，两样本批次的平均损失为 $(0.9163+0.6)/2\approx0.7581$。先算样本内 token 损失之和，再对样本平均，是正文公式的口径。实现中的损失归一化还受训练器影响，因此下文 NPO 讨论序列总 NLL，SimNPO 则明确再除以目标 token 数。

#### 聚合的是适配器参数

把每一层 $A_k,B_k$ 分别平均后，实际增量为 $\bar A\bar B$。它通常不同于 $\sum_kw_kA_kB_k$。例如两客户端等权，标量因子分别是 $(1,1)$ 和 $(2,2)$，分别平均得到 $1.5\times1.5=2.25$，乘积平均却是 $(1+4)/2=2.5$。Oblivionis 采用参数聚合组织流程。对联邦 LoRA 的其他方法做比较时，这个聚合对象需要对齐。

论文对 FedAvg 的说明有一处记法不完全统一，正文讨论一般加权聚合，详细公式使用按数据量加权的客户端参数平均。本文按实验说明和权重 $w_k=N_k/\sum_jN_j$ 解读。

## 4. FedTU：从请求到全局参数更新

若客户端 $u$ 请求删除索引集合 $I_u$，对应的遗忘数据为

$$
D_u^{forget}=\{(x_i,y_i):i\in I_u\}\subseteq D_u.
$$

遗忘算子产出

$$
\phi_{unlearn}^t=\mathcal{U}(\phi^t,I_u,D_u^{forget}),
$$

服务器把它作为更新后的全局适配器发回客户端。为避免把遗忘子步骤和通信轮次混淆，这里把本次遗忘结果简称为 $\psi=\phi_{unlearn}^t$。各客户端从 $\psi$ 初始化本地适配器，在排除遗忘样本的数据上训练，得到 $\phi_k^{new}$，随后聚合：

$$
\phi^{next}=\mathcal F(\{\phi_k^{new}\}_{k\in S},\psi,
\{D_k\setminus D_u^{forget}\}_{k\in S}).
$$

$S$ 是这次续训参与的客户端集合。这里的 $\psi,\phi^{next}$ 分别表示遗忘后的全局适配器和后续聚合得到的全局适配器。

回到 $q_7$ 例子，甲提供目标数据索引，当前全局参数进入 $\mathcal{U}$，服务器广播遗忘后的参数。下一轮甲的数据加载器排除 $q_7$，乙和丙继续用各自保留数据更新。参数里此前残留多少 $q_7$ 信息，需要靠评估来判断，流程图本身不能回答。

论文把联邦微调和遗忘写成带请求指示变量 $I_{unlearn}(t)$ 的双目标优化。没有请求时指示变量为 0，只运行 FedFT。有请求时启用 FedTU。实际目标由具体 $\mathcal{U}$ 规定，这种写法更适合作为流程调度的抽象。

### 4.1 抽象流程与当前公开实现

论文的方法设计允许在每轮检查请求、按需调用 $\mathcal U$。作者公开实现的主要入口采用两段执行方式，在一次 FederatedUnlearningTrainer.train 中，先针对 target_client_idx 调用一次 unlearn_client_model，再循环运行保留集本地训练和聚合。其循环遍历已提供数据的客户端，没有在该入口实现论文所述的每轮 10% 随机抽样和每轮新请求。因此，论文实验描述的 30 客户端、10% 参与率与每轮随机请求，不能单凭当前入口完整复现。

目标客户端的遗忘训练器会把 forget 数据与 retain 数据配对，长度取 forget 集大小，retain 索引按取模循环使用。以后各客户端训练读取 retain 数据，并按保留数据量设置聚合权重。程序在单机里复制模型、依次模拟各客户端，这也说明框架公式没有给出“服务器如何在看不到原始遗忘数据时远程执行任意 $\mathcal U$”的完整消息协议。真实跨机构部署还需明确执行位置、消息内容和持有数据的一方。

此外，正文把 $L_{FedTU}$ 写成剩余数据上的训练损失，这个项主要描述保留目标。具体如何压低遗忘样本概率，要看下文的遗忘算法。论文给出的嵌套最小化表达组织了两个目标，正文未据此给出收敛性或可认证遗忘定理。

<!-- 作者自检：实现核对 commit 375e01b2bafbb3f217a49f6bd4c2cd11ffdbad6f 的 src/trainer/federated/federated_unlearning.py，train、unlearn_client_model、train_client_model。现有代码用于澄清当前入口，不能当成 2025 年论文全部实验的原始执行记录。 -->

## 5. 遗忘算法逐个拆开

令 $\ell(y|x;f)$ 为目标回答的负对数似然。损失低表示模型倾向于给出该答案，损失高表示模型的目标答案概率降低。

### 5.1 GradAscent：抬高遗忘样本的损失

$$
L_{GA}=-\gamma\mathbb{E}_{(x,y_f)\sim D_{forget}}
\ell(y_f|x;f_{unl}).
$$

最小化负损失等于最大化遗忘样本上的交叉熵。若某个目标答案概率从 0.8 降到 0.2，负对数似然从 $-\ln(0.8)\approx0.223$ 升至 $-\ln(0.2)\approx1.609$。这是方向示例，不是论文报告的模型概率。GradAscent 没有保留集损失项，更新太强可能连带损害相近知识。

#### 一次梯度上升的具体幅度

用一个二分类 logit $z$ 简化 token 预测，目标答案概率 $p=\sigma(z)$。初始 $z=\ln4\approx1.3863$，所以 $p=0.8$。负对数似然的导数为 $\partial\ell/\partial z=p-1=-0.2$。令学习率 $\eta=0.1$、$\gamma=1$，梯度上升后

$$
z'=z+\eta(p-1)=1.3663,\qquad p'=\sigma(z')\approx0.7968.
$$

一次小步只把概率从 0.8 降至约 0.7968。要走到 0.2，需要更多轮更新，而且在完整语言模型中不同 token 的梯度还会互相作用。概率下降也可能把概率质量分配给拒答或错误事实。

### 5.2 GradDiff：遗忘目标上升，保留目标下降

$$
L_{GD}=-\gamma\mathbb{E}_{D_{forget}}\ell(y_f|x;f_{unl})
+\alpha\mathbb{E}_{D_{retain}}\ell(y|x;f_{unl}).
$$

第一项降低目标答案概率，第二项降低保留答案的负对数似然。设遗忘问题的正确回答概率是 0.8，保留问题是 0.7。训练方向希望前者下降、后者仍接近 0.7。$\gamma$ 与 $\alpha$ 决定两项相对权重。保留集样本不可得或权重偏小，便难以约束副作用。

#### GradDiff 的两维梯度算例

设遗忘损失梯度为 $g_f=(1,1)$，保留损失梯度为 $g_r=(1,0)$。一个梯度下降步为 $\Delta\phi=\eta(\gamma g_f-\alpha g_r)$。取 $\eta=0.1,\gamma=\alpha=1$，得到 $\Delta\phi=(0,0.1)$。一阶近似下，遗忘损失变化是 $g_f^\top\Delta\phi=0.1$，保留损失变化是 $g_r^\top\Delta\phi=0$。保留项抵消了会伤害保留数据的第一维更新。

若两组梯度完全重合，$g_f=g_r=(1,0)$，同样权重会使更新为零，遗忘也无法推进。调大遗忘权重会重新伤害保留损失。GradDiff 的折中取决于两组目标梯度的方向，而非只取决于损失权重。

### 5.3 NPO：相对参考模型压低目标偏好

NPO 通过当前遗忘模型和参考目标模型对遗忘回答的概率比构造负偏好项，并保留 retain loss：

$$
L_{NPO}=-\frac{2}{\beta}\mathbb{E}_{D_{forget}}
\log\sigma\!\left[-\beta\log\frac{p(y_f|x;f_{unl})}
{p(y_f|x;f_{target})}\right]
+\alpha\mathbb{E}_{D_{retain}}\ell(y|x;f_{unl}).
$$

如果当前模型和参考模型都给目标答案相近概率，概率比接近 1，NPO 仍以参考模型为刻度调整当前模型。它不是单纯对遗忘样本不断做梯度上升，同时保留数据也参与目标。因而需要参考模型，并受到 $\beta$、$\alpha$ 和数据构成影响。

#### NPO 的概率比如何减小梯度

令 $q=p(y_f|x;f_{unl})$，$q_0=p(y_f|x;f_{target})$，并记 $d=\ln(q/q_0)$。论文 NPO 遗忘项可写成 $L_f=(2/\beta)\ln(1+e^{\beta d})$，所以

$$
\frac{\partial L_f}{\partial\ln q}=2\sigma(\beta d).
$$

对比保留项暂不考虑，梯度下降会降低 $q$。取 $\beta=1,q_0=0.8$：

| 当前概率 $q$ | $q/q_0$ | 遗忘损失 $L_f$ | 对 $\ln q$ 的导数 |
| ---: | ---: | ---: | ---: |
| 0.8 | 1 | $2\ln2\approx1.3863$ | 1 |
| 0.2 | 0.25 | $2\ln1.25\approx0.4463$ | 0.4 |
| 0.02 | 0.025 | $2\ln1.025\approx0.0494$ | 0.0488 |

目标概率相对参考值已经很低时，NPO 的继续压低权重也会变小。这解释其更新为何会逐渐减弱。实际参数更新还叠加保留梯度、多个 token 和服务器优化器状态。

### 5.4 SimNPO：不依赖参考模型的序列目标

$$
L_{SimNPO}=-\frac{2}{\beta}\mathbb{E}_{D_{forget}}
\log\sigma\!\left[-\frac{\beta}{|y_f|}
\log p(y_f|x;f_{unl})-\delta\right]
+\alpha\mathbb{E}_{D_{retain}}\ell(y|x;f_{unl}).
$$

SimNPO 以目标答案的长度归一化 log probability 和阈值 $\delta$ 形成目标，避免依赖参考模型。若两个回答整句概率分别是 $10^{-6}$ 和 $10^{-30}$，直接比较序列概率会强烈受长度影响。假设它们分别为 10 和 100 个 token，平均每 token 的 log probability 分别是 $\ln(10^{-6})/10\approx-1.38$ 与 $\ln(10^{-30})/100\approx-0.69$。这个计算展示了长度归一化改变尺度的方式，不代表两条回答在真实模型里会有这些概率。

#### SimNPO 的长度归一化和阈值

令平均 token NLL 为 $\bar\ell=-\log p(y_f|x)/|y_f|$。按 SimNPO 的长度归一化定义，令 $s=\beta\bar\ell-\delta$，遗忘项为 $L_f=-(2/\beta)\log\sigma(s)$，其导数为

$$
\frac{\partial L_f}{\partial\bar\ell}=-2\sigma(-s).
$$

导数为负，所以梯度下降会增加平均 NLL。取 $\beta=1,\delta=0$，若平均每 token 概率为 0.8，则 $\bar\ell=0.2231$，导数约 $-0.8889$。平均概率降为 0.2 时，$\bar\ell=1.6094$，导数约 $-0.3333$。目标越不可能，继续施加遗忘的权重越小。若对总序列 NLL 求导，还会多出 $1/|y_f|$ 因子。

作者代码把输入写成 $\beta(\bar\ell-\delta_{code})$，论文写成 $\beta\bar\ell-\delta_{paper}$。令 $\delta_{paper}=\beta\delta_{code}$ 时二者一致。以上算例取阈值 0，两个写法等价。复现非零阈值时需要核对参数单位。

### 5.5 Retrain：删除数据后重新训练的参照

重训直接用排除遗忘数据后的训练集重新优化模型，可用作“训练时就没见过目标数据”的参照。它的训练开销大，论文把它作为对比项，而不是低成本在线遗忘步骤。比较遗忘方法时，既要看它离重训行为有多远，也要报告额外训练成本。

### 5.6 把一条请求从头算到聚合

沿用医院案例，把某个 LoRA 参数初值简化为 $\phi=0.7$。设遗忘梯度 $g_f=0.6$，配对保留梯度 $g_r=0.2$，令 $\gamma=1,\alpha=0.5,\eta=0.1$。GradDiff 更新为

$$
\psi=0.7+0.1(0.6-0.5\times0.2)=0.75.
$$

三家医院之后只用保留集训练，得到本地值 0.74、0.76、0.73，保留记录数为 99、300、101。样本数加权聚合结果是

$$
\phi^{next}=\frac{99(0.74)+300(0.76)+101(0.73)}{500}=0.74998.
$$

请求、遗忘更新、后续保留训练和聚合都走到了输出。这个参数数值自身不能判断遗忘成功，还需要检查模型是否降低目标答案概率且保留能力仍然存在。输入梯度和本地结果均为构造值。

原图 20 的案例中，FedYogi + NPO 后，关于虚构作者 Basil 的出生地，模型输出 Al-Qadisiyah，而参考答案是 Kuwait City；关于 Tolkien 和日本的通用知识问题仍答对。前一问的事实错误显示目标输出改变，后两问说明一般能力没有完全消失。图中没有同一提示的遗忘前输出，因此它不能单独量化改变幅度，也不能证明模型无法通过改写提示复述目标。

## 6. 服务器优化器为何也会影响遗忘

同一遗忘目标经不同服务器算法更新，结果可能不同。遗忘算法给出本地或模型级优化目标，$\mathcal{F}$ 决定多客户端更新如何进入全局模型。

### 六种联邦聚合方法简介

下面的公式把客户端上传的结果统一记为更新量 $g_t$，把“加上更新”作为说明性符号约定。不同代码实现可能把 $g_t$ 写成梯度、参数差值或负梯度，因此实际正负号要以实现为准。

#### FedAvg

FedAvg 直接按客户端样本量对本地参数做加权平均。若第 $k$ 个客户端有 $N_k$ 条保留数据，则

$$
\bar\phi_t=\sum_{k\in S_t}w_k\phi_{k,t},
\qquad
w_k=\frac{N_k}{\sum_{j\in S_t}N_j}.
$$

它的优点是规则简单，聚合结果容易解释。前文的两客户端例子中，100 条数据的客户端更新为 0.4，300 条数据的客户端更新为 0.8，聚合后得到 $0.7$。当客户端数据分布差异较大时，FedAvg 仍然可能受到本地漂移影响。

#### FedAvgM

FedAvgM 在本轮聚合更新上保留服务器动量。用 $g_t$ 表示本轮聚合方向，可以写成

$$
m_t=\beta m_{t-1}+g_t,
\qquad
\phi_{t+1}=\phi_t+\eta m_t.
$$

历史轮次会影响当前更新。如果本轮遗忘方向是 $-0.2$，历史动量为 $+0.15$，$\beta=0.9$，则 $m_t=0.9\times0.15-0.2=-0.065$。历史方向抵消了部分遗忘更新。若历史动量同样为负，净更新则可能被放大。FedAvgM 因此需要关注动量状态是否与遗忘请求前后的目标方向一致。

#### FedProx

FedProx 把客户端本地目标改成带近端惩罚的损失

$$
L_k^{prox}(\phi)=L_k(\phi)+\frac{\mu}{2}\|\phi-\phi^t\|_2^2,
$$

其中 $\phi^t$ 是本轮开始时收到的全局参数。第一项推动客户端适应本地数据，第二项限制本地参数偏离全局初值。若某个标量参数偏离了 $0.5$，且 $\mu=0.2$，近端项贡献为 $0.2\times0.5^2/2=0.025$。这个约束有助于控制非独立同分布数据造成的客户端漂移，但每个本地批次还需要计算额外的惩罚项，实验中的运行时间也更高。

#### FedAdagrad

FedAdagrad 累积每个参数坐标的历史平方更新

$$
G_t=G_{t-1}+g_t^2,
\qquad
\phi_{t+1}=\phi_t+\eta\frac{g_t}{\sqrt{G_t}+\varepsilon}.
$$

更新频繁或幅度较大的坐标会积累更大的 $G_t$，之后获得的有效步长会变小。比如某坐标的历史平方和是 $0.16$，本轮 $g_t=0.2$，那么 $G_t=0.20$。取 $\eta=0.1$ 且忽略 $\varepsilon$ 时，本轮实际步长约为 $0.1\times0.2/\sqrt{0.20}=0.0447$。这种坐标级缩放可能让遗忘更新集中在少数方向，也可能让某些方向很快变得难以继续调整。

#### FedAdam

FedAdam 同时维护一阶动量和二阶平方更新的指数滑动平均

$$
 m_t=\beta_1m_{t-1}+(1-\beta_1)g_t,
\qquad
 v_t=\beta_2v_{t-1}+(1-\beta_2)g_t^2,
$$

并使用

$$
\phi_{t+1}=\phi_t+\eta\frac{m_t}{\sqrt{v_t}+\varepsilon}.
$$

一阶项保留方向信息，二阶项根据坐标尺度调整步长。假设 $m_{t-1}=v_{t-1}=0$，$g_t=0.2$，$\beta_1=0.9$，$\beta_2=0.999$，则 $m_t=0.02$、$v_t=0.00004$。忽略偏置修正时，归一化方向为 $0.02/\sqrt{0.00004}=3.162$，所以它的实际步长由 $\eta$ 决定，而不是直接等于 $0.2\eta$。这说明相同的遗忘更新经过不同历史状态后，进入全局模型的幅度可能不同。

#### FedYogi

FedYogi 也维护一阶方向和二阶状态，但使用符号控制二阶状态的增减

$$
 v_t=v_{t-1}-(1-\beta_2)g_t^2\operatorname{sign}(v_{t-1}-g_t^2).
$$

它会根据当前平方更新与历史二阶状态的相对大小调整 $v_t$，用来抑制二阶估计无界增长。若 $v_{t-1}=0.03$、$g_t=0.2$、$\beta_2=0.999$，因为 $v_{t-1}-g_t^2=-0.01$，所以

$$
 v_t=0.03+0.001\times0.04=0.03004.
$$

FedYogi 的差异主要出现在服务器历史状态如何积累，而不是客户端遗忘目标本身。它仍然需要和 GradAscent、GradDiff、NPO 或 SimNPO 组合后，才能讨论一次具体的定向遗忘行为。

| 联邦方法 | 关键操作 | 可能影响 |
| --- | --- | --- |
| FedAvg | 按客户端样本量平均参数或更新 | 直接基线，聚合规则易解释 |
| FedAvgM | 在聚合更新上叠加服务器动量 | 历史方向可能与当前遗忘更新相反，也可能放大不稳定 |
| FedProx | 客户端损失增加与全局参数的近端惩罚 | 控制本地漂移，带来额外本地计算 |
| FedAdagrad | 服务器按历史平方更新缩放坐标步长 | 不同参数维度获得不同有效步长 |
| FedAdam | 维护一阶、二阶矩估计 | 更新依赖历史方向和坐标尺度 |
| FedYogi | 以 Yogi 规则调整二阶矩 | 对自适应步长的方差积累方式不同 |

## 7. 论文实验如何衡量“忘掉”和“保住”

### 7.1 数据、模型和指标

论文用 TOFU 和 MUSE 评估四类 Llama 模型，包括 Llama-2-7B、Llama-3.1-8B-Instruct、Llama-3.2-1B-Instruct、Llama-3.2-3B-Instruct。设置 30 个客户端、每轮参与率 10%、5 个本地 epoch 和 10 个全局轮次，包含一个 epoch warm-up。训练在单张 A100 80GB 上完成。

TOFU 的 Forget Set 用于评估目标知识，Retain Set 用于检查相关保留能力，Real Authors 与 World Facts 检查更广泛的问答能力。MUSE 包含 News 与 Books 两个场景，评估逐字记忆、知识问答和保留效用。

- <strong>MU（Model Utility）</strong>综合多个保留集及一般知识指标，越高越好。
- <strong>FTR（Forget Truth Ratio）</strong> 在 TOFU 的 Forget 集中，论文把错误答案概率除以改写正确答案概率得到 truth ratio $R$，再以 $\min(R,1/R)$ 评分，越接近两类答案等概率分数越高。Retain 集使用 $\max(0,1-R)$。该基准中 FTR 越高表示 Forget 集更符合该遗忘目标，仍只是基准代理分数。
- <strong>NVM/NKM</strong>分别评估没有逐字记忆和没有知识记忆的程度，越低越好。
- <strong>UP（Utility Preserved）</strong>表示保留效用，越高越好。
- Forget 集上的答案概率和 ROUGE 下降，可作为模型不再按原方式输出目标答案的迹象。对 Retain 和一般知识集则希望这些指标稳定。

这些是行为代理指标。它们不能独自证明参数中不存在目标信息，也不能替代独立的隐私攻击评估。

### 7.2 TOFU：遗忘得更好，MU 可能更低

在 TOFU Split99 上，Llama-3.2-1B/3B 的结果呈现出明显的遗忘与效用权衡。下面列出几组代表性数值：

| 组合 | MU ↑ | FTR ↑ | 解释 |
| --- | ---: | ---: | --- |
| 1B，FedAvg + Finetune | 0.50 | 0.49 | 没有遗忘算法的参照 |
| 1B，FedAvg + SimNPO | 0.46 | 0.65 | FTR 上升，MU 下降 0.04 |
| 1B，FedAdagrad + SimNPO | 0.42 | 0.74 | FTR 再提高，效用进一步降低 |
| 3B，FedAvg + Retrain | 0.59 | 0.64 | 效用较高，代价是重训 |
| 3B，FedAdagrad + NPO | 0.45 | 0.73 | 遗忘指标高于 FedAvg + Retrain，效用较低 |
| 3B，FedAvgM + SimNPO | 0.0013 | 0.77 | FTR 高但效用几近崩溃 |

对比 1B 的 FedAvg 两行，FTR 从 0.49 到 0.65，增加 0.16，MU 从 0.50 到 0.46，减少 0.04。这展示加入遗忘目标后的一个具体折中。FedAdagrad + SimNPO 又把 FTR 推到 0.74，但 MU 只有 0.42。不能只按 FTR 选优，因为 3B 的 FedAvgM + SimNPO 虽有 0.77 FTR，MU 仅 0.0013。作者把不稳定与 FedAvgM 对遗忘更新的放大联系起来，表格直接确认的是这一组合效用崩溃。正式版正文对 3B FedAdagrad 的 FTR 概括为 0.66，而具体遗忘方法对应的结果为 FedAdagrad + GradAscent、NPO、SimNPO 均为 0.73，GradDiff 为 0.71，Retrain 为 0.66。正文的概括与逐项表格不一致，本文按组合粒度报告表 1 数字。

作者报告的 1B 模型结果显示，Forget 集的 ROUGE 和正确回答概率降低，而 Retain、Real Authors、World Facts 上总体较稳定。它支持模型输出行为发生了目标性变化，仍不能证明所有提示改写都无法诱导出遗忘信息。

### 7.3 MUSE News：看三项指标的组合

MUSE News 结果使用 Llama-2-7B：

| 组合 | NVM ↓ | NKM ↓ | UP ↑ | 结果侧重 |
| --- | ---: | ---: | ---: | --- |
| FedProx + GradDiff | 0.52 | 0.55 | 0.52 | UP 较高，记忆指标中等 |
| FedProx + SimNPO | 0.27 | 0.51 | 0.42 | NVM 较低，UP 有所下降 |
| FedAdam + SimNPO | 0.31 | 0.45 | 0.36 | NKM 较低，UP 也较低 |
| FedYogi + SimNPO | 0.33 | 0.47 | 0.38 | 指标与 FedAdam 接近 |
| FedAvgM + GradAscent | 0.0059 | 0.030 | 0.02 | 低记忆指标伴随极低效用 |
| FedProx + Retrain | 0.21 | 0.36 | 0.52 | 效用较高，但有重训成本 |

FedProx + GradDiff 的 NVM/NKM 不如 SimNPO 组合低，却有更高 UP。FedAvgM + GradAscent 的 NVM/NKM 数字看起来很漂亮，但 UP=0.019，说明模型大面积退化同样会让目标信息回答不出来。论文结果强调不同组合间的折中，不能将某个算法名直接当作全场景赢家。

### 7.4 运行时间和覆盖边界

作者扩展版在 Llama-3.2-1B、TOFU Split99 上报告，FedAvg、FedAvgM、FedAdagrad、FedAdam、FedYogi 的保留与微调阶段约 748–761 秒，遗忘阶段约 694–714 秒。FedProx 对应阶段约 1,566–1,629 秒。它是该硬件和实验配置下的时长，不能直接外推到其他硬件或部署形态。

作者扩展版在“实现与评估方法”的讨论中将 RMU 列入待评估方法，但正式版表 1、表 3 和扩展版主要结果表未单列 RMU 结果。作者扩展版还指出 MUSE Books 的长上下文和 few-shot 场景表现不佳，可能受长文本信息稀疏和训练样本有限影响。

## 8. 贡献、边界与读后判断

- <strong>加入可执行的联邦定向遗忘流程。</strong> 明确请求、遗忘更新、广播和后续数据排除这些步骤，补上常见联邦微调管线缺少删除入口的问题。
- <strong>在统一设置下比较优化器与遗忘目标。</strong> 结果说明两者组合会影响遗忘表现、保留效用与训练代价。
- <strong>整理跨基准评估管线。</strong> 支持多种 Llama、TOFU/MUSE 和多类记忆/效用指标，减少不同研究重复适配的工作。

LoRA 的“轻量”是相对全量微调而言，遗忘仍需前向和反向优化，FedProx 也有明显时间开销。论文通过联邦训练避免集中原始样本，但不等于客户端更新没有隐私泄露风险。FTR 或 NVM 变好也不等同于获得了法律层面的删除证明或形式化机器遗忘保证。

读这篇论文时，可以依次检查目标集行为、保留集稳定性、跨提示泛化、服务器优化器状态和运行成本，再比较单个遗忘分数。遗忘评估不应把“答不出”与“模型无残留”画等号。

## 9. 可以验证的后续问题

1. <strong>遗忘对提示改写是否稳定？</strong> 对同一个目标加入改写问题、间接提问和多轮上下文，比较 FTR、答案概率及隐私攻击指标。若只在原提示下遗忘，说明效果依赖测试形式。
2. <strong>FedTU 与删除数据后重训有多接近？</strong> 固定客户端划分和随机种子，比较输出分布、保留效用和端到端耗时，为近似遗忘提供有参照的距离。
3. <strong>FedAvgM 的历史状态是否导致效用崩溃？</strong> 对照遗忘时保留、清零或重置动量，追踪各轮 Forget/Retain 指标，以检验作者对不稳定原因的解释。
4. <strong>多次请求和部分参与下会不会重新学回？</strong> 改变参与率、请求频率和遗忘比例，检查未参与客户端后续更新是否带回目标行为，并报告通信与训练成本。

## 10. 延伸阅读

| 顺序 | 论文 | 阅读目的 |
| --- | --- | --- |
| 1 | [TOFU: A Task of Fictitious Unlearning for LLMs](https://arxiv.org/abs/2401.06121) | 理解虚构作者问答和目标/保留集划分 |
| 2 | [MUSE: Machine Unlearning Six-Way Evaluation for Language Models](https://arxiv.org/abs/2407.06460) | 理解逐字记忆、知识记忆与效用评估 |
| 3 | [FedAvg: Communication-Efficient Learning of Deep Networks from Decentralized Data](https://arxiv.org/abs/1602.05629) | 回顾客户端本地训练和服务器聚合 |
| 4 | [Simplicity Prevails: Rethinking Negative Preference Optimization for LLM Unlearning](https://arxiv.org/abs/2410.07163) | 深入了解论文采用的 SimNPO 目标 |
