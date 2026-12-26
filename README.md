# Mobius Client - Issue Tracker

Public issue tracker for the **Mobius Final Fantasy client** - both online / server play and **Local Mode**, the client's fully offline mode.

This repository is for **bug reports and tracking only**. There is no client code here - the client is developed in a private repository, and fixes are shipped in normal client updates. Every client issue, from first report to closed, is tracked here so anyone can see what is open, what is confirmed, and what has been fixed.

## Filing an issue

Use the **Bug report** template and include as much of this as you can:

- **Mode** - Online (and which server: Valhalla, Dystopia, Masamune, or Custom IP) or Local Mode
- **Client version and build** - shown in the header / title screen (for example 1.0.0)
- **Platform** - Android, Windows, macOS, or iOS, plus your device if you know it
- **Where it happened** - chapter, region, node, battle, menu, or feature
- **What you did, what you expected, and what actually happened**
- **Can you make it happen again?** - every time, sometimes, or only once
- Screenshots or a short video if they show the problem

Please search the open and closed issues first - your issue may already be reported or fixed.

**Do not post** passwords, account credentials, private keys, or personal information. If a save file would help reproduce a problem, say so in the issue and wait to be asked before attaching anything.

## How issues are handled

1. A report is filed here, with the client version it was reported in.
2. It is labelled (`local-mode` or `online`) and confirmed (or marked as needing more information).
3. The fix is made in the private client repository.
4. The issue is closed here once the fix is confirmed, with the version it is fixed in noted on the issue.

Labels show where an issue stands: `needs-info`, `confirmed`, `in-progress`, `fixed-in-next-release`, `duplicate`, and `not-a-bug`.

## About Local Mode

Local Mode is an early / beta feature. It is fully offline after the first content download, and most systems work, but edge cases still exist - especially in later chapters and regions that have had less testing. Keep a backup copy of your save.

- Local Mode guide: https://mobiusff.com/local-mode
- Community Discord: https://discord.gg/E68VuAfdes
