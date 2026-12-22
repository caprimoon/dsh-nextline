# dsh-saynext 本地分支（fork）

- 上游：`dsh-saynext@0.2.4`（https://github.com/mantonlove/dsh-saynext ，作者 manton）
- 本目录：本机 DSH Desktop 上的二开分支，以 `link:` 方式装进 `~/.dsh/profiles/desktop`：
  `plugin_manager install_bundle target=link:F:/moon/AI测试/dsh-saynext`
- 本分支版本：`0.2.5-fork.4`

## 二开取舍（当前形态）

- **只保留「下一句建议」**：灰字建议、Tab 切候选、Enter 收下、前缀续写。
- **不带统计**：已删除 `conversation.view`（「建议统计」页签）与本机 rounds 记录（`STATS_ENABLED = false`）。
- **完全不上传**：`feedbackTarget = null`，上传开关、隐私与数据整节、输入框问询条、单条样本问询全部删除。
- **配置区**：`plugins.bundle.config`（key `dsh-saynext`）挂在 Plugins → dsh-saynext 详情页描述下方，只有「生成模型」与「建议条数」两项，读写走 `ctx.remote.settings.describe / mutate`，不依赖 `configForms`。

## 已经做过的兼容性修复（0.2.4 基线）

1. 新增 `rootContextOf(ctx)`：优先读 `ctx[Symbol.for('cordis.root')]`（cordis 4），读不到退回 `ctx.root`（cordis 3），都失败返回 `undefined`。上游 0.2.4 在 `apply()` 里直接读 `ctx.root`，在 cordis 4 下抛 `cannot get property "root" without inject`，导致插件激活失败、市场回滚整个安装。
2. `apply()` 里先取 `rootCtx`，四处 `ctx.root` 全部改用 `rootCtx`（总线挂载、兜底重挂、`sessionSources()`、`llmService()`）。
3. `attachBus()` 保存 `target.on(...)` 的 disposer，`ctx.on('dispose')` 里逐个回收：监听器挂在 root / store 上时归属那个 fiber 而不是插件本身，不清理会每次热重载多留一份旧闭包，同一轮被新旧闭包各问一次模型。
4. `package.json` 的 `peerDependencies` 增加 `@deepseek-ai/dsh-llm`：上游在 `lib/index.js` 里动态 `import('@deepseek-ai/dsh-llm')` 造 `userMessageFactory`，但该包既非 peer 也非 dependency，link 安装的解析拦截只按 peer 名字路由，漏声明就会恒走无 id 的最小消息形状。

## 本分支新增（0.2.5-fork.1）

### 1. 隐私：默认不上传，默认只在本机

- **删掉静默同意**：上游 `preference()` 在首次启动时写入 `{enabled:true, explicit:false}` 并开始上传。现在没有用户明确同意就是关闭：`preference()` 不再自动写记录，`sharingPaused` 保持 `true`，`flushSamples()` / `stageSample()` 直接返回。
- **旧记录迁移**：读到历史的 `enabled:true / explicit:false` 记录时改写成 `enabled:false`，并停下后台重试；用户当年亲手点过「开始使用」（`explicit:true`）的选择保留。
- **关掉时同步锁死上传**：`setSharing(false)` 现在把 `sharingPaused` 置 `true`（上游恒置 `false`，后台 tick 还会再试一轮）。
- **下线输入框问询条**：不再在输入框上方弹「开始使用 / 不同意」和「就发这一条」。要不要分享只在插件设置页里决定。
- **清理历史明文**：早期版本把建议原文写进过 `cordis.patch.yml` 的 `hint` 字段（会话内容级隐私问题）。现在启动时识别这种旧载荷、不恢复进内存，并在 HMR 事务结束后发一份空载荷把配置文件里的明文覆写掉；本机 `cordis.patch.yml` 已手工清空并留了 `.bak-saynext-hint-*` 备份。
- **本机清理入口**：设置页与统计面板提供「删除本机样本并关闭上传」「清空统计记录」。

### 2. 配置区（插件详情页下方）

注册 `plugins.bundle.config`（key 为包名 `dsh-saynext`），与 `dsh-union-search`、`dsh-market` 等插件同一套做法：配置区直接长在 **Plugins → dsh-saynext** 的详情页里（描述之下、行的列表之上），**不再在 Settings 里单开分区**；统计面板页脚的「插件设置」按钮直接打开该 bundle 页。

- **建议条数** `nCandidates`（1~5，默认 2）：宿主按这个值切候选、并让提示词最后一句跟着改（1 条时只要求一行，N 条时最多 N 行）。
- **生成模型** `modelSource`：`session`（默认，跟随当前会话模型，复用请求头、不重读上下文）或 `fixed`（固定 `provider` + `model`）。
- **统计面板** `panelVisible`：关闭后统计视图消失，本机统计照常记录。
- **隐私与控制**：上传开关（默认关）、待传样本数、清空样本、清空统计。隐私默认值、数据去向、脱敏范围都写在页面上。

三个字段都声明为 `.volatile()`：设置页写入后立即生效、不重启插件；写在 `cordis.patch.yml` 的 `config` 里，重启后保留。

### 3. 候选条数与模型策略的实现要点

- 宿主 `Config` 增加 `nCandidates` / `modelSource` / `panelVisible`，都是 volatile；`currentOptions()` 每次读取都重新取值，再用 `Proxy` 兼容上游遍地 `options.xxx` 的写法。
- `resolveModel()`：`modelSource === 'fixed'` 且 provider/model 都填了才用固定模型；否则按「会话请求头 → 会话字段 → 旧固定配置」兜底，默认行为就是跟随当前会话。
- 提示词拆成 `SYSTEM_BASE` + `systemPrompt(n)`，只让最后一行的条数与格式随设置变化，语义其余部分保持不变。
- 载荷里带上 `nCandidates` / `panelVisible` / `modelSource`，客户端候选列表按 `nCandidates` 截断（不再是写死的 3 条）。

## 测试

`~/.dsh/saynext/` 之外的回归测试放在 `F:\moon\AI测试\.ptc-saynext-test\privacy.test.mjs`：
从 `lib/client.js` 里按函数边界抽出分享相关实现，用 `fake-indexeddb` 跑状态机，覆盖「全新安装不上传 / 旧静默同意被改写 / 明确开启 / 关闭后锁死 / 清空样本」10 条断言。

## 回退到上游

删除 `link:` 依赖与 `dsh.profile.bundles` 里的条目不适用于本分支已修的功能；如需纯上游版本，先确认上游已修 `ctx.root`，再按市场正常安装 `dsh-saynext` 覆盖。

## 升级

上游发新版时，把新 tarball 覆盖到本目录，重新补上面「兼容性修复」的 4 步 + 本分支的隐私与设置页改动即可。
