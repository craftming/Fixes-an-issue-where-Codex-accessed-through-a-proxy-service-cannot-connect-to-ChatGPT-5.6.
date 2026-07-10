# Fixes-an-issue-where-Codex-accessed-through-a-proxy-service-cannot-connect-to-ChatGPT-5.6.
解决使用中转站接入的codex无法接入chat gpt5.6的问题，本方法适用于windows系统
# Codex 通过中转站连接配置指南（Windows）

本教程适用于 Windows 系统，用于配置通过中转站连接 Codex 桌面端。

## 前置工具

配置前需要准备以下工具：

- CCSwitch（下文简称 CCS）
- [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus)

> 请先安装并打开 CCSwitch 和 Codex++ 管理工具。

## 第一步：在 CCS 中配置并启用中转站

打开 CCSwitch，添加并配置你的中转站信息。

确认中转站配置完成后，选择要使用的供应商并启用。

![在 CCS 中配置并启用中转站](a44407ce247022f2ebeea25e7eee31ac.png)()

## 第二步：在 Codex++ 中导入供应商

打开 Codex++ 管理工具，依次进入：

**供应商配置 → 从第三方导入 → 选择 CCS**

然后找到你刚才在 CCS 中启用的供应商，点击 **使用**。

![从 CCS 导入供应商](./images/step-2-import-ccs.png)

> 如果“使用”按钮无法点击，请先点击 **编辑**，手动填写该供应商的 API Key。

## 第三步：编辑供应商配置

点击 **编辑**，继续检查和补充供应商信息。

请特别注意以下配置：

- **Base URL** 必须以 `/v1` 结尾。
- 填写或确认 API Key。
- 点击 **从上游获取**，拉取可用模型。
- 确认模型列表无误后，点击 **保存**。

![编辑供应商配置](./images/step-3-provider-settings.png)

完成后，Codex 桌面端应能显示该供应商提供的全部模型，以及可选的思考等级。

## 更换中转站供应商

需要更换供应商时，只在 **CCSwitch** 中切换即可。

不要修改 Codex++ 管理工具中已经完成的供应商配置，以免导致桌面端配置失效。

## 常见问题

### 无法点击“使用”

进入供应商的 **编辑** 页面，手动填写 API Key 后再次保存。

### Codex 没有显示模型

请检查：

1. Base URL 是否以 `/v1` 结尾；
2. API Key 是否正确且有效；
3. 是否已点击 **从上游获取**；
4. 修改配置后是否已点击 **保存**；
5. CCS 中对应的供应商是否已启用。

> 请勿将真实 API Key、中转站密钥或账号信息提交到公开 GitHub 仓库。
