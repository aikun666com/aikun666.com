# ai鲲算力 · WorkBuddy 模型接入 1.1.1

[下载 Skill 安装包 install.zip](https://raw.githubusercontent.com/aikun666com/aikun666.com/main/skill/install.zip) · [SHA-256 校验](skill/install.zip.sha256)

技能标识 `aikun666`。面向已安装的个人电脑 WorkBuddy，提供本机模型选择与接入辅助。不是 Codex、WorkBuddy 或其他客户端安装器，不会替换宿主默认模型。

## 使用方式

1. 下载 ZIP 后，在 WorkBuddy 的 **专家·技能·连接器 → 技能 → 添加技能 → 上传技能** 导入，启用后新开本机任务，发送「用 aikun666 打开 ai鲲算力，选择我账户中的模型」。
2. 默认尝试打开 Windows 本机 Edge；无法打开时可使用系统浏览器，macOS 默认系统浏览器。只监听 127.0.0.1 随机端口，不需要外部前端资源。需要本机 Python 3.9+。手动解压后在含 SKILL.md 的 aikun666 目录运行：

   Windows：`py -3 -B scripts/setup.py auth`

   macOS：`sh scripts/setup.sh auth`

   需要时追加 `--system-browser` 或在本机交互终端追加 `--terminal`。

3. 自己在官网注册、登录、充值并创建个人 API Key；只在本人电脑的隐藏输入框输入 Key。不要发到聊天、日志、截图或命令行。先确认目录/余额读取，再同意计费测试，任选本人账号的对话模型。
4. 选中的新增模型经最小接口测试通过后才尝试写入本机 WorkBuddy 模型配置，已有同 ID 不覆盖，保留默认和原有配置，保存备份及撤回编号。正常退出重开 WorkBuddy，核对原生模型下拉，并以本人实际授权的请求和使用日志作最终验收。

## 目录与其他客户端

- 无 Key 时仅提供用户提供的 2026-12-30 平台目录历史快照（224 个唯一 ID：89 对话、28 图片、94 视频、13 音频），不是实时权限或模型可用性承诺。
- 有效 Key 读取的实际目录完全替换快照（实际目录为空即显示空），可刷新；图片、视频、音频仅供目录浏览。不会把目录查询当成计费模型验证。
- 非 WorkBuddy 客户端如确实支持 OpenAI-compatible Chat Completions，可运行 `auth --api` 获取所选、实测通过的标准连接参数，由本人手动配置，不读取或修改其他宿主文件。兼容性以实际客户端、服务协议和账户权限为准。
- 主线路 `https://api.vv666.ai/v1`，备用线路 `https://api.lk666.ai/v1`；两者都可能收到本人 Key 与授权请求。第三方按实际用量计费，不含账号、Key、免费额度或自动付款。配置与备份可能含明文 Key，仅由本人保存。

## 支持与验收

`sync` 刷新并添加；`doctor` 检查本地结构；`restore --token 撤回编号` 在校验通过后恢复。更多请阅读包内 README.txt 与 SKILL.md。

已验证 ZIP 完整性、本机模拟目录替换、用户同意和配置备份/撤回，以及本机 HTTP 安全门禁；当前未在真实 Windows Edge 与 WorkBuddy 正式客户端进行完整真机导入或实际付费账户调用验证。接口返回的模型名称不证明底层供应商身份。若本机结构不支持，使用 [WorkBuddy 官方自定义模型入口](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Model)。

官网：https://aikun666.com
