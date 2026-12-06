<p align="center">
  <a href="https://kickup.dev">
    <img src="https://kickup.dev/wp-content/uploads/2026/11/kickup-ninja.webp" alt="KickUp ninja" width="140">
  </a>
</p>

<h1 align="center">KickUp</h1>

<p align="center">
  <b>A terminal with buttons for Windows.</b><br>
  Save and organize your CLI commands as buttons. Run them in the right shell and folder, one by one or in a chain.
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NWJR9M6G6DW"><img src="https://img.shields.io/badge/Microsoft%20Store-Get%20it%20free-FFA0A8?style=for-the-badge&logo=windows&logoColor=0B2235&labelColor=0F3049" alt="Get it on the Microsoft Store"></a>
  <a href="https://kickup.dev"><img src="https://img.shields.io/badge/Website-kickup.dev-5CC2F2?style=for-the-badge&labelColor=0F3049" alt="kickup.dev"></a>
</p>

<p align="center">
  <img src="https://kickup.dev/wp-content/uploads/2026/11/kickup-demo-960.webp" alt="KickUp demo: starting KickUp buttons, switching tabs, smart validation and the history bar" width="860">
</p>

## Why KickUp?

Most of us type the same commands in the same folders every day. KickUp turns them into buttons that remember everything: the shell, the folder, admin mode and the order they should run in.

## Features

- **Save any command as a button.** Give it a name and an icon, pick the shell (CMD, PowerShell, Git Bash or WSL) and lock it to a folder. No more `cd`.
- **Chain buttons into one-click workflows.** Pull, install, test and start your app with a single click, across folders and shells.
- **Modular folder scanning.** Point KickUp at a folder like `C:\Repos` and it finds your projects. You decide what counts as a project.
- **Smart validation.** Before a KickUp runs, it checks the active tab: shell, folder, admin mode and whether the tab is busy. If something doesn't match, KickUp tells you why.
- **QuickStart bar.** Pin your favorites and run them with the F1-F12 keys.
- **History bar.** Every KickUp you run gets an icon. Click it to jump back to that tab and line.
- **Tabs that follow you.** Tabs name themselves after the folder you're in, in any shell.
- **A real terminal underneath.** Built on ConPTY and xterm.js, with GPU rendering, clickable links, images and emojis, drag and drop, image paste and search across tabs.

## Install

From the [Microsoft Store](https://apps.microsoft.com/detail/9NWJR9M6G6DW), or with winget:

```powershell
winget install kickup --source msstore
```

Want more shells? CMD and Windows PowerShell come with Windows. Add the others with one command each:

```powershell
# PowerShell 7
winget install --id Microsoft.PowerShell --source winget

# Git Bash
winget install --id Git.Git -e --source winget

# WSL
wsl --install
```

## Pricing

| Base | Unlimited Lifetime |
|---|---|
| Free | $11.99 one-time |
| 3 folders, 10 KickUp buttons | Unlimited folders and buttons |
| No registration needed | No subscription |

## Feedback and support

Found a bug or have an idea? Use the contact form on [kickup.dev](https://kickup.dev/#contact).

## License

KickUp is proprietary software and is not open source. This repository is the public home of the project. The goal is to make Termila, the terminal inside KickUp, open source in the future.

<p align="center">
  <a href="https://kickup.dev/privacy-policy-for-kickup/">Privacy Policy</a> · © 2026 Illius Media
</p>
