# WorkBuddy 每日签到 / WorkBuddy Daily Check-in

一个用来完成 WorkBuddy 每日签到的 Agent Skill：签到、查状态、统计连续天数，并自动延长凭据有效期，避免每月手动重录。

An Agent Skill for WorkBuddy daily check-in: claim the daily reward, query status, track streak, and auto-extend the credential so you don't re-enter it every month.

> 只服务使用者本人的一个账号。凭据由本人提供，只存在技能目录里，可一键清除。
> Serves one account only — yours. The credential is user-supplied, stored inside the skill directory, and removable with one command.

---

## 功能 / Features

| 能力 | 说明 |
|---|---|
| 每日签到 | 调用官方签到接口领取当日奖励，已签过自动跳过（幂等） |
| 状态查询 | 今日是否已签、连续天数、积分 |
| 自动续期 | 每次运行先延长一次凭据有效期，链条不断 |
| 连续统计 | 当前连续、历史最长 |
| 一键清除 | `--purge` 删除本地凭据 |

| Feature | Notes |
|---|---|
| Daily check-in | Claims the daily reward; idempotent, skips if already claimed |
| Status query | Today's state, streak, points |
| Auto renew | Extends the credential on each run |
| Streak stats | Current and longest |
| Purge | `--purge` wipes the local credential |

## 环境 / Requirements

- Python 3.8+，只用标准库，无第三方依赖
- 仅需出网访问 `copilot.tencent.com`

## 安装 / Install

### 方式一：skills.sh / npx（Claude Code、Cursor、Codex 等）

```bash
npx skills add windcool18-maker/wbd-checkin -g -a claude-code
```

### 方式二：git clone

```bash
git clone https://github.com/windcool18-maker/wbd-checkin.git
cd wbd-checkin
```

### 方式三：手动

把整个目录复制到你的 Agent 技能目录，例如 `~/.claude/skills/wbd-checkin/`。

## 用法 / Usage

```bash
# 1) 录入凭据（交互粘贴，支持整行 Authorization 头）
python3 scripts/setup.py

# 2) 查看指引（分设备）
python3 scripts/setup.py --guide

# 3) 验证（只查状态，不领取）
python3 scripts/checkin.py --dry-run

# 4) 签到
python3 scripts/checkin.py
```

带续期凭据录入（录一次，之后长期免维护）：

```bash
python3 scripts/setup.py --token '访问凭据' --renew-key '续期凭据'
```

清除：

```bash
python3 scripts/setup.py --purge
```

## 手机上用 / On mobile

安卓和 iPhone 路径相同，**只需借一次电脑**：

1. 电脑浏览器登录 WorkBuddy 网页端，开发者工具 → 网络 → 任意请求的 `Authorization`，复制 `Bearer ` 后面那串
2. 发给自己（微信文件传输助手 / 备忘录 / 邮件），不要发群聊
3. 在手机端粘给助手，说「这是我的凭据，帮我录入」

之后每天在手机上直接说「签到」。

手机浏览器没有开发者工具，也无法在不代替用户登录的前提下取得凭据，所以这一步绕不过去。详见 `使用说明.md`。

## 安全边界 / Security boundary

| 项 | 说明 |
|---|---|
| 账号范围 | 只服务使用者本人的一个账号，无多账号逻辑 |
| 请求目标 | 只请求官方地址，无备用域、无转发 |
| 凭据存放 | 只存技能目录下 `config.json`（权限 0600），不写入系统目录 |
| 本机数据 | 不扫描、不读取、不解密客户端或浏览器数据 |
| 输出 | 任何日志都不打印凭据内容或片段 |
| 清除 | `setup.py --purge` 一键删除 |

## 不要提交凭据

`config.json` 已写入 `.gitignore`。如果你 fork 后要提交，先确认里面没有你的真实凭据。

## 目录结构

```
SKILL.md           技能定义（frontmatter + 指令）
使用说明.md         中文使用手册
scripts/wbcfg.py   配置读写与请求封装
scripts/checkin.py 签到主流程
scripts/setup.py   凭据录入 / 检查 / 清除
```

## License

MIT
