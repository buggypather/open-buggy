# Open Buggy

All of buggypather's open-source projects in one place. **Suggestions, issues and pull requests are welcome** on any of them.

## Android and phones

| Project | What it is |
| --- | --- |
| [an-bash-snips](https://github.com/buggypather/an-bash-snips) | Ready-made Termux scripts for automating an Android phone: triggers (a text from someone, a missed call, battery low, home Wi-Fi, a time of day) and actions (open an app, start an email draft, speak, notify) that snap together. Safe to try: a dry-run switch, and nothing sends without asking. |
| [an-automate-snips](https://github.com/buggypather/an-automate-snips) | The same ideas for the Automate app, written block by block: triggers, actions and whole flows to build by tapping. |
| [fzbuild](https://github.com/buggypather/fzbuild) | Builds Android apps from their source code on your phone, in Termux: drop in a GitHub ZIP or link, run `fzbuild`, and install the APK. Builds every app in a folder at once, with the Termux fixes (aapt2, Java version, missing SDK parts) done for you. |

## Typescript Libraries

| Project | What it is |
| --- | --- |
| [rar5-ts-reader](https://github.com/buggypather/rar5-ts-reader) | Lists what's inside a RAR 5 archive by reading only its headers (fast even for huge or remote files), and extracts files stored without compression. TypeScript, no dependencies, browsers and Node, plus a `rar5ls` command. Handles self-extracting and multi-volume archives. |
| [divmod4](https://github.com/buggypather/divmod4) | Division with a remainder, every way: truncated (JavaScript's `%`), away from zero (its opposite), floored (Python), ceiling, Euclidean and nearest. For numbers and BigInts, no dependencies. |

## Windows and Linux

| Project | What it is |
| --- | --- |
| [boot-times](https://github.com/buggypather/boot-times) | Shows how long your Windows PC took to start up over its last boots, and what slowed them down, from the boot record Windows already keeps. A `boot-times` command for npm and PowerShell, plus a desktop shortcut. |
| [open-boot-programs](https://github.com/buggypather/open-boot-programs) | A curated list of programs that deal with booting a PC: how long boots take, what starts at boot or sign-in, what's waiting for the next restart, and boot USB makers and boot managers. Sorted into works on both, Windows and Linux. |
| [shell-aliases](https://github.com/buggypather/shell-aliases) | Short commands for the things you type all day, for Windows cmd, Linux (bash and zsh) and Termux: files and folders, network checks, git, npm, Python, Docker and `adb`, each with a one-step installer. |

## Claude Code and developer tools

Install all three plugins from one place: [claude-plugins](https://github.com/buggypather/claude-plugins)
(`claude plugin marketplace add buggypather/claude-plugins`).

| Project | What it is |
| --- | --- |
| [claude-plugins](https://github.com/buggypather/claude-plugins) | One marketplace for the three Claude Code plugins below: add it once, then install any of them. |
| [save-me-dude](https://github.com/buggypather/save-me-dude) | A Claude Code plugin that saves every conversation, your requests and every command or file change Claude makes, to dated folders on your computer. |
| [notify-me-dude](https://github.com/buggypather/notify-me-dude) | A Claude Code plugin that shows a desktop notification when Claude starts, needs permission, replies or finishes (Windows, Mac, Linux). |
| [crash-me-dude](https://github.com/buggypather/crash-me-dude) | A Claude Code plugin that notes errors as they happen and makes redacted crash reports from Claude Code and its IDE extension, ready to save or send. |
| [nested-code-vsc-acode](https://github.com/buggypather/nested-code-vsc-acode) | Colours deeply nested JSON by depth, with code-inside-code (like HTML in a TypeScript template string) planned next. One shared engine with two editors: a VS Code extension and a plugin for Acode on Android, both keeping the editor's normal syntax mode. |
| [view-me-claude](https://github.com/buggypather/view-me-claude) ([VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=buggypather.view-me-claude)) | A light VS Code panel beside Claude Code: your phones (adb), running agents and builds, plan usage, servers your agents started, and sessions you can bring back. |

## DevDocs: documentation offline

Documentation packs for [DevDocs](https://github.com/buggypather/devdocs/tree/main-custom-docs) (the doc packs version): searchable, readable offline, and updated every week.

| Project | What it is |
| --- | --- |
| [devdocs](https://github.com/buggypather/devdocs/tree/main-custom-docs) | DevDocs with **doc packs**: add any documentation by pasting a repository's address. |
| [devdocs-pack-builder](https://github.com/buggypather/devdocs-pack-builder) | A template that turns Markdown docs from any public GitHub repository into a doc pack. |
| [devdocs-pack-aosp](https://github.com/buggypather/devdocs-pack-aosp) | Android OS (AOSP) documentation: building, porting, testing and securing Android. |
| [devdocs-pack-chromium](https://github.com/buggypather/devdocs-pack-chromium) | Chromium's developer documentation. |
| [devdocs-pack-firebase](https://github.com/buggypather/devdocs-pack-firebase) | The Firebase JavaScript SDK's API reference. |
| [devdocs-pack-firebase-guides](https://github.com/buggypather/devdocs-pack-firebase-guides) | Firebase's guides: Authentication, Firestore, Cloud Functions, Hosting and more. |
| [devdocs-pack-google-cloud](https://github.com/buggypather/devdocs-pack-google-cloud) | Google Cloud's guides for popular products, each as its own doc. |
| [devdocs-pack-example](https://github.com/buggypather/devdocs-pack-example) | A small example pack to copy when making your own. |

## Learning

| Project | What it is |
| --- | --- |
| [lang-flashcards-english](https://github.com/buggypather/lang-flashcards-english) | Printable flashcards for the 1,500 most common English words, in 15 languages. |
| [Tutorials](https://github.com/buggypather/Tuts) | Practical guides on databases, Termux, Android and Shizuku, written while learning and tested on real devices. Each guide is a page on the site. |
---

Know of a project missing here, or a link that's broken? Open an issue or a pull request.
