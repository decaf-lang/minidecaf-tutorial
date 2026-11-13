# 实验指导 step13：寄存器分配算法改进

step13 的目标是实现论文 [*TOPLAS'1996: Iterated Register Coalescing*](https://dl.acm.org/doi/pdf/10.1145/229542.229546) 提出的寄存器分配算法，并以此代替 [step5 中提到的当前代码框架中的分配算法](../step5/example.html#简单的启发式寄存器分配算法)。

语法上没有改动。

我们只接受 pdf 格式的实验报告，你需要将报告放在仓库的 `./reports/<branch-name>.pdf`，比如 stage 6 的实验报告需要放在 `stage-6` 这个 branch 下的 `./reports/stage-6.pdf`。整个 stage 6 只需要提交一份报告。

对于 stage 6 的 CI 按照如下步骤来进行：
- 首先，运行 step1-step13 的所有测例，如果全部通过则进入下一步，反之 CI 失败
- 之后，会在 step13 的测例上，将 stage 6 的运行性能与 stage 5 最新 commit 的运行性能进行对比，输出汇总结果，这一步的性能结果y不会影响 CI 结果
- 最后会检查是否存在报告，如果不存在则 CI 失败

性能对比结果的模拟输出如下所示（数据均为模拟）：
```
Stage6 performance comparison
Stage5 commit: 123456...
Stage6 commit: abcdef...
Stage6 regression: 200 / 200
Stage5 performance correctness: 15 / 20
Stage6 performance correctness: 20 / 20
Improved performance cases: 19 / 20
Metric                            Stage5 paired  Stage6 paired     Stage6 all    Reduction  Count ratio
Static memory instructions                1,000            200            300       80.00%      5.0000x
Static assembly instructions              2,600          2,000          2,700       23.08%      1.3000x
Dynamic memory accesses                  50,000         10,000         15,000       80.00%      5.0000x
Dynamic instructions                    130,000        100,000        140,000       23.08%      1.3000x
Status: ok
```

四个性能指标依次表示：
- Static memory instructions：生成的汇编中读写内存的指令条数，例如 `lw`、`sw`。
- Static assembly instructions：生成的汇编指令总条数；`li`、`call` 等伪指令各计一条。
- Dynamic memory accesses：程序运行时实际发生的内存读取和写入次数。例如循环中的一条 `lw` 执行 1,000 次，就计 1,000 次读取；统计范围为测例代码，不包含启动代码和运行库。
- Dynamic instructions：程序运行时实际执行的机器指令总数，同一指令每执行一次计一次。统计范围同样为测例代码；伪指令按展开后实际执行的机器指令计数。

表格各列依次表示：
- Stage5 paired：stage 5 在两个分支都运行正确的测例上的指标**总量**。
- Stage6 paired：stage 6 在上述同一组测例上的指标总量，与 Stage 5 paired 直接比较。
- Stage6 all：stage6 在全部性能测例上的指标总量，包括 stage 5 未通过的测例。
- Reduction：配对指标的减少比例，即 `(Stage5 paired - Stage6 paired) / Stage5 paired × 100%`。正数表示计数减少，负数表示计数增加。
- Count ratio：配对指标的计数比，即 `Stage5 paired / Stage6 paired`。例如 `5x` 表示 stage5 的计数是 stage6 的 5 倍。

stage 6 的评分规则是：
- 基础得分：如果你的 stage 6 相较于 stage 5，在所有测例上均取得性能提升，则得满分，反之按照取得性能提升的测例数量折算
- bonus：如果你的 stage 6 相较于 stage 5 有卓越的性能提升，可以获得总评不超过 5 分的加分，助教会根据你的 CI 结果和实验报告来决定

在本地，你可以通过 `minidecaf-tests/README.md` 里面的指导进行测试，也可以自行构造更多样例进行测试，如果你构造了更多样例并且取得了良好的优化，请包含在实验报告中

如果你的测试集还不包括 step13 的样例，请运行 `git submodule update --recursive` 来更新，如果还是无法更新请联系助教

你需要：

1. 改进你的编译器，支持上面提到的寄存器分配算法。
   * 除了替换位于 `backend/reg/bruteregalloc.py` 的分配算法外，你可能还需要修改其他文件以适配算法的需求。如果你忘了这部分内容，可以看看 [step 6 的数据流分析一节](../step6/dataflow.md)。
   * 你需要**为代码添加合理的注释**以便批阅。
   * 你需要设计新测例（见本节实验指导），用以检测新分配算法的优化效果。
2. 完成实验报告（具体要求请看实验指导书的首页）。实验报告中需要包括：
   * 你的学号姓名
   * 简要叙述，为了完成这个 stage 你做了哪些工作（即你的实验内容）
   * 你的 CI 运行结果，包括性能提升测例数量、性能指标等
   * 详细说明你的代码的运行逻辑
   * **举例说明**：对于某几个测例（可以是任意 step 的测例），你在本节实验之前的代码编译出什么？本节实验之后编译出什么？它是如何被优化的？
   * 如果你希望介绍你自行设计的测例，可以分别使用改进前后的代码编译，比较访存和指令数量，解释优化发生的位置。
   * 如果你复用借鉴了参考代码或其他资源，请明确写出你借鉴了哪些内容。*并且，即使你声明了代码借鉴，你也需要自己独立认真完成实验。*
   * 如有代码交给其他同学参考，也必须在报告中声明，告知给哪些同学拷贝过代码（包括可能通过间接渠道传播给其他同学）。
