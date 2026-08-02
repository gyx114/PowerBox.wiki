# AI 助手配置

## 支持的 AI 供应商

PowerBox 目前支持以下 **6 家 AI 供应商**（源码详见 AIApiClient.cpp GetVendors() 方法）：

| 供应商 | 默认模型 | API 端点 |
|--------|----------|----------|
| OpenAI | gpt-3.5-turbo | https://api.openai.com/v1/chat/completions |
| DeepSeek | deepseek-v4-flash | https://api.deepseek.com/v1/chat/completions |
| 通义千问 | qwen-turbo | https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions |
| 智谱AI | glm-4-flash | https://open.bigmodel.cn/api/paas/v4/chat/completions |
| Moonshot | moonshot-v1-8k | https://api.moonshot.cn/v1/chat/completions |
| 硅基流动 | deepseek-ai/DeepSeek-V3 | https://api.siliconflow.cn/v1/chat/completions |

> 提示：在设置对话框中切换供应商时，各供应商的 API Key 独立存储，互不影响（源码见 SettingsDlg.cpp OnCbnSelchangeAiVendor）。

## 获取 API Key

### OpenAI
1. 访问 [OpenAI Platform](https://platform.openai.com/api-keys)
2. 登录您的 OpenAI 账号
3. 点击"Create new secret key"
4. 复制生成的 API Key

### DeepSeek
1. 访问 [DeepSeek 开放平台](https://platform.deepseek.com/)
2. 注册并登录账号
3. 进入"API Keys"页面
4. 点击"创建 API Key"
5. 复制生成的 API Key

### 通义千问
1. 访问 [阿里云百炼平台](https://bailian.console.aliyun.com/)
2. 登录阿里云账号，开通百炼服务
3. 在"API-KEY 管理"中创建 API Key

### 智谱AI
1. 访问 [智谱AI 开放平台](https://open.bigmodel.cn/)
2. 注册并登录账号
3. 进入"API Keys"页面创建 API Key

### Moonshot
1. 访问 [Moonshot 开放平台](https://platform.moonshot.cn/)
2. 注册并登录账号
3. 进入"API Keys"页面创建 API Key

### 硅基流动
1. 访问 [硅基流动平台](https://cloud.siliconflow.cn/)
2. 注册并登录账号
3. 进入"API 密钥"页面创建 API Key

## 配置步骤

1. 打开 PowerBox
2. 点击菜单栏 **文件** > **设置**
3. 在设置对话框的 **AI 配置** 区域：

   **第一步：选择供应商**
   - 在"AI 供应商"下拉框中选择你需要的供应商

   **第二步：填写 API Key**
   - 在"API Key"输入框中粘贴对应的 API Key
   - 点击"显示"按钮可查看/隐藏已输入的 Key（默认以星号隐藏）

   **第三步：保存设置**
   - 点击"确定"保存配置

   > 注意：切换供应商时会自动保存当前供应商的 API Key，不同供应商的 Key 独立存储。

## 使用 AI 助手

### AI 对话

1. 在主窗口右侧 AI 面板底部的输入框中输入问题
2. 按 **回车键** 或点击发送按钮（源码见 MFCApplication1Dlg.cpp PreTranslateMessage 中 IDC_EDIT_AI_INPUT 的处理）
3. AI 回复将以 Markdown 格式渲染显示在面板中
4. 支持流式输出，实时显示回复内容

### 对话历史管理

- 点击"历史"按钮打开历史对话管理对话框
- 可查看、加载、重命名、删除已保存的对话记录
- 对话自动保存，默认保存在 `%AppData%\PowerBox\conversations\` 目录（以 `.conv` 文件格式存储），可在 `config.ini` 的 `[Paths]` 节的 `ConversationDir` 中自定义保存路径
- 下次启动可继续之前的对话

### 进程 AI 分析

1. 切换到"进程管理"标签页
2. 右键点击任意进程
3. 选择"AI 分析"
4. AI 将返回该进程的安全评估、用途说明和建议操作

### 进程 AI 扫描

1. 切换到"进程管理"标签页
2. 点击"AI 扫描"按钮
3. AI 将扫描所有进程并在弹窗中列出可疑/无用进程
4. 支持批量结束选中进程

## 使用建议

- 首次使用建议先进行简单的对话测试，确认 API Key 配置正确
- 如果遇到网络连接问题，请检查网络环境是否能正常访问 AI 供应商的 API 端点
- 进程 AI 分析功能会向 AI 发送进程名称和路径信息，不含个人数据