# dsh-nextline

一轮回答结束后，用**当前会话的模型**替你想好下一句：输入框里出现一行灰字，按一次 Enter 收下，再按一次才发送。

> `dsh-nextline` 是 [mantonlove/dsh-saynext](https://github.com/mantonlove/dsh-saynext) 0.2.4 的衍生版本（`1.0.0`），只保留「下一句建议」，去掉了统计面板与上传。改动明细见 [FORK.md](FORK.md)。

> 兼容 `dsh 0.2.0-rc.2 ~ 0.3.x` 与 `0.4.0-alpha.x`（`engines.dsh` 已放开到 `<0.5.0-0`，1.0.2 起）。

## 现在的样子

- **只做建议**：灰字建议、Tab 切换候选、Enter 收下、前缀续写，行为与上游一致。
- **没有统计面板**：会话视图里没有统计页签，本机也不记录任何轮次对照数据。
- **没有上传**：上游的收件地址已移除，上传开关、隐私分区、问询条全部删除；插件不向任何第三方发送数据。
- **配置区在插件详情页**：Plugins → dsh-nextline 的详情页，描述下方。
  - **生成模型**：默认「跟随当前会话模型」（复用会话的模型与请求头，不重读上下文）；也可固定 `provider` + `model`。
  - **建议条数**：1~5，默认 2。宿主按它切候选，提示词最后一句跟着变。

## 安装

在 DSH 里用本机插件索引（含本插件）即可找到：

```
https://caprimoon.github.io/dsh-plugin-index/index.json
```

添加方式：**Plugins → Discover → Add index source**，搜 `dsh-nextline`。

也可以直接从仓库装（需要这台机器上已有可用的 pnpm / DSH 运行时）：

```
dsh plugin add github:caprimoon/dsh-nextline#v1.0.2
```

## 配置怎么存

配置区写入本 profile 的 `cordis.patch.yml`，字段都是 `volatile`：保存后立即生效，不重启插件，重启 DSH 后保留。

```yaml
- id: saynext
  name: dsh-nextline
  config:
    nCandidates: 2
    modelSource: session   # session | fixed
    provider: ''           # modelSource: fixed 时生效
    model: ''
```

其余闸门（`enabled`、`cooldownMs`、`minTranscriptChars`、`timeoutMs`、`reasoningEffort`）仍可在这个块里手改。

## 数据与隐私

- 一次生成会把本会话最近的对话摘要发给你在 DSH 里为该会话配置的模型提供方；这与会话本身使用同一套凭据和条款。
- 建议文本只经宿主下发的一条内部配置通道传给界面，不写入项目目录，也不往设置文件里写正文；宿主另存一份启动缓存，供重启后立即显示。
- 诊断日志只记会话号、回合号、模型与状态行，不记正文；设环境变量 `DSH_SAYNEXT_TRACE=0` 可关闭。

## 开发

- 宿主侧（`lib/index.js`）改完要重启 DSH；只改界面侧（`lib/client.js`）刷新窗口即可。
- 仓库没有提交构建产物以外的额外依赖，`lib/client.js` 即运行时文件。

许可：MIT（沿用上游）。
