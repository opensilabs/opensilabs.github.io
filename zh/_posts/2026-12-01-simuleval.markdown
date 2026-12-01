---
layout: post
lng_pair: id_20261201_simuleval
title: "边听边译怎么打分？SimulEval 给机器同传的统一考卷"
author: OpenSI-Labs
category: 机器翻译
tags: [SimulEval, 同步翻译, 同声传译, 机器翻译, 延迟指标, EMNLP 2020]
date: 2026-12-01 00:00:00 -0800
img: /assets/img/posts/2026-12-01-simuleval.png
---

联合国开会时有同声传译：发言人话还没说完,译员已经开口,译文只比原声晚几秒钟。让机器做同样的事,就叫**同步翻译**。这篇 2020 年的论文不提出新的翻译模型,它做的事更基础,也更持久:给整个领域造了一把**统一的尺子**——一个叫 SimulEval 的开源评估工具包,自动模拟"边听边译"的全过程,同时量出一个系统的**翻译质量**和**延迟**,让所有人第一次能在同一条件下公平比成绩。它后来成为 IWSLT 2020 首届同步语音翻译评测的官方评估工具,至今仍是这个领域的标准考卷。

**原论文**:Ma, X., Dousti, M. J., Wang, C., Gu, J., & Pino, J. (2020). *SimulEval: An Evaluation Toolkit for Simultaneous Translation*. EMNLP 2020 系统演示论文,第 144–150 页。预印本:[arXiv:2007.16193](https://arxiv.org/abs/2007.16193);代码:[facebookresearch/SimulEval](https://github.com/facebookresearch/SimulEval)。本文是对这篇论文的通俗解读。

## 先说清:同步翻译难在哪

普通机器翻译是"离线"的:把整句话读完,再一口气译出来。同步翻译不行,它必须**边听边译**:原文还没说完,译文就要先出去。区别画出来就是这样:

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="250" viewBox="0 0 760 250" role="img">
<text x="380" y="28" text-anchor="middle" font-size="20" font-weight="bold">离线翻译与同步翻译:过程对比</text>
<text x="10" y="66" font-size="17" font-weight="bold">离线翻译</text>
<rect x="10" y="76" width="420" height="32" fill="#bcd3f5" stroke="#5b84c4"/>
<text x="220" y="98" text-anchor="middle" font-size="16">先读完整句 x₁…x₁₀</text>
<rect x="440" y="76" width="310" height="32" fill="#f5d9bc" stroke="#c48a5b"/>
<text x="595" y="98" text-anchor="middle" font-size="16">再写出译文 y₁…y₁₀</text>
<text x="10" y="132" font-size="16" fill="#555">第一个译词,要等整句话读完才出现。</text>
<text x="10" y="168" font-size="17" font-weight="bold">同步翻译(wait-3 策略)</text>
<g font-size="16" text-anchor="middle">
<rect x="10" y="178" width="56" height="32" fill="#bcd3f5" stroke="#5b84c4"/><text x="38" y="200">读 x₁</text>
<rect x="70" y="178" width="56" height="32" fill="#bcd3f5" stroke="#5b84c4"/><text x="98" y="200">读 x₂</text>
<rect x="130" y="178" width="56" height="32" fill="#bcd3f5" stroke="#5b84c4"/><text x="158" y="200">读 x₃</text>
<rect x="190" y="178" width="56" height="32" fill="#f5d9bc" stroke="#c48a5b"/><text x="218" y="200">写 y₁</text>
<rect x="250" y="178" width="56" height="32" fill="#bcd3f5" stroke="#5b84c4"/><text x="278" y="200">读 x₄</text>
<rect x="310" y="178" width="56" height="32" fill="#f5d9bc" stroke="#c48a5b"/><text x="338" y="200">写 y₂</text>
<rect x="370" y="178" width="56" height="32" fill="#bcd3f5" stroke="#5b84c4"/><text x="398" y="200">读 x₅</text>
<rect x="430" y="178" width="56" height="32" fill="#f5d9bc" stroke="#c48a5b"/><text x="458" y="200">写 y₃</text>
</g>
<text x="500" y="200" font-size="16">……读一个、写一个</text>
<text x="10" y="238" font-size="16" fill="#555">只读了 3 个词就写出第一个译词——快,但要冒猜错的风险。</text>
</svg>
</figure>

难就难在**信息还没到齐就必须开口**。比如德语的动词常常躲在句尾:"Ich habe gestern das Buch *gelesen*"(我昨天这本书**读了**),"读"这个动作在最后一个词才露面。译员顺着译,译到一半还不知道这本书是被读了、买了还是烧了;想抢先开口,就得**预测**后文,猜错就翻车。

所以每个同步翻译系统的每一步,都只做一个二选一的决定:**读**(再多听一点)还是**写**(再多译一点)。决定这个的规则叫**策略**。最有名的简单策略是 **wait-k**(Ma et al., 2019):先读 k 个词,之后读一个、写一个交替进行。k 越大越稳、越慢;k 越小越快、越险。

## 评估的麻烦:多了一个"延迟"维度

评价离线翻译,只看一件事:译得好不好,标准分是 BLEU(把机器译文与人工参考译文比对重合度)。评价同步翻译还要多看一件事:**等得久不久**,也就是延迟。这里先说清:本文说的"延迟"不是电脑跑得快不快,而是**开口翻译之前需要先听进去多少原文**——听得越少就开口,延迟越低。

2020 年之前,这个领域的延迟测量是一团乱账,论文里列了三条:第一,**指标定义不精确**,尤其对"切分"含糊其辞——文本按词还是按子词切?语音按片段还是按秒算?切法不同,分数不可比。第二,**指标本身五花八门**:平均比例、平均延迟、可微平均延迟……各家挑对自己有利的报。第三,**几乎没人公开测量代码**,同名指标各家算出来也不一样。结果就是:A 说自己延迟 3.2,B 说 2.8,你根本不知道 B 是不是真更快,还是仅仅尺子不同。

SimulEval 的工作因此分两半:先把延迟指标**严格地写成数学**(包括从文本推广到语音),再写出一套**自动模拟同传并打分**的软件。下面先看数学——其实只需要一个记号。

## 把问题写成数学:只需要一个记号 dᵢ

设源句 X 有 |X| 个词(语音任务里是 |X| 段音频,第 j 段时长记为 Tⱼ),参考译文记为 Y*,系统实际输出的译文 Y 有 |Y| 个词。系统一步步地读和写,我们盯住每一个译词,记:

**dᵢ = 写下第 i 个译词时,已经读进来的源文量**

文本任务里,如果写 yᵢ 时已经读了 j 个源词,就有 **dᵢ = j**;语音任务里,读的是时长,**dᵢ = T₁ + T₂ + … + Tⱼ**(单位:秒)。举个具体的:d₁ = 3,意思是"读了 3 个源词,才写出第 1 个译词"。

就这么简单。整个系统的延迟,浓缩成一串数字 D = (d₁, d₂, …, d_|Y|)。所有延迟指标,都是对这串数字做的不同统计。质量则等译完之后再算:把 Y 和 Y* 比对,得 BLEU(工具还内置 TER、METEOR)。接下来是三把先后出现的尺子,一把比一把讲究。

## 第一把尺子:AP——平均读了百分之几

**平均比例**(Average Proportion,Cho & Esipova, 2016)是最直观的想法:写每个译词时平均读过的源文,占全句的百分之多少。

**AP =(d₁ + d₂ + … + d_|Y|)/(|X| × |Y|)**

AP 在 0 到 1 之间,越小越快。但它有个硬伤:**尺子会随句子长度变形**。拿 wait-3 策略来说,源、译都是 10 个词时 AP = 0.72(下一节会算);同样的策略、同样的等待习惯,换成 100 个词的长句,AP 却变成 0.52——系统没变快,是尺子变了。此外 AP 在 [0, 1] 上分布也不均匀:从 0.9 降到 0.8 很容易,从 0.7 降到 0.6 难得多,同样的 0.1 不是同样的进步。这把尺子只能粗看。

## 第二把尺子:AL——平均落后理想译员几个词

**平均延迟**(Average Lagging,Ma et al., 2019)的想法巧妙得多:先请出一位**理想译员**作参照——他零等待、匀速翻译,产出的译文和你的系统一模一样,只是开口时机完美。匀速意味着:写第 i 个词时,理想译员恰好读了 (i−1)/γ 个源词,其中 **γ = |Y| / |X|** 是译文与源文的长度比(每读 1 个源词,平均要写出 γ 个译词,所以每写一个词"消耗" 1/γ 个源词)。

**AL =(1/τ) × [ (d₁ − 0) + (d₂ − 1/γ) + … + (d_τ − (τ−1)/γ) ]**

每一项 dᵢ − (i−1)/γ,就是写第 i 个词时你比理想译员多读了几个源词,也就是**落后了几个词**;把这些落后量平均起来,就是 AL。其中 τ 是"第一次把源句读完"时写到的译词序号——读完之后的部分,落后无从谈起,不计入。

AL 的好处是实实在在的:单位就是"词",说"AL = 3"就是"平均落后 3 个词",谁都懂;而且它**长度不变**,10 个词的句子和 100 个词的句子算出的 AL 可以直接比。这也成了后来最常用的延迟指标。

## 第三把尺子:DAL——不许"追回"落后的进度

AL 有个可钻的空子:它只算到 τ 为止,而且落后量可以靠后面"赶工"抵消。更极端的情形是模型**提前收尾**——没听完就把译文写完、吐出句末标记。论文图 1 专门画了这种情形:模型一旦停笔,它相对理想译员的"落后"甚至会变成负数,等于抢跑还得了便宜分。

**可微平均延迟**(Differentiable Average Lagging,Cherry & Foster, 2019)的修法是给延迟序列加一条单调性规矩:先造一个调整后的延迟 d′ᵢ,

**d′₀ = 0;d′ᵢ = max( dᵢ , d′ᵢ₋₁ + 1/γ )**

意思是:每写一个词,调整后的延迟**至少增加 1/γ**——理想译员写每个词也要"消耗"这么多源文,你已经落下的进度,永远不许靠后面猛赶追回来。然后把 AL 公式里的 d 换成 d′,并且对**全部**译词求平均(不再只算到 τ):

**DAL =(1/|Y|) × [ (d′₁ − 0) + (d′₂ − 1/γ) + … + (d′_|Y| − (|Y|−1)/γ) ]**

(它叫"可微",是因为这个定义经过改造后可以放进训练里当损失函数用,不过在 SimulEval 里它只是一把更严的尺子。)

## 一个算例:三把尺子一起量 wait-3

把三把尺子放到同一个例子上,全都算一遍,就都懂了。设源句和译句都是 10 个词(|X| = |Y| = 10,所以 γ = 1),用 wait-3 策略:先读 3 个词,然后读一个写一个;读完最后两个词之后,把剩下的译词连着写完。延迟序列是:

| 第 i 个译词 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| dᵢ(已读源词) | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 10 | 10 |
| 理想策略应读 (i−1)/γ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| 落后量 dᵢ − (i−1)/γ | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | — | — |

- **AP** =(3+4+5+6+7+8+9+10+10+10)/(10×10) = 72/100 = **0.72**。这正是论文里给的数字;而同一策略在 100 词长句上 AP = 0.52,尺子变形的毛病当场现形。
- **AL**:τ = 8(写第 8 个词时刚好读完 10 个源词),落后量一路都是 3,平均 **AL = 3**——不多不少,正是它开头先等的那 3 个词。
- **DAL**:d′ 序列是 3, 4, 5, 6, 7, 8, 9, 10, 11, 12(最后两步 d 不再涨,但 d′ 按规矩各加 1),每一项 d′ᵢ − (i−1) 仍都是 3,**DAL = 3**。

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="470" viewBox="0 0 760 470" role="img">
<text x="380" y="30" text-anchor="middle" font-size="20" font-weight="bold">wait-3 的延迟曲线(源、译各 10 个词,γ = 1)</text>
<rect x="108" y="50" width="252" height="88" fill="#ffffff" fill-opacity="0.88" stroke="#cccccc"/>
<line x1="120" y1="74" x2="162" y2="74" stroke="#2563eb" stroke-width="3"/>
<text x="170" y="80" font-size="16">实际延迟 dᵢ(wait-3)</text>
<line x1="120" y1="100" x2="162" y2="100" stroke="#888888" stroke-width="2" stroke-dasharray="6 4"/>
<text x="170" y="106" font-size="16">理想策略 (i−1)/γ</text>
<line x1="120" y1="126" x2="162" y2="126" stroke="#dc2626" stroke-width="2.5" stroke-dasharray="6 4"/>
<text x="170" y="132" font-size="16">调整延迟 d′ᵢ(DAL)</text>
<line x1="90" y1="60" x2="90" y2="410" stroke="#333" stroke-width="2"/>
<line x1="90" y1="410" x2="700" y2="410" stroke="#333" stroke-width="2"/>
<g font-size="16" fill="#555">
<text x="78" y="415" text-anchor="end">0</text>
<text x="78" y="325" text-anchor="end">3</text>
<text x="78" y="235" text-anchor="end">6</text>
<text x="78" y="145" text-anchor="end">9</text>
<text x="78" y="55" text-anchor="end">12</text>
<text x="90" y="434" text-anchor="middle">0</text>
<text x="210" y="434" text-anchor="middle">2</text>
<text x="330" y="434" text-anchor="middle">4</text>
<text x="450" y="434" text-anchor="middle">6</text>
<text x="570" y="434" text-anchor="middle">8</text>
<text x="690" y="434" text-anchor="middle">10</text>
</g>
<g stroke="#e3e3e3"><line x1="90" y1="320" x2="690" y2="320"/><line x1="90" y1="230" x2="690" y2="230"/><line x1="90" y1="140" x2="690" y2="140"/><line x1="90" y1="50" x2="690" y2="50"/></g>
<text x="26" y="235" font-size="16" text-anchor="middle" transform="rotate(-90 26 235)">已读源词数 dᵢ</text>
<text x="700" y="434" text-anchor="end" font-size="16" fill="#555">第 i 个译词</text>
<line x1="90" y1="410" x2="690" y2="140" stroke="#888888" stroke-width="2" stroke-dasharray="6 4"/>
<polyline points="150,320 210,290 270,260 330,230 390,200 450,170 510,140 570,110 630,110 690,110" fill="none" stroke="#2563eb" stroke-width="3"/>
<g fill="#2563eb"><circle cx="150" cy="320" r="5"/><circle cx="210" cy="290" r="5"/><circle cx="270" cy="260" r="5"/><circle cx="330" cy="230" r="5"/><circle cx="390" cy="200" r="5"/><circle cx="450" cy="170" r="5"/><circle cx="510" cy="140" r="5"/><circle cx="570" cy="110" r="5"/><circle cx="630" cy="110" r="5"/><circle cx="690" cy="110" r="5"/></g>
<polyline points="570,110 630,80 690,50" fill="none" stroke="#dc2626" stroke-width="2.5" stroke-dasharray="6 4"/>
<g fill="#dc2626"><circle cx="630" cy="80" r="4"/><circle cx="690" cy="50" r="4"/></g>
<line x1="390" y1="200" x2="390" y2="290" stroke="#111" stroke-width="1.6"/>
<line x1="384" y1="208" x2="390" y2="200" stroke="#111" stroke-width="1.6"/><line x1="396" y1="208" x2="390" y2="200" stroke="#111" stroke-width="1.6"/>
<line x1="384" y1="282" x2="390" y2="290" stroke="#111" stroke-width="1.6"/><line x1="396" y1="282" x2="390" y2="290" stroke="#111" stroke-width="1.6"/>
<text x="402" y="250" font-size="16">差 3 个词 = AL</text>
<text x="255" y="285" font-size="16" fill="#2563eb">实际延迟 dᵢ</text>
<text x="520" y="262" font-size="16" fill="#666">理想策略</text>
</svg>
</figure>

*图:蓝线是 wait-3 每写一个词时已读的源词数;灰虚线是理想策略;两条线之间的竖直距离恒为 3,就是 AL。红虚线是 DAL 的调整延迟:源文读完之后 d 不再增长,但 d′ 仍按每词 +1 爬升,落下的进度不许追回。*

## 从文本到语音:把"词"换成"秒"

三把尺子本来都是为文本定义的,SimulEval 的另一半工作是把它们**搬到语音任务上**——这正是乱象最重的地方(有人按片段算,有人按秒算)。搬法很自然:dᵢ 本来就是"已消费的源文量",语音里它天然是**已听音频的秒数**。于是:

**AP_speech =(d₁ + … + d_|Y|)/(|Y| × (T₁ + … + T_|X|))**

分母里的 (T₁ + … + T_|X|) 是整段音频的总时长。AL 的搬法多一个关键修正:理想译员改为**按参考译文 Y\* 的长度匀速产出**,即理想延迟 d\*ᵢ =(i−1) ×(音频总时长)/ |Y\*|,于是

**AL_speech =(1/τ′) × [ (d₁ − d\*₁) + … + (d_τ′ − d\*_τ′) ]**,τ′ 是第一次听完整段音频时写到的译词序号;DAL 里的 γ 也相应换成 **γ_speech = |Y\*| /(音频总时长)**,单位是"每秒应产出的译词数"。

为什么理想译员要改按参考译文算?还是防提前收尾:语音里有长停顿,模型很容易在停顿处误判"说完了",过早吐出句末标记,交出一份过短的译文。若理想线按系统自己的短译文算,它反而能占便宜;按参考译文的长度拉理想线,提前收尾就无利可图。这个修正同时也回填给了文本版的 AL 定义讨论——是这篇论文在指标本身上的一个实质贡献。

## 工具本身:服务器出题,客户端答题

数学之外,SimulEval 是一套真能跑的软件,结构是**服务器—客户端**:

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="320" viewBox="0 0 760 320" role="img">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#333"/></marker></defs>
<text x="380" y="30" text-anchor="middle" font-size="20" font-weight="bold">SimulEval 的结构:服务器出题,客户端答题</text>
<rect x="20" y="60" width="320" height="210" rx="10" fill="#eef4fc" stroke="#5b84c4"/>
<text x="180" y="94" text-anchor="middle" font-size="18" font-weight="bold">服务器(Server)</text>
<g font-size="16">
<text x="42" y="128">保管数据:源文 + 参考译文</text>
<text x="42" y="158">收到 READ → 发出下一段源文</text>
<text x="42" y="188">收到 WRITE → 收译词、记延迟</text>
<text x="42" y="218">全部译完 → 统一算分:</text>
<text x="42" y="248">BLEU · AP · AL · DAL</text>
</g>
<rect x="420" y="60" width="320" height="210" rx="10" fill="#fdf3e7" stroke="#c48a5b"/>
<text x="580" y="94" text-anchor="middle" font-size="18" font-weight="bold">客户端(Client)</text>
<g font-size="16">
<text x="442" y="128">Agent:你的模型 + 策略</text>
<text x="442" y="158">policy:这一步读还是写?</text>
<text x="442" y="188">predict:写时生成下一个译词</text>
<text x="442" y="218">State:记住已读、已写的内容</text>
<text x="442" y="248">预处理 / 后处理(如分词)</text>
</g>
<line x1="342" y1="140" x2="418" y2="140" stroke="#333" stroke-width="2" marker-end="url(#arr)"/>
<text x="380" y="128" text-anchor="middle" font-size="16">源片段 xⱼ</text>
<line x1="418" y1="185" x2="342" y2="185" stroke="#333" stroke-width="2" marker-end="url(#arr)"/>
<text x="380" y="173" text-anchor="middle" font-size="16">译词 yᵢ</text>
<text x="380" y="228" text-anchor="middle" font-size="16" fill="#555">经 REST 接口</text>
<text x="380" y="302" text-anchor="middle" font-size="16" fill="#555">两边可以合在一台机器上跑,也可以分开——比赛时正是分开的(见下文)。</text>
</svg>
</figure>

**服务器**只做四件事:读入源文和参考译文;客户端说 READ,就发下一段源文;客户端说 WRITE,就收下译词并记下这一刻的延迟 dᵢ;全部结束后统一算分(句级指标逐句算,语料级指标最后汇总)。**客户端**里有两样东西:一个 **Agent**(智能体),装着你的模型和策略;一个 **State**(状态),替 Agent 记着已经读过的源文、已经写出的译文,还负责预处理和后处理(文本里比如分词,语音里比如把音频转成声学特征)。

对使用者来说,要写的代码少得惊人:只需定义一个 Agent 类,实现两个函数——**policy**(看当前状态,决定这一步 READ 还是 WRITE)和 **predict**(决定 WRITE 时,生成下一个译词)。论文给的 wait-k 例子,核心就是这么几行:

```python
class WaitKTextAgent(TextAgent):
    def policy(self, state):
        # 已读比已写多出的部分还不到 k 个词、且源文没读完 → 继续读
        if len(state.source) - len(state.target) < self.waitk \
           and not state.finish_read():
            return READ
        return WRITE

    def predict(self, state):
        # policy 返回 WRITE 时被调用,生成下一个译词
        return self.model.predict(state)
```

一条命令就能启动评估(服务器与客户端也可以分开启动);评估中途断了还能续跑。工具还带一个**网页可视化界面**:评估完打开页面,鼠标划过原文,就能看到那一刻译文写到了哪里、模型在哪儿等了、哪儿抢了——对理解一个策略的实际行为非常直观。

为什么非要把服务器和客户端分开?IWSLT 2020 的案例给出了答案。那是首届同步语音翻译评测:为了防作弊,测试集的源端**不能发给参赛者**。有了这个结构,组织者只需在服务器端保管数据,参赛者把自己的 Agent 打包成 Docker 交上来,组织者在统一环境里逐个运行、统一打分——不管你的系统用什么框架写的,考的都是同一张卷子。这也是 SimulEval 第一个大规模实战用例。

## 看成绩的正确方式:一条曲线,而不是一个数

同步翻译的成绩永远不能只报一个数。同一个系统,把策略从 wait-3 换成 wait-7,质量会涨、延迟也会涨。所以标准报法是**画一条曲线**:横轴延迟(AL),纵轴质量(BLEU),每个点是一个策略设置(比如 wait-1、wait-3、wait-5……),连起来就是这个系统的"质量—延迟权衡曲线"。比较两个系统,就比两条曲线:谁的曲线更靠左上(同样的延迟下质量更高,或同样的质量下延迟更低),谁就更好。SimulEval 把算分口径统一之后,这些曲线才第一次真正可比。

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="460" viewBox="0 0 760 460" role="img">
<text x="380" y="30" text-anchor="middle" font-size="20" font-weight="bold">成绩要看一条曲线:质量—延迟权衡(示意)</text>
<line x1="90" y1="60" x2="90" y2="400" stroke="#333" stroke-width="2"/>
<line x1="90" y1="400" x2="700" y2="400" stroke="#333" stroke-width="2"/>
<g font-size="16" fill="#555">
<text x="78" y="405" text-anchor="end">0</text>
<text x="78" y="320" text-anchor="end">10</text>
<text x="78" y="235" text-anchor="end">20</text>
<text x="78" y="150" text-anchor="end">30</text>
<text x="78" y="65" text-anchor="end">40</text>
<text x="90" y="426" text-anchor="middle">0</text>
<text x="210" y="426" text-anchor="middle">2</text>
<text x="330" y="426" text-anchor="middle">4</text>
<text x="450" y="426" text-anchor="middle">6</text>
<text x="570" y="426" text-anchor="middle">8</text>
<text x="690" y="426" text-anchor="middle">10</text>
</g>
<text x="26" y="230" font-size="16" text-anchor="middle" transform="rotate(-90 26 230)">质量(BLEU),越高越好</text>
<text x="395" y="452" text-anchor="middle" font-size="16" fill="#555">延迟(AL,单位:词),越左越快</text>
<line x1="90" y1="115" x2="690" y2="115" stroke="#888888" stroke-width="2" stroke-dasharray="6 4"/>
<text x="686" y="105" text-anchor="end" font-size="16" fill="#666">离线翻译的质量上限</text>
<polyline points="150,255 210,204 270,170 390,141 510,128 630,121" fill="none" stroke="#2563eb" stroke-width="3"/>
<g fill="#2563eb"><circle cx="150" cy="255" r="5"/><circle cx="210" cy="204" r="5"/><circle cx="270" cy="170" r="5"/><circle cx="390" cy="141" r="5"/><circle cx="510" cy="128" r="5"/><circle cx="630" cy="121" r="5"/></g>
<g font-size="16" text-anchor="middle">
<text x="150" y="238">wait-1</text>
<text x="210" y="187">wait-2</text>
<text x="270" y="153">wait-3</text>
<text x="390" y="124">wait-5</text>
<text x="510" y="111">wait-7</text>
<text x="630" y="146">wait-9</text>
</g>
<text x="150" y="88" font-size="17" fill="#2563eb">↖ 越靠左上越好</text>
</svg>
</figure>

*图:同一系统换不同 wait-k 得到的一串点(示意曲线,非论文实测数据)。等得越久质量越好,但收益递减,逐渐逼近离线翻译的上限。*

## 它留下了什么,又没解决什么

SimulEval 的分量不在某个公式,而在**它成了标准**:定义写死、代码开源、比赛背书。此后同步翻译论文报延迟,大多直接用它计算,AP/AL/DAL 成了通用语言;再有人报出"延迟更低",读者终于可以追问一句:是同一把尺子量的吗?

也要说清它的边界。第一,这套指标量的是**算法延迟**(开口前需要多少源信息),不是**真实延迟**——模型算得慢不慢、机器卡不卡,不在这把尺子里;真实部署里两者都要算,后来的评估工作又把计算时间补了进去。第二,质量端仍然靠 BLEU 这类自动指标,它们对译文好坏的判断和人类感受并不总是一致。第三,只要有固定的尺子,就会有针对尺子的优化——DAL 防住了提前收尾,但"防作弊"和"作弊"之间的拉锯不会停。尺子统一了,考试才公平;但考得好,不等于真的译得好,这条界限值得一直记着。

回到开头那间考场:这篇论文最值得学的,其实是一种做研究的基础设施意识——当一个领域连"怎么量"都没有共识时,先把尺子造好、把定义写死、把代码公开,往往比再刷高一两个点更能推动所有人往前走。

## 参考文献

- Ma, X., Dousti, M. J., Wang, C., Gu, J., & Pino, J. (2020). SimulEval: An Evaluation Toolkit for Simultaneous Translation. *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations*, 144–150. arXiv:2007.16193. 代码:https://github.com/facebookresearch/SimulEval
- Ma, M., Huang, L., Xiong, H., et al. (2019). STACL: Simultaneous Translation with Implicit Anticipation and Controllable Latency using Prefix-to-Prefix Framework. *Proceedings of ACL 2019*, 3025–3036.(wait-k 策略与 AL 指标出处)
- Cherry, C., & Foster, G. (2019). Thinking Slow about Latency Evaluation for Simultaneous Machine Translation. arXiv:1906.00048.(DAL 指标出处)
- Cho, K., & Esipova, M. (2016). Can Neural Machine Translation Do Simultaneous Translation? arXiv:1606.02012.(AP 指标出处)
- Papineni, K., Roukos, S., Ward, T., & Zhu, W.-J. (2002). BLEU: A Method for Automatic Evaluation of Machine Translation. *Proceedings of ACL 2002*, 311–318.
- Ansari, E., Axelrod, A., Bach, N., et al. (2020). Findings of the IWSLT 2020 Evaluation Campaign. *Proceedings of the 17th International Conference on Spoken Language Translation*, 1–34.
