# XINGHOH 插件分发仓库

此仓库仅分发已批准公开发布的插件目录和安装包。当前上架：[智能无限画布 0.18.0](./packages/canvas-0.18.0.zip)、[项目清单 1.0.0](./packages/titles-1.0.0.zip)。当前对话直接创建画布、读取和编辑、导入清单需要支持面板协议 v1 的新版客户端，仅更新插件不会为旧客户端增加工具。

画布直连、邀请协作、关闭前等待保存和上一版恢复需客户端支持对应协议。旧客户端仍沿用原智能体选择流程，请等待显示「已保存」后再关闭画布。

- 目录：[catalog.json](./catalog.json)，每项包含 `id`、`name`、`version` 和 `sha256`。
- 安装包：`packages/<id>-<version>.zip`。安装前请核对目录中的 SHA-256。
- 目录地址：https://raw.githubusercontent.com/liuxiongfeiheting/xinghoh-plugin-downloads/main/catalog.json

## HERMES 0.1.0（Windows x64 测试版）

需要支持引擎插件和分片下载的 XINGHOH-BOT 客户端。请从插件市场安装，不要把单个分片当成本地面板插件。安装后配置兼容 OpenAI 的模型地址、模型 ID 和凭据。可执行引擎使用当前用户权限，不是沙箱。已做隔离回环测试，跨设备桌面验收尚未完成。

`engine-hermes-0.1.0.zip.part01` 至 `part03` 位于 `packages/`，按序拼接后对完整 ZIP 核对目录中的 SHA-256。基于 [NousResearch/hermes-agent v1.1.1](https://github.com/NousResearch/hermes-agent/tree/v1.1.1)，包内附上游及 Python 许可文件。
