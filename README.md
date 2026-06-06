# Hermes Cloud → Windows Guide

**Run your AI agent on a cloud VM and give it secure access to your local Windows machine.**

You talk to your agent from anywhere (Feishu, Telegram, Hermes Desktop, etc.), the agent lives on a cheap Linux VM, and it can read/write files on your Windows PC through a locked-down SSH sandbox.

## What you'll build

```
You (user)
  ├─ via Feishu / Telegram / Discord / any chat app
  │     ↓
  └─ via Hermes Desktop (Electron GUI)
        ↓
Cloud VM ($5-15/month, Linux)
  └─ AI Agent (Hermes Agent)
        ↓ SSH (restricted user)
Your Windows PC
  ├─ SSH Gate — blocks dangerous commands,
  │   allows reads from anywhere, writes
  │   only to a workspace folder
  └─ PowerShell
```

By the end, you can:

- Ask your agent "read my desktop report" — it reads via SSH
- Ask your agent "generate a chart and save it" — it writes to your local workspace
- Work from your phone, laptop, or any machine — the agent is always on
- Do this **without** giving the agent full control of your Windows machine

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Step 1: Set up a cloud VM](#2-step-1-set-up-a-cloud-vm)
3. [Step 2: Install Hermes Agent on the VM](#3-step-2-install-hermes-agent-on-the-vm)
4. [Step 3: Install Hermes Desktop (optional)](#4-step-3-install-hermes-desktop-optional)
5. [Step 4: Set up SSH on Windows](#5-step-4-set-up-ssh-on-windows)
6. [Step 5: Install and configure SSH Gate](#6-step-5-install-and-configure-ssh-gate)
7. [Step 6: Connect the agent to Windows](#7-step-6-connect-the-agent-to-windows)
8. [Step 7: Daily operations](#8-step-7-daily-operations)
9. [Security model](#9-security-model)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Prerequisites

| What | Why | Cost |
|------|-----|------|
| **Cloud VM** (Linux) | Runs the agent 24/7 | $5-15/month |
| **Windows PC** | Local files, GPU, your daily machine | Already have it |
| **OpenSSH Server** on Windows | Lets the agent connect via SSH | Free (built into Windows) |
| **Hermes Agent** on the cloud VM | The AI agent itself | Free (open source) |
| **SSH Gate** (`ssh-gate.ps1`) | Security sandbox for SSH | Free (MIT) |

**Optional but recommended:**
- **Hermes Desktop** — GUI client to talk to your cloud agent
- Tailscale — secure tunnel between cloud VM and Windows (no public ports)
- A messaging platform (Feishu, Telegram) — talk to the agent from your phone

### Not required

- SCP/SFTP — Gate doesn't support them, but you won't need them
- Public IP on your Windows PC — use Tailscale or a cloud proxy
- GPU on the cloud VM — keep it on your Windows machine

---

## 2. Step 1: Set up a cloud VM

Pick any Linux provider. A $5-15/month VM is plenty — Hermes Agent is lightweight.

**Recommended specs:**

| Spec | Minimum | Recommended |
|------|---------|-------------|
| CPU | 1 core | 2 cores |
| RAM | 1 GB | 2 GB |
| Disk | 20 GB | 50 GB |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 |

**Providers (community tested):**
- [Tencent Cloud LightHouse](https://buy.cloud.tencent.com/lighthouse) — 2核2G ¥230/year (~$32)
- [Hostinger VPS](https://hostinger.com) — $5-10/month
- [Hetzner Cloud](https://hetzner.com) — €4-8/month
- AWS Lightsail / DigitalOcean / Linode — $5-12/month

**After provisioning, SSH in and do the basics:**

```bash
ssh ubuntu@your-vm-ip

# Update the system
sudo apt update && sudo apt upgrade -y

# Install basics
sudo apt install -y curl git python3 python3-pip
```

---

## 3. Step 2: Install Hermes Agent on the VM

```bash
# One-command install
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# The installer sets up a Python venv and installs everything
# After it finishes, check it works:
cd ~/.hermes/hermes-agent
source venv/bin/activate
hermes --version
```

### Configure a model provider

Hermes needs a model to talk to your user. Pick one:

```bash
# Recommended: DeepSeek (cheap, good, no approval needed)
hermes config set provider deepseek
hermes config set model deepseek-chat
hermes config set api_key "sk-your-deepseek-key"

# Or: OpenRouter (200+ models, one API key)
hermes config set provider openrouter
hermes config set model anthropic/claude-sonnet-4
hermes config set api_key "sk-or-your-openrouter-key"
```

### Configure messaging (optional but recommended)

Talk to Hermes from Feishu, Telegram, etc. instead of SSH:

```bash
# See available platforms
hermes gateway --help

# Example: configure Feishu
hermes config set feishu.app_id your_app_id
hermes config set feishu.app_secret your_app_secret

# Start the gateway
hermes gateway start
```

Now you can message your agent from Feishu / Telegram / Discord. The agent runs on the cloud VM and responds 24/7.

---

## 4. Step 3: Install Hermes Desktop (optional)

Hermes Desktop is an Electron GUI that connects to your cloud Hermes Agent.

- **GitHub:** https://github.com/NousResearch/hermes-agent
- **Download:** Check the Releases page for your platform

Install it on your laptop, point it at your cloud VM's Hermes Agent. Now you have a chat interface that talks to the same agent as your phone messaging app.

---

## 5. Step 4: Set up SSH on Windows

The agent needs to SSH into your Windows machine. Here's how:

### Install OpenSSH Server

```powershell
# Run as Administrator in PowerShell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

# Check it's running
Get-Service sshd
```

### Create a dedicated user for the agent

```powershell
# Create a user that the agent will connect as
net user agent-user "a-strong-password" /add
net localgroup Administrators agent-user /add
```

### Open the firewall

```powershell
New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" `
  -DisplayName "OpenSSH Server (sshd)" `
  -Enabled True -Direction Inbound -Protocol TCP `
  -Action Allow -LocalPort 22
```

### Connect the cloud VM to Windows

The challenge: your Windows PC is behind a router/NAT, so the cloud VM can't reach it directly. Two options:

**Option A: Tailscale (recommended)**

Install [Tailscale](https://tailscale.com/download) on both the cloud VM and Windows. They'll get secure IPs (like `100.x.x.x`) and can talk directly.

```bash
# On the cloud VM
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# On Windows, install Tailscale and log into the same account
```

**Option B: SSH reverse tunnel**

Start a tunnel FROM Windows TO the cloud VM:

```powershell
# On Windows (run once or set up as a scheduled task)
ssh -R 2222:localhost:22 ubuntu@your-cloud-vm-ip
```

On the cloud VM, `ssh agent-user@localhost -p 2222` reaches Windows.

---

## 6. Step 5: Install and configure SSH Gate

Gate is the PowerShell script that intercepts every SSH command and enforces security rules.

### Download the Gate script

```powershell
# On Windows, download ssh-gate.ps1 from:
# https://github.com/gonghy868/ssh-windows-agent-gate
# Save it to D:\agent-user\workspace\scripts\ssh-gate.ps1
```

### Configure sshd_config to use Gate

Edit `C:\ProgramData\ssh\sshd_config` as Administrator:

```
Match User agent-user
    ForceCommand powershell -NoProfile -File "D:\agent-user\workspace\scripts\ssh-gate.ps1"
```

Then restart SSH:

```powershell
Restart-Service sshd
```

### Test the connection

From your cloud VM:

```bash
ssh agent-user@windows-tailscale-ip "dir C:\Users\*\Desktop"
```

You should see the desktop contents listed. Now try a write:

```bash
ssh agent-user@windows-tailscale-ip "Set-Content D:\agent-user\workspace\test.txt -Value 'Hello from cloud agent'"
```

Check `D:\agent-user\workspace\test.txt` on Windows — it should exist.

---

## 7. Step 6: Connect the agent to Windows

Now tell Hermes Agent it can access Windows via SSH. Add this to the system prompt or a context file:

```
You can access the user's Windows machine via SSH.
Host: <windows-tailscale-ip>
User: agent-user
Password: <password>
Commands are filtered by SSH Gate:
- Read any file (Get-Content, dir, etc.)
- Write to D:\agent-user\workspace\ only
- No dangerous commands (shutdown, regedit, etc.)
```

Or configure Hermes to use the SSH terminal backend:

```bash
hermes config set terminal.backend ssh
hermes config set terminal.ssh.host <windows-ip>
hermes config set terminal.ssh.user agent-user
hermes config set terminal.ssh.password <password>
```

---

## 8. Step 7: Daily operations

### Reading files from Windows

```bash
# The agent does this automatically when you ask
# "帮我看看桌面上那个 report.pdf"
# Agent runs: ssh agent-user@win "Get-Content 'C:\Users\me\Desktop\report.pdf' -Raw"
```

### Writing files to Windows

```bash
# The agent writes results to the workspace
# "把分析报告存到电脑上"
# Agent runs: ssh agent-user@win "Set-Content 'D:\agent-user\workspace\analysis.md' -Value '...'"
```

### Transferring files from the cloud to Windows

```bash
# Binary files (images, PDFs) need base64 encoding
# On the cloud VM:
BASE64=$(base64 -w0 /home/ubuntu/generated-chart.png)
ssh agent-user@win "Set-Content 'D:\agent-user\workspace\chart.b64' -Value '$BASE64'"
ssh agent-user@win "[System.IO.File]::WriteAllBytes('D:\agent-user\workspace\chart.png', \
  [System.Convert]::FromBase64String( \
  [System.IO.File]::ReadAllText('D:\agent-user\workspace\chart.b64').Trim()))"
ssh agent-user@win "Remove-Item 'D:\agent-user\workspace\chart.b64'"
```

The Hermes Agent automates all of this — you just tell it what you need.

### Using ChatGPT/Claude Code on Windows via Gate

Gate also supports `claude` CLI (experimental):

```bash
ssh agent-user@win "claude -p 'refactor this file' --allowedTools 'Read,Edit'"
```

---

## 9. Security model

### What the agent CAN do

- Read any file on your Windows machine
- Write files to `D:\agent-user\workspace\` (configurable)
- Run `claude` CLI with restricted flags
- Read environment variables
- List directories, search files, inspect system state

### What the agent CANNOT do

- Shut down, restart, or format your PC
- Modify user accounts or permissions
- Write files outside the workspace directory
- Run `claude` without RESTRICTED flags
- Chain commands to bypass gate logic
- Modify the Gate script itself
- Use SCP/SFTP (protocol doesn't work with ForceCommand)

### Three layers of defense

| Layer | What it does | What it stops |
|-------|-------------|---------------|
| **Blacklist** | Blocks dangerous commands upfront | shutdown, regedit, IEX, chaining |
| **Read whitelist** | Lists allowed read-only commands | Everything else is rejected |
| **Write path restriction** | Limits writes to workspace | Writing to system dirs, startup folder |

### Files are isolated

- Agent writes to the workspace folder → files appear on your Windows desktop
- You can open, edit, delete them normally
- The agent cannot touch anything outside workspace with write access
- The workspace is like a "drop box" — one-way secure delivery

---

## 10. Troubleshooting

### "Permission denied" when SSHing

- Check that the agent-user exists and is in Administrators group
- Check that password authentication is enabled in sshd_config
- Check Windows Firewall allows port 22

### SSH hangs on connect

- Tailscale networks: check both machines are connected to the same Tailscale account
- Try `tailscale ping <windows-ip>` from the cloud VM

### "SSH GATE: BLOCKED" messages

- You're running a command that's not in the whitelist
- Use only the commands listed in the read/write whitelists above
- For ad-hoc needs, connect as an admin user (no Gate)

### File content is garbled

- Binary files need base64 encoding — raw Get-Content only works for text
- Chinese characters in paths: use wildcards (`C:\Users\*\Desktop`) instead of full paths

### The agent doesn't know it can use Windows

- Add a context file (`AGENTS.md` or `~/.hermes/context.md`) with the SSH connection details and Gate rules
- Or tell it explicitly: "You have SSH access to my Windows PC. Gate is installed. You can read any file and write to the workspace."

---

## Related Resources

- [ssh-windows-agent-gate](https://github.com/gonghy868/ssh-windows-agent-gate) — The Gate script itself (security rules, version history, full documentation)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — The self-improving AI agent
- [Hermes Desktop](https://github.com/NousResearch/hermes-agent) — Desktop GUI for Hermes Agent (see Releases page)

## License

MIT
