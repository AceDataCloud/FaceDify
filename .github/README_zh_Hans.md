<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Face Transform Dify 插件

在有权使用的图片中检测面部关键点，并返回结构化坐标。

[English](README.md) · [服务和价格](https://platform.acedata.cloud/services/8efa1d83-9b75-4562-b44a-af95ce563d05?utm_source=github&utm_medium=referral&utm_campaign=evergreen) · [下载工作流](https://raw.githubusercontent.com/AceDataCloud/FaceDify/main/docs/quickstart.dify.yml)

## 1. 安装插件

### 从 Dify Marketplace 安装

在 Dify Marketplace 打开 [Face Transform](https://marketplace.dify.ai/plugin/acedatacloud/face)，选择 **Install（安装）** 和目标工作区。

### 本地安装

若工作区允许安装本地包，从 [GitHub Releases](https://github.com/AceDataCloud/FaceDify/releases/latest) 下载 `.difypkg`。在 Dify 选择 **Plugins → Install Plugins → Local Package**，上传下载的文件。

插件需要能通过 HTTPS 访问 `api.acedata.cloud`。

![Installed plugin in Dify](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/01-installed.png)

## 2. 获取能调用该服务的 API Key

1. 登录 [Ace Data Cloud → 我的应用](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。
2. 找到 **通用应用**。若没有这个卡片，点击 **初始化通用应用**。通用应用 Key 可用于账号有权使用的多个服务；服务专用 Key 仅限对应服务。首次运行前，检查 **人脸处理** 的调用权限、余额和当前价格。 **人脸处理** 服务访问受限，需使用已获得该服务权限的应用。
3. 如果 **通用应用** 卡片上没有 Key，先点击 **创建 API Key**。然后点击图中 **①复制** 使用当前 Key；要给 Dify 单独创建一个 Key，点击 **②管理密钥**，再点右上角 **创建**。

![复制已有Key或打开管理密钥](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/get-api-key-en.png)

4. 为单独创建的 Key 填名称，例如 `Dify`，按需设置用量、过期时间和 API 限制，点击 **创建**，再从列表或应用页复制 Key。如果启用了 **Allowed APIs / 允许的 API**，应包含本例所需的同步接口：`/face/analyze`。

![创建独立的Dify凭据](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/create-api-key-en.png)

Dify 只粘贴复制出的 Token 字符串，不加 `Bearer `、引号或截图中的遮挡字符。不要用 `platform-...` 一类平台管理 Token 代替调用服务的 API Key。首次运行前确认服务权限和余额。

## 3. 在 Dify 中保存凭据

1. 进入 **Integrations → Tools → Tool Plugin → Face Transform**。
2. 点击 **API Key Authorization Configuration（API Key 授权配置）**。如果已有凭据，先点 **1 Authorization**，再进入配置。
3. **Authorization Name（授权名称）**填写 `Ace Data Cloud`；**Ace Data Cloud Bearer Token** 填刚复制的 Key。
4. 选择谁可以使用该凭据，点 **Save（保存）**。不要把 Key 放进提示词或导出的工作流。

![Dify工具授权窗口](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/02-authorize.png)

## 4. 创建最小工作流并填参数

打开 **Studio（工作室）→ Create from Blank（从空白创建）→ Workflow（工作流）**，输入名称。点击节点旁的 **+** 添加 Tool，在本插件下选择准确的工具名称。按顺序拖动节点右侧连接点：

**Start → Face Transform（面部转换） → Output**。

把生成节点重命名为 **Face Transform**，便于对照截图。首跑先用固定参数，Start 不用加输入。调用节点的 **Retry on Failure（失败重试）**保持关闭。

![节点连线总览](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/03-workflow.png)

选中生成/调用节点，按表填写；没有列出的可选参数先留空。

| Dify 字段 | 首跑值 |
|---|---|
| 操作 (`action`) | `keypoints` |
| 分析模式 (`mode`) | `1` |

**图片链接** (`image_url`):

```text
https://platform2.cdn.acedata.cloud/seedream/00355681-7e81-49a4-a8fc-d2165fe1e9fd.jpg
```

本例操作 `keypoints` 只分析关键点，不修改人脸。请使用有权处理的图片 URL；截图中的虚构人像为之前生成的测试素材。

![填写实际参数](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/03-configure.png)

## 5. 输出同步结果

添加 **Output** 节点：`status` 选择 **Face Transform → status**，`success` 选择 **Face Transform → success**，`data` 选择 **Face Transform → data**。不用加任务查询或等待节点。点击 **Test Run → Start Run**。查看结构化人脸分析字段。图片中没有检测到人脸时，可能返回空分析；该工具不会生成新图片。

![同步结果输出映射](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/05-output.png)

## 6. 检查预期输出

完成后结果形态如下；示例 URL 只说明字段位置，要使用你自己返回的链接：

```json
{
  "status": "succeeded",
  "success": true,
  "data": {
    "face_shape_set": [],
    "image_width": 1024,
    "image_height": 1024
  }
}
```

![真实Dify成功结果](https://raw.githubusercontent.com/AceDataCloud/FaceDify/887fa46ee37d554be8e0be94f37d7413464e894c/_assets/tutorial/06-result.png)

实际运行示例；你的任务 ID 和链接会不同。

## 常见问题

| 现象 | 处理方法 |
|---|---|
| 授权失败、401/403 | 重新复制完整 API Token，去掉 `Bearer `；检查服务权限、余额、过期时间和允许的 API。 |
| 参数错误、400 | 使用可访问的 HTTPS 人脸图片，选择关键点操作，Analyze Mode 填 1。 |
| 429 限流 | 稍后再试并降低并发；不要打开付费生成的自动重试。 |
| 超时或 5xx | 先核对请求历史再重试，必要时向支持提供请求的 Trace ID。 |

[下载可导入工作流](https://github.com/AceDataCloud/FaceDify/raw/refs/heads/main/docs/quickstart.dify.yml)。在 Studio 导入后配置自己的凭据；文件不含任何 Key。

## 隐私、费用与支持

插件免费，API 按当前服务价格计费。插件把所选输入与凭据发送至 `api.acedata.cloud`，凭据由 Dify 保存；详见[隐私说明](https://github.com/AceDataCloud/FaceDify/blob/main/PRIVACY.md)。只提交有权处理的内容。

[源码](https://github.com/AceDataCloud/FaceDify) · [问题反馈](https://github.com/AceDataCloud/FaceDify/issues) · dev@acedata.cloud · [高级功能](https://github.com/AceDataCloud/FaceDify/blob/main/CAPABILITIES.md)。开发、品牌来源和验证材料位于源码仓库，不影响以上首跑步骤。
