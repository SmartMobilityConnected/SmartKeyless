# SmartKeyless

SmartKeyless fills in saved website logins in Chrome on Windows. When you add a login, you pick the fields and sign-in button on the page. SmartKeyless remembers those choices for the next visit.

Your logins stay on your PC, encrypted under your Windows account. You can use Windows Hello or your master password to approve sign-ins. You can also move your logins to another PC with an encrypted backup.

## Install on Windows 11 (64-bit)

1. Download [SmartKeyless-2.1.9.zip](https://github.com/SmartMobilityConnected/SmartKeyless/releases/download/v2.1.9/SmartKeyless-2.1.9.zip) and extract it to a folder you want to keep.
2. Run `SmartKeyless einrichten.cmd` from that folder.
3. In Chrome, open `chrome://extensions/` and turn on **Developer mode**. Click **Load unpacked** and select the extracted `Erweiterung` folder. Keep it in place after installation.
4. Open SmartKeyless from Chrome's Extensions menu and set a master password.

The extension and setup script are in German. To add your first login, open the sign-in page and choose **Neue Anmeldung** in SmartKeyless. Chrome asks for permission to access the site when you save the entry.

If SmartKeyless is already installed, you can select the ZIP under **Einstellungen** → **SmartKeyless aktualisieren**. If that option is missing, see the update instructions in `Lies mich.txt` inside the ZIP.
