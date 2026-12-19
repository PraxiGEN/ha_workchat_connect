# <img src="custom_components/workchat_connect/brand/icon.png" width="64"> 企微通 (WorkChat Connect)

[![Release](https://img.shields.io/github/v/release/PraxiGEN/ha_workchat_connect)](https://github.com/PraxiGEN/ha_workchat_connect/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/PraxiGEN/ha_workchat_connect/blob/main/LICENSE)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://www.hacs.xyz/docs/faq/custom_repositories/)
[![Home Assistant 2026.1.0 or newer](https://img.shields.io/badge/Home%20Assistant-2026.1.0%2B-41bdf5.svg)](https://www.home-assistant.io/)

**企微通（WorkChat Connect）** 是 Home Assistant 的企业微信（WorkChat）集成：通过企业微信自建应用实现双向消息通信——从 HA 向企微推送通知与媒体，在 HA 接收企微消息并生成传感器与事件。

## ✨ 核心特性

- 📨 **多类型消息推送**：`workchat_connect.notify` 服务支持 text、markdown、textcard、template_card、news、image、file、voice、video；另提供 Notify 通知实体（`notify.send_message`，文本消息）。
- 📤 **媒体中转**：`workchat_connect.upload_media` 将本地文件上传至企业微信（临时素材有效期 3 天）并返回 `media_id`，可用于后续图片 / 文件 / 语音 / 视频消息。
- 🔄 **双向通信**：接收企业微信回调的文本、语音、图片、位置与菜单点击消息，并触发事件 `workchat_connect_message`、`workchat_connect_media_uploaded`。
- 📊 **传感器集成**：文本 / 语音 / 图片 / 位置 / 菜单点击消息传感器，以及回调信息、媒体上传诊断传感器；接收的语音文件保存至 `/media/workchat`。
- 🔐 **安全与诊断**：企业微信 AES-CBC 加密与签名校验；直接访问回调 URL 可查看实时诊断页（Access Token 状态、Agent ID 等）。
- 🌐 **代理支持**：可选 HTTP 代理访问企业微信 API，适配动态 IP 或隔离网络。
- 🧩 **多应用并存**：支持配置多个企微应用条目，服务可按 `config_entry_id` 路由；设备名称自动继承企微后台配置的应用名。

## 📦 安装

需要 **Home Assistant 2026.1.0** 或更高版本（品牌图标正常显示建议 HA 2026.3+）。

### 通过 HACS / 市场安装（推荐）

> 自 Home Assistant **2026.11** 起，HACS 已内置为系统自带的 **市场（Marketplace）**，位于 **设置 > 市场**；更早版本请先独立安装 [HACS](https://www.hacs.xyz/)。

本集成尚未进入市场默认列表，需先添加自定义仓库：

1. 打开 Home Assistant，进入 **设置 > 市场**。
2. 点击右上角 **⋮ → 添加自定义仓库**。
3. 填入 `https://github.com/PraxiGEN/ha_workchat_connect`，类型选 **Integration（集成）**。
4. 搜索 **WorkChat Connect**，进入详情页点击安装。

> 安装或更新后仅在 Home Assistant 提示时重启。

### 手动安装

1. 从 [Release](https://github.com/PraxiGEN/ha_workchat_connect/releases) 下载 `workchat_connect.zip`。
2. 解压得到 `workchat_connect` 文件夹，放入 `<config>/custom_components/`。
3. 重启 Home Assistant。
4. 搜索 **workchat_connect**，进入详情页点击 **安装**。

## 🔗 更多

- **文档：** [配置与使用指南](md/DOCS.md) | [更新历史](md/CHANGELOG.md)
- **感谢：** [yzg790787394/workchat_integration](https://github.com/yzg790787394/workchat_integration)（原版深度重构基础）。
- **贡献：** 欢迎提交 Issues 或 Pull Requests，参与前请阅读 [CONTRIBUTING.md](https://github.com/PraxiGEN/.github/blob/main/CONTRIBUTING.md)。
- **AI 协作：** 在 AI 编码助手协助下完成开发。
- **许可：** [MIT](LICENSE)。

## ⭐ 支持

如果它帮到了您，欢迎点个 Star，也欢迎分享给需要的朋友。
