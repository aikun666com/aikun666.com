# ai鲲算力

下载 [Skill 安装包 install.zip](https://raw.githubusercontent.com/y54pwbkfzg-tech/aikun666.com/main/skill/install.zip)。技能标识为 `aikun666`。如需校验，从同一版本获取 [SHA-256](skill/install.zip.sha256)。

本包用于个人电脑上的 WorkBuddy 配置，或在支持本地脚本的其他 Agent 中独立调用。它不是 Codex 桌面安装器，不会把宿主的模型菜单切换为本站的目录。

## 如何安装

1. 在 WorkBuddy 的技能管理界面导入本仓库的 `skill/install.zip`，启用后新开会话，输入“用 aikun666 执行 auth”。如手动解压，请保留 `aikun666/` 文件夹及其内部结构，进入含 `SKILL.md` 的目录。
2. 手动运行：Windows 使用 `py -3 -B scripts/setup.py auth`，macOS / Linux 使用 `sh scripts/setup.sh auth`。需要本机 Python 3.9+；无 Tk 时在个人交互终端追加 `--terminal`。
3. 在官网自行注册或登录、确认充值条款、创建个人 API Key。只把 Key 输入自己电脑的向导，不要发到聊天里。请勿分享含密钥的配置、日志、截图或备份。

安装包不含账号或额度。API 按用量计费，最低充值额、价格和可用型号以平台及账户实际显示为准。主线路为 `https://api.vv666.ai/v1`，部分错误会回退至 `https://api.lk666.ai/v1`；两者均可能收到请求和个人 Key。短调用验证可能产生费用，先核对授权与预算。

支持 `auth`、`topup`、`sync`、`doctor`、`restore`，具体说明见包内 README。当前分发的是 V1 本地填 Key 版，不含网页设备授权。上线某个 ZIP 不等于已验证某个付费账户的所有模型。
