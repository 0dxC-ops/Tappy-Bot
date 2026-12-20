# Contributing to tappy-bird
 
Thanks for wanting to help out! tappy-bird is a depth-aware crypto trading bot for Kraken, built to run on a cheap Android phone in Termux, and also on Debian/Kali, Windows PowerShell, and Mac. Contributions of all sizes are welcome: bug reports, ideas, docs fixes, and code.
 
## Before you start
 
**This project involves real money.** Please read this first:
 
- The bot defaults to **paper trading**. Keep it that way, and test every change in paper mode before anything else.
- **Never commit API keys, secrets, or `.env` files.** If you accidentally push a key, revoke it on Kraken right away, then tell me.
- Nothing in this repo is financial advice. Use it at your own risk.
 
## Ways to contribute
 
### Report a bug
Open an [Issue](../../issues) and include:
 
- What you expected to happen and what happened instead
- Your setup (Termux on Android, Debian/Kali, Windows, or Mac) and your Python version
- The error message or log output (with any keys or account info removed)
- Whether you were in paper mode or live mode
 
### Suggest a feature
Open an Issue and describe the idea and why it would help. For bigger changes, please open an Issue first so we can talk it over before you spend time building it.
 
### Improve the docs
Typos, unclear steps, and missing setup instructions (especially for Termux, Windows, and Mac) are all great things to fix.
 
### Submit code
1. **Fork** the repo using the Fork button at the top right of the page.
2. **Clone** your fork to your machine:
   ```
   git clone https://github.com/YOUR-USERNAME/tappy-bird.git
   ```
3. **Create a branch** for your change:
   ```
   git checkout -b my-change
   ```
4. **Make your changes** and test them in paper mode.
5. **Commit** with a short, clear message:
   ```
   git add .
   git commit -m "Fix crash when order book is empty"
   ```
6. **Push** your branch:
   ```
   git push origin my-change
   ```
7. Open a **Pull Request** on GitHub and describe what you changed and why.
 
## Guidelines
 
- **Keep changes focused.** One fix or feature per pull request is easier to review.
- **Keep it simple.** The bot should stay easy to run on low-end phones, so avoid heavy dependencies unless they're worth it.
- **Fail safely.** If something goes wrong (for example, the ML part fails or the API is down), the bot should stop or fall back to a safe behavior instead of placing trades.
- **Keep secrets out of the code.** Use environment variables or a local config file that is not committed.
- **Comment anything non-obvious**, especially around trading logic.
- **Check other platforms** if you can. If your change might behave differently on Termux, Windows, or Mac, mention it in your pull request.
- **Check licenses before adding code or packages.** Don't copy code from other projects unless its license is compatible with GPL v3, and tell me about any new dependency so its license can be checked.
 
## Pull request checklist
 
Before you submit, make sure:
 
- [ ] I tested this in paper mode
- [ ] I did not include any API keys or personal info
- [ ] My changes don't break the default safe settings
- [ ] I updated the README or comments if needed
 
## Be kind
 
Everyone starts somewhere, and plenty of contributors here are beginners. Be respectful and patient, and keep feedback constructive.
 
## Questions?
 
Open an Issue with your question and I'll get back to you as soon as I can.
