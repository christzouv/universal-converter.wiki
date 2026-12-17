# Installing

## Windows (10 and 11, 64-bit)
- **Installer:** download `Universal-Converter-Setup-x.y.exe` from the [newest release](https://github.com/christzouv/universal-converter/releases/latest) or the [website](https://getuniversalconverter.com/) and run it. You choose the language in the installer.
- The installer isn't code-signed yet, so Windows may show a SmartScreen warning: click **More info**, then **Run anyway**. The website links the virus scan of the newest installer.
- **Microsoft Store:** [Universal Converter: PDF, Video & Images](https://apps.microsoft.com/detail/9MZPJBDX706J) installs without the warning, and the Store keeps it up to date.
- **Uninstall:** Windows Settings > Apps > Installed apps > Universal Converter > Uninstall, or the "Uninstall Universal Converter" shortcut in its Start menu folder. You are asked whether to keep your settings.

## Mac (Apple silicon, M1 or newer, macOS 12 or later)
1. Download the `.dmg` from the [website](https://getuniversalconverter.com/) or the [Mac releases](https://github.com/christzouv/universal-converter/releases?q=%22for+Mac%22&expanded=true).
2. Open it and drag **Universal Converter** into **Applications**.
3. The app isn't signed by Apple, so the first time macOS blocks it. Try to open it once and click **Done** on the warning. Then open **System Settings > Privacy & Security**, scroll down, click **Open Anyway** next to the message about Universal Converter and confirm with your password. You only do this once.
- **Uninstall:** drag Universal Converter from Applications to the Bin. Settings are kept in `~/Library/Application Support/Universal Converter`.

## Android (10 or newer)
1. On your phone, open [Universal Converter on Google Play](https://play.google.com/store/apps/details?id=com.christostzouvaras.universalconverter) (or search for it in the Google Play app).
2. Tap Install in Google Play. Google Play keeps the app up to date.
- All 50 languages are built in; choose one in the app's Settings.
- **Uninstall:** like any other app, from the home screen or Android Settings > Apps.

## Linux (64-bit x86_64: Ubuntu 22.04, Debian 12, Fedora 36 or later)
1. Download `Universal-Converter-x.y-x86_64.AppImage` from the [website](https://getuniversalconverter.com/) or the [Linux releases](https://github.com/christzouv/universal-converter/releases?q=%22for+Linux%22&expanded=true).
2. Make it executable: right-click it, open **Properties > Permissions** and allow it to run as a program (or in a terminal: `chmod +x Universal-Converter-*.AppImage`).
3. Double-click it. Nothing is installed: the app is this one file.
- **Uninstall:** delete the AppImage. Settings are kept in `~/.config/Universal Converter`.
