# Changelog

User-facing changes to Clamshell for Mac. This file mirrors the app's own changelog, which is also published at [clamshell.dev/changelog](https://clamshell.dev/changelog). The format follows [Keep a Changelog](https://keepachangelog.com/), and versions follow [Semantic Versioning](https://semver.org/).

Earlier 1.x versions are listed on [clamshell.dev/changelog](https://clamshell.dev/changelog).

## [2.0.6] - 2026-11-23

### Fixed

- If you closed the lid and then connected an external display, part of that display could stay black. It now shows the full picture.
- With Agent Screen on, a screenshot taken while the lid was closed could show Clamshell's closing screen and not your desktop. Scripts and apps that read the screen now see the desktop.

## [2.0.5] - 2026-11-19

### Changed

- When you install Clamshell for the first time, setup no longer shows the "Help improve Clamshell" step. Instead, Clamshell sends a few anonymous counts: that it opened for the first time, that the trial started, the first time you used it, that the trial ended, and the kind of problem when one happens. They carry no ID and no files or work content. To turn them off, go to Settings > About and switch off Send anonymous usage counts under Privacy.
- If you already use Clamshell, your earlier choice stays as it was. Its switch moved from Settings > General to Settings > About, under Privacy.
- Setup is one step shorter. The last screen, "Clamshell lives up here", shows the price after the 7 free days, and its Continue button starts your free trial. If you quit before you press it, setup starts over the next time you open Clamshell.

### Fixed

- The "last day" and "trial ended" reminders could be lost when you allowed notifications during setup. They are now scheduled as soon as you allow them, also when you allow them later in System Settings.

## [2.0.4] - 2026-11-18

### Added

- Agent Screen can keep the display on for the whole time the lid is closed. In its description, click "turns off" to change it to "stays on". Use it when your own scripts or apps need the screen and Clamshell can't see them the way it sees agents. The display stays black, and your Mac locks when you open the lid. It uses more battery, so "turns off" stays the default.

## [2.0.3] - 2026-11-15

### Added

- If your free trial ended before Clamshell 2 came out, you get 3 more days to try Clamshell 2, once. Clamshell offers them the next time it opens; click Start 3 free days.
- After the trial, if you hold Option while you close the lid and your Mac sleeps, Clamshell tells you so when you open the lid again.

### Changed

- The reminders on the last day of the trial and when it ends now arrive on time even while Clamshell is not running. The last-day reminder and the menu say what time the trial ends.
- When the trial ends, the window that opens says "Closing the lid now puts your Mac to sleep". It no longer takes focus from the app you are using, and it opens by itself at most 4 times: when the trial ends, 3 days later, 14 days later, and once when you open Clamshell a month or more later. After that it opens only when you try to arm.
- After the trial, the menu says that closing the lid now sleeps your Mac.
- Clamshell asks to show its notifications when you start the free trial, so the trial reminders reach you. It still asks only once.

### Fixed

- If Clamshell could not confirm a bought license for a while, the menu and the window talked about the trial instead. They now ask you to connect this Mac to the internet, with a Try Again button.

## [2.0.2] - 2026-11-14

### Added

- Settings > General has a new switch, Get beta updates. Turn it on to get new versions before everyone else; they may have rough edges. Turn it off and Clamshell goes back to the regular version. It is off unless you turn it on.
- Agent Status, Agent Notifications and the other Agents modules now follow Kiro sessions too, in the Kiro IDE and the Kiro CLI, next to Claude Code, Codex, Grok and OpenCode. Nothing is set up or changed in Kiro.
- On a MacBook without a lid-angle sensor, Settings > General says that holding Option while you close the lid can't arm Clamshell there, and that pressing both Option keys or the menu bar icon still does. Close the notice and it stays gone.

### Changed

- The buy screen, menu and trial reminders show the price in the currency checkout will charge you.
- Settings always opens on General.

### Fixed

- Cleaning Lock: Option, Command, Control, Shift and Fn do nothing while the cover is up. Before, wiping the keyboard could open another app's shortcut (such as a chat panel on a double Option) over the cover, and pressing both Option keys ended the cover early.

## [2.0.1] - 2026-11-11

### Changed

- Right-clicking the menu bar icon keeps Clamshell armed until you turn it off again, as in Clamshell 1. Opening the lid no longer ends it. Option + Option and Option + close lid still arm for the next close.

### Fixed

- The "Clamshell session interrupted" message could appear even though the Mac never went to sleep, and modules such as Battery Budget stopped early with it. Both now happen only when the Mac really slept.
- The Bluetooth permission prompt now describes what Clamshell uses Bluetooth for.

## [2.0.0] - 2026-11-09

### Added

- A new app icon and menu bar icon, hand-drawn from one shell stroke. Armed and paused sessions change only the menu bar icon's color.
- Press both Option keys together (Option + Option) to arm for the next close. It is on by default and needs no extra permission.
- Modules: optional extras in a new Modules section of Settings, one switch each. Browse them as cards, search them and filter by group. Each has its own icon, its own page and a short walkthrough the first time you turn it on. Clamshell works fully without any of them, and its safety rules always come first.
- Agents: Agent Screen (agents can use the screen with the lid closed), Agent Status (see what your Claude Code and Codex agents are doing from the menu bar), Agent Notifications (know when an agent needs you or is done), Finish Work, Then Sleep (let your agents finish, then let your Mac sleep), Agent Light (your agents' state on a light you can see across the room) and Sleep Until Reset (sleep through a usage limit and wake when it resets).
- Keyboard: Caps Lock (Caps Lock becomes an arm switch, and its light shows when your Mac stays awake) and Cleaning Lock (lock the keyboard and trackpad while you wipe them).
- Sound: Lid-Close Sound (eight new sounds, a preview on every choice and its own volume) and Quiet Close (closing the lid mutes your Mac; opening it brings the sound back).
- Power: Always On While Plugged In, Home Server (always armed, lid closed, for a Mac that serves), Battery Budget (a closed session uses only the battery you allow, then sleeps), Low Power While Closed, Fan Boost (full fan speed while your Mac is closed), Bluetooth Off While Closed, Sleep Means Sleep (no Power Nap or network wakes while asleep on battery) and Stay Off When Opened (a shut-down Mac stays off when you open the lid or plug it in).
- Time: Sleep Timer (your Mac goes to sleep after a set time, fading the music out) and Sleep When Idle (a closed Mac sleeps once nothing is working).
- Awake: Keep Awake (keep your Mac awake with the lid open, indefinitely, for a set time or while your agents work), Awake While Connected (stays awake while you're connected over SSH or Screen Sharing) and Finish Jobs, Then Sleep (let downloads, exports and backups finish, then let your Mac sleep).
- Sessions: Bag Check (warns you if your Mac didn't sleep in your bag), Eject on Sleep (your external drives eject when your closed Mac sleeps) and Lid Shortcuts (run your own shortcuts when you close and open the lid).
- Security: Password After Close (close the lid and the next unlock needs your password).
- Triggers: Arm While an App Runs, Arm on a Wi-Fi Network, Arm on a Schedule and Arm When a Drive Connects. Clamshell arms by itself while an app you choose runs, on the Wi-Fi network you choose, during the hours you choose, or while a drive you choose is connected.
- Make Your Own: describe a module to any AI coding agent (Claude Code, Codex, Cursor) and it builds one, with its own icon, a description you edit in place and rules that keep your Mac awake or end the session. It appears in the new Custom group.
- Permissions a module needs open a small floating guide under System Settings: drag Clamshell into the list and it closes by itself.

### Changed

- A redesigned Settings window that can be resized.
- Right-clicking the menu bar icon now arms for the next close only. Every way to arm is always on: Option + close lid, Option + Option and right-click.
- Option + Option replaces the Control-Option-Command-L shortcut.
- Disarm on low battery lives in General and always triggers at 20% on battery power. It never disarms while plugged in.
- Agent Screen is off by default, so Clamshell turns the display off on close unless you turn it on.
- An external display no longer pauses Clamshell. With a monitor connected, closing the lid keeps your Mac awake, even on battery. With a TV, projector or AirPlay mirroring your screen, closing the lid keeps the picture there, and opening the lid afterwards locks your Mac.
- The closing animation always plays, except when Reduce Motion is on.
- The `configure` automation URL now accepts only `lowBatteryDisarm`. Scripts that set the arming methods or the low-battery threshold get an error naming the setting that no longer exists.
- The first time you open Settings, Clamshell asks once to show its notifications as banners.
- The optional survey after you buy adds "GitHub or a forum" and "A developer tool" as answers, then asks one more optional question: what made you buy. You can close it at any point.

