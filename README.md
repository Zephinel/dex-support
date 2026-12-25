# Dex Support

Official support and issue tracker for **Dex**.

This repository is the place to report bugs, request features, ask for help, and share feedback about the Dex browser extension.

## Get Support

- **Report a bug:** [Open a new issue](https://github.com/Zephinel/dex-support/issues/new)
- **Request a feature:** [Open a new issue](https://github.com/Zephinel/dex-support/issues/new)
- **Check known issues:** [Browse existing issues](https://github.com/Zephinel/dex-support/issues)

Before opening a new issue, please take a quick look at the existing issues to see whether the same problem has already been reported.

## Reporting a Bug

Including the following information will make it much easier to investigate the problem:

- Dex version
- Browser and browser version
- Operating system and version
- Steps to reproduce the issue
- What you expected to happen
- What actually happened
- Screenshots or screen recordings, when helpful
- Relevant error messages or logs, if available

Please remove any passwords, tokens, cookies, private download URLs, personal information, or other sensitive data before posting screenshots or logs.

## Feature Requests

Feature ideas are welcome. When submitting a request, please describe:

- The problem or workflow you want to improve
- What you would like Dex to do
- Why the change would be useful

## Dex Helper

Dex Helper is a small optional program for Mac and Windows. With it, Dex can open a finished download with an application you choose for each kind of file. Without it, Dex opens files with the system default.

**The easiest way:** in Dex, open **Settings > Downloads > Open With** and click **Install Helper**. Dex shows each step and connects by itself. The section is in Dex versions that support the helper; if you do not see it, update Dex.

The program is not signed, so macOS and Windows may warn about it. It is installed for the current user only and needs no administrator rights.

### Install by hand

**Mac** (macOS 12 or later): paste this line into Terminal and press Return.

```sh
(cd "$(mktemp -d)" && curl -fsSLO https://github.com/Zephinel/dex-support/releases/latest/download/dex-helper-mac.zip && unzip -q dex-helper-mac.zip && ./dex-helper/dex-helper install)
```

If you download [dex-helper-mac.zip](https://github.com/Zephinel/dex-support/releases/latest/download/dex-helper-mac.zip) with a browser instead, macOS blocks the program the first time. Follow the README in the archive, and if it is blocked, open **System Settings > Privacy & Security**, click **Open Anyway**, and run it again.

**Windows** (Windows 10 or later): download [Dex-Helper-Setup.exe](https://github.com/Zephinel/dex-support/releases/latest/download/Dex-Helper-Setup.exe), or [Dex-Helper-Setup-ARM64.exe](https://github.com/Zephinel/dex-support/releases/latest/download/Dex-Helper-Setup-ARM64.exe) for a computer with an ARM processor, and open it. If Windows says it protected your PC, click **More info**, then **Run anyway**.

Then open the section in Dex and click **Install Helper**. It finds the installed helper and connects.

### Uninstall

**Mac:** paste this line into Terminal.

```sh
"$HOME/Library/Application Support/Dex Helper/dex-helper" uninstall
```

**Windows:** open **Settings > Apps**, find **Dex Helper** and uninstall it.

### Check a download

[SHA256SUMS.txt](https://github.com/Zephinel/dex-support/releases/latest/download/SHA256SUMS.txt) lists the checksums. Compare with `shasum -a 256 <file>` on a Mac or `Get-FileHash <file>` in PowerShell.

---

## Dex 助手

Dex 助手是一个可选的小程序，用于 Mac 和 Windows。装上它，Dex 可以用你为每种文件选的应用打开下载好的文件；不装，就用系统默认应用打开。

**最简单的办法：** 在 Dex 里打开“设置 > 下载设置 > 打开方式”，点“安装助手”。Dex 会显示每一步，装好后自动连上。支持助手的 Dex 版本才有这一项；没看到的话，请更新 Dex。

程序没有签名，所以 macOS 和 Windows 可能会提示风险。它只为当前用户安装，不需要管理员权限。

### 手动安装

**Mac**（macOS 12 或更新版本）：把这行命令粘贴到“终端”，按回车。

```sh
(cd "$(mktemp -d)" && curl -fsSLO https://github.com/Zephinel/dex-support/releases/latest/download/dex-helper-mac.zip && unzip -q dex-helper-mac.zip && ./dex-helper/dex-helper install)
```

如果用浏览器下载 [dex-helper-mac.zip](https://github.com/Zephinel/dex-support/releases/latest/download/dex-helper-mac.zip)，macOS 第一次会拦下它。照压缩包里的 README 做；被拦下时，到“系统设置 > 隐私与安全性”点“仍要打开”，再运行一次。

**Windows**（Windows 10 或更新版本）：下载 [Dex-Helper-Setup.exe](https://github.com/Zephinel/dex-support/releases/latest/download/Dex-Helper-Setup.exe)，ARM 处理器的电脑下载 [Dex-Helper-Setup-ARM64.exe](https://github.com/Zephinel/dex-support/releases/latest/download/Dex-Helper-Setup-ARM64.exe)，然后打开它。如果 Windows 提示“已保护你的电脑”，点“更多信息”，再点“仍要运行”。

装好后，在 Dex 的同一处点“安装助手”，它会找到装好的助手并连上。

### 卸载

**Mac：** 把这行命令粘贴到“终端”。

```sh
"$HOME/Library/Application Support/Dex Helper/dex-helper" uninstall
```

**Windows：** 打开“设置 > 应用”，找到 Dex Helper 或“Dex 助手”，卸载它。

### 核对下载的文件

[SHA256SUMS.txt](https://github.com/Zephinel/dex-support/releases/latest/download/SHA256SUMS.txt) 里有校验值。Mac 上用 `shasum -a 256 <文件>`，Windows 的 PowerShell 里用 `Get-FileHash <文件>`，和它对比。

## About This Repository

This repository is dedicated to **Dex support and issue tracking**. Product source code is maintained separately. The downloads of [Dex Helper](#dex-helper) are also kept here.

Thanks for helping make Dex better.
