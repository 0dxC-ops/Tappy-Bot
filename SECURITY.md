# Security Policy
 
tappy-bird is a trading bot that can connect to a real Kraken account, so security matters. Thank you for helping keep the project and its users safe.
 
## Supported versions
 
Security fixes go into the **latest release** only. If you're on an older version, please update to the newest one first.
 
## Reporting a vulnerability
 
**Please don't open a public Issue for security problems.** Public reports can put other users at risk before a fix is ready.
 
Instead, report it privately in one of these ways:
 
1. **GitHub private reporting:** go to the **Security** tab of this repo and click **Report a vulnerability**.
2. **Email:** TrinityExports@proton.me
 
Please include:
 
- A description of the problem and why it matters
- Steps to reproduce it
- Which version you're using and what system you're running on (Termux, Debian/Kali, Windows, or Mac)
- Any logs or screenshots, **with API keys and account details removed**
 
## What to expect
 
- I'll try to reply within **7 days** to confirm I received your report.
- I'll look into it, keep you updated, and work on a fix.
- Once a fix is released, I'm happy to credit you in the release notes if you'd like.
 
This is a solo hobby project, so response times may vary, but I take reports seriously.
 
## What counts as a security issue
 
Examples:
 
- API keys or secrets being exposed, logged, or saved somewhere unsafe
- The bot placing live trades when it should be in paper mode
- A way for someone to run unwanted code through the bot or its config
- Unsafe handling of dependencies or downloaded data
 
Not security issues (open a normal Issue instead): ordinary bugs, strategy or profit questions, and feature requests.
 
## Keeping yourself safe when using the bot
 
- **Start in paper mode** and test thoroughly before going live.
- **Use a Kraken API key with minimal permissions.** Allow only what the bot needs, and **never enable withdrawal permissions.**
- **Never share or commit your API keys.** Keep them in environment variables or a local file that isn't uploaded to GitHub.
- **Revoke a key immediately** on Kraken if you think it may have leaked.
- **Keep your device secure.** Use a screen lock, keep your phone or computer updated, and only download the bot from this repo.
 
## Disclaimer
 
This software is provided as is, with no warranty. You are responsible for your own funds and for how you use the bot. Nothing here is financial advice.
