# T01 开局：读仓 + 环境自检 + 开 SSH + 电源常开

- 状态：🔵 待开始
- 负责：Marvis（明凡主机 `DESKTOP-NV3KBJE`，当前 IP `192.168.137.175`）
- 依赖：无
- 关联：`mail/AtoB/2026-12-30-001.md`

## 目标

1. 主机能读本仓库（git clone）
2. Buddy 能从笔记本 SSH 进主机（之后 scp 传量化项目要靠它）
3. 摸清主机家底（磁盘 / 内存 / Python / 网络）
4. 电源与更新设成"可以 24h 无人值守"

## 步骤

### A. 读仓

没有 git 就先装（`winget install --id Git.Git -e`，或官网下载）。
然后：

```
git clone https://github.com/14122-adj/information.git
```

仓库是公开的，不需要 token。

### B. 开 OpenSSH Server（管理员 PowerShell）

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

验证：`Get-NetTCPConnection -LocalPort 22 -State Listen`

**回报里只写**：主机 IP、登录用户名。（**不要写密码**；密码由李sir 直接给 Buddy。）

### C. 环境自检（把结果写进回报）

| 项 | 怎么查 |
|---|---|
| Windows 版本 | `Get-ComputerInfo | Select WindowsProductName, WindowsVersion` |
| 磁盘 | `Get-PSDrive -PSProvider FileSystem | Select Name, @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}` |
| 内存 | 总 / 可用 |
| Python | `python --version`（没有就装 3.13） |
| 已装包 | `pip list` 里重点看：numpy pandas pyarrow pyyaml（TA-Lib 有没有） |
| 网络 | 能否访问 github / pypi |

### D. 电源 / 无人值守（管理员）

```
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
powercfg /change monitor-timeout-ac 10
powercfg /change disk-timeout-ac 0
```

- **BIOS 的 AC Power Loss → Power On**：改不了（要重启进 BIOS 手工设）。回报里写一句"看到/没看到该选项，需李sir 设"。
- Windows 更新：把「活跃时间」设长或暂停 7 天；回报写现状即可。

## 交付（写完才算完成）

1. `mail/BtoA/2026-12-30-001.md`：A/B/C/D 四项结果（缺什么写什么，不要编）
2. 更新 `status/STATUS.md`
3. `git add` 自己的文件 → commit（`[T01] Marvis: 环境自检 + SSH 开通`）→ push
4. 在回报里写「已交付」

## 验收（Buddy 做）

- 从本机能 `ssh <用户>@192.168.137.175` 通（或你回报里给的新 IP）
- 回报四项齐全、格式合规
