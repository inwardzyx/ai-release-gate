# AI 发布门禁平台（ai-release-gate）

> 把"改 AI（prompt / 模型 / 检索参数）"从 **改代码 + 重启 + 祈祷**，变成一次
> **可门禁、可灰度、可回滚、可审计**的发布。
> 业务是 AI，技术是后端：服务拆分、幂等、发号器、乐观锁、状态机、消息、超时预算。

**当前进度：W3 闭环**（config + release + gate + Python 执行器；8 条判据全绿）。门禁判定通过就留在 CANARY、不通过**自动回滚**。

---

## 一条命令起 MySQL

```powershell
docker run -d --name arg-mysql -p 3307:3306 -e MYSQL_ROOT_PASSWORD=arg_root_2026 `
  -v D:\ai-release-gate\deploy\init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro mysql:8.0

# 起 config-svc（本项目自己的库是 3307，不和别的项目混）
D:\tools\jdk-25.0.5+8\bin\java.exe -jar config-svc\target\config-svc-0.1.0-SNAPSHOT.jar
```

```powershell
# 冒烟 + 两条判据（幂等、版本号并发安全）
D:\Python-project\.venv\Scripts\python.exe scripts\smoke_config.py
```

---

## 服务与端口

| 服务 | 端口 | 库 | 状态 |
|---|---|---|---|
| config-svc | 8081 | `arg_config` | ✅ W1 完成 |
| release-svc | 8082 | `arg_release` | ✅ W1 完成 |
| gate-svc | 8083 | `arg_gate` | ✅ W2/W3 完成 |
| eval-executor（Python） | 8084 | — | ✅ W3（**stub 评分**，真实 105 题待接） |
| eval-executor（Python） | — | — | ⏳ W3 |

---

## config-svc 接口（已实现）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/config/versions` | 建版本；可带 `Idempotency-Key` 头 |
| GET | `/api/config/versions?promptKey=&limit=` | 版本列表（新的在前） |
| GET | `/api/config/versions/latest?promptKey=` | 最新版本；没有就 404 + `ApiError` |
| GET | `/api/config/ping` | 只证进程活着（不查库） |

**语义**：新建返回 **201 + Location**；命中幂等键返回 **200 + 同一个版本**。
错误体统一 `{code, message, traceId}`；每个响应都带 `X-Request-Id`。

---

## 判据（每条都能证明会红）

| # | 判据 | 现状 |
|---|---|---|
| 1 | 同一 `Idempotency-Key` 提交两次 ⇒ 201 然后 200，**同一 id** | ✅ 通过 |
| 2 | 30 并发建版本 ⇒ 30 个 201，版本号 **1..30 无重复** | ✅ 通过（修前 19/30 是 500） |
| 3a | 同一 tenant 1000 次读 ⇒ 结论完全一致 | ✅ 通过 |
| 3b | 桶号与**独立实现**（Python 版 SHA-256）20 个租户逐个一致 | ✅ 通过 |
| 3c | 过期 rev 改状态 ⇒ 409 CONCURRENT_MODIFICATION | ✅ 通过 |
| 3d | 回滚 = 指针切换：B 回滚后 gray 立刻回到 A | ✅ 通过 |
| 4a | canary 一个发布 ⇒ 恰好 1 个门禁任务 | ✅ 通过 |
| 4b | 同一 eventId 手工投 **100 次** ⇒ 仍只有 **1** 个任务 | ✅ 通过 |
| 4c | 消费完 pending = 0（每条都 ack 了） | ✅ 通过 |
| 5 | 门禁不通过 ⇒ **自动回滚**，/api/gray 立刻回到上一版 | ✅ 通过（B 门槛 0.9 > stub 0.8 ⇒ 回滚到 A） |
| 6 | 同一 job 重复回调 3 次 ⇒ 状态只变一次 | ✅ 通过（changed=false × 3，B 的 rev 不变） |
| 7 | 门禁通过 ⇒ 保持 CANARY、gatePassed=true（可人工放量） | ✅ 通过 |

---

## 踩坑记录

### 2026-11-25 · 版本号分配的竞态：正确性保住了，可用性没保住

**第一版**：`SELECT COALESCE(MAX(version),0)+1` → `INSERT`，靠唯一索引 `uk_key_ver` 兜底 + 冲突重试 3 次。

**实测（30 并发建版本）**：`{201: 11, 500: 19}`，日志里是
`Duplicate entry 'conc_key-11' for key 'cfg_version.uk_key_ver'`。

**问题在哪**：唯一索引只保证"不会出现两个同号"，**不保证请求能成功**。
重试次数追不上竞争窗口 —— 30 个线程同时读同一个 max，只有一个能插入，其余全在重试里耗完。

**第二版**：加一张发号器表 `cfg_counter(prompt_key, version)`，
用 `INSERT ... ON DUPLICATE KEY UPDATE version = version + 1` 原子领号，
同 key 的请求在这一行上串行；随后同一事务里读回自己领到的号。

**关键细节**：这一步**必须 `@Transactional`** —— 否则两条 JdbcTemplate 语句可能拿到不同连接，
行锁覆盖不到后面那条 `SELECT`，等于白做。

**复测**：`{201: 30}`，版本号 1..30 无重复。

**保留了什么**：`uk_key_ver` 没删。它从"主要手段"降级为"最后防线"——
主要手段会换，最后防线不该撤。


### 2026-11-25 · 我的**判据**写错了两次（假红，不是代码错）

第 7/8 步第一次跑是红的，但代码是对的，错在期望：

1. 第一次：我在"回滚第一个发布"之后又建第二个发布，期望回滚能回到第一个 —— 但那时**指针已经被清空**（第一个发布没有 prev），所以第二个发布的 `prev` 是 null。**发布 A 已被回滚，它就不该再作为回退目标**。
2. 第二次：期望"回滚唯一生效的版本 ⇒ gray 404"，但那个版本的 `prev` 是上一轮遗留的生效版本，指针**正确地**切到了它。

**教训**：判据红了不等于代码错，也不等于判据错 —— 要先分清"是期望错了还是实现错了"。
分不清就会出现两种坏结果：把对的代码改坏（迎合错误期望），或者把错的判据删掉（消灭证据）。
这次的结论是**改期望**，理由写在脚本注释里（"回滚目标 = prevReleaseId，没有 prev 才清空"）。

**另外**：这一条连"红"本身都依赖数据库当前状态 —— 同一个脚本连跑两次，`prev` 指向会变。
所以判据要么自己造干净状态，要么显式读取真实 `prev` 再断言（现在选后者）。


### 2026-11-25 · W2：至少一次投递 + 消费幂等（判据 4 全绿）

**链路**：`canary` 在同一事务里写 `outbox_event` → `OutboxPublisher`（每 300ms 扫表）投到 Redis Stream → `gate-svc` 消费组读取 → 幂等建 `gate_job` → ack。

| 判据 | 实测 |
|---|---|
| 4a 正常路径 | 一次 canary ⇒ 该发布**恰好 1** 个门禁任务 |
| 4b 重复投递 | 同一 `eventId` **手工投 100 次** ⇒ 该 eventId 仍只有 **1** 个任务（`uk_event` 挡掉 99 次） |
| 4c 可观测 | 消费完 `pending = 0`（每条都 ack 了） |

**为什么用 outbox 而不是"写完直接 XADD"**：
直接 XADD 有两个窗口 —— 事务回滚但消息已发（幽灵事件）、事务提交但进程崩了（丢事件）。
outbox 把"写业务"和"记事件"合成一个事务，投递失败下一轮再试，语义变成**至少一次**；
重复由消费端的唯一索引去掉。**"恰好一次"不是靠消息系统，是靠业务表的唯一约束。**

**ack 顺序**：必须"处理成功 → ack"。反过来（先 ack 后处理）在处理失败时消息就永久丢了；
而"处理成功但没 ack"的最坏结果只是重复投递 —— 被唯一索引挡住。两害相权。

### 2026-11-25 · W2 踩的坑

1. **Spring Data Redis 的 API 和我想的不一样**：手动 ack 用 `StreamReadOptions.empty().noack()`，
   不是 `autoAcknowledge(false)`（该方法无参）；`StreamReadRequest` 属于监听容器那套，不适用于 `opsForStream().read(...)`。
2. **`mvn -pl gate-svc` 单独构建会缺 common**：兄弟模块要先在反应堆里装好（`-am` 或整体构建）。
3. **构建时 jar 被正在运行的服务占着** → `repackage` 报 "Unable to rename"。
   跑服务期间改代码必须先停进程（这条在 policy-desk 也踩过，属于 Windows 特有）。


### 2026-11-25 · W3：闭环（门禁判定 + 自动回滚 + 回调幂等）

**链路全通了**：

```text
canary(门槛 0.50) → outbox → Stream → gate 建任务(快照 promptKey@version)
   → 提交 Python 执行器（202，不等结果）→ 执行器跑完回调
   → gate 写结果（幂等：只在"未判定"时生效）→ release-svc 判定
        ├─ 通过  → 保持 CANARY，等人放量（自动放量不该由门禁决定）
        └─ 不通过 → **自动回滚**（指针切回 prev）
```

实测（`scripts/smoke_gate_w3.py`）：

| 判据 | 实测 |
|---|---|
| 5 自动回滚 | B 门槛 0.90 > stub 0.80 ⇒ `state=ROLLED_BACK`，`/api/gray` 回到 A |
| 6 回调幂等 | 同一 job 回调 3 次，`changed=false` × 3；B 的 rev 保持不变（没被二次回滚） |
| 7 通过路径 | C 门槛 0.50 ⇒ 保持 `CANARY`、`gatePassed=true` |

**★ 诚实标注**：执行器现在的评分是 **stub（固定 0.80）**，只验证管道；
真实评测（接 campus 的 105 题 + McNemar）是下一步，接口已定成"给 jobId 交分数"，换实现不动调用方。

**三个坑**：
1. **Redis `XGROUP CREATE` 在 stream 不存在时失败**（Spring Data Redis 的 `createGroup` 不带 MKSTREAM）⇒
   先写一条占位消息建出 stream、建完组再删掉。否则"服务先起、发布后起"这种最正常的顺序下消费组根本建不出来。
2. **MySQL 没有 `ADD COLUMN IF NOT EXISTS`**，而把 `ALTER` 写进 `schema.sql` 会在**第二次启动**时报重复列 ⇒
   新列必须直接写进 `CREATE TABLE`。
3. **执行器是独立进程**：服务全绿 ≠ 端到端通。第一次跑判据时 gate 提交到 8084 超时，日志里才有线索 ——
   "每个服务都能 ping 通"不等于"链路能跑"。

### 2026-11-25 · W4：trace 跨进程 + 压测水位 + 故障注入

**判据 8 · 一次发布能在 4 个进程的日志里找到同一个 traceId**

```text
本次 traceId = w4trace-j2er9k
  config-svc 1   release-svc 2   gate-svc 3   executor 2
```

★ 关键点：**异步链路的 trace 必须跟着事件走，不能跟着线程走**。
同步调用靠 `X-Request-Id` 头；而"发布 → 门禁"是消息触发的，消费线程上没有那个头。
所以 `traceId` 写进 outbox 的事件体，消费者取出来放回 MDC，再用 HTTP 头带给执行器，回调时再带回来。
（同时修掉两处"成功路径不打日志"：不打就永远查不到，只有出错才有日志等于没有 trace。）

**判据 9 · 压测水位（/api/gray，应用每请求都要调的热路径）**

| 并发 | 请求数 | rps | p50 | p95 | p99 |
|---|---|---|---|---|---|
| 1 | 1,516 | 190 | 4.8 | 8.6 | 12.4 |
| 4 | 8,413 | 1,052 | 3.4 | 6.1 | 8.6 |
| 16 | 16,386 | **2,048** | 6.8 | 15.2 | 22.7 |
| 32 | 16,299 | 2,037 | 12.5 | **37.3** | 54.9 |

⇒ **单进程约 2000 rps 饱和，拐点在 16 并发**（32 并发吞吐不再涨、p95 变 2.5 倍）。
这也回答了"平台会不会拖慢主链路"：满负荷下 /gray 的 p95 是 15ms 量级，冷启动单请求 5ms。

**判据 10 · 执行器挂掉：任务不丢、恢复后自愈**

| 步骤 | 实测 |
|---|---|
| 杀掉执行器后发起发布 | **200 / CANARY**（发布不被下游拖死） |
| 8 秒后看任务 | 存在、`state=RUNNING`、`attempts=2`、`passed=NULL`（**没丢，只是没跑完**） |
| 拉起执行器 | 扫描器重投 ⇒ `attempts=3`、`state=PASS`、`score=0.8` |

**坑**：我第一次跑这条时，8084 上还留着**旧代码的执行器实例**，新进程 import 失败退出，旧进程继续服务 ——
`/ping` 照样 200，判据却"看起来通过了"。**端口上的进程是哪个、跑的是哪版代码，必须核实**（
和 policy-desk 那次"镜像里是旧 jar"是同一类事故）。

### 2026-11-25 · W5：接真评测（不再是 stub）

`EVAL_KIND=campus` 时，执行器会把 campus-policy-rag 的**盲出题集子集**打给 `/chat`，
按 gold 条款命中率打分（`命中数 / 题数`），再把分数回调给门禁。

| 判据 11 | 实测 |
|---|---|
| 门槛 0.50 + 真评测 4/5=0.80 | **通过**，保持 `CANARY`（job.detail：`campus 真评测: 4/5 命中 (0.8) | 6.9s`） |
| 门槛 0.90 + 同一个 0.80 | **不通过 ⇒ 自动回滚**，`/api/gray` 回到上一版 |

**★ 诚实边界（写在这里，不许含糊）**：这一版评的是 campus **当前生效**的那一版，
不是"本次发布会生效的那一版"——候选版本的 prompt/参数在 config-svc 里，而 campus 还不支持
"按版本取配置"。要真正做到"评候选版本"，下一步是让被评测服务接 config-svc。
所以现在的正确说法是：**门禁的判决依据是真的（真服务、真题集、真命中率），但被测对象是线上现状。**

### 2026-11-25 · 长任务把"扫描器"的假设打穿了（真 bug）

接上真评测后一次任务要 20~40 秒，而扫描器原来是"RUNNING 且 5 秒没更新就重投"⇒
**正在正常跑的任务会被当成卡死**，attempts 一路涨到 5（重投本身无害，但 attempts 这个指标废了）。

修法两条，缺一不可：
1. **提交失败就放回 QUEUED**（让"5 秒快速重投"只覆盖"没提交成功"）；
2. **RUNNING 用长租约**（300 秒）才允许重投 —— 租约必须**大于任务时长**，否则就是自己在制造假故障。

### 2026-11-25 · 第三次踩到"旧进程假绿"，这次加了机制而不是只加注释

判据第一次"通过"时，`detail` 里写的却是 `stub evaluator`：8084 上还是旧执行器，
新进程 bind 失败退出，**旧进程继续服务旧代码**。（同类事故：旧 jar / 旧镜像 / 旧执行器。）

这次除了记笔记，还做了两件事：
1. 执行器 `/ping` 现在报 `evalKind` 与 `codeMtime` —— 能一眼看出"跑的是哪个实现、代码改于何时"；
2. 判据 `smoke_campus_gate.py` **第一步就断言** `evalKind == "campus"`，不满足直接退出 ——
   **判据的第一件事应该是"我在测我以为的那个东西"。**

### 2026-11-25 · 扩到 20 题 + 用实测基线定阈值

**先把噪声量出来，再定门槛**（campus 的老规矩）：

| 跑次 | 命中 | 分数 | 耗时 |
|---|---|---|---|
| 第 1 次 | 18/20 | **0.90** | 31.7s |
| 第 2 次 | 18/20 | **0.90** | 59.5s |

⇒ **基线 0.90，两次一致（本样本内噪声 0）**；耗时 32–78 秒（波动来自 429 的退避等待）。
20 题比 5 题更有代表性：**均匀抽样**（等步长取题），不是"拿前 N 道"。

**阈值定 0.80**（= 基线 − 2 题）：允许一次小幅抖动，再差就回滚。
判据 11 复跑：门槛 0.80 ⇒ 通过（`18/20 命中 = 0.9 | 78.2s`）；门槛 0.95 ⇒ 自动回滚。

**★ 一个必须写进报告的坑：429 被当成"答错"**

第一版评测器把**任何异常都记为未命中**。同一版本因此跑出 18/20=0.90（70s）与 14/20=0.70（20s）——
快了一倍是因为请求被 campus 的限流打了 **429**（`/health` 里 `denied_rate` 涨了），
而我把"没调通"算成了"答错"。**这就是"缺失 ≠ 零"的现场版**：分数掉了 0.2，但它反映的是限流不是质量。

修法三条（缺一不可）：
1. 429/5xx/超时 **重试 + 退避**（尊重 `Retry-After`），最多 3 次；
2. 仍失败的记 `errored`，**不记 0 分**；
3. `errored > 10%` 就**抛异常** ⇒ 任务 ERROR ⇒ 门禁保持"未判定" ⇒ 扫描器重投。
   **宁可不判，也不许拿脏数据判决。**

**★ 第三次"旧进程假绿"之后，机制补上了**

判据说"通过"，但 `detail` 里还是 `4/5 命中`（旧的 5 题版本），`/ping` 也还是旧代码 ——
8084 上一直是旧执行器在服务。这次除了改 `stop_services.py`（原来按路径匹配，**执行器从来没被停掉**），
还让 `/ping` 报 `evalLimit` 与 `evalCodeMtime`，判据前置断言 `evalKind == campus && evalLimit >= 20`。
**判据的第一步必须是"我在测我以为的那个东西"。**

## 一条命令起全栈（2026-11-25）

```bash
mvn -DskipTests package           # 先把三个 jar 打出来（镜像只负责装进 JRE，不重复下载依赖）
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml ps     # 六个容器应全 healthy
```

实测（空库从头）：

| 容器 | 状态 |
|---|---|
| arg-mysql-compose / arg-redis-compose | healthy |
| arg-config-svc / arg-release-svc / arg-gate-svc | healthy |
| arg-eval-executor | healthy |

起完直接跑判据：`python scripts/smoke_release.py`（4 条）与 `python scripts/smoke_gate_w3.py`（异步链路）——
**都在容器里跑通，不是"容器 up 就算成功"**。

几个刻意的选择：
- **mysql 映射 3308 / redis 映射 6381**：宿主机上已经有开发用的 3307/6380，默认不冲突。
- **镜像不跑 mvn**：jar 是刚 build 的，镜像只装 JRE + 拷 jar，构建 5 秒且结果可复现。
- **非 root 运行 + tzdata**：容器里 `USER app`；时区写死 Asia/Shanghai，否则跨服务对日志时间会错位。
- **healthcheck 用业务接口**（`/api/*/ping`），不是"端口在听"——端口在听的时候 Spring 可能还没就绪。
- **executor 默认 `EVAL_KIND=stub`**：容器里默认不去连外部被评测系统，否则"一条命令"会因为外部依赖不可达永远不绿。
  要真评测：`EVAL_KIND=campus CAMPUS_URL=http://host.docker.internal:8028 docker compose ... up -d`。

### 判据脚本在"空库"上崩了一次（已修）

`smoke_release.py` 第 8 步回滚"没有 prev 的发布"时，`/api/gray` 返回 404，body 是错误对象（没有 `releaseId`），
脚本直接 `KeyError`。**这正是空库才走到的分支**——之前开发库里有历史数据，`prev` 一直非空，从没踩到。
改成先看状态码、再用 `.get()` 取值。

## 单元测试（2026-11-25 补）

```bash
mvn -B test                 # 16 条，秒级
python scripts/mutate_tests.py   # 变异测试：把实现改坏，确认测试会红
```

| 模块 | 测试 | 条数 |
|---|---|---|
| release-svc | `StableHashTest`：跨语言固定向量、1000 次稳定、空租户落 0、0..99 边界、100 桶覆盖、百分比单调 | 6 |
| release-svc | `ReleaseStateTest`：合法迁移、16 种组合逐个断言、终态、两个 helper 与迁移表同源 | 5 |
| gate-svc | `GateJobRepositoryTest`（H2/MySQL 模式真 SQL）：重复事件只建 1 条、不同事件不误伤、回调只生效一次、markRunning 一次性、detail 截断 | 5 |

**★ 变异测试（证明测试不是摆设）**：三次变异都按预期变红，还原后回绿。

| 变异 | 结果 |
|---|---|
| 分桶 `Math.floorMod` → `%`（负数出界） | `StableHashTest` **3 条红** |
| 状态机允许 `ROLLED_BACK → CANARY`（复活） | `ReleaseStateTest` **2 条红** |
| `finish` 去掉 `AND passed IS NULL`（重复回调覆盖） | `GateJobRepositoryTest` **1 条红** |

顺带做的一个重构：状态机判断原来散在三个方法里（`!= PENDING` / `!= CANARY` / `canRollback()`），
收成 `ReleaseState.canGoTo(next)` —— 这样单测覆盖它就是覆盖三条路径，改一处不会漏两处。

**为什么单测跑 H2 而不是 MySQL 容器**：这层 SQL 没用到 MySQL 特有语法；换 Testcontainers
会让单测从秒级变成几十秒，**单测一慢就没人跑**。真正的 MySQL 行为由端到端判据兜住（投 100 次那条）。

## 2026-11-25 · 接真实系统（回答"这不是 toy"）

平台不再"自己跟自己玩"：它现在**驱动 campus-policy-rag 的答案模板**，并且**拦下过真实回归**。

### 链路

```text
config-svc 存 prompt 模板（带版本）          campus 每请求按版本取模板
release-svc 维护生效指针  ──/api/releases/active──▶  campus（不带版本头时走指针）
executor 评测候选版本  ──X-Config-Version: N──▶  campus（请求级覆盖，不动线上）
gate 判定 → release-svc 决定「保持 / 自动回滚」
```

### 判据 12：campus 真的按版本取模板

| 请求 | 结果 |
|---|---|
| `X-Config-Version: 2`（基线） | `configVersion=2, source=header`，prompt 167 字符（含"引用要求"） |
| `X-Config-Version: 3`（变差） | `configVersion=3, source=header`，prompt 93 字符（无引用要求） |
| 不带头 | `source=pointer`（平台生效版本）或 `source=default`（平台不可达，**降级可见**） |

### 判据 13：发布/回滚真的改变了被发布系统的行为

```text
起点            campus: configVersion=1  source=default
发布 v2 灰度100%  → 门禁通过
再问 campus     campus: configVersion=2  source=pointer   ← 行为变了
回滚            campus: configVersion=1  source=default   ← 行为改回去了
```

### 判据 14：门禁拦下真实回归（最关键的一条）

指标换成 **grounding**（答案的 4 字片段里有多少出现在资料原文中）——对 prompt 敏感；
原来的"gold 条款在 sources 里"只看检索，prompt 改了它不动，判不出候选版本好坏。

| 发布 | 门槛 | 评测分 | 结果 |
|---|---|---|---|
| v2 基线 | 0.40 | **0.469** | 通过，指针→v2 |
| v3 变差 | 0.40 | **0.2601** | **不通过 ⇒ 自动回滚** |

回滚后：`/active` 与 `/api/gray` 仍是 v2，campus 不带版本头仍答 `source=pointer/version=2`
—— **线上用户没受影响**。

### 这一轮抓到的两个真 bug

1. **评测失败不回调**：执行器连不上被测系统时只改内存状态、不发回调 ⇒ 门禁任务永远停在
   `RUNNING`（要等 300 秒租约）。改成"失败也回调，但带 `error`、`score/passed` 为 null"：
   gate 只把任务标 `ERROR`（**不写发布结果**），门禁保持"未判定"等重投。
   **绝不把"调用失败"记成"质量不达标"** —— 那会把网络问题变成发布事故。
2. **容器里环境变量名写错**（`EVAL_QUESTIONS` vs 评测器读的 `CAMPUS_QUESTIONS`）⇒
   题集路径仍是宿主机路径、评测 FileNotFoundError。因为 bug 1 已修，这个错误被如实报到门禁
   （`job.detail` 里能直接看到路径），不是静默失败。

## 当前口径（2026-11-27 · grounding 指标，20 题）

> ⚠️ 本文件里 2026-11-25 那几节（「扩到 20 题 + 用实测基线定阈值」「接真评测」等）里的 `18/20 = 0.90` 是**旧指标**的结果：
> 当时的分值是"gold 条款是否出现在 `sources` 里"——那衡量**检索**，改 prompt 它不动，
> 所以门禁判不出候选版本好坏。现在换成 **grounding**（答案的 4 字片段有多少出现在资料原文里）。

今天实跑（`python scripts/smoke_gate_catches_regression.py`，EVAL_LIMIT=20）：

| 发布 | 门槛 | grounding | 结果 | 耗时 |
|---|---|---|---|---|
| v2 基线（模板同内置） | 0.40 | **0.4523**（19 题可判 / 20，拒答 1） | 通过，指针→v2 | 143.0s |
| v3 变差（去掉引用与"不知道就说不知道"） | 0.40 | **0.2908**（19 / 20） | **不通过 ⇒ 自动回滚** | 33.0s |

回滚后 `/api/releases/active`、`/api/gray` 与 campus 不带版本头都在 v2 —— **线上未受影响**。

### 同一门禁、两套数字：换过一次指标（2026-11-27 写清楚）

| 时间 | 指标 | 数字 | 门槛 |
|---|---|---|---|
| 11-25 | gold 条款是否出现在 `sources` 里 | 18/20 = 0.90 | 0.80 通过 / 0.95 回滚 |
| 11-27 起 | **grounding**：答案片段里引自资料的比例 | 基线 0.45 / 变差版 0.29 | 0.40 通过 / 回滚 |

**不是两套门禁**，是同一条链路换了一次指标。换的原因：旧指标只看检索，
改 prompt 它不动 ⇒ 门禁判不出候选版本好坏。两套数字都对，只是对应不同指标，别混着引用。
