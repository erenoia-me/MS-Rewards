<p align="center">
  <img src="assets/banner.png" alt="MS-Rewards v4.5.0-beta Banner" width="100%" />
</p>

<h1 align="center">MS-Rewards v4.5.0-beta</h1>

<p align="center">
  <strong>Modern Multi-Profile Desktop Companion &amp; Progress Tracker for Microsoft Rewards</strong><br/>
  Built with <strong>Python</strong>, <strong>pywebview</strong>, native <strong>Microsoft Edge</strong> profiles, smart topic suggestions, daily checklist tracking, and optional <strong>Discord DM</strong> remote status &amp; control.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Python-3.10%20%E2%80%93%203.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10-3.12" />
  <img src="https://img.shields.io/badge/UI-5%20Themes%20%2B%202%20Layouts-8B5CF6?style=flat-square" alt="5 Themes and 2 Layouts" />
  <img src="https://img.shields.io/badge/Multi--Profile-Isolated%20Sessions-10B981?style=flat-square" alt="Multi-Profile" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square" alt="MIT License" />
</p>

---

## Interface Showcase

Switch seamlessly between **Compact Pro** and **Bento Dashboard**, with 5 curated dark themes (*Cosmic Obsidian*, *Cyber Grid*, *Sakura Night*, *Synthwave Retro*, and *Arctic Frost*).

<table>
  <tr>
    <td width="40%" align="center">
      <strong>Compact Pro — Cosmic Obsidian</strong><br/><br/>
      <img src="assets/screenshots/compact-pro.png" alt="MS-Rewards Compact Pro Theme" width="100%" />
    </td>
    <td width="60%" align="center">
      <strong>Bento Dashboard — Cyber Grid</strong><br/><br/>
      <img src="assets/screenshots/bento-dashboard.png" alt="MS-Rewards Bento Dashboard Theme" width="100%" />
    </td>
  </tr>
</table>

---

## Highlights

- **Zero-Config Windows Launcher (`Run_MS-Rewards.bat`)**: Double-click once to verify and install missing prerequisites cleanly in the background (**Python 3.12**, **Microsoft Edge**, **Edge WebView2 Runtime**, `.venv`, and packages), then launch with no console window.
- **Dual-Layout, 5-Theme Desktop Workspace**: Real-time profile progress pills (`PC`, `Daily ✓`, `Check ✓`, `Read 30/30`), individual quick-run buttons, analytics dashboard, and color-coded activity logs.
- **Isolated Native Microsoft Edge Profiles**: Keeps each profile's `EdgeProfile/`, preferences, statistics, and optional proxy cleanly separated, with live-toggleable background window visibility (`Hide browser`) that never affects your personal Edge browser or interrupts active apps.

---

## Key Features

### Daily Progress & Smart Topic Discovery
- **Per-Profile Progress & Smart Resume**: Tracks daily PC, Mobile, Visual, Daily Set, Check-in, and Read-to-Earn progress per profile so resumed sessions pick up cleanly where you left off.
- **Natural Regional Topic Suggestions**: Generates fresh Arabic & English search topics via your configured LLM provider (Gemini, OpenAI, OpenRouter, Ollama, or custom OpenAI-compatible APIs), enriched with live Google Trends and proxy-aware locale settings.
- **30-Day Cross-Profile Topic History**: Normalizes recent topics across profiles so your daily topics stay fresh and non-repetitive.
- **Edge Ecosystem Support**: Supports daily Microsoft Edge Address Bar searches, optional light Microsoft Copilot interaction, Visual Search, and Rewards Dashboard checklists.

### Daily Checklists, Streaks & Verification
- **Flexible Task Selection**: Combine any subset of tasks (`Searches`, `Daily`, `Desktop Quest`, `Check-in`, `Read & Earn`) and run all checked profiles or a single profile directly.
- **New & Legacy Dashboard Support**: Detects your Rewards dashboard layout, clears celebration notices cleanly, tracks pending claimable points, and verifies **Bing App Streak (`Check-in: 0/1` vs `1/1`)** and **Bing Search Streak** directly from `/earn`.
- **Quota & Balance Overview (`Detect`)**: Checks daily limits and remaining progress across profiles with built-in internet connectivity recovery.

### Mobile Companion Support
- **Standalone Read-to-Earn Mode (PC OAuth)**: Optional lightweight mode with per-profile Windows DPAPI-encrypted credentials and natural pacing — no Android emulator needed.
- **Shared Single LDPlayer Instance**: Optional Android Bing app companion running inside a single shared LDPlayer instance with live in-app profile switching, smart email matching, adaptive screen scaling, and smart skip when server streaks are already complete.

### Scheduling, Remote Control & Security
- **Built-In Scheduler**: Windows Task Scheduler integration (UTF-16 XML export with restart-on-failure) and Linux `systemd` user timer support.
- **1-Click Discord DM Companion (`discord_relay/`)**: Optional self-hostable DM-only control panel (`/panel`, single-panel anti-spam UX, profile status, task toggles, Hide Browser toggle, scheduling, and live alerts) secured with DPAPI-encrypted pairing tokens and strict HTTPS enforcement.
- **Credential Protection & Secret Redaction**: All API keys, OAuth refresh tokens, and relay pairing tokens are stored via OS `keyring` or Windows DPAPI (`*.dpapi`) — never plaintext. Rotating diagnostics (`config/debug_errors.log`) redact sensitive keys by default.

---

## 💖 Free Ways to Support MS-Rewards

**MS-Rewards** and its **24/7 Discord DM Relay** are 100% free and open-source. If this tool saves you time every day, you can support ongoing updates at **zero cost**:

1. **Create a new Microsoft Rewards account via the Referral Link** — [**Join Microsoft Rewards (Referral)**](https://rewards.bing.com/welcome?rh=WnahiS26zfI&ref=rafsrchae)  
   *You earn 100% of your normal points while helping keep MS-Rewards updates and the free 24/7 Discord Relay running for everyone!*
2. **Star this repository on GitHub** — click ⭐ **Star** at the top right so more people can discover the project.

---

## Quick Start (Windows — Recommended)

1. Clone or download the repository:
   ```powershell
   git clone https://github.com/erenoia-me/MS-Rewards.git
   cd MS-Rewards
   ```
2. Double-click **`Run_MS-Rewards.bat`**.
   - Any missing prerequisites are installed silently via `src/bootstrap.ps1` (logged to `config/bootstrap.log`).
   - **MS-Rewards** opens right away once ready.

---

## Running Manually from Source

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python MS-Rewards.py
```

For command-line / scheduled runs:
```powershell
python MS_Rewards_CLI.py --help
```

---

## Building a Portable Windows EXE

1. Ensure `assets\icon.png` or `assets\icon.ico` is present.
2. Run **`Build_EXE.bat`** to package **`dist\MS-Rewards.exe`** via PyInstaller (`MS-Rewards_Portable.spec`).

> **Portable Mode:** Create an empty `config\` folder beside `MS-Rewards.exe` to keep all profiles, settings, and logs self-contained.

---

## Project Structure

```text
MS-Rewards/
├── MS-Rewards.py              # Desktop GUI entry point (pywebview + system tray)
├── MS_Rewards_CLI.py          # Scheduled / command-line entry point
├── Run_MS-Rewards.bat         # One-click Windows launcher & silent bootstrapper
├── Build_EXE.bat              # Portable Windows EXE builder (PyInstaller)
├── src/
│   ├── api.py                 # pywebview API facade
│   ├── bootstrap.ps1          # Silent prerequisite installer
│   ├── diagnostics.py         # Rotating error logger with secret redaction
│   ├── file_lock.py           # Cross-process atomic JSON & lock primitives
│   ├── network.py             # Connectivity guard, safe navigation & waits
│   ├── quotas.py              # Network-aware quota & progress detector
│   ├── safety.py              # Session & challenge state detection
│   ├── discord_relay_client.py# DPAPI-secured WebSocket client for Discord DM panel
│   ├── services/              # Account, settings, mobile, stats, query & scheduler services
│   ├── emulator/              # Native Edge session manager & Win32 window visibility
│   ├── search/                # Topic generator, LLM queries, trends & history
│   ├── dailytasks/            # Dashboard reader, claims, /earn streaks & Edge ecosystem
│   └── android/               # Optional LDPlayer companion & PC OAuth Read-to-Earn
├── discord_relay/             # Optional self-hostable Discord DM relay (Docker / Python)
├── gui/                       # 5-theme, dual-layout desktop UI (HTML/CSS/JS)
├── assets/screenshots/        # UI previews (excluded from EXE builds)
└── tests/                     # Unit test suite (160 tests)
```

---

## Running Tests

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -p "test_*.py" -v
```

---

## Support the Project

If **MS-Rewards** is helpful to you, you can support ongoing development for free:
- Star the repository on GitHub: [erenoia-me/MS-Rewards](https://github.com/erenoia-me/MS-Rewards)
- Join Microsoft Rewards via referral: [Sign up with Referral](https://rewards.bing.com/welcome?rh=WnahiS26zfI&ref=rafsrchae)

---

## Disclaimer

This project is provided strictly for **personal productivity and educational purposes only**. It is an independent open-source project and is **not affiliated with, endorsed by, or sponsored by Microsoft**. Please use responsibly and in accordance with Microsoft's terms of service.

---

## Author, Attribution & License

Developed and maintained by **[erenoia](https://github.com/erenoia-me/MS-Rewards)**. Originally inspired by and rewritten from [safarsin/AutoRewarder](https://github.com/safarsin/AutoRewarder) under the [MIT License](LICENSE).
