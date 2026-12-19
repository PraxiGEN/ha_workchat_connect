# 使用指南 (Documentation)

适用 **WorkChat Connect 1.2.2** 及以上版本；最低 Home Assistant 版本 **2026.1.0**。

## 📑 目录

- [配置](#-配置)
- [服务](#-服务)
- [事件](#-事件)
- [自动化示例](#-自动化示例)
- [故障排除](#-故障排除)
- [网络架构与实现说明](#网络架构与实现说明)

## ⚙️ 配置

### 1. 获取企业微信参数

在开始前，从企业微信管理后台获取自建应用的以下信息：

| 参数 | 获取位置 |
|---|---|
| **企业 ID (CorpID)** | 我的企业 > 企业信息 > 企业ID |
| **应用 Secret** | 应用管理 > 选择应用 > 应用详情 |
| **应用 ID (AgentID)** | 应用管理 > 选择应用 > 应用详情 |
| **Token / EncodingAESKey** | 应用管理 > 选择应用 > 接收消息 > 设置 API 接收，点击「随机获取」 |

同时准备一个公网可访问的 **外部 URL**（Home Assistant 的外网地址），并在「应用详情 > 企业可信 IP」中加入 Home Assistant 出口公网 IP；使用代理时填代理服务器的固定 IP。

### 2. 添加集成

1. 进入 **设置 > 设备与服务 > 添加集成**，搜索 **WorkChat Connect**。
2. 填写以下字段并提交：

| 字段 | 必填 | 说明 |
|---|---|---|
| 企业 ID (CorpID) | 是 | 用于回调消息解密与 API 鉴权 |
| 应用密钥 (Secret) | 是 | 提交时即时校验凭据，失败会提示「认证失败」或「连接企业微信服务器失败」 |
| 应用 ID (AgentID) | 是 | 与应用绑定；同一 `CorpID + AgentID` 不可重复添加 |
| 回调 Token | 是 | 与企微后台「接收消息」中的 Token 一致，同时作为回调 URL 路径凭据 |
| EncodingAESKey | 是 | 与企微后台「接收消息」中的 EncodingAESKey 一致 |
| 默认接收人 | 否 | 默认 `@all`；多个成员用 `\|` 分隔，也可填指定成员 ID |
| 公网回调 URL | 是 | 默认自动填入 HA 外部地址，保存时会规范化为以 `/` 结尾 |
| 代理地址（可选） | 否 | 访问企微 API 的 HTTP 代理，必须以 `http://` 或 `https://` 开头 |

<a href="../img/配置流界面.jpeg"><img src="../img/配置流界面.jpeg" alt="添加 WorkChat Connect 集成的配置流表单" width="320"></a>

提交成功后生成条目 `企微应用 <AgentID>`。多个企业 / 应用可分别添加条目并存：

<a href="../img/条目界面.jpeg"><img src="../img/条目界面.jpeg" alt="设备与服务页面中的企微通条目与设备" width="100%"></a>

- **重新配置**：在条目菜单中选择「重新配置」，可修改上述凭据（不含默认接收人）。
- **配置选项**：在条目菜单中选择「选项」，可修改 **默认接收人** 与 **代理地址**，保存后自动重载生效。
- 每个条目对应一个服务型设备，设备名称自动读取企微后台配置的应用名（如「弱电柜」），版本号跟随集成版本：

<a href="../img/服务界面.jpeg"><img src="../img/服务界面.jpeg" alt="企微通设备页面：服务信息、传感器、通知程序、诊断与活动" width="100%"></a>

### 3. 设置企业微信回调

1. 在 HA 中打开「回调状态」传感器的属性，复制 **回调地址**：`https://<你的域名>/api/workchat_callback/<Token>`。
   也可以在条目菜单选择「下载诊断信息」查看，或直接访问该地址打开诊断页。
2. 登录企业微信管理后台，进入 **应用管理 > 选择应用 > 接收消息 > 设置 API 接收**。
3. 填入：
   - **URL**：上面复制的回调地址
   - **Token**：与集成中配置的一致
   - **EncodingAESKey**：与集成中配置的一致
4. 点击保存，企微会立即发起一次 URL 验证（GET + `echostr`），集成自动完成签名校验与解密应答。
5. 在「企业可信 IP」中确认已加入 HA 出口 IP。

> 回调地址中的 Token 即凭据，请勿公开；修改 Token 后需同步更新企微后台的 URL。

## 🚀 服务

服务按 `config_entry_id` 路由；未指定时使用注册表中的第一个条目。

### `workchat_connect.notify`

发送企业微信应用消息。

| 参数 | 必填 | 类型 | 默认值 | 说明 |
|---|---|---|---|---|
| `msg_type` | 是 | string | `text` | 消息类型：`text`、`markdown`、`textcard`、`template_card`、`news`、`image`、`file`、`voice`、`video` |
| `message` | 视类型 | string | - | 文本 / Markdown 内容，卡片描述，视频描述，或图文单条的 description |
| `title` | 视类型 | string | - | 文本卡片 / 视频 / 图文单条的标题 |
| `media_id` | 视类型 | string | - | 媒体 ID（`image` / `file` / `voice` / `video` 必填），由 `upload_media` 获得 |
| `url` | 视类型 | string | - | 文本卡片跳转地址 |
| `btntxt` | 否 | string | `详情` | 文本卡片按钮文字 |
| `picurl` | 否 | string | - | 图文单条的封面图 URL |
| `articles` | 视类型 | list | - | 图文消息文章列表（`news`，对象列表）；不填时按单条图文构造 |
| `template_card_data` | 视类型 | object | - | 模版卡片数据（`template_card` 必填，结构见企业微信文档） |
| `touser` | 否 | string | 配置的默认接收人 | 接收成员 ID，多个用 `\|` 分隔，`@all` 为全员 |
| `safe` | 否 | int | `0` | `1` 为保密消息（通知栏隐藏正文） |
| `config_entry_id` | 否 | string | 第一个条目 | 多应用并存时指定目标配置项 |

#### 文本 / Markdown

```yaml
action: workchat_connect.notify
data:
  msg_type: text
  message: "客厅温度过高！当前温度: {{ states('sensor.living_room_temperature') }}℃"
```

```yaml
action: workchat_connect.notify
data:
  msg_type: markdown
  message: >-
    **设备告警**
    > 前门摄像头检测到移动
```

#### 文本卡片

```yaml
action: workchat_connect.notify
data:
  msg_type: textcard
  title: "安防通知"
  message: "前门检测到有人活动"
  url: "https://your-ha-domain/lovelace/security"
  btntxt: "查看详情"
```

#### 图文消息

```yaml
action: workchat_connect.notify
data:
  msg_type: news
  articles:
    - title: "天气预警"
      description: "今日将有暴雨，请关好门窗"
      url: "https://weather.com"
      picurl: "https://example.com/weather.jpg"
    - title: "设备状态"
      description: "所有设备运行正常"
      url: "https://your-ha-domain/lovelace/devices"
      picurl: "https://example.com/devices.jpg"
```

#### 模版卡片

`template_card_data` 直接透传给企业微信 `template_card` 字段，支持 `text_notice`、`horizontal_content_list` 等卡片类型：

```yaml
action: workchat_connect.notify
data:
  msg_type: template_card
  template_card_data:
    card_type: horizontal_content_list
    source:
      item_name: "HA 智能管家"
      icon_url: "https://home-assistant.io/images/favicon-192x192.png"
    main_title:
      title: "客厅环境报告"
      desc: "当前室内环境数据已更新"
    horizontal_content_list:
      - keyname: "室内温度"
        value: "26.5℃"
      - keyname: "室内湿度"
        value: "45%"
      - keyname: "空气质量"
        value: "优"
        color: 2
    card_action:
      type: 1
      url: "https://your-ha-domain/lovelace/living-room"
```

```yaml
action: workchat_connect.notify
data:
  msg_type: template_card
  template_card_data:
    card_type: text_notice
    source:
      item_name: "安防中心"
    main_title:
      title: "🚨 发现非法闯入"
    sub_title_text: "前门区域检测到移动异常"
    horizontal_content_list:
      - keyname: "发生位置"
        value: "别墅前门"
      - keyname: "警报级别"
        value: "特急"
        color: 1
    card_action:
      type: 1
      url: "https://your-ha-domain/lovelace/security"
```

#### 图片 / 文件 / 语音 / 视频

需先调用 `upload_media` 获得 `media_id`：

```yaml
action: workchat_connect.notify
data:
  msg_type: image
  media_id: "1Yv-zXfHjSjU-7LH-GwtYqDGS"
```

```yaml
action: workchat_connect.notify
data:
  msg_type: video
  media_id: "2hY-zXfHjSjU-8LH-GwtYqDHT"
  title: "门口监控"
  message: "刚刚录制的 10 秒片段"
```

### `workchat_connect.upload_media`

上传本地文件到企业微信临时素材（**有效期 3 天**），返回 `media_id`。

| 参数 | 必填 | 类型 | 默认值 | 说明 |
|---|---|---|---|---|
| `type` | 是 | string | `file` | 媒体类型：`image`、`voice`、`video`、`file` |
| `file_path` | 是 | string | - | 文件的本地绝对路径 |
| `file_name` | 否 | string | 原文件名 | 接收方看到 / 企微保存的文件名 |
| `config_entry_id` | 否 | string | 第一个条目 | 多应用并存时指定目标配置项 |

```yaml
action: workchat_connect.upload_media
data:
  type: image
  file_path: "/config/www/living_room_snapshot.jpg"
  file_name: "living_room.jpg"
```

服务响应为对象，包含 `media_id`：

```json
{
  "media_id": "2hY-zXfHjSjU-8LH-GwtYqDHT"
}
```

> 上传成功会更新「媒体上传」传感器状态并触发 `workchat_connect_media_uploaded` 事件。`media_id` 3 天后失效，不要在自动化中长期硬编码。

### `notify.send_message`（通知实体）

每个条目提供一个通知实体 **通知助手**，支持文本消息（可通过 `data` 传入上述 `msg_type` 等字段，默认 `text`）：

```yaml
action: notify.send_message
target:
  entity_id: notify.workchat_notifier  # 示例，实际 entity_id 以实体详情页为准
data:
  title: "值班提醒"
  message: "主卧空调已开启"
```

> 支持标题（`title`）与 `data` 透传（`msg_type` 等字段）；实体 ID 随设备（应用名）生成，请在实体详情页确认实际 `entity_id`。发送失败会抛出异常，可在自动化中感知。

## 📡 事件

每个条目创建设备（制造商 Tencent，型号 WorkChat API Platform，版本号同步集成版本）。回调消息与媒体上传会触发以下事件：

| 事件 | 触发时机 | 事件数据 |
|---|---|---|
| `workchat_connect_message` | 收到企微回调消息 | `type`（`text` / `voice` / `image` / `location` / `menu_click` / `event`）、`user`、`agent_id`、`timestamp`；按类型附带 `content`、`media_id`、`format`、`msg_id`、`pic_url`、`lat`、`lon`、`label`、`event`、`event_key` |
| `workchat_connect_media_uploaded` | 媒体上传成功 | `media_id`、`file_path`、`type`、`upload_time` |

## ⚡ 自动化示例

**高温报警（文本卡片）**

```yaml
alias: 高温报警通知
triggers:
  - trigger: numeric_state
    entity_id: sensor.living_room_temperature
    above: 30
actions:
  - action: workchat_connect.notify
    data:
      msg_type: textcard
      title: "高温警告"
      message: "客厅温度过高！当前温度: {{ states('sensor.living_room_temperature') }}℃"
      url: "https://your-ha-domain/lovelace/climate"
      btntxt: "调整空调"
```

**收到位置消息后更新设备追踪**

```yaml
alias: 更新位置追踪
triggers:
  - trigger: event
    event_type: workchat_connect_message
    event_data:
      type: location
actions:
  - action: device_tracker.see
    data:
      dev_id: mobile_app_workchat
      location_name: "{{ trigger.event.data.label }}"
      gps:
        - "{{ trigger.event.data.lat }}"
        - "{{ trigger.event.data.lon }}"
```

**抓图 → 上传 → 发送图片**

```yaml
alias: 门口有人时发送抓图
triggers:
  - trigger: state
    entity_id: binary_sensor.front_door_motion
    to: "on"
actions:
  - action: camera.snapshot
    target:
      entity_id: camera.front_door
    data:
      filename: "/config/www/front_door.jpg"
  - action: workchat_connect.upload_media
    data:
      type: image
      file_path: "/config/www/front_door.jpg"
    response_variable: upload
  - action: workchat_connect.notify
    data:
      msg_type: image
      media_id: "{{ upload.media_id }}"
```

## 🛠 故障排除

### 1. 诊断页

直接用浏览器访问回调地址（即企微后台填写的 URL）：

`https://<你的域名>/api/workchat_callback/<Token>`

- 页面显示 **集成版本、配置项数量、Access Token 状态与过期时间、Corp ID / Agent ID、External URL、回调地址、最近消息时间、最近媒体上传、最近 20 条事件**。
- 显示「有效 (Ready)」：网络与凭据正常。
- 显示「未获取 (Error)」：检查 CorpID / Secret 是否正确、HA 外网是否可达、代理是否可用。
- 页面无法打开或返回 403：Token 不匹配，或外部访问（反向代理 / FRP / 防火墙）未打通。

### 2. 下载诊断信息

在 **设置 > 设备与服务 > WorkChat Connect 条目菜单 > 下载诊断信息** 可导出 JSON（`config_entry` 中的 Secret、EncodingAESKey、Token 会自动脱敏，附带协调器运行状态）。

### 3. 常见问题

| 现象 | 可能原因 | 解决方法 |
|---|---|---|
| 提交配置提示「认证失败」 | CorpID / Secret 错误 | 核对企微后台应用 Secret；注意首尾空格 |
| 提交配置提示「连接企业微信服务器失败」 | 网络不通 / 代理配置错误 | 检查代理地址是否以 `http://` 或 `https://` 开头且可访问 |
| 提示「该企业应用 (Agent ID) 已经配置过」 | `CorpID + AgentID` 重复 | 删除旧条目或使用其他应用 |
| 企微后台保存回调提示验证失败 | Token / EncodingAESKey 不一致或回调地址不可达 | 核对三项与集成配置一致；确认公网可访问 `/api/workchat_callback/<Token>` |
| 消息发送失败 / 收不到 | UserID 错误、应用可见范围不足、IP 不在可信列表 | `touser` 填成员账号而非手机号；检查应用可见范围与「企业可信 IP」 |
| 图片 / 文件消息报错 | `media_id` 过期或类型不符 | 临时素材有效期 3 天；`upload_media` 的 `type` 需与后续消息类型匹配 |
| 传感器不更新 | 签名校验失败 / 加密密钥错误 | 查看诊断页与调试日志；确认企微后台「接收消息」已保存并启用 |
| 语音消息没有 `local_path` 或为 `.amr` | 未安装 `ffmpeg` 或下载失败 | 检查 HA 容器是否有 `ffmpeg`；查看日志中的转码 / 下载错误 |

### 4. 调试日志

在 `configuration.yaml` 中开启调试日志后重启 HA：

```yaml
logger:
  default: info
  logs:
    custom_components.workchat_connect: debug
```

日志中可查看 Token 获取、回调签名校验、消息解密与语音转码过程。

## 网络架构与实现说明

### 典型网络架构

家庭宽带（动态 IP）环境下，推荐用带固定公网 IP 的 VPS 同时承担回调穿透与 API 代理，以满足企微的「可信 IP」要求：

```
[ 家庭局域网 ]                 [ 公网 VPS (固定 IP) ]             [ 腾讯服务器 ]
      │                                 │                                 │
 Home Assistant                         FRP Server                        │
 (企微通集成)   ◀──────[ FRP 隧道 ]──────▶  (监听 443 端口)   ◀──────[ Webhook ]────── 企微回调
      │                                 │                                 │
   API 请求        ─────[ HTTP 代理 ]─────▶  Squid Proxy   ─────[ 可信 IP ]─────▶  企微 API
```

1. **FRP 穿透**：把企微推送的回调（Webhook）安全转发到内网 HA。
2. **HTTP 代理**：把 HA 发出的 API 请求经 VPS 转发，使企微看到的来源为 VPS 固定 IP（需填入「可信 IP 列表」）。

### 实现要点

- **全异步非阻塞**：发信、上传、Token 获取、媒体下载均基于 `aiohttp` 在事件循环中执行，弱网或代理高延迟时不阻塞本地自动化。
- **Access Token 并发锁**：异步锁保证 Token 过期时仅一个请求去刷新，其余请求等待复用新 Token，避免触发企微高频限制。
- **多条目共享路由**：全局服务与回调视图只注册一次，回调按 URL 中的 Token、服务按 `config_entry_id` 分发到对应协调器。
- **资源生命周期**：卸载条目时清理语音文件与注册表；最后一个条目卸载后移除全局服务。诊断数据 30 分钟轮询一次，回调与上传会即时推送刷新实体。
- **安全**：回调使用 AES-CBC 加解密与 SHA1 签名校验；诊断页凭回调 Token 访问；诊断信息导出自动脱敏凭据。
