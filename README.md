# ai鲲算力 · WorkBuddy 模型接入 1.2.3

[安装引导首页](https://aikun666com.github.io/) · [完整图文使用教程](https://aikun666com.github.io/guide.html) · [下载 install.zip](https://aikun666com.github.io/skill/install.zip) · [安装包 SHA-256](skill/install.zip.sha256) · [公开配置说明 manifest](skill/manifest.json)

1.2.3 **WorkBuddy 零后台正式版**：供已安装 WorkBuddy 的 Windows 电脑配置本人授权的 ai鲲算力模型。零后台指不新增远端服务；本机配置页使用有生命周期限制的回环服务。不是 WorkBuddy/Codex 安装器，不修改默认模型或其他客户端。

- 安装包 318,537 字节，共 26 个文件。
- SHA-256：`5609d32fcc0e5a8e0bf34517e3cdb375c763b0b00d07b02bce30edcb4809e85f`。
- 公开 manifest 13,293 字节，SHA-256：`cc52419b7617b06fc2d456c4ef56ac82b98812bcf7e74c4d250c10674249b7e6`；与包内默认说明逐字节一致。
- 最终安装包隔离解压复测 结果见随包独立验收报告（含 Linux Chromium 158 浏览器自动化）。真实 Windows + Edge + WorkBuddy 5.14.x、真实付费模型/工具调用和手机连接电脑联调仍待人工验收。本机配置回读不等于客户端实际显示、模型或工具能力已经测试通过。

本版工作台：填入API 密钥 → 五场景搭配 → 一键导入。仅首次预选当前账户真实可用的五核心；前沿/视频图片/全部对话三Tab保留选择、右侧我的搭配和本地收藏。已有当前账号且可证明本站归属的模型可复开勾选，独立确认移除并备份。6图+6视频已按官方媒体提交/异步查询文档完成纯模拟协议验证（Muse Video 2.0 默认；即梦5.5为第六图；豆包 SD 2.6 用专属 Ark 协议；Muse默认4秒），仅本账号可用时可选默认；6+6 为推荐池，明确指定其他可用媒体 ID 时走统一异步协议，不替换型号。导入只保存设置，不生成作品；真实用量与媒体成品下载仍待本人实测。模型原始 ID 仍精确用于请求，不覆盖第三方配置。页面可收到写入回执后抵抗客户端热重载失联的误报；未确认时重开核对历史，不重复写。正常闲置30分钟退出。无需主流程收费测试。

[公开参考价表 pricing.json](skill/pricing.json)：仅供相对单位倍率，十二款精确对话型号，七项原始价格与五项用户提供的已核倍率，日期独立；三类倍率各用本类基准，未知或过期显示横线。图片、视频仅展示所选组合有可靠计价依据的倍率，不把起价冒充所选费用。模型真实费用以平台用量为准。用户本机5.13.2静态证据确认 credits 字段及 name:id 拼接。新写/明确选择更新的本站工具管理条目省略name/api/useCustomProtocol，固定 /v1 Base URL 及原请求ID；仅确认证据版本适配可信字符串credits。版本检测异常会提供诊断；已核实倍率仍以字符串保存，客户端能否显示须按实际版本确认。Claude三个指定型号及Gemini helium原生协议并非已核本站OpenAI兼容通道，实际对话待本人确认。

[构建时模型能力数据 model_capabilities.json](skill/model_capabilities.json)：按精确授权模型使用本地证据，不改变实际请求 ID，实时明确否定或更小能力优先。不代表中转线路实测。媒体页可保存所选引擎的默认画面与时长偏好，明确临时参数覆盖默认值，导入不会生成或计费。

「② 视频图片生成」的精选 6+6 为顶部快捷推荐；下方按账户真实授权展示完整图片与视频目录，可搜索并直接保存任意已授权引擎为默认。离线仅展示随包实际对话及媒体目录作示意预览，不显示音频。

## 新手安装

1. 在 Windows 电脑下载 ZIP，打开 WorkBuddy「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，导入并启用。只发截图、下载或解压 ZIP 不代表已经启动。
2. 对具备本机执行许可的 WorkBuddy 说：“启动刚安装的 ai鲲算力（aikun666）技能，帮我打开本机模型配置页面，不自动执行付费测试。”使用实际可运行的 Python 3.9+，优先复用 WorkBuddy 自身环境检测或 Python 官方安装渠道；不绕过系统执行策略。若没有自动打开，可在本人授权的本机终端运行 `py -3 -B scripts/setup.py auth`（或经检测的其他解释器）。优先开启 Edge，失败才用系统浏览器并显示本机地址。
3. **1. 官网注册登录并充值 → 2. 进入「API 密钥」点击「+ 创建 API 密钥」并复制 → 3. 粘贴 API 密钥并一键导入**。API 密钥 仅在本机隐藏框填写，不发到聊天、邮件、截图或日志。新 API 密钥 验证失败不覆盖旧凭据、不借旧 API 密钥 进行模型请求；仅明确清除入口可清除旧凭据。有效 API 密钥 实时目录替换历史预览。
4. 选择账号授权的对话模型，核对数量与配置目标。点击「一键导入 WorkBuddy」并确认：只读核验、备份、原子写入、再次回读。**默认不发送任何模型推理请求**。若账号余额不足、无法核对或明确无 API 资格，停止写入；图片、视频、音频单独处理；账号返回且类型信息缺失的 ID 由用户显式选择标准对话协议，不覆盖已有同 ID。已有模型不重复新增。
5. 只有配置真实写入并回读成功才显示实际模型与撤回编号。回 WorkBuddy 新建对话，在模型选择器的「自定义」中核对。WorkBuddy 5.1+ 官方支持模型配置热更新，本技能的首次写入、追加及撤回仍待真实 Windows 联调。若找不到模型，展开排查，必要时保存工作并从 Windows 系统托盘完全退出后重开。

## 可选模型验证与五项自检

- 从底部诊断区打开可选单模型核验并本人明确确认后，最多一次文本请求、另可选一次已获准的工具请求（可能计费）；明确否定与未知工具能力不发送工具请求。单测不自动写入，单测失败不强制阻断零推理配置写入。成功回执同范围复用，未知结果必须先核对实际用量并明确确认后才可重试；不自动重发。声明、推定和实际测试分开。
- 「一键检测并修复」只读核对 WorkBuddy 目标、账户目录及余额、两固定端点无 API 密钥 可达性、配置和最近三笔本站备份记录、脱敏诊断。各自修复动作须另行预览确认，不自动更换 API 密钥、切换线路、替换供应商或执行付费请求。
- 主线路 `https://api.vv666.ai/v1`，备用线路 `https://api.lk666.ai/v1`。公开 manifest 固定 HTTPS 无鉴权读取，异步短超时；失败使用内置或有效缓存。仅更新许可范围内显示及推荐、已知两线路优先级，不会远程执行代码、替换已有配置或改变 API 密钥 目的地址；新版仅提示手动下载。
- 未连接时可浏览随包实际对话及媒体目录的示意目录，不显示音频；预览不代表真实权限，也不能发模型请求或改配置。有效 API 密钥 的目录动态展示，成功空目录就是 0，认证失败不会冒充实时目录。账户资格或余额未核实阻断操作；可选模型测试及实际聊天、工具调用按账户规则计费。
- Windows 选择器凭据使用当前用户 DPAPI；浏览器不持久化明文 API 密钥；宿主 models.json 与本机备份可能含个人密钥，请谨慎保管。仅本机随机回环服务、同源鉴权、多标签/进程目标保护、限时心跳；失联中文恢复，未知请求不自动重发。仅本机环回探活绕过代理，外部网络遵循系统代理。
- 手机端需连接已配置且在线的电脑使用，手机云端不能代替本机安装。通用 OpenAI-compatible API 参数为独立只读入口，不配置其他客户端。详细见[完整图文使用教程](https://aikun666com.github.io/guide.html)及包内 README.txt、SKILL.md、离线 guide.html。

[WorkBuddy 官方模型说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model) · [腾讯更新日志](https://wb.tencentbuddy.com/docs/workbuddy/Changelog)

## 固定回退版本

[1.2.2 已发布固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/7de805105c08e9fec8cf935b2dbed18e3e6f9fbd/skill/install.zip)，218,192 字节，SHA-256 `74e1dc8df3ad1519924ed2b83c5ba0dd2aa37a8d4c1a1ba690d997bce06fbf01`。

[1.2.1 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/c15ef08f1890b84495b95549e23d36d7014faeda/skill/install.zip)，222,705 字节，SHA-256 `0ad218c57ec046c275fe10e6b89a4a6f4d01951ef9da7cff04dc4a0bbd5527a4`。

[1.2.0 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/2bca4f9f6e89caf870e7386426230454f233c75d/skill/install.zip)，166,132 字节，16 文件，SHA-256 `a634c5ae5d13b81d783a9c5c4a6951a8e7f4da8b1dbbcec30b03365674ccda30`。

[v1.1.7 回退标签安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/refs/tags/v1.1.7/skill/install.zip)（已核对与旧固定提交逐字节相同）；

[1.1.7 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/bd3e741e1219206375122abbf1fbaa406f584edb/skill/install.zip)，141,643 字节，15 文件，SHA-256 `50400f43882dc6140863ea5df0e890f1ef378bb3447fa0deb7a5bd2759ab4af3`。

[1.1.6 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/54d232aea8d845e400413ae684e767126e251e86/skill/install.zip)，118,456 字节，15 文件，SHA-256 `9a6e1bb244bd872de05d181061a20d4ef1f9cc057fba5e227b037c1f70faa4ff`。

[1.1.5 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/a9d63ef46a878a8ccf302b3cb46f4413c33b7b08/skill/install.zip)，112,814 字节，15 文件，SHA-256 `f822e003ae22aec6e58339d2d8034386750e9689ba50d8101db955e9b2e7dbcc`。

回退前核对版本和校验值。恢复旧安装包不等于自动恢复宿主模型配置，也不会撤销之前的已发送请求或费用。

官网：https://aikun666.com
