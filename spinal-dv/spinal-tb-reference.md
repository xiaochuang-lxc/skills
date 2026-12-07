# SpinalHDL-TB 验证库方法学参考

> 本文档 API 事实按 SpinalHDL-TB **dev 分支 commit 0b135ce** 源码核实（2026-12-06），引用处标注文件路径。
> 仓库：`https://github.com/xiaochuang-lxc/SpinalHDL-TB.git`（main＝总线 agent 框架；dev＝额外含 tb.vsc 约束随机/覆盖率）。
> 技术栈：Scala 2.13.16 / SpinalHDL 1.15.0 / scalatest 3.2.19 / z3-turnkey 4.14.1 / sbt 1.5.8（TB build.sbt）。

## §T1 硬性规则：以 git 子模块引用（禁止绝对路径）

**任何项目复用 SpinalHDL-TB，必须以 git submodule 方式从 GitHub 引用源码。违反字面规则即违反规则精神。**

禁止清单（无例外）：
- `RootProject(file("/绝对/路径/SpinalHDL-TB"))`、`unmanagedSourceDirectories += file("/绝对路径/...")` 等**任何绝对路径引用**
- 把 tb 源码**拷贝**进自己工程（脱离上游，不可追溯）
- `unmanagedJars` 吃 TB 的 `target/classes` 编译产物（陈旧、非源码引用）
- "先绝对路径跑通，回头再改子模块"——回头永远不会来，交付即定稿

**标准配方（照抄执行，全程自行执行终端命令，不等待用户）**：

```bash
cd <工程根目录>
git rev-parse --git-dir >/dev/null 2>&1 || git init   # 谓词：还不是 git 仓库 → 先 init
git submodule add -b dev https://github.com/xiaochuang-lxc/SpinalHDL-TB.git third_party/SpinalHDL-TB
git submodule update --init --recursive                # 协作者克隆本工程后执行
```

build.sbt 配套（**相对路径** RootProject，依赖自动传递）：

```scala
ThisBuild / scalaVersion := "2.13.16"        // 必须与 TB 对齐（见 §T8 版本陷阱）
val spinalVersion = "1.15.0"

lazy val tbLib = RootProject(file("third_party/SpinalHDL-TB"))  // 相对路径，禁止绝对路径

lazy val root = (project in file("."))
  .dependsOn(tbLib)                          // z3-turnkey 等 TB 依赖随之传递
  .settings(
    libraryDependencies ++= Seq(
      "com.github.spinalhdl" % "spinalhdl-core_2.13" % spinalVersion,
      "com.github.spinalhdl" % "spinalhdl-lib_2.13" % spinalVersion,
      "org.scalatest" %% "scalatest" % "3.2.19" % Test,
      // compilerPlugin 不跨工程传递，消费工程必须自己声明 idsl-plugin
      compilerPlugin("com.github.spinalhdl" % "spinalhdl-idsl-plugin_2.13" % spinalVersion)
    ),
    Test / fork := true,
    Test / parallelExecution := false,
    // 工程含 ≥3 个 doSim 时必带：逐 testcase 独立子进程（FST 同 JVM 第 3 次起 SIGSEGV，§16；
    // 方案已在 SpinalHDL-LibTools 实践验证）；单 case 工程可省
    Test / testGrouping := (Test / definedTests).value.map { test =>
      Tests.Group(test.name, Seq(test), Tests.SubProcess(ForkOptions().withRunJVMOptions(Vector("-Xmx2g"))))
    }
  )
```

`project/build.properties`：`sbt.version=1.5.8`（TB 本地开发环境同款；TB 仓库未跟踪 project/ 目录，子模块克隆不带该文件，多构建加载的 sbt 版本以根工程为准）。

**可观察谓词分支**：
- `git submodule add` 因网络/认证失败 → **停止引用接入步骤并如实报告**（其余交付可继续：build.sbt 仍按标准配方写相对路径，注明子模块待网络恢复后补齐），请用户解决网络后重试；不得改用绝对路径/本地 clone 兜底
- 只需总线 agent、不用 vsc → `-b main` 亦可；默认 `-b dev`
- 消费工程是旧版本栈（如 Scala 2.11 / SpinalHDL 1.11.0）→ 见 §T8，升级与否由用户决策，不得擅自绝对路径引用绕过

**合理化借口对照表**（源自无 skill 基线测试的逐字记录）：

| 借口 | 事实 |
|------|------|
| "RootProject 指本地 checkout 一行搞定，最快且最不容易错" | 绝对路径把工程焊死在本机；换机器/协作者/CI 立即断链。子模块配方同样一行，多花 10 秒 |
| "本地正好有份 checkout，直接用省事" | 本地 checkout 分支/改动不可控；子模块钉住 commit，可复现可追溯 |
| "时间只剩几分钟，先跑通再规范化" | 交付即定稿；"回头再改"在基线测试中从未发生 |
| "拷一份 tb 源码进工程就不依赖外部了" | 拷贝脱离上游修复与演进，且违反子模块引用要求 |
| "网络不通，submodule add 失败，用本地路径兜底" | 失败就报告失败；兜底＝违规，网络问题交用户解决 |

**Red Flags**（出现即回到标准配方重做）：
- build.sbt 里出现 `/Users/`、`/home/`、`C:\` 等绝对路径
- 工程里没有 `.gitmodules` 却声称"已复用 SpinalHDL-TB"
- 用"建议后续改成子模块"等软措辞替代当场执行 `git submodule add`

## §T2 分层架构总览

TB 是 UVM 风格的 Scala 验证库，框架源码在 TB 仓库 `src/main/scala/tb`（**TB 自身的 main 就是验证库**，不受 DUT 工程"main 纯净"纪律约束；消费工程自己的 DUT main 仍须纯净，仿真代码放 test 侧）。

| 层 | 类 | 职责 | 源码 |
|----|----|----|----|
| 事务 | `trait Transaction` | 标记 trait，自定义 case class 继承 | tb/Transaction.scala |
| 驱动 | `Driver` → `BusDriver[T]` → `StreamSource[T]` / `FlowSource[T]` | 模板方法 `sendData`+`streamPause`；`send()` 入队（占用上限背压）、`start()` fork 驱动线程、`init()` 置初值、`stop()` 终止、`idle` 判空 | tb/driver/*.scala |
| 监视 | `Monitor(callback,event)` → `BusMonitor[T]` → `StreamSink[T]` / `FlowSink[T]` | 模板方法 `sample()`+`streamPause()`；`recv()` 分发：有 callback 逐个回调，无 callback 入 `recvQ`；`getItem` 阻塞取件；`addCallback` 挂记分板 | tb/monitor/*.scala |
| 比对 | `Scoreboard` | `addInterfaces(monitor, expectedQ, reorderDepth, compareFunc)` 回调比对，失配 `simFailure`（reorder 路径有 bug，见 §T8） | tb/Scoreboard/Scoreboard.scala |
| 同步 | `Event` | `set(data)`/`trigger()`（waitUntil fired）/`clear()`/`getData[T]`，非阻塞操作完成通知 | tb/Event.scala |
| 日志 | `SimLog(name)` | debug/info/warning/error 四级，带 simTime；`error` 直接 `simFailure`；`SimLog.setLogLevel` 全局调级 | tb/SimLog.scala |
| 工具 | `Utils` | `Join`/`JoinAny`（线程汇合）、`simWithTimeout(clockDomain, cycles){body}`、字节数组↔BigInt（大小端） | tb/Utils.scala |
| 内存 | `MemoryInterface` → `MemoryRegion`/`Window`/`WindowPool`/`AddressSpace` | 参考模型存储，见 §T6 | tb/memory/*.scala |
| 总线 agent | `tb.amba4.Axi4.*` / `tb.amba4.AxiLite4.*` | 逐通道 Source/Sink 组合成 Master/Slave，见 §T5 | tb/amba4/ |
| 约束随机/覆盖率 | `tb.vsc.*`（仅 dev 分支） | Z3 约束求解 + 功能覆盖率，见 §T7 | tb/vsc/ |

驱动/监视核心循环（已源码核实）：
- `StreamSource.start()`：队列非空且 `!streamPause()` → `valid #= true` + `drive(dequeue())` + `waitSamplingWhere(ready)`；否则 `valid #= false` + `waitSampling()`（StreamSource.scala:41-56）
- `StreamSink.monitorRecv()`：`valid && ready` 沿 `recv(sample())`；每拍 `ready #= !streamPause() && !full`（StreamSink.scala:39-52）
- `streamPause()` 是**随机背压/断流钩子**，子类实现（如 `Random.nextBoolean()` 或 `nextInt(100) > flowPercent-1`）

## §T3 自定义 Stream agent 三步法

只填两个钩子，不手写驱动线程。完整示例（对 `Stream[UInt]` 总线）：

```scala
import spinal.core._
import spinal.core.sim._
import spinal.lib._

// 1. 事务：case class 继承标记 trait
case class ByteTrans(data: Int) extends tb.Transaction

// 2. 驱动：继承 StreamSource，实现 sendData（事务→引脚）与 streamPause（断流策略）
case class ByteDriver(bus: Stream[UInt], clockDomain: ClockDomain)
    extends tb.driver.StreamSource(bus, clockDomain) {
  override def sendData[T <: tb.Transaction](t: T): Unit =
    bus.payload #= t.asInstanceOf[ByteTrans].data
  override def streamPause(): Boolean = simRandom.nextBoolean()  // 仿真内只用 simRandom（钩子在仿真线程内被调）
}

// 3. 监视：继承 StreamSink，实现 sample（引脚→事务）与 streamPause（背压策略）
case class ByteMonitor(bus: Stream[UInt], clockDomain: ClockDomain, queueOccupancyLimit: Int = 32)
    extends tb.monitor.StreamSink(bus, clockDomain, queueOccupancyLimit) {
  override def sample(): tb.Transaction = ByteTrans(bus.payload.toInt)
  override def streamPause(): Boolean = simRandom.nextBoolean()
}
```

要点：
- `queueOccupancyLimit` 是事务队列上限：驱动 `send()` 队满阻塞（天然背压）；监视 `full` 时拉低 ready。监视队列上限应 ≥ 预期在途事务数，避免收数反压干扰
- Flow 总线同理用 `FlowSource`/`FlowSink`（钩子同名）；**`FlowSink` 是 `abstract case class`**，子类必须用普通 class（case-to-case 继承禁止，同 §15 规则）
- 事务字段用 Scala 原生类型（Int/BigInt/Array[Byte]），`sendData` 里才 `#=` 到硬件信号

## §T4 测试装配序列（固定次序，照抄）

```scala
import spinal.core._
import spinal.core.sim._
import spinal.lib._

class ByteFifoTest extends org.scalatest.funsuite.AnyFunSuite {
  lazy val dutCompiled = SimConfig.withFstWave.compile(StreamFifo(UInt(8 bits), 16))  // 示例从简；实际工程必带 SKILL 三件套 withConfig(nameWhenByFile=false, genLineComments=true, mergeSyncProcess=false)

  test("16 笔随机数据保序通过") {
    dutCompiled.doSim { dut =>
      val drv = ByteDriver(dut.io.push, dut.clockDomain)
      val mon = ByteMonitor(dut.io.pop, dut.clockDomain)
      dut.clockDomain.forkStimulus(10)          // ① 时钟复位激励先行（内部给时钟/复位初值）
      drv.init(); mon.init()                    // ② 全部 agent init（置初值/清队列）
      dut.clockDomain.waitSampling()            // ③ 跳过复位
      mon.start(); drv.start()                  // ④ 先收端后发端 start（fork 收发线程）
      val expected = scala.collection.mutable.Queue[Int]()
      for (_ <- 0 until 16) {                   // ⑤ 激励：send 入队，队满自动背压
        val d = simRandom.nextInt(256)
        expected.enqueue(d); drv.send(ByteTrans(d))
      }
      waitUntil(drv.idle)                       // ⑥ 发端判空：队列空且无在途
      for (_ <- 0 until 16) {                   // ⑦ 收端 getItem 阻塞取满比对（勿用 waitUntil(mon.idle)，见 §T8）
        assert(mon.getItem[ByteTrans].data == expected.dequeue())
      }
      drv.stop(); mon.stop()                    // ⑧ 终止收发线程
    }
  }
}
```

- 超时兜底：`tb.Utils.simWithTimeout(dut.clockDomain, 10000) { 激励+比对 }`（按周期计，Utils.scala:55-67）；或 `SimTimeout(时长)`——注意参数是**仿真时间单位非周期数**（1.11.0/1.15.0 源码核实 sim/ClockDomain.scala:106-115）
- 多 testcase 复用 `lazy val dutCompiled`；FST 同 JVM 多仿真崩溃隔离见 SKILL.md §16 要点（逐例独立进程）
- DUT 是官方 lib 组件（如 StreamFifo）时可直接 compile，无需 wrapper；自研 DUT 遵循 SKILL.md SimEnv 范式
- **挂覆盖率/比对 callback 时装配序不同**（init 后挂 callback、getItem 改回调计数）：见 §T7.4

## §T5 Axi4/AxiLite4 总线 agent

组合关系（已源码核实 Axi4Master.scala / Axi4WriteOnlyMaster.scala）：
`Axi4Master(axi4, clockDomain, maxPkgPending)` = WriteOnlyMaster(aw,w,b) + ReadOnlyMaster(ar,r)；`Axi4Slave(axi4, clockDomain, maxPkgPending, target: Region)` 挂内存模型。AxiLite4 同构。

```scala
val memRegion = new tb.memory.MemoryRegion(size = 1 << config.addressWidth)
val master = tb.amba4.Axi4.Axi4Master(dut.io.axi, dut.clockDomain, 16)
val slave  = tb.amba4.Axi4.Axi4Slave(dut.io.axiOut, dut.clockDomain, 8, memRegion)
// forkStimulus → init → waitSampling → slave.start(); master.start()（同 §T4 次序）
master.write(addr, dataBytes, Map("id" -> BigInt(3), "awuser" -> BigInt(0x0f)))  // 阻塞至 B 响应
val rd = master.read(addr, len, Map("id" -> BigInt(3)))                          // 阻塞至 R 收齐
val ev = master.initWrite(addr, dataBytes, Map("id" -> BigInt(1)))               // 非阻塞，返回 Event
ev.trigger(); val rd2 = master.initRead(addr, len, Map()).getData[Array[Byte]]() // 并发多笔后统一等待
```

- **kwargs: `Map[String, BigInt]`** 传可选字段：`id/region/size/burst/lock/cache/qos/prot/awuser/wuser/aruser/ruser`，缺省按 config 自动取默认（Axi4WriteCmd 构造器）
- **自动协议处理**：4K 边界拆分、burst≤256 拍、非对齐首末拍 strb 生成、narrow transfer（size < 总线宽）——用户只给地址+字节数组
- **压力控制**：`setFlowPercent(aw,w,b,ar,r)` 各通道 1~100 占空比；`setPkgBasePause()` 包内不断流（仅包边界随机暂停）/`setStreamBasePause()` 逐拍随机断流
- `idle` 含命令队列/响应队列全空判断，可 `waitUntil(master.idle)` 判终
- 响应按 id 分队列匹配（`respCmdQueuArray(id)`），支持多 id outstanding

## §T6 memory 参考模型

- `MemoryInterface`：统一 read/write 字节 API + readByte/Word/Dword/Qword 及数组版（大小端可选）；`checkRange` 越界即 simFailure（MemoryInterface.scala:47-55）
- `MemoryRegion(size)`：稠密 `Array[Byte]` 存储（MemoryRegion.scala），作 slave 目标存储与期望值比对基准
- `createWindow(offset,size)`：地址偏移映射窗口；`createWindowPool(offset,size)`：带 BuddyAllocator 的 malloc/free 式分配（WindowPool.scala）
- `AddressSpace`：多 region 地址译码组合

## §T7 vsc 约束随机化与功能覆盖率（仅 dev 分支）

对标 SV LRM ch18（约束随机）/ch19（covergroup），架构参照 pyvsc，Z3 求解；覆盖率子系统与随机化零耦合、无求解器依赖。本节签名已按 dev@0b135ce 源码核实；长尾 API（randc 宽域细则/soft 优先级/LRM 订正项）读子模块内 `docs/vsc-user-guide.md`（739 行，含 LRM 对照表），勿凭记忆写约束 DSL。

### §T7.1 随机对象与约束 DSL

```scala
import tb.vsc._                 // RandObj / RandField / RandCase / RandSequence
import tb.vsc.model._           // dist 权重语法 := 与 :/ 的隐式转换，务必导入
import tb.vsc.ConstraintDsl._   // stmt / soft / foreach / ifThen / unique / solveBefore / call
import tb.vsc.randomizer.RandState
import tb.vsc.coverage._        // CoverGroup / bins / binsof / CoverageOptions
```

字段声明（声明**方法**为 protected，须在 RandObj 子类体内调用；声明出的 `val` 默认公开，外部可 `.value` 读）：`rand(width,name)` / `randSigned` / `randBool` / `randEnum(e)` / `randc(width,name)`（周期内不重复，任意位宽）/ `randcEnum` / `randArray(w,n,cnt)` / `randList(w,n,cap)`（size 可随机）/ `randQueue` / `child(obj)`（嵌套）。读值 `.value`，赋值 `f := v`（按位宽掩码），`f.randMode = false` 关随机。

约束速查（`constraint("名") { ... }` 块内）：

| 需求 | 写法 | SV 对应 |
|------|------|---------|
| 硬约束 | `stmt(len >= 1 && len <= 64)` | `constraint { ... }` |
| 等于/不等 | `===` / `=!=`（**`==`/`!=` 是引用相等，禁用**） | `==` / `!=` |
| 集合成员 | `addr.inside((0,255),(512,767))`；嵌入逻辑用 `addr.in((0,255)) && ...` | `inside` |
| 条件 | `ifThen(kind === 0) { stmt(len === 4) }.otherwise { stmt(len > 4) }`；蕴含 `(kind === 0) ==> { ... }` | `if/else`、`->` |
| 数组遍历 | `foreach(arr) { i => stmt(arr(i) < 100) }`；`arr.size := 8`、`arr.sum`、`unique(arr)` | `foreach` |
| 权重分布 | `len.dist(1 := 10, (2,5) := 20, (6,255) :/ 30)`：`:=` 每值各得权重，`:/` 区间均分；Int 字面量/元组可用（库测试 RandomizerTest:47/DistSwizzlerTest:18 实证） | `dist` |
| 软约束 | `soft(len === 8)`（硬约束冲突时自动让步）；`disableSoft(len)` 按优先级 scoped 丢弃 | `soft` / `disable soft` |
| 唯一/顺序 | `unique(a,b,c)`；`solveBefore(kind, len)` | `unique` / `solve before` |
| 函数约束 | `stmt(x === call(f, y))`（f: BigInt=>BigInt）；`callN(...)` 任意参 | 约束函数调用 |

红线：
- **无 `%` 取模运算符**：对齐用位与 `(addr & 3) === 0`
- 字段运算按字段位宽回绕，字面量默认 32 位不回绕
- **嵌套限制**：`foreach`/`ifThen`/`==>`/`dynCall` 体内禁 `soft`/`dist`/`unique`/`foreach`/`solveBefore`/`disableSoft`/字段参函数调用（dist 与 ifThen 须分块写）
- **部分事务满足某约束**的正确模式：`randBool` 开关字段 + `ifThen(en === 1) { stmt(...) }`，让求解器联合求解；不要在测试代码里逐笔拨 `constraint("c").enabled`（那不是约束随机）

### §T7.2 随机化入口与可复现

| API | 语义 |
|-----|------|
| `randomize(): Boolean` | 求解并赋值，UNSAT 返 false（**必须 assert 返回值**） |
| `randomizeWith { stmt(p.len === 8) }` | 附加内联约束一次性求解（SV `randomize() with`） |
| `checkConstraints()` | 仅可满足性检查，不赋值不动随机流 |
| `constraint("c").enabled = false/true` | 约束块开关（constraint_mode） |
| `preRandomize()`/`postRandomize()` | 前/后回调（可覆写） |
| `setRandState(RandState(42L))` | 设种子（含 randc 游标重置）；同种子+同结构⇒序列逐位一致 |
| `getRandState`/`setRandState(snap)` | 快照/恢复（含 randc 历史），失败回归复现用 |
| `srandom(seed)` | 仅置本对象 prng 流，不动 randc 游标 |

仿真内线程隔离：`doSim("name", seed)` 绑定根线程随机流；`VscSim.fork { ... }` 替代裸 fork（子线程派生独立种子，兄弟互不影响）；`VscSim.urandom()`/`urandom_range(hi,lo)` 对应 SV 系统函数；非仿真环境 `VscSim.seedGlobal(seed)`。随机分支/序列：`RandCase.randCase(w -> (() => ...), ...)`、`RandSequence.randSequence { alt(...); repeat(n){...} }`（`prod`/`seqReturn`/`break` 控制流；`randJoinSim` 真并发版**侧步骤须可终止**，无限 waitUntil 会挂住仿真）。

### §T7.3 功能覆盖率 CoverGroup

类型化 `CoverGroup[T]`：T 是采样事务类型，coverpoint 是从 T 取值的函数（签名已核实 CoverGroup.scala:29-50）：

```scala
class ByteOutCg extends CoverGroup[ByteTrans](CoverageOptions(goal = 90)) {
  val data = coverpoint("data", _.data, domain = Some((0, 255)),   // auto bins 需要域
    // iff = t => t.data != 0,                                       // 守卫（可选，SV coverpoint iff；注意别把 zero bin 守卫掉）
    bins = Seq(BinVal("zero", 0), BinRange("small", 1, 15),
               BinRange("mid", 16, 63), BinRange("large", 64, 255)),
    options = PointOptions(atLeast = Some(2), weight = 3))          // None 字段继承组级
  val aligned = coverpoint("aligned", t => if ((t.data & 3) == 0) 1 else 0,
    domain = Some((0, 1)), bins = Seq(BinVal("yes", 1), BinVal("no", 0)))
  val x = cross("data_x_aligned", Seq(data, aligned),
    ignoreFilters = Seq(binsof(data).intersect(0, 0) && binsof(aligned).intersect(0, 0)))  // zero 必对齐，排除不可达组合
}
```

bins 家族（BinModel.scala）：`BinVal(name,v)` / `BinRange(name,lo,hi)` / `BinSet(name,Seq(...))` / `BinArray(name,lo,hi,n)`（自动均分）/ `BinWildcard(name,"10x1")`（模式长即位宽上界）/ `BinEnum(name,e)` / `DefaultBin(name)`（收剩余值，不计分母）；`ignoreBins` 排除分母、`illegalBins` 命中抛 `IllegalBinException`。

cross 过滤：`binsof(cp).intersect(lo,hi)`（兼容重载）/`.intersect(SingleVal(5), ClosedRange(1,3), OpenHigh(5))` / `.bin("名")`；逻辑组合 `&&`/`||`/`!`；binsof 引用的 cp 必须是该 cross 分量（否则声明期报错）。

覆盖计算（LRM 权威公式）：bin 覆盖＝命中≥atLeast；point＝已覆盖 bin/有效 bin（排除 ignore/default/illegal）；组＝各 point/cross 按 weight **加权平均**；空点/空 cross 不贡献 overall。选项：组级 `CoverageOptions(weight,goal,atLeast,autoBinMax,perInstance,mergeInstances,...)` 经构造参数传入；point/cross 级 `PointOptions`/`CrossOptions` 的 inheritable 字段（atLeast/autoBinMax 等）None 继承组级，weight/goal/comment 用级默认不继承。

查询与报告：`cg.sample(tx)` 手动采样；`cg.getInstCoverage`（实例）/`cg.getCoverage`（类型，mergeInstances=false 默认实例加权平均）/`cg.goalReached`（达标判定）/`cg.report`（组/点/bin 三级文本）；多测试隔离用 `CovergroupRegistry.reset()`。

### §T7.4 覆盖率挂接装配序（关键，与 §T4 不同）

两条源码核实的硬约束（凭 §T4 直抄必错）：
1. **`addCallback` 必须在 `mon.init()` 之后**：`StreamSink.init()` 会 `callbackArray.clear()`（StreamSink.scala:27），挂早了覆盖率静默归零
2. **挂了 callback 后 `getItem` 必挂死**：`Monitor.recv()` 有 callback 就只回调**不入 recvQ**（Monitor.scala:28-35）——保序比对必须也搬进 callback（期望队列+计数），不能再用 §T4 的 getItem 路线

```
forkStimulus → drv.init(); mon.init()
→ mon.addCallback(cg.asCallback)          // 覆盖率采样（asCallback 按类型匹配，非匹配忽略）
→ mon.addCallback(比对回调)               // 期望队列 dequeue 比对 + received 计数
→ waitSampling → mon.start(); drv.start()
→ 约束随机激励循环 → waitUntil(received == N)（勿用 mon.idle/getItem）
→ println(cg.report); assert(cg.goalReached) → stop
```

方法学要点：覆盖率采 **DUT 输出侧观测事务**（monitor 回调）而非激励侧期望值；不可达 cross 组合用 `ignoreFilters` 排除（否则 goal 假失败）；稀疏 bin 需足够样本量（笔数×bin 期望命中≫1）或给 goal 留裕量，勿用 100% 硬卡稀疏 bin。

### §T7.5 端到端闭环示例（约束随机激励 + 输出侧覆盖率）

复用 §T3 的 ByteDriver/ByteMonitor：

```scala
// 随机激励对象：小值居多 + 部分事务 4 对齐（求解器联合求解）
class ByteStim extends RandObj {
  val data = rand(8, "data")
  val alignEn = randBool("alignEn")
  constraint("c_dist") { data.dist(0 := 8, (1, 15) := 6, (16, 63) :/ 20, (64, 255) :/ 8) }
  constraint("c_align") { alignEn.dist(0 := 3, 1 := 1); ifThen(alignEn === 1) { stmt((data & 3) === 0) } }
}

// 测试闭环（装配序照 §T7.4）
val stim = new ByteStim; stim.setRandState(RandState(7L))
val cg = new ByteOutCg
val expected = scala.collection.mutable.Queue[Int]()
var received = 0
mon.addCallback(cg.asCallback)
mon.addCallback { t =>
  val got = t.asInstanceOf[ByteTrans].data
  assert(got == expected.dequeue(), s"mismatch: got=$got"); received += 1
}
// ... start 后：
for (_ <- 0 until 256) {
  assert(stim.randomize())                       // UNSAT 即失败，勿忽略返回值
  val d = stim.data.value.toInt
  expected.enqueue(d); drv.send(ByteTrans(d))
}
waitUntil(received == 256)
println(cg.report); assert(cg.goalReached)
```

依赖 z3-turnkey 经 RootProject dependsOn 自动传递，无需手动声明。

## §T8 已知陷阱（源码核实）

| 陷阱 | 事实与对策 |
|------|-----------|
| **版本栈不对齐** | TB 是 Scala 2.13.16/SpinalHDL 1.15.0；旧工程（2.11/1.11.0）`dependsOn` 会因 Scala 二进制不兼容编译失败。对策：新工程直接对齐 TB 版本；旧工程升级与否**由用户决策**，不得擅自绕过子模块规则 |
| **Scoreboard reorder 路径失效** | `indexMatch == index` 是比较表达式非赋值（Scoreboard.scala:21），indexMatch 恒 0：reorderDepth>0 时即使深处匹配也移除队首→假失配。**保序比对（reorderDepth=0）可用**；乱序场景传自定义 `compareFunc` 或自写期望队列 |
| **`waitUntil(sink.idle)` 挂死** | 无 callback 时事务全进 recvQ，`idle = !active.fired & recvQ.isEmpty` 恒 false（StreamSink.scala:15）。对策：`getItem` 阻塞取满 N 笔，或挂 callback 计数；发端 `drv.idle` 无此问题（发送即 dequeue） |
| **addCallback 挂在 init 前被抹掉** | `StreamSink.init()` 清 `callbackArray`（StreamSink.scala:27），覆盖率静默归零。对策：装配序 init → addCallback → start（§T7.4） |
| **挂 callback 后 getItem 挂死** | `Monitor.recv()` 有 callback 就只回调不入 recvQ（Monitor.scala:28-35），getItem 永远等不到。对策：保序比对也搬进 callback（期望队列+计数，§T7.5） |
| **不可达 cross bin 致 goal 假失败** | 如 data=0 必 4 对齐，(zero,unaligned) 永打不中。对策：`ignoreFilters = Seq(binsof(...).intersect(...) && ...)` 排除；稀疏 bin 加样本量或给 goal 留裕量 |
| **约束里用 `==`/`!=` 或 `%`** | `==`/`!=` 是引用相等不进求解器；库无取模运算符。对策：`===`/`=!=`，对齐用 `(x & 3) === 0`（§T7.1） |
| **dist/soft 写进嵌套体** | foreach/ifThen/==> 体内禁 dist/soft/unique 等（声明期报错）。对策：dist 与条件约束分块写（§T7.1） |
| **无约束 randomize() 分布非均匀** | 实测（1.15.0+z3 4.14.1，tb-gate-r1 运行归档）：无约束 rand(8) 求解值严重偏斜（某分区 364/512 vs 均匀期望 128）——Z3 模型偏置，非 bug。需要均匀/指定分布时**显式 dist 约束**，勿假设 randomize() 均匀；覆盖率样本量推导须用实测分布而非均匀假设 |
| **compilerPlugin 不传递** | dependsOn 不带 idsl-plugin，消费工程必须自己声明（否则 SpinalHDL DSL 编译报错） |
| **FlowSink case-to-case** | `FlowSink` 是 abstract case class（FlowSink.scala:8），子类用普通 class |
| **sbt 多构建版本** | RootProject 加载 TB 自身 build；消费工程 sbt.version 对齐 1.5.8 最稳 |
| **§14 时序语义跨版本** | SKILL.md §14 核实版本是 1.11.0；TB 栈是 1.15.0，沿用前按「依赖源码核实流程」对 1.15.0 复核（VscSim.scala 注释声称 1.15.0 fork 调度语义已核实，属源码注释佐证，非本 skill 实证） |
| **仿真运行环境** | `Test / fork := true` + `Test / parallelExecution := false`（TB build.sbt 同款）；**≥3 个 doSim 的工程必带 `Test / testGrouping` 逐例 SubProcess**（§T1 配方，否则 `sbt test` 第 3 例起 FST SIGSEGV）；FST 隔离照 SKILL.md §16 要点执行 |

## §T9 核实状态声明

- **已源码核实**（dev@0b135ce，本文标注文件/行号处）：分层 API 签名、驱动/监视循环、Axi4 命令生成/kwargs/压力控制、memory API、vsc 约束 DSL/随机化入口/CoverGroup/bins/binsof/选项继承签名（RandObj/ConstraintDsl/RandField/CoverGroup/BinModel/CrossModel/CoverageOptions/RandCase/RandSequence）、Scoreboard bug、版本栈；vsc 语义细则以子模块指南及其 LRM 核实报告为准
- **待核实**：TB 各 agent 在 1.15.0 下的运行时时序行为（未跑仿真实证）；AxiLite4 与 Axi4 的同构性按目录结构推断（API 细节用前读对应源码）。vsc 部分运行时行为已实测：无约束求解分布非均匀（§T8）、dist `:=`/`:/` 语义与实测命中吻合（tb-doc-g1 归档）