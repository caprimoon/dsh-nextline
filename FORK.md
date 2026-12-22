# FORK.md — dsh-nextline 与上游的差异

- 上游：`dsh-saynext@0.2.4` · https://github.com/mantonlove/dsh-saynext · 作者 manton
- 本分支：`dsh-nextline`，版本 `0.2.5-fork.5`
- 保持不变的内部标识（为了不丢已有配置与缓存）：加载器 entry id 仍是 `saynext`，设置命名空间 `saynext`，诊断日志与启动缓存目录、`DSH_SAYNEXT_TRACE` 环境变量名照旧。

## 1. 兼容性修复（0.2.4 基线，cordis 4）

1. 新增 `rootContextOf(ctx)`：优先读 `ctx[Symbol.for('cordis.root')]`，读不到退回 `ctx.root`，都失败返回 `undefined`。上游在 `apply()` 里直接读字符串 `ctx.root`，在 cordis 4 下抛 `cannot get property "root" without inject`，插件激活失败、市场回滚整次安装。
2. `apply()` 里先取 `rootCtx`，原先四处 `ctx.root` 全部改用 `rootCtx`（总线挂载、兜底重挂、`sessionSources()`、`llmService()`）。
3. `attachBus()` 保存 `target.on(...)` 的 disposer，`ctx.on('dispose')` 里逐个回收：监听器挂在 root / store 上时归属那个 fiber 而不是插件本身，不清理会每次热重载多留一份旧闭包，同一轮被新旧闭包各问一次模型。
4. `package.json` 的 `peerDependencies` 增加 `@deepseek-ai/dsh-llm`：上游动态 `import()` 它来造消息，但既非 peer 也非 dependency；link 安装的解析拦截只按 peer 名字路由，漏声明会恒走无 id 的最小消息形状。

## 2. 只保留「下一句建议」

- 删除统计：不再注册 `conversation.view`（「建议统计」页签），`STATS_ENABLED = false`，`record()` / `reconcile()` 直接返回，本机不写 rounds 记录。
- 删除上传：`feedbackTarget = null`，`flushSamples()` / `stageSample()` / `preference()` 第一步即返回；上传开关、隐私分区、输入框问询条、单条样本问询全部删除。旧版本留下过「已开启」记录也不会再发数据。
- 早期版本曾把建议原文写进 `cordis.patch.yml` 的 `hint` 字段：现在启动时识别这类旧载荷、不恢复进内存，并在宿主空闲后发一份空载荷覆写。

## 3. 配置区（插件详情页）

- 注册 `plugins.bundle.config`，`key` 用包名 `dsh-nextline`，渲染在 **Plugins → dsh-nextline** 详情页描述之下、行/版本/来源之前；不在 Settings 里单开分区。
- 只有两项：**生成模型**（`modelSource`: `session` | `fixed`，配 `provider` / `model`）与**建议条数**（`nCandidates`，1~5，默认 2）。
- 读写只用 `ctx.remote.settings.describe()` / `mutate()`，不依赖 `configForms` 或官方表单控件：第三方插件的 ctx 上不一定有 `configForms`，声明成必需会让插件激活失败。控件自绘（输入框、分段选择、保存/放弃/恢复默认）。
- 三个相关字段都是 `.volatile()`：保存后立即生效、不重启插件；写在 `cordis.patch.yml` 的 `config` 里，重启后保留。

## 4. 生成与提示词

- `Config` 增加 `nCandidates` / `modelSource`（都是 volatile）；`currentOptions()` 每次读取都重新取值，再用 `Proxy` 兼容上游遍地 `options.xxx` 的写法。
- `resolveModel()`：`modelSource === 'fixed'` 且 provider/model 都填了才用固定模型；否则按「会话请求头 → 会话字段 → 旧固定配置」兜底，默认就是跟随当前会话。
- 提示词拆成 `SYSTEM_BASE` + `systemPrompt(n)`，只让最后一行的条数与格式随设置变化，其余语义保持稳定。
- 载荷带 `nCandidates` / `modelSource`，客户端候选列表按 `nCandidates` 截断（不再是写死的 3 条）。

## 5. 宿主写入的健壮性

- 插件热重载/重新启用期间，`settings.update` 会撞上宿主 HMR 事务（`HMR transactions cannot be nested`）或短暂 `inactive context`。写入按 `ctx.settings → root.settings → root.get('settings') → ctx.inject` 逐个候选、带退避重试，全部失败时保留本机镜像，下一次生成再写。

## 6. 回退与升级

- 回退到上游：把 profile 依赖与加载器条目改回 `dsh-saynext`，并确认上游已修 `ctx.root`。
- 升级上游：把新版代码覆盖进来，重新补上第 1 节的 4 处兼容修复、第 2 节的裁剪与第 3 节的配置区即可。
