# Changelog

Android versions are published on the [Releases](https://github.com/sunnyberd/Tasbih/releases) page.
The web app updates by itself; its cache version is noted in brackets.

## 0.34 — 2026-12-13 (web v178)

### Changed
- The window of a single prayer no longer repeats the Off / Notification buttons — the bell in the "Prayer times" list does that. The sound list is always shown, so you can pick a sound in advance even while the notification is off.
- New first sound "Off": the prayer notification still arrives, just silently.
- Under each prayer the list now shows only "Notification" or "No notification" (plus your reminders), without the sound name.
- "For all prayers" copies the sound only; whether each prayer notifies stays its own bell.
- In My reminders the bell looks and responds like the prayer bell, and the switch slides smoothly — the window is no longer redrawn on each tap.

## 0.33 — 2026-12-13 (web v176)

### Added
- My reminders: the bell next to a reminder switches it between with sound and silent (a silent one still arrives, just quietly). The switch turns the reminder on or off by itself, and tapping the rest of the row opens it for editing.
- The window of a single prayer and the reminder window close by pulling them down by the top, like "Prayer times". If the window is scrolled, pulling down first scrolls it back to the top.

### Changed
- These windows open smoother: their content is prepared before they slide in, there is no second blur behind them, and the keyboard no longer pops up by itself when you add a reminder.
- The "Adhan" button is hidden until adhan recordings are added.
- Web (v177): a silent reminder is also silent when it comes as a push notification on the website.

## 0.32 — 2026-12-04 (web v175)

### Fixed
- Your own goal: after subtracting below the start of the current round, the next app start used to reset that start to zero — the ring then looked almost full and the ball sat near the finish (164370 / 166000). Now the app undoes the goal's auto-extension instead, and a round already broken this way is repaired on start (164370 / 165000).

## 0.31 — 2026-12-04 (web v174)

### Fixed
- Your own goal with auto-extend: if you added a number, the goal extended (165000 → 166000), and then you subtracted the same number, the goal stayed at 166000 and the ring was empty. Subtracting now undoes the extension, so the goal and the ring return to where they were.
- Adding a number larger than the auto-extend step (for example +2500 with a step of 1000) now extends the goal by as many steps as needed, so the ring and the next goal stay correct.

## 0.30 — 2026-12-04 (web v173)

### Fixed
- Adding a number by holding the counter ring: if it jumped past the goal (for example 257 + 1306 with a goal of 1000), the ring of the next round stayed empty until the next tap. Now it is filled to the right place at once — for your own goal and for 33 / 66 / 100.

## 0.29 — 2026-11-22 (web v172)

### Added
- **My reminders**: up to 3 reminders of your own for any prayer time (sunrise too) — your text, before or after, 5–60 minutes or any number up to 180. They arrive every day, even if the notification for the prayer itself is off.

### Changed
- Abu Umamah's du'a is no longer a separate switch and is not turned on for new users. If it was on, it became an ordinary reminder with the same time, so nothing is lost.

## 0.28 — 2026-11-21 (web v171)

### Changed
- "Calculation method" is now a bottom sheet like "Prayer times": a handle on top, swipe it down to close. While it is open the prayer times sheet hides behind it; pulling the method sheet down reveals the prayer times sheet behind it.
- After exporting data the message is now simply "Data exported", like after importing.

## 0.27 — 2026-11-21 (web v170)

### Changed
- The app and the website are now built from a minified copy of the code: no comments or extra whitespace, about half the size, faster start on slower phones. Behaviour is unchanged.

## 0.26 — 2026-11-19 (web v168)

### Fixed
- Special dhikr folders are now included in backups and cloud sync; folders edited on two devices are merged instead of overwritten.
- Prayer calculation method is picked by the phone's time zone: Saudi Arabia, Kuwait, Qatar, UAE and Bahrain no longer get the Tehran method, Russia gets its own method.
- Fajr and Isha at high latitudes in summer (Moscow, Kazan, St Petersburg) — previously shown as `--:--`.
- Damaged data in storage or in a backup file no longer prevents the app from starting.
- Drag and drop of special dhikrs moves the right dhikr to the right place.
- Edits of a built‑in special dhikr are visible in all 15 languages.
- Floating counter taps are not lost if counting fails.
- Android: Azkar notifications pass through Do Not Disturb in dark dhikr mode.
- Android: reminders are scheduled 30 days ahead, with a reminder to open the app before they run out.

### Changed
- Repository reorganised: icons and screenshots in `assets/`, hadiths in `data/`, helper scripts in `js/`.
- The Android APK is published on GitHub Releases.

## 0.25 and earlier

- Long‑press the special dhikr ring to add or subtract a number (v166).
- New statistics: periods, cards, line / bar charts, share of each dhikr, custom period (v152–v165).
- Per‑prayer notifications with their own sounds and Abu Umamah's dua (v163).
- Dimming buttons and quick icons around the counter (v142–v147).
- Floating counter over other apps counts every tap (v148–v151).
- Dark dhikr mode: Do Not Disturb, click only in headphones, update check (v138–v139).
- Android app: notifications through Android alarms, Google sign‑in, themed system bars (v116–v125).
- Push notifications even when the app is closed (v115).
- Performance work: local fonts, lazy data, split translations and code (v103–v108).
- The 99 Names of Allah in all 15 languages (v109–v110).
