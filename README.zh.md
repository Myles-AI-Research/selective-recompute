# 循环模型中的选择性重算

[English](README.md)

一行程序先读取一个寄存器，据此决定接下来读哪个寄存器。后续的一次更正可能同时改变答案和答案的来源。若这一行在休眠时仍只监听原来的来源，就可能错过更正。

**跳过一行能省时间吗？** 如果下一行需要这一行的结果，跳过它就可能出错。如果结果还没被读取就遭到覆盖，即便更新正确，也可能白费功夫。[原研究](note.pdf)探讨哪些行可以安全地休眠。[成本补充研究](costs/supplement.pdf)则衡量每行还需计算一个向量时，这些决策要付出多大代价。

[预印本 v1.1.1](https://github.com/Myles-AI-Research/selective-recompute/releases/tag/v1.1.1) 为[原研究](manuscript/BUILD.md)和[补充研究](costs/manuscript/BUILD.md)提供了可编辑的 LaTeX 源文件和数据检查程序。测量结果和证明均未改变。

## 什么时候跳过一行才划算？

我们在同一个参数已冻结的程序执行器中加入了实际的矩阵运算。一种简单的对照方法是从首个变化处起更新其后的所有行。我们让它与逐个监测来源的控制器有同样的机会复用先前结果。

| CPU 对比 | 两轮运行均胜出的设置数 |
|---|---:|
| 监测来源与更新后缀对比，循环向量为 64 维 | 54 组中有 42 组 |
| 同样的对比，双方都在键未变时复用该键上次的结果 | 54 组中有 9 组 |
| 从最终输出反向追溯，分别与两种缓存方法对比，运行五轮，宽度为 16、32 和 64 | 两项对比均为 81/81 |

[缓存机制的证明](costs/Cross.lean)解释了为何第一项对比中的优势大多消失了。如果跳过的行保留了完整的输入键，两种调度方式又都以这个键缓存结果，那么它们执行高成本投影运算的行和轮次就完全相同。不过，两者找出这些行所花的时间仍可能不同。

在只运行五轮时，我们可以先确定各行从何处读取，再只计算最终答案所需的向量。之所以可行，是因为读取地址完全由符号决定。在完整深度下，按顺序遍历一次是更强的对照。实验使用合成输入，在单个 CPU 线程上运行，既不能说明 GPU 上的性能，也不能证明能为语言模型提速。

[运行补充实验](costs/README.md) · [查看配对结果](costs/tables/summary.csv) · [查看漏检变化的例子](costs/example.py) · [成本研究初版 v1.1.0](https://github.com/Myles-AI-Research/selective-recompute/releases/tag/v1.1.0)

若使用克隆的仓库，请用 Python 3.10 或更高版本运行以下命令。若使用独立的补充材料压缩包，请进入解压后的目录，跳过第一行。

```sh
cd costs
python -B verify.py
```

该命令会核对补充材料清单，利用保存的测量值重建十张表，并重放选定的失败案例。[原生程序和 Lean 操作说明](costs/README.md)介绍了如何编译、重新实验和核验证明。

## 哪些行可以休眠？

原研究测试了一个通过训练得到的小型程序执行器，未向它提供依赖图中的边。**如果两次读取都通过局部检查，监测两个来源就足够了。否则，该行继续运行。** 在一个 96 行的测试程序中，同时改变前面的两个符号会使某个结果翻转，单独改变其中任意一个却都没有影响。在这一步，要在所有可能的联合变化下都能判断是否可沿用原结果，至少需要监测四个来源。四个来源也确实足够。控制器此时选择不休眠，仍可复现完整的参考轨迹。即使更新的行数更少，它相较于连续更新整个后缀也没有稳定的速度优势。允许的轮数足够多时，按顺序遍历一次更快。

论文讨论了该实验与已有的证书、监视文字、增量计算和循环推理之间的关联。本研究的独特证据包括训练后某一行的反例、经核对的整数投票、配对干预，以及对同一冻结算子的成本测量。代码没有训练通用的依赖关系预测器。模型架构给定了行边界、名称字母表和两次读取的选项。训练时提供最终符号，可以每行都提供，也可以只提供最后一行。数据均为合成数据。

[阅读论文](note.pdf) · [核验证明](Watch.lean) · [查看测量结果](tables/quality.csv) · [复现实验](EXPERIMENT.md)

## 快速核对原研究

在仓库根目录下，用 Python 3.10 或更高版本运行以下命令。

```sh
python -B study.py check
```

该命令仅使用标准库，将 [evidence.zip](evidence.zip) 读入临时存储区，检查文件哈希值，重算报告中的汇总表，并对照 [Watch.lean](Watch.lean) 中的整数列表核验四来源示例。请预留 200 MB 临时空间。不要启用 Python 优化选项，这些选项会禁用断言。若要将失败案例保存在新文件夹中供检查，请运行 `python -B study.py unpack records`。若只需运行小型精确示例，请执行 `python -B witness.py records`。

若要仅凭标准库，从输入文本和训练所得的权重重建失败案例，请运行以下命令。

```sh
python -B exhaustive.py
```

该命令会检查首次出现不一致的轮次、九个自由符号的全部 262,144 种补全方式，以及选取三个来源的全部 286 种组合。受影响的是从一开始计数的第 14 行。源代码和证明中的索引是 13。在这个案例中，沿用旧值的执行结果碰巧与解释器一致，完整网络反而算错了。

## Lean 证明

请使用 [lean-toolchain](lean-toolchain) 指定的版本，即带 Std 的 Lean 4.36.0。在 Linux 上将 Lean 工具加入 PATH 后，在本目录中运行以下命令。

```sh
export LEAN_PATH=.
lean -j1 -o Watch.olean Watch.lean
leanchecker -v Watch
```

重放时，Lean 内核会连同导入的模块一起检查。[证明日志](tables/check.log)列出了 29 个声明及其依赖的公理。这不表示研究经过外部核验或同行评审。

| 论文条目 | Watch 命名空间下的声明 | 核验范围 |
|---|---|---|
| 命题 1 | silent_iff, transport, replay, firstDefect | 任意有限轮数，精确标记变化的比特，每行要么在上次求值时通过认证，要么保持活跃 |
| 命题 2 | allVotes, noVotes, margin, uniqueWin, ceilingVote, leader, one, chain | 自由投票者可选任意类别。平票时优先选索引较小者。取并集可保持自适应读取的结果 |
| 二元选择器 | two, necessary, fixed | 局部可能必须监测两个来源，若固定使用同一个集合，则可能需要三个 |
| 命题 3 | Row.control, Row.pinned, Row.sufficient, Row.necessaryPins, Row.liveChange | 索引为 13 的行上的整数实例，允许任意同时替换 |
| 正权投票 | subLe, thresh, collision, safety, pad, zeroBase, joint, ratio | 与子集和问题的精确等价关系及权重不等式。未对复杂性类别作形式化断言 |
| 顺序对照 | ordered | 仅依赖严格在前的行，以及按顺序求得的行方程组的解 |

这些证明以数学定义的投票和转移规则为起点。文本解析器、浮点表构造、数值层面的来源迁移、生成的程序、C++ 控制流和实际耗时均另行检查。整数证明未认证训练时使用的连续网络。[witness.py](witness.py) 将全部五份权重列表和两个输入状态与 Lean 中的字面量逐一比对。

## 重新运行实验

请使用 Linux、Python 3.10+ 和支持 GCC 或 Clang 内建函数的 C++17 编译器。测试过的 CPU 版本使用 GCC 13.3.0 编译，选项为 `-O3 -std=c++17 -ffp-contract=off`。驱动程序可通过 `CXX` 接收编译器可执行文件的路径。请使用全新的输出路径，依次运行以下命令。

```sh
python3 -B study.py predict rerun
python3 -B study.py bench rerun
python3 -B study.py aggregate rerun
```

预测步骤会重新构建两个原生程序，运行开发集上的网格实验和两个测试轮数设置，并检查所选配置和质量表。基准测试在笔记本电脑上需要几分钟。每次输出的耗时会有所不同。基准测试和预测命令只需要 Python 标准库与编译器，无需 GPU 或互联网连接。若要比对第二次运行的数值，[replication](replication/) 中提供了另一次独立构建的计时汇总。该目录中的校验和文件标明了此次构建生成的 CSV 文件。只有最初一组实验保留了原始时钟采样记录。[initial.patch](initial.patch) 记录了最初七个区块的计时实验所用的源代码。在 Linux 上，可用 `patch -o initial.cpp engine.cpp < initial.patch` 重建这份源代码。当前引擎加入了直接比较轨迹的功能，以及供 events.cpp 包含该引擎的开关。十一个区块的实验使用当前源代码。

若要独立核对数值，请在单独的 Python 3.13 环境中安装 NumPy 2.3.2，然后运行以下命令。

```sh
python -B study.py audit independent
```

该命令会重新生成原始输入，在 NumPy 中重放稠密模型，重建配对测试和失败记录，进行软状态与位置消融实验，并与存档输出比对。也可将 `independent` 换成 `rerun`，核查原生程序重跑的结果。已保存的结果来自 Windows x64 上的 Python 3.13，训练使用 PyTorch 2.8.0+cpu，在单个 CPU 线程上进行。要在新文件夹下重新训练，请使用上述 PyTorch 构建版本和 NumPy 版本，执行 `python -B learn.py training-copy`。请保留所有随机种子。数值库、编译器和硬件都可能影响学到的权重或舍入结果，因此我们提供了冻结的十进制参数文件。默认复现流程不包括重新训练。

原生基准测试请使用随附的输入和模型文件。要重现首页中依据开发集做出的分组，请运行 `python -B strata.py`。该子组是在查看结果后选定的。

请用 Python 3.11+ 和 Tectonic 0.17.0 运行 `python -B paper.py rebuilt.pdf`，生成 PDF。要生成补充材料，请在仓库根目录运行 `python -B costs/paper.py costs/rebuilt.pdf`。两条命令都会在编译前核验表格所依据的数据。参见[主文 LaTeX 源文件](manuscript/paper.tex)、[补充材料 LaTeX 源文件](costs/manuscript/paper.tex)以及[离线检查和 PDF 检查](manuscript/BUILD.md)。

原来的排版脚本见 [v1.1.0](https://github.com/Myles-AI-Research/selective-recompute/tree/v1.1.0)。实验流程、列定义和注意事项见 [EXPERIMENT.md](EXPERIMENT.md)。

## 署名与许可

引用重新排版的版本时，请注明下文对应的标题、Selective Recompute contributors、[v1.1.1](https://github.com/Myles-AI-Research/selective-recompute/releases/tag/v1.1.1) 和适用的许可协议。

[成本补充研究](costs/)可独立使用。引用时请注明 *When does skipping a row pay?*、Selective Recompute contributors、v1.1.0 和[发布页](https://github.com/Myles-AI-Research/selective-recompute/releases/tag/v1.1.0)。原创软件和 Lean 源文件采用 [MIT](costs/LICENSE) 许可。论文、说明文字、表格及适用的原始记录采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。署名、修改和第三方条款见[补充材料的署名与例外](costs/SCOPE.md)。

[版本 1.0](https://github.com/Myles-AI-Research/selective-recompute/tree/v1.0.0)。原创程序与证明代码以及代码补丁采用 [MIT 许可](LICENSE)。原创文字和表格，包括 LaTeX 稿件内容，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。在相关权利适用的范围内，合成数据、模型参数和实验记录也按 CC BY 4.0 处理。引用时请注明 *When can a recurrent model safely skip a step?*、版本 1.0、材料来源或存档标识符以及许可协议。请标明所作修改。复制软件或其中的实质性部分时须保留 MIT 许可声明。混合文件、例外和贡献说明见 [SCOPE.md](SCOPE.md)。这不意味着外部作品也获得了许可。
