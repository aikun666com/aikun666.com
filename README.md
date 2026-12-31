# ai鲲算力 · WorkBuddy 模型接入 1.1.7

[安装引导首页](https://aikun666com.github.io/) · [下载 Skill 安装包 install.zip](https://aikun666com.github.io/skill/install.zip) · [SHA-256 校验](skill/install.zip.sha256)

1.1.7 易用性完善版，正式发布。技能标识 `aikun666`，用于个人电脑已安装的 WorkBuddy 连接个人 ai鲲算力账户。不是 WorkBuddy 或 Codex 安装器，不改宿主默认模型。

- 安装包：141,643 字节，15 个文件。
- SHA-256：`50400f43882dc6140863ea5df0e890f1ef378bb3447fa0deb7a5bd2759ab4af3`。
- 安装包在隔离环境解压后复测 278 项通过，1 项 Linux Chromium GUI 测试因没有可用浏览器而跳过。真实 Windows + Edge + WorkBuddy 5.14.x、用户付费模型、手机连接电脑联调仍待核验；不承诺本技能在所有客户端、系统环境或账号权限下一次生效。

## 新手安装

1. 在目标 Windows 电脑下载 ZIP；打开 WorkBuddy 「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，导入后启用。只发截图或解压 ZIP 不代表已经启动。
2. 对有本机执行许可的 WorkBuddy 说：“用 aikun666 打开本机模型选择页，只读取目录和余额，测试前等我确认。”需可正常运行的 Python 3.9+，请优先使用 WorkBuddy 自身环境检测和安装入口（如有）或 Python 官方下载；不绕过系统执行策略。若页面未打开，用本机授予权限的真实 Python 运行 `py -3 -B scripts/setup.py auth`（或已核验的其他解释器）；macOS/Linux 用 `python3 -B scripts/setup.py auth`，本技能主体为 WorkBuddy 电脑端。本机页面优先尝试 Edge，区分服务健康与页面确实打开，不假报弹窗完成。
3. 在本机页面选择「使用教程」，新用户按实际邮箱登录截图注册；自行核对到账福利、余额与实际 API 权限，创建个人 API Key。Key 不发到聊天、邮件、日志或截图，不内置账号和密钥。已有 Key 用户三步：**粘贴个人 Key → 选择模型 → 确认添加**。粘贴约 500ms 后自动读取目录与余额，只在认证目录查询成功后保存，失败不覆盖旧凭据，当前会话不借旧账户测试。空白草稿不清除旧 Key，只有专用“忘记本机 Key”入口清除；新 Key 验证失败后须主动恢复原账户。充值后返回页面自动只读刷新目录与余额。
4. 在「对话候选」选模型。图片、视频、音频、类型待确认或无权限模型禁止付费测试。只在本人点击标有“可能产生费用”的测试按钮时发模型请求；已有同 ID 或内置同名不覆盖、不重测。单项失败时在原确认范围内继续其余适合验证的模型；认证、额度、全局网络等异常暂停。逐项显示通过、明确失败、结果未知与尚未执行，批次不全通过默认不写入；可明确选择只添加已通过项，不重测。结果未知可能已计费，须先核对实际用量并明确同意再次测试；不会自动重试或重放。提交时可停止后续测试，已发送请求可能仍产生费用。
5. 只有配置真正写入并回读校验成功才显示实际新增模型数量与 ID。回 WorkBuddy 新建对话，打开模型选择器，在「自定义」核对。腾讯官方 WorkBuddy 5.1+ 支持配置热更新，但本技能本机回读不等于原生菜单已生效，首次写入、追加、撤回热更新尚待真实 Windows 联调。若找不到模型，可展开排查；必要时保存工作，再从 Windows 托盘彻底退出并重新打开。

## 账号、模型与安全

- 无 Key 时仅显示用户提供的 2026-12-30 历史 224 项目录，只读预览。有效 Key 的实际目录完全替换历史快照，成功空目录就是 0，失败不显示历史模型冒充当前账户结果。余额未知会明确提示，余额不足不导入。
- 模型工具/图像/推理能力声明依据明确元数据及已知能力规则，不能当作线路工具调用真机通过。是否可选以实时账户目录、宿主支持与实测为准；首次真实对话按本人账户规则计费。
- 主线路 `https://api.vv666.ai/v1`，备用线路 `https://api.lk666.ai/v1`。仅本机受保护界面使用个人 Key；浏览器不持久化明文 Key；Windows 使用 DPAPI，macOS 使用系统登录钥匙串，Linux 使用权限 0600 文件（未加密）。宿主配置及备份可能含凭据，请勿共享。清除 Key 不会撤销服务商 Key 或删除已写入的宿主模型。
- 本机服务仅监听 127.0.0.1 随机端口，保留同源鉴权及生命周期限制；页面超时可复制重开指令，多标签旧目标的操作会被拒绝。对于异常中断留下的未知请求，会保留本机不可逆风险标记，重开不会自动重发；请先查真实用量，再明确确认。未验证的能力声明不可当作实际工具调用结果，不更改全局代理或安全配置。
- 安装但未初始化 WorkBuddy 或配置目录不明确时先「重新检测」。需要通用 OpenAI-compatible Chat Completions 参数时显式选择通用 API 模式，只向本人提供已验证的标准参数，不替换其他客户端配置。
- 原配置备份、撤回、同 ID 防重复与安全写入保留。详细见包内 README.txt、SKILL.md 和离线 `scripts/web/guide.html`。手机连接电脑使用需电脑在线，手机云端模式不能代替本机安装。
- [WorkBuddy 官方模型说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model) · [腾讯更新日志](https://wb.tencentbuddy.com/docs/workbuddy/Changelog)

## 固定回退版本

[1.1.6 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/54d232aea8d845e400413ae684e767126e251e86/skill/install.zip)，118,456 字节，15 个文件，SHA-256 `9a6e1bb244bd872de05d181061a20d4ef1f9cc057fba5e227b037c1f70faa4ff`。

[1.1.5 固定提交安装包](https://raw.githubusercontent.com/aikun666com/aikun666com.github.io/a9d63ef46a878a8ccf302b3cb46f4413c33b7b08/skill/install.zip)，112,814 字节，15 个文件，SHA-256 `f822e003ae22aec6e58339d2d8034386750e9689ba50d8101db955e9b2e7dbcc`。请先核对版本与哈希，再自行决定是否回退；回退包不会自动恢复已修改的宿主配置。

官网：https://aikun666.com
