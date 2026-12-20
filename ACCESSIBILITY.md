# Accessibility
 
tappy-bird is a trading bot that runs in a terminal. Anyone who wants to use it or help improve it should be able to, including people who use screen readers, keyboards only, voice control, magnification, or high-contrast settings, and people who find technical writing hard to follow.
 
This document explains what I'm aiming for, what I ask of contributors, how to report a barrier, and what you can expect when you do. If you hit a barrier while installing, running, or reading about the bot, that's a problem I want to fix, and you don't need to explain or justify it to report it.
 
## Priorities
 
This project is a command-line tool and a set of written guides. There are no visual screens to design, so the main accessibility concerns are the text the bot prints and the documents that explain how to set it up. I focus on these outcomes:
 
- **Output that works with a screen reader.** Messages are plain text, in a sensible order, with clear wording instead of symbols or decorative characters that get read out as noise.
- **Nothing that depends on color alone.** If the bot uses color to show something like a profit, a loss, or an error, the same information is also written in words.
- **Keyboard-only use.** Everything in the bot can be done by typing. Nothing requires a mouse or touch gestures.
- **Plain-language documentation.** Setup steps are written in short, direct sentences, with commands you can copy exactly as shown. Jargon is explained the first time it appears.
- **Clear errors.** When something goes wrong, the message says what happened and what to try next.
- **Safe defaults.** The bot starts in paper-trading mode, so people using assistive tools aren't put at financial risk by a misread or misclicked setting.
 
I'm not claiming the project meets any formal accessibility standard. Meeting a recognized level such as WCAG is a goal for the written documentation, not something that has been checked or certified.
 
## Contributor expectations
 
If you're changing something that users see or read, please check the following before opening a pull request:
 
- **Text output:** Make sure messages make sense when read aloud in order. Avoid using symbols, emoji, or ASCII art as the only way to carry meaning.
- **Color:** Don't use color as the only signal. Add a word like "ERROR", "WARNING", or "PROFIT" as well.
- **Documentation:** Use short sentences and descriptive headings. Give links meaningful text (for example, "Termux setup guide" rather than "click here"). Add alt text to any image.
- **Commands:** Put commands in code blocks so they can be copied exactly, and explain what each one does.
- **Evidence:** In your pull request, briefly describe how you checked your change, for example "ran it in a terminal with a screen reader" or "read the output top to bottom and it still made sense". It's fine to say you weren't able to test with assistive technology. Just be honest about what you did and didn't check.
 
I don't currently run automated accessibility checks. If a project tool is added later, it will be listed here.
 
## Reporting accessibility issues
 
If something in the bot or its documentation is hard or impossible to use, please tell me. You can report it by:
 
1. **Opening an Issue** on this repository and adding the label `accessibility` if you can. If you can't add labels, that's fine, I'll add it.
2. **Emailing** TrinityExports@proton.me if you'd rather not post publicly or can't use GitHub Issues.
 
It helps if you can tell me:
 
- What you were trying to do
- What happened instead
- Where it happened (the file, document, or command)
- Your operating system (Termux on Android, Debian/Kali, Windows, or Mac)
- Any assistive technology you use, if relevant
 
Screenshots, recordings, or copied terminal output are welcome but never required. **You never need to share a disability or personal details.** Please remove any API keys or account information from anything you send.
 
### Severity
 
I sort accessibility reports into three levels when I review them. You don't need to choose one yourself.
 
- **Blocker:** You can't complete a core task at all. For example, the setup steps can't be followed with your tools, or the bot's output is unreadable with a screen reader.
- **Major:** You can complete the task, but only with a lot of extra effort or a workaround. For example, important information is shown only through color, or an error message gives no hint of what to do.
- **Minor:** It's an annoyance or inconvenience that doesn't stop you. For example, a confusing heading, a vague link, or wording that could be simpler.
 
### How we respond
 
- I'll acknowledge your report within **7 days**.
- I'll tell you whether I can reproduce it and what I plan to do.
- If a fix will take a while, I'll share a workaround when I know of one.
- I'll keep the Issue updated as I make progress.
- When a fix is released, I'll ask you to check whether it solves the problem for you, if you're willing.
 
This is a solo hobby project, so I can't promise fixed timelines for every fix, but I'll be upfront about what's realistic.
 
## Ownership and maintenance
 
The project maintainer (@0dxC-ops) is responsible for accessibility. That means reviewing reports, checking contributions against the expectations above, and keeping this document accurate.
 
I'll review this document whenever I publish a new release. If the project changes hands or gets additional maintainers, this section will be updated to name who is responsible.
 
## Supported environments
 
The bot is meant to run on:
 
- Termux on Android (no root needed)
- Debian and Kali Linux
- Windows PowerShell
- Mac
 
These are the systems the bot itself targets. **I have not formally tested the bot or its documentation with specific screen readers or other assistive technologies**, such as TalkBack, NVDA, VoiceOver, or voice control. I can't promise that every combination works, and I'd like to hear from anyone who tries it.
 
## Known limitations
 
No formal accessibility testing has been done, so I can't say there are no barriers. What I can say is what I know and what I haven't checked:
 
- Terminal output has not been checked with screen readers, so some messages may read awkwardly or in a confusing order.
- Some output may use color to help show information, and it may not always be backed up with words everywhere. I'm treating this as something to fix.
- The setup guides assume some comfort with the command line, which can be a barrier for beginners. I'm working to make them clearer.
- Documentation images, if any, may be missing alt text.
 
If you find another barrier, please report it using the process above. Anything I confirm will be added to this list, along with a workaround and a link to the Issue tracking it.
 
## Feedback and improvements
 
If you have ideas for improving this document or how the project handles accessibility, open an Issue or send an email using the contact details above. If you've run into a barrier right now, please use the reporting process above so it can be tracked and fixed.
 
