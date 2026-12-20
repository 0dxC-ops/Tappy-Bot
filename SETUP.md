# Setup

The bot needs Python 3 and a few libraries. It runs on Android (Termux), Debian/Ubuntu/Kali, macOS and Windows (PowerShell). The ML libraries (scikit-learn, scipy, joblib) are
optional: without them the bot runs on its logic rules alone.

## Android (Termux), no root needed

1. Install **F-Droid** from https://f-droid.org/ and use it to install **Termux**. (Use the
   F-Droid build. The Play Store version is outdated.)
2. Optional: install **Aurora Store** from F-Droid if you want Play Store apps without signing
   in with a Google account.
3. In Termux:

```
pkg update && pkg upgrade
pkg install python python-numpy python-scipy make ninja pkg-config openblas clang ca-certificates
pip install --upgrade pip meson meson-python ninja cython requests joblib
MATHLIB="m" MAX_JOBS=2 pip install scikit-learn --no-build-isolation
```

If one of these refuses to install, an AI assistant is good at working out the fix from the
error message. Some of the heavier science packages may need a small Debian install inside
Termux (about 2.8 GB). The ML layer is optional, so you can skip them.

`pkg` is Termux's installer (like `apt` on Debian). `sudo` isn't needed unless the phone is rooted.

4. Get the files onto the phone (copy `bot.py` over, or use `nano bot.py` and paste it in:
   `Ctrl+X`, then `Y`, then `Enter` to save).
5. Run it:

```
python bot.py
```

Useful extras: `pkg install ranger` (a file browser, quit with `q`).
Keep the phone awake while the bot runs: `termux-wake-lock`, and turn off battery
optimization for Termux in Android settings, or Android may stop it in the background.

## Debian / Ubuntu / Kali

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y python3 python3-pip python3-numpy python3-scipy python3-sklearn python3-requests python3-joblib python3-dev build-essential
python3 -c "import numpy, requests, sklearn, scipy, joblib; print('ok')"
python3 bot.py
```

Optional hardening on a laptop: a firewall (`sudo apt install ufw gufw`, then
`sudo ufw default deny incoming`, `sudo ufw default allow outgoing`, `sudo ufw enable`),
`keepassxc` for an encrypted password manager, and a VPN of your choice.

## macOS (Terminal)

1. Open **Terminal** (Spotlight, then type "Terminal").
2. Check for Python 3: `python3 --version`. On a Mac the command is `python3`, not `python`.
   If it isn't installed or is older than 3.7, either install it from
   https://www.python.org/downloads/ or, if you use Homebrew, run `brew install python`.
   (If macOS offers to install the "command line developer tools", say yes.)
3. Go to the project folder (change the path to wherever you unzipped it) and install the libraries
   in a virtual environment. Homebrew's Python requires this, and it keeps things tidy anyway:

```
cd ~/Downloads/tappy-bird-fork
python3 -m venv .venv
source .venv/bin/activate
pip install numpy requests scikit-learn scipy joblib
```

   The ML libraries are optional. If one of them fails to install, run
   `pip install numpy requests` and the bot will run on its logic rules alone.
4. Run it in paper mode (no keys, no real orders):

```
python bot.py
```

   (Inside the virtual environment `python` works. If you open a new Terminal window later, run
   `source .venv/bin/activate` again first, or use `.venv/bin/python bot.py`.)
5. Keep the Mac awake while it runs. Put `caffeinate -i` in front of the command:

```
caffeinate -i python bot.py
```

   Closing the laptop lid still puts a MacBook to sleep unless it's plugged in with an external
   display, so leave it open.

**Live-mode keys on macOS.** Use a `.env` file, the same as on Linux:

```
cp .env.example .env
nano .env
chmod 600 .env
python bot.py --live
```

## Windows (PowerShell)

1. Install Python 3 from https://www.python.org/downloads/ and **tick "Add python.exe to PATH"**
   in the installer. (Or in PowerShell: `winget install Python.Python.3.12`.) Close and reopen
   PowerShell afterwards.
2. Unzip the project, then in PowerShell go to the folder (change the path to wherever you unzipped it):

```powershell
cd $HOME\Downloads\tappy-bird-fork
python --version
```

3. Install the libraries. A virtual environment keeps them tidy but is optional:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install numpy requests scikit-learn scipy joblib
```

   If PowerShell says running scripts is disabled, run this once and try again (or skip the
   virtual environment and just run the `pip install` line):

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

4. Run it in paper mode (no keys, no real orders):

```powershell
python bot.py
```

   `Ctrl+C` pauses it, same as on the phone. Use Windows Terminal or PowerShell 7 if you can: colors
   and symbols look best there. The bot switches colors on for the older console too.
5. Keep the PC awake while it runs: Settings > System > Power > set Sleep to **Never** (at least when
   plugged in). A sleeping PC means a stopped bot.

**Live-mode keys on Windows.** Use a `.env` file, not typed commands, because PowerShell saves
every command you type (including pasted keys) in a history file.

```powershell
Copy-Item .env.example .env
notepad .env
icacls .env /inheritance:r /grant:r "${env:USERNAME}:(R,W)"
```

Fill in the key and secret in Notepad and save. The `icacls` line makes the file readable only by
your Windows account (the Windows version of `chmod 600`). Then:

```powershell
python bot.py --live
```

(Setting `$env:KRAKEN_API_KEY = "..."` also works, but only for that PowerShell window, and it lands in
your command history.)

## Kraken API key (live mode only)

1. Create the key in a **web browser** on Kraken (key creation isn't available in the app).
2. Permissions: **Create & modify orders** only. Leave **withdraw** off.
3. Put the key and secret in `.env` (copy from `.env.example`), then `chmod 600 .env`.
   Don't keep them in a loose text file or in `bot.py`.
4. If you ever think a key was exposed, delete it on Kraken and create a new one.

## Running it

| Command | What it does |
| --- | --- |
| `python bot.py` | Paper mode: watches the market, sends no orders |
| `python bot.py --backtest --candles 10080` | Replays recent candles (about a week) |
| `python bot.py --live` | Real money. Asks you to type `LIVE` |
| `python bot.py --live --yes` | Real money, no question (for restarts) |
| `python bot.py --verbose` | Extra logging (combine with any of the above) |

On Windows, use `python` as shown. On Debian and macOS, use `python3` if `python` isn't found (inside a virtual environment, `python` works).
