# dsh-saynext（本地二开分支）

一轮回答结束后，用**当前会话的模型**替你想好下一句：输入框里出现一行灰字，按一次 Enter 收下，再按一次才发送。

> 这是 `F:\moon\AI测试\dsh-saynext` 的二开分支（`0.2.5-fork.4`），上游为 [mantonlove/dsh-saynext](https://github.com/mantonlove/dsh-saynext) 0.2.4。与上游的差异见 [FORK.md](FORK.md)。

## 现在的样子

- **只做建议**：灰字建议、Tab 切换候选、Enter 收下、前缀续写，行为与上游一致。
- **没有「建议统计」**：会话视图里不再有统计页签，本机也不再记录任何轮次对照数据。
- **没有上传**：收件地址已置空，「上传对话片段给作者」及其开关、问询条全部删除；插件不向任何第三方发送数据。
- **配置区在插件详情页**：Plugins → dsh-saynext 的详情页，描述下方。
  - **生成模型**：默认「跟随当前会话模型」（复用会话的模型与请求头，不重读上下文）；也可固定 `provider` + `model`。
  - **建议条数**：1~5，默认 2。宿主按它切候选，提示词最后一句跟着变。

## 配置怎么存

配置区写入本 profile 的 `cordis.patch.yml`，字段都是 `volatile`：保存后立即生效，不重启插件，重启 DSH 后保留。

```yaml
- id: saynext
  name: dsh-saynext
  config:
    nCandidates: 2
    modelSource: session   # session | fixed
    provider: ''           # modelSource: fixed 时生效
    model: ''
```

其余闸门（`enabled`、`cooldownMs`、`minTranscriptChars`、`timeoutMs`、`reasoningEffort`）仍可在这个块里手改。

## 数据与隐私

- 一次生成会把本会话最近的对话摘要发给你在 DSH 里为该会话配置的模型提供方；这与会话本身使用同一套凭据和条款。
- 建议文本只经宿主下发的 `saynext.hint` 传给界面，不写入项目目录，不落盘到设置文件（仅镜像到 `~/.dsh/saynext/cache.json`，权限 0600）。
- 诊断日志 `~/.dsh/saynext/trace.log` 只记会话号、回合号、模型与状态行，不记正文；`DSH_SAYNEXT_TRACE=0` 可关闭。

## 常用命令

```bash
# 宿主修改要重启 DSH；只改 lib/client.js 时刷新窗口即可
npm install --no-save fake-indexeddb   # 如需跑测试
```

许可：MIT（沿用上游）。
