# Tease & Keep Sales Tracker

Counts your live Infloww sale pop-ups while you work. Each creator gets a card and a small floating counter with the
total of the current shift.

## Download

**[Download TeaseAndKeep-SalesTracker-Setup.exe](https://github.com/TeaseNKeep/TeaseAndKeep-SalesTracker/releases/latest/download/TeaseAndKeep-SalesTracker-Setup.exe)** (Windows 10 or 11, 64-bit)

It is free. You need no account, no key and no internet connection to use it.

## Install

1. Run **TeaseAndKeep-SalesTracker-Setup.exe**.
2. If Windows shows **"Windows protected your PC"**, that is because the installer has no paid signing certificate.
   Click **More info**, then **Run anyway**. If you want to be sure that you have the original file, compare its
   [checksum](#check-the-file) first.
3. Follow the steps. No administrator rights are needed. A shortcut is put on your desktop.

If an antivirus program blocks the file, do not switch your protection off. Tell the person who sent you the link.

## Start your first shift

1. Open the Infloww desktop app so that the **top right corner** of its screen is visible. That is where the sale pop-ups appear.
2. Open the tracker. If Infloww is not on your main monitor, choose its monitor under **Settings**.
3. Press **Start tracking**. Every new purchase pop-up is added to its creator. New creators appear by themselves.
4. Press **Stop tracking** for a break, **Resume tracking** to go on, and **Finish shift** at the end.

Compare the first sale of each creator with Infloww. The tracker reads the screen, so nobody can promise that it never
misses or misreads one. When it is not sure, it does not guess: it asks you under **pop-ups to check**.

## Good to know

- A pop-up counts only while it is visible. If another window covers it, or the PC is locked, add the sale with **Add sale**.
- Only purchases count. Tips, subscriptions and the notification history do not.
- It was made for the dark design of Infloww in English with "$" amounts. If you use Infloww in a browser, switch off
  **Only count pop-ups shown by the Infloww app** in Settings.
- All times are shown in Belgrade time (Central European Time).
- Closing the window keeps the tracker running next to the Windows clock. Right-click its icon there to exit.
- The small **X** on a card removes a creator from the dashboard. The sales stay in the history, and the next sale brings
  the card back.
- **Previous shifts** can delete a whole shift. Switch on **Deleted shifts** there to restore it.
- If the tracker says that text recognition is missing: open Windows Settings, **Time & language**, **Language & region**,
  add **English** with optical character recognition, and restart the tracker.

## Privacy

The tracker only looks at the corner of the screen that you choose, and only while tracking or its detection test is on.
It never clicks, types or connects to Infloww. Nothing is uploaded, there is no telemetry and no AI service, and screenshots
are not saved. Your sales stay in the `Data` folder of the program on your own computer.

## Update

Download the newest installer and run it. Your history, settings and an unfinished shift are kept.

## Remove

Uninstall it in Windows Settings under **Apps**. You are asked whether to delete your sales history too.

## Check the file

The checksum of the current installer is in [TeaseAndKeep-SalesTracker-Setup.exe.sha256](TeaseAndKeep-SalesTracker-Setup.exe.sha256).
To compare it, open PowerShell in your download folder and run:

```powershell
Get-FileHash .\TeaseAndKeep-SalesTracker-Setup.exe
```

Tease & Keep Sales Tracker is an independent tool and is not made or approved by Infloww.
