# Changelog

User-facing changes to Clamshell for Mac. This file mirrors the app's own changelog, which is also published at [clamshell.dev/changelog](https://clamshell.dev/changelog). The format follows [Keep a Changelog](https://keepachangelog.com/), and versions follow [Semantic Versioning](https://semver.org/).

Earlier 1.x versions are listed on [clamshell.dev/changelog](https://clamshell.dev/changelog).

## [2.1.0] - 2026-11-30

### Added

- New module, Arm While Agents Work: while one of your AI agents is working or waiting on you, Clamshell arms by itself, so you can just close the lid and the work keeps going, plugged in or on battery. When your agents stop, your Mac sleeps normally about 2 minutes later. An agent waiting on you counts for 15 minutes and each agent for 4 hours at most. Turn it on in Settings > Modules > Agents.
- AI agents and scripts can now arm and disarm Clamshell with a command and get the result back. Run `/Applications/Clamshell.app/Contents/Helpers/clamshell arm`, `disarm` or `status` (in the Setapp edition the app is in `/Applications/Setapp`). If Clamshell does not arm, for example because the Mac is too hot, the command says why and exits with an error, so an agent knows before you close the lid. `--help` lists everything, and the same text is in the app as `Contents/Resources/AGENTS.md`.
- Settings > General has a new Copy button under Support. It copies one sentence you can paste into Claude Code, Codex or any other agent, so it remembers how to arm and disarm Clamshell.
- Clamshell now speaks Simplified Chinese. It follows your Mac's language, in both the direct and Setapp editions.
- If your Mac locks with the lid closed while one of your AI agents is working or waiting on you, and Agent Screen is off, Clamshell tells you once, the next time you open the lid, that Agent Screen leaves your Mac unlocked while the lid is closed so agents that use the screen or your apps keep working. The notification has a button that opens Agent Screen in Settings.

### Changed

- Updates now install by themselves. Clamshell already downloaded them in the background, but they only installed when Clamshell quit, which a menu bar app rarely does. With Install updates automatically on in Settings > General, Clamshell now restarts itself to install a downloaded update, but only at a safe moment: it is not armed, no automatic arm is paused or waiting, the lid is open, no Clamshell window or menu is open, no module or AI agent it follows is busy, you have not used your Mac for a few minutes, and no video, presentation or full-screen app is in front. It comes back as it was: not armed, with your settings, and with no window, notification or sound. If an update could not install this way for 7 days, Clamshell shows it to you, and updates marked critical are offered right away.
- When an update is ready, Settings > General says so, with a button that restarts Clamshell to install it now. If Clamshell is armed, turn it off first. If restarting would turn Clamshell on again, for example because you paused an automatic arm, the update installs later. You can close it for that update or choose not to see it again. If Install updates automatically is on, Check for Updates in Settings > About takes you there too.
- Checking for and downloading updates can no longer be turned off. If you had turned automatic updates off, Install updates automatically stays off for you: updates still download, and they install when you quit Clamshell or press Restart to install.
- If you first installed Clamshell from version 2.0.5 on, its anonymous usage counts now also count which modules you turn on, and once a week which ones are still on. A module you made yourself is counted only as "custom", never by its name. These counts carry no ID. To turn them off, go to Settings > About and switch off Send anonymous usage counts under Privacy.
- If you turn on Agent Screen from now on, it keeps the built-in display on, black and unlocked, until you open the lid. This uses more battery for as long as the lid is closed, and your Mac stays unlocked behind the closed lid until you open it, then locks. To have the display turn off when your agents stop, choose "turns off" in Agent Screen's description in Settings > Modules. Restore Defaults also sets it to stay on. Agent Screen itself stays off until you turn it on.
- If you already use Agent Screen, it still turns the display off when your agents stop, and now it follows all of your agents (below). If you had chosen "stays on", it stays on.
- With "turns off", Agent Screen now keeps the display on while any of your AI agents is working or waiting on you, not only while one uses the screen, a browser or a preview, so agents that drive apps through commands keep working too. An agent waiting on you counts for 15 minutes and each agent for 4 hours at most, as in Arm While Agents Work. An agent that has shown no activity for 30 minutes no longer counts.

### Fixed

- With an external display connected in extended mode, closing the lid could briefly show the closing animation on that display. The animation now stays on the built-in display and ends just before the lid shuts.
- With Agent Screen on, connecting a display while the lid was closed could show your desktop unlocked on it until you opened the lid. Your Mac now locks when the display connects.
- Turning Agent Screen off while it kept the screen with the lid closed, for example from a script, left your Mac unlocked until you opened the lid. It now locks and turns the display off right away. Switching to "turns off" at that point starts following your agents from then on.
- With Agent Screen on, if your last external display went away while the lid was closed, for example a monitor unplugged or turned off overnight, your Mac locked and turned its displays off, and agents and scripts using the screen stopped. Now Agent Screen decides, just as when you close the lid with no other display: while it keeps the screen, your Mac stays unlocked for them and locks when the display turns off or when you open the lid.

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

