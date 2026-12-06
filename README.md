# AdaHome

![AdaHome: four Home setups with stock Sailfish ambiences](screenshots/showcase.png)

A Patchmanager patch for **Sailfish OS** that turns the homescreen into a minimal, text-only home:

| | Stock Sailfish | AdaHome |
|---|---|---|
| Home (after leaving an app, unlocking, the home key) | Covers of running apps | Big clock and date, up to 8 apps as plain text |
| Second page (swipe in from the left or right edge) | Events: notifications, weather, calendar | Weather, active Alarms, Calendar and Running apps (section headers, small covers 3 per row, dimmed background) |
| Notifications | Events page | Top menu (pull down from the top), below the toggles; or on the second page, as in stock (Settings → Layout → Notifications). An icon per app with notifications in the status bar |

Tested on the Jolla Phone (2026), Sailfish OS 5.2.0.22.

The screenshots use stock Sailfish ambiences; notifications, calendar entries, alarm and weather location in them are placeholders.

## Home

<p>
<img src="screenshots/home-origami.png" width="24%" alt="Home, apps left">
<img src="screenshots/home-sailfish5.png" width="24%" alt="Home, apps centered, bigger text">
<img src="screenshots/picker.png" width="24%" alt="Choosing an app for a slot">
<img src="screenshots/loading.png" width="24%" alt="Loading screen while an app starts">
</p>

- **Clock and date:** tap opens the clock or calendar app. Long-press chooses which app that is ("Default" = the stock Clock / Calendar).
- **Apps:** 0–8 slots (default 4) shown as text. An empty slot shows a grey "App". Long-press a slot to choose its app from a searchable list (ignores case, accents and separators; Enter picks the first match). To rename a slot, long-press it, type the new name into the search field and tap **Rename**.
- **Tap on empty space:** the App Grid peeks up, like a tap on Home in stock Sailfish.
- **Long-press on empty space:** Settings. While Settings is open, the clock and date stay visible so changes show right away.
- **Swipe left or right** (not from the screen edge, also when it starts on an app or the clock): opens a configurable app (defaults: right to left = Calculator, left to right = Contacts; "Off" switches to the second page). Swipes from the edge still switch pages as before.
- **Double tap on empty space:** turns the display off and locks, like the stock Top menu lock button (off by default).
- **Loading screen:** while an app starts, its icon, name and a spinner show until the app's window appears (tap to hide; hides by itself after 10 s).
- On Home the status bar uses the Home text colour and hides its clock (Home has its own). Optionally it stays hidden until you touch Home. Elsewhere it stays as it is.
- The status bar shows an icon for each app with notifications, after its left icons (Settings → Appearance → Notification icons). It's the same status bar on Home, the second page and the Top menu; the lock screen keeps its stock one. The optional status bar in the Top menu shows none (the notifications are listed right below it).

## Second page

<img src="screenshots/second-page.png" width="24%" alt="Second page: weather, alarms, calendar, running apps">

Swipe in from the left or right screen edge. Each section has a section header and only shows when it has something to show. While you scroll, the header of the current section sticks to the top of the screen:

- **Weather** (the header is optional: Settings → Layout → Weather header)
- **Alarms:** all alarms that are switched on, with time, name and the days they repeat on ("Every day", "Weekdays", "Weekend" or short day names; nothing for a one-time alarm). Alarms that won't go off within the next 24 hours are dimmed. Tap opens the clock app chosen for the Home clock. This list also shows when the weather widget is off
- **Calendar**
- **Notifications** (only with Settings → Layout → Notifications: Second page): as on the stock Events page, including system updates and the feeds of accounts like Mastodon and Nextcloud. Long-press a notification for remove mode: swipe single ones away, or **Clear all** / **Exit** in the header. Expanding a group scrolls it into view. Shows "No notifications" when empty
- **Running apps:** the covers, small and 3 per row by default (Settings → Layout → Always small covers; off = stock behaviour), the most recently used app first (Settings → Layout → Recent apps first; off = stock order). Long-press a cover for **Close all**, as in stock Sailfish

The background is dimmed on this page, not on Home.

## Links between Android apps

When an Android app opens a link in another Android app that is already running (e.g. a web link in WhatsApp or Signal that opens in an Android browser), Android brings that app to the front only inside AppSupport and doesn't tell the Sailfish homescreen. The first app's window just goes away. In stock Sailfish you then see the running apps (Home is the covers there) and tap the app yourself; with AdaHome you would land on the text-only Home.

AdaHome handles this:

- If AppSupport reports within 1.5 s which app received the link and that app already has a window, AdaHome brings that window to the front, as if you had tapped its cover.
- Otherwise you land on the second page with the running apps, like in stock Sailfish.
- If the receiving app wasn't running yet, it opens normally (that already worked).

To know which app received the link, AdaHome listens to three signals of AppSupport's service `com.jolla.apkd` on your session bus: `appShown`, `appOpened` and `appClosed`. They only carry an app name such as `org.mozilla.fennec_fdroid/org.mozilla.fenix.IntentReceiverActivity`, no link or content. AdaHome only listens (it calls no AppSupport methods), keeps the name for 1.5 s to compare it with the window that just went away, and stores or sends nothing. Stock lipstick listens to other services the same way (e.g. the keyboard).

## Settings

<p>
<img src="screenshots/settings-1.png" width="24%" alt="Settings: Home screen and Layout">
<img src="screenshots/settings-2.png" width="24%" alt="Settings: Appearance and Gestures">
</p>

All values are stored in dconf under `/desktop/lipstick-jolla-home/ada_home/`.

| Section | Setting | Default | Key |
|---|---|---|---|
| Home screen | Apps on home screen | 4 | `slot_count` |
| | Show date time (Off / On / Date only) | On | `date_time` |
| | App alignment (Left / Center / Right) | Left | `alignment` |
| Layout | Apps at the bottom | Off | `bottom` |
| | Side margin, Top margin, Bottom margin (steps of one standard spacing) | 0 | `margin_side`, `margin_top`, `margin_bottom` |
| | Clock to apps distance (Auto = centred) | Auto | `apps_gap` |
| | Always small covers (running apps 3 per row) | On | `small_covers` |
| | Recent apps first (running apps sorted by last use) | On | `recent_first` |
| | Weather header (on the second page) | On | `weather_header` |
| | Notifications (Top menu / Second page) | Top menu | `notifications_place` (0 / 1) |
| Appearance | Text size | 1.0 | `text_scale` |
| | Font weight (Thin / Normal / Bold; replaces the old Bold font switch, which still sets the default) | Normal | `font_weight` (0 / 1 / 2) |
| | Text shadow (Off / Small / Medium / Large) | Small | `shadow_level` |
| | Text color (Ambience / Ambience highlight / White / Black) | Ambience | `text_color` |
| | Hide status bar (on Home; touching Home shows it for a moment) | Off | `hide_status_bar` |
| | Hide status bar clock (on Home only; in apps it stays) | On | `hide_status_clock` |
| | Notification icons (in the status bar: an icon for each app with notifications) | On | `status_notifications` |
| | Status bar in Top menu (with time and date) | Off | `top_menu_status_bar` |
| | Hide alarm bell (in the status bar; alarms stay listed on the second page) | Off | `hide_alarm_bell` |
| | Auto show keyboard (in the app list) | On | `auto_keyboard` |
| Gestures | Swipe left app, Swipe right app | Calculator, Contacts | `swipe_left_app`, `swipe_right_app` |
| | Double tap to lock | Off | `double_tap_lock` |

Chosen apps are stored as `.desktop` file paths: `slot_apps`, `slot_names` (renamed labels, empty = the app's own name), `clock_app`, `date_app`.

"Ambience" colours come from the current ambience, which already picks them to contrast with its background. The shadow adapts too: dark behind light text, a light glow behind dark text.

## The Top menu

<img src="screenshots/topmenu.png" width="24%" alt="Top menu with notifications">

- A **Notifications** section below the toggles, with **Clear all** (unless they're set to the second page). Notifications, including the feeds of accounts like Mastodon and Nextcloud (below the notifications), can be swiped away directly (stock Sailfish needs a long-press first). Removing a Nextcloud item also deletes it on the server, as in stock. Hidden while the device is locked. While you pull the menu down, the section is uncovered from the top (newest first) as the menu's edge moves down.
- The big lock button at the top is gone (the power key locks). Long-pressing the power key still shows power off / reboot there.
- The gear (Organize, Top menu settings) sits at the right end of the Notifications line instead of its own row.
- Optionally a **status bar** in the empty strip at the top (Settings → Appearance → Status bar in Top menu): battery and time left of the camera, the date (`dd.MM.`) right of it, before the network icons. The date hides when more status icons would push it into the camera.

## Install

AdaHome is a Patchmanager patch; Patchmanager 3 must be installed. Install it **either** from the [Patchmanager web catalog](https://coderus.openrepos.net/pm2/project/ada-home-sailfish) **or** as an RPM, not both: both put it into the same folder (`/usr/share/patchmanager/patches/ada-home-sailfish/`). To switch, remove the installed one first (see [Undo](#undo)).

If "Activate enabled patches when booting" is off in Patchmanager (the default), the patch has to be activated again after every reboot.

### From the Patchmanager web catalog

1. Settings → Patchmanager → pull down → **Web Catalog**, open **AdaHome** and tap the newest version under **Files** to install it.
2. Back in Patchmanager: activate **AdaHome**, then pull down → **Restart preloaded services** (this restarts the homescreen and closes open apps).

**Updating:** Patchmanager checks the catalog 15 minutes after boot and then every 2 hours, and shows an "Update available" notification; opening **Web Catalog** checks right away. Install the new version the same way (AdaHome can stay active). The old version keeps running until you deactivate and activate AdaHome again, then pull down → **Restart preloaded services**. Your settings stay.

### As an RPM

1. Download `ada-home-sailfish-<version>-<release>.noarch.rpm` from the [releases](https://github.com/lorenz-graf/ada-home-sailfish/releases) on the phone and tap it in the file manager to install it (with developer mode on), or install it as root:
   ```
   devel-su pkcon install-local ada-home-sailfish-<version>-<release>.noarch.rpm
   ```
2. Settings → Patchmanager: activate **AdaHome**, then pull down → **Restart preloaded services** (this restarts the homescreen and closes open apps).

**Updating:** install the new RPM the same way. It deactivates AdaHome before replacing the files, so activate it again afterwards (step 2). Your settings stay. Patchmanager doesn't show update notifications for patches installed as an RPM; new versions are on the [releases](https://github.com/lorenz-graf/ada-home-sailfish/releases) page.

<details>
<summary>Without the RPM (copy the patch by hand)</summary>

1. Copy `patch/ada-home-sailfish/` to the phone, e.g. to `~/ada-home-sailfish/`.
2. Install it as root:
   ```
   devel-su sh -c 'cp -r ~defaultuser/ada-home-sailfish /usr/share/patchmanager/patches/ && chown -R root:root /usr/share/patchmanager/patches/ada-home-sailfish'
   ```
3. Activate it as in step 2 above.

Remove it with `devel-su rm -rf /usr/share/patchmanager/patches/ada-home-sailfish` after deactivating it. Installing the RPM later replaces a hand-copied patch (it deactivates it first).
</details>

### Other patches

Patchmanager applies the active patches one after another. Two patches can change the same file as long as they change different lines. If they change the same lines, the one applied later fails to activate.

**Active together with AdaHome on my phone:**

| Patch | Version | What it changes |
|---|---|---|
| Launcher Search List (`sfos-patch-launcher-list`) | 0.2.6 | App Grid |
| Compact Battery (`sfos-patch-compact-battery`) | 0.1.2 | Battery icon in the status bar |
| Status Bar in apps + Compact Cellular (`status-bar-compact-cellular`) | 0.2.0-local1 | Status bar; also `compositor.qml` and `HomeLayer.qml`, but other lines than AdaHome. A local merge of the two patches below, not in the catalog |

**Also checked:**

- **Status Bar in apps** (`sfos-patch-status-bar` 0.2.0): used with AdaHome on the phone, works.
- **Compact Cellular Indicator** (`compact-cellular-indicator` 1.0.0) and **Homescreen Running Apps Cover Icons** (`homescreen-cover-icons` 0.2.0): dry run only (both apply cleanly with AdaHome, in both orders), not used on the phone.
- **Status Bar in apps** and **Compact Cellular Indicator** can't be active together, with or without AdaHome: with Status Bar in apps applied, Compact Cellular Indicator fails in `StatusArea.qml`. That's why I use the merged version above.

**What to expect from other patches** (not tested unless listed above):

- **Status bar patches** should work: AdaHome changes no status bar file. On Home it only sets the status bar colour and hides the status bar clock (and optionally the alarm bell) at runtime; the notification icons are added to the status bar's left icons at runtime too. A patch that replaces the clock or the alarm icon with its own item may stay visible on Home. The optional Top menu status bar is a second copy of the stock one, so a patch's changes should show there too; if the patch already puts a clock after the battery, that clock is used instead of AdaHome's.
- **App Grid, Silica and app patches** don't touch the files AdaHome changes.
- **Events view patches:** Home replaces the Events list (it stays only on the lock screen), so anything a patch adds to the Events view won't show on Home.
- **Cover patches:** changes to the cover itself (`SwitcherItem.qml`) should work. Patches that change the covers page layout (`Switcher.qml`) may conflict.
- **Notification and Top menu patches** will likely conflict: AdaHome changes `TopMenu.qml`, `TopMenuNotifications.qml`, `NotificationListView.qml` and `NotificationStandardGroupItem.qml`.
- **Patches that change `compositor.qml` or `HomeLayer.qml`** (page switching, edge swipes) may conflict, depending on the lines.

<details>
<summary>Stock files AdaHome changes, and how to check another patch</summary>

All under `/usr/share/lipstick-jolla-home-qt5/`: `compositor.qml`, `layers/HomeLayer.qml`, `eventsview/EventsWindow.qml`, `switcher/Switcher.qml`, `eventsview/EventFeedList.qml`, `notifications/NotificationListView.qml`, `notifications/NotificationStandardGroupItem.qml`, `topmenu/TopMenu.qml`, `topmenu/TopMenuNotifications.qml`. The other files in the patch are new.

Files another patch changes: `grep '^+++ ' /usr/share/patchmanager/patches/<patch>/unified_diff.patch`. With AdaHome active and the other patch not active, a dry run shows whether the other patch still applies on top (nothing is changed):

```
cd / && patch -p1 --dry-run -N < /usr/share/patchmanager/patches/<patch>/unified_diff.patch
```

`FAILED` means the two patches change the same lines.
</details>

## Undo

- **Deactivate:** Settings → Patchmanager → AdaHome → deactivate, then **Restart preloaded services**. The homescreen is stock again.
- **If the homescreen is broken:** hold the power key to restart. With "Activate enabled patches when booting" off, the phone comes up with the stock homescreen. Patchmanager also turns all patches off by itself when lipstick reports a QML type error or its service fails.
- **Uninstall:** Settings → Patchmanager → long-press **AdaHome** → **Deactivate**, then long-press → **Remove** (works for both install ways; for the RPM, Patchmanager removes the package, no password needed). Or as root: `devel-su pkcon remove ada-home-sailfish` (deactivates the patch first). The homescreen is stock after the next **Restart preloaded services** or reboot.
- **Remove the settings:** `dconf reset -f /desktop/lipstick-jolla-home/ada_home/`

## How it works

Patchmanager serves patched copies of the homescreen's QML (`/usr/share/lipstick-jolla-home-qt5/`) to lipstick; nothing on disk is changed. The patch:

- changes where navigation lands (`compositor.qml`, `layers/HomeLayer.qml`): the Events page becomes Home, the covers become the second page, and the wallpaper dimming follows the covers page
- handles link hand-offs between Android apps (`compositor.qml`): when the app on screen lowers its own window, it shows the covers page, and brings forward the app AppSupport reports in its `appShown`/`appOpened`/`appClosed` D-Bus signals (see [Links between Android apps](#links-between-android-apps))
- adds the Home page (`eventsview/HomeFavourites.qml`, `HomeAppPicker.qml`, `HomeSettings*.qml`, `HomeTextShadow.qml`) to the Events window (`eventsview/EventsWindow.qml`); the stock Events list stays for the lock screen. The loading screen is part of the Home page and follows the covers page's own launch tracking
- adds weather, active alarms and calendar above the covers (`switcher/CoversWidgets.qml`, `switcher/CoversAlarms.qml`, `switcher/Switcher.qml`)
- adds the notifications to the Top menu (`topmenu/TopMenuNotifications.qml`, `topmenu/TopMenu.qml`, `notifications/*`), or to the second page (`switcher/CoversNotifications.qml`), both with the stock notification and account feed lists. Outside the stock Events window the feed list needs a few workarounds: a stand-in for `eventsWindowLoader` (a lipstick object only the Events window has), its own check for removable feed groups (`notifications/AdaFeeds.js`; the Nextcloud plugin's own flag can stay off, so stock Clear all skipped it), and in `eventsview/EventFeedList.qml` a `viewVisible` property plus `showingInActiveView` for the feeds (without it the Nextcloud feed never reloaded new items). In the Top menu, feed items get draggable while the menu is open, so they swipe away directly like notifications
- leaves the status bar files alone: the Home page sets the status bar's colour, hides its clock (and optionally the whole bar) while Home is shown, optionally hides the alarm bell, and adds the notification icons after the status bar's left icons, all at runtime, so status bar patches still apply. If a patch rebuilds the status bar so the clock or the bell can't be found, they just stay visible (and the notification icons don't show). The lock screen has its own status bar and isn't changed. The optional Top menu status bar (`topmenu/TopMenuStatusBar.qml`) is another copy of the stock status bar; the time and date are put into its icon rows at runtime

## Build

The patch is built from the difference between the stock files and the changed files:

- `stock/`: the unmodified `/usr/share/lipstick-jolla-home-qt5/` from the phone, read-only. Not in git (Jolla's code is proprietary; only the diff is published).
- `work/`: the same tree with the changes. Not in git; recreate it from the patch with `cp -a stock work && patch -p1 -d work < patch/ada-home-sailfish/unified_diff.patch`.

```
./build-patch.sh   # -> patch/ada-home-sailfish/{patch.json,unified_diff.patch}
./build-rpm.sh     # -> build/ada-home-sailfish-<version>-<release>.noarch.rpm
```

The version is `VERSION=` in `build-patch.sh` (written to `patch.json`), the RPM release is `Release:` in `rpm/ada-home-sailfish.spec`. `build-rpm.sh` packages the patch as it is in `patch/` and needs `rpmbuild` (Arch: `pacman -S rpm-tools`); it writes an rpm v4 package with a gzip payload, since Sailfish has rpm 4.16. The package's scriptlets deactivate the patch (`patchmanager -u`) before an update replaces its files and before an uninstall removes them, because Patchmanager reverses a patch with its diff.

Before writing the patch it runs three checks, the last two over SSH on the phone. The phone's address comes from `PHONE=user@host` or from a file `phone.conf` (one line, git-ignored):

1. `qmllint-qt5` on every changed QML file (syntax).
2. `check-imports.py`: asks the phone which installed QML module provides each type a file uses, and fails on a missing import. qmllint doesn't catch these; lipstick only reports "X is not a type" when it starts.
3. `check-compile.py`: creates each changed file with `qmlscene` on the phone (lipstick's own module replaced by a stub) to catch compile errors such as overriding a built-in property.

After a Sailfish OS update, fetch `stock/` again from the phone, rebuild and check that the patch still applies.

### Development on the phone

`deploy.sh` builds the patch and puts it live in one step (deactivate, install, activate, restart the homescreen, report crashes and QML warnings) without the `devel-su` password. It needs the development helper in [`dev-helper/`](dev-helper/): copy that folder to the phone as `~/ada-home-dev/` and install it once as root:

```
devel-su sh -c 'sh ~defaultuser/ada-home-dev/ada-home-dev setup && /usr/libexec/ada-home-dev/ada-home-dev enable 4'
```

After that, once per session (the window expires by itself; `deploy.sh` checks it before changing anything and says so when it has run out):

```
devel-su /usr/libexec/ada-home-dev/ada-home-dev enable 4
```

`enable <hours>` (1–24) writes a polkit rule with an expiry time that lets `defaultuser`, also over SSH, start exactly two units: one copies the staged patch from `~/ada-home-sailfish/` into Patchmanager (it refuses any patch that touches files outside `/usr/share/lipstick-jolla-home-qt5/` or uses `..` in a path), the other records the journal to `/run/ada-home-dev/journal.txt` (stops by itself after 3 hours, since `/run` is in RAM). `disable` removes the rule early, `uninstall` removes the helper completely.

## License

BSD-3-Clause, see [LICENSE](LICENSE): use, modify and redistribute freely (also commercially), keep the copyright notice, and don't use the authors' names to promote derived products.

- Everything written for this project (the new QML files, the changes in the patch, scripts, dev helper, docs): © 2026 Lorenz Graf and contributors
- The patch modifies Jolla's homescreen QML (`lipstick-jolla-home-qt5`), which is proprietary and not covered by this license; the diff contains context lines from those files. Not affiliated with or endorsed by Jolla
