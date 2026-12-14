# LumaDock

A dock for macOS with folders like on iPhone, widgets, window previews and several docks for home and work. While LumaDock is on, Apple’s Dock steps aside. Press **⌃⌥D** and the original Dock is back.

<p align="center"><img src="docs/icon.png" alt="LumaDock icon: a lighthouse above a glass dock" width="256"></p>

*LumaDock was called Docking up to version 2.0.1.*

## Why LumaDock?

The macOS Dock does one thing well and then stops. LumaDock keeps what you like about it (the magnification, the feel, the shortcuts) and adds what you have always been missing.

- **Folders like on iPhone.** Drag one app onto another and you have a folder. Give it a name, a color, a symbol or your own picture.
- **Widgets right on the dock.** Clock, weather, timer, alarm, stopwatch, calendar, battery, CPU and memory, music, a note, keep awake and desktops, without opening anything.
- **A dock for every situation.** A Home dock and a Work dock, switched by hand, by schedule, by desktop or by display.
- **See your windows before you click.** Rest the pointer on an app to see its windows, then bring one forward, minimize it or close it. **⌥Tab** switches between windows, with search.
- **Your apps, all in one place.** The Launcher shows every app in a window or full screen, with search, categories and folders.
- **Always a way back.** One shortcut switches between LumaDock and the original Dock. When you quit LumaDock, your Dock comes back exactly as it was.
- **Native, small and private.** Written in Swift and SwiftUI for Apple Silicon and Intel, in 16 languages, with light and dark mode. No account, no ads and no tracking.

## Features

- **Magnification like the macOS Dock**: smooth, with neighbours pushed apart.
- **Folders**: 4 or 9 mini icons; open them as a grid, or as stacks in fan, grid or list view. Drop files on a stack to move them.
- **Widgets**: clock, weather for where you are or for a city you pick (Open-Meteo, no account), timer with Pomodoro, alarm, stopwatch, calendar, battery, system (CPU, memory, disk, network), music, note, keep awake and desktops. With Pro also clipboard history, quick toggles (Wi‑Fi, Bluetooth, dark mode, brightness, keyboard light, lock screen), reminders that sync with your iPhone, links, sound (volume and output), file search, web search, recent downloads, a currency and unit converter (daily rates, works offline), wind with a compass, year progress, emoji, voice memos and My Progress (your own named tasks that run work and break rounds, several at once).
- **Three widget sizes**: Small (as wide as an icon), Medium (twice as wide) or Large (four times as wide), in Settings › Widgets or by right-clicking a widget. Wider widgets show more: your next meeting with a Join button, a CPU graph with rings, the song’s cover with controls, round buttons for the timer and stopwatch. Medium and Large are Pro.
- **Bigger widget panels** (Pro): rest the pointer on a widget for half a second. The calendar shows the month with your events, the clock world clocks and a quick timer, the weather 12 hours, 7 days and more cities, and the system widget smooth graphs and the busiest apps.
- **Several docks (profiles)**: each with its own apps, folders and widgets. Switch from the menu bar, with **⌃⌥1** … **⌃⌥9**, by schedule, per desktop or per display. Copy apps, folders and widgets from the main dock to the others: pick them in **Settings › Dock › Profiles › ⋯ › Copy from the Main Dock…**, or right-click an item › **Copy to Dock**. A click on the profile button at the end of the dock goes to the next dock; a right-click lists them all.
- **More docks on screen at once** (Pro): each with its own shortcuts, apart from your profiles (an AI dock, for example): drag apps, folders and widgets onto it from the Finder, the Launcher or the main dock, drop one app on another for a folder, right-click › **Remove from This Dock** (Finder included). Or let it show only the open apps. Each has its own place, size, theme and auto-hide, on any edge of any screen (upright on the left and right) or floating anywhere. Press on an empty spot of a dock and drag: only then do the places it can go light up on every screen. Right-click › **Move To** and **Lock Position**. A dock can also fold into one small button that opens when the pointer comes. With auto-hide, each dock comes out only at its own edge.
- **Windows don't cover the Dock**: a window that is zoomed or let go over the dock stops at its edge (needs Accessibility).
- **Only apps on the current desktop**: the open-apps section can follow the desktop you are on.
- **Other displays**: a display's dock mirrors the main dock or (Pro) shows only the open apps.
- **Full screen like the macOS Dock**: over a full-screen app the dock hides, and comes in when the pointer rests on the screen edge. You choose how long (0.5 to 5 seconds) in **Settings › General › Full-screen apps**.
- **Window previews** with Music and Spotify showing the song and Calendar the next events.
- **⌥Tab window switcher** with search.
- **Badges and progress** on icons, like on the macOS Dock.
- **Launcher** (**⌃⌥Space**): all apps with search, categories and pages, and folders you make by dragging one app onto another or from the right-click menu, each with its own name, color, symbol or picture. Drag an app past a folder's edge to take it out. Sort by your own order, A–Z, recently installed or most used, with folders first, and hide the Recently used row if you like.
- **Themes**: 12 themes plus your own colors, saved as `.lumadocktheme` files to share. Bottom, left, right or top, a floating dock, or taskbar mode.
- **Fit to screen width**, or keep your size and let a long dock scroll.
- **Open apps that don’t fit**: up to 8 open apps sit next to your dock apps; when more are open, a **+N** button shows the rest.
- **Quick actions**: right-click an open app for **New Window** and **Close All Windows**; right-click a folder to quit or hide all of its apps.
- **Trash, Downloads, recent apps and a file shelf**, each of which can be hidden. Drag a file, folder or app onto the Trash to move it to the Trash (Put Back works in Finder); a disk dropped there is ejected.
- **Memory use on hover**: rest the pointer on an open app to see how much memory it uses, for example *Safari · 870 MB* (the same number as Activity Monitor, with the app's helper processes); a folder shows how many of its apps run and their total, and inside an open folder each app shows its own. Turn it off in **Settings › Appearance › Show memory usage on hover**.
- **Import from the macOS Dock** in **Settings › General**, with **Remove duplicate apps** and **Copy diagnostics** if something goes wrong.
- **Backup and restore**, with an optional copy in iCloud Drive.
- **AppleScript, Shortcuts and a `lumadock` command** for Terminal.
- **Languages**: 16 (English, Srpski, Hrvatski, Deutsch, Español, Français, Italiano, Português, Nederlands, Türkçe, Русский, 中文, 日本語, 한국어, العربية, हिन्दी).
- **An illustrated guide** in every language: menu bar icon › **LumaDock Guide**.

## Free and LumaDock Pro

Every feature works free for **15 days** after you install LumaDock, with no key and no account. The trial can be used once per Mac. After that LumaDock keeps working for free, and a **LumaDock Pro** license key unlocks the rest.

| Always free | LumaDock Pro |
| --- | --- |
| Dock with magnification, every position, moving docks by dragging | More docks (profiles), several docks on screen at once, folding a dock into a button, schedules, a dock per desktop or display, open-apps-only displays, copying between docks |
| Windows kept clear of the dock, apps of the current desktop, mirrored displays | |
| Folders made by dropping one app on another | Folder names, colors, symbols and pictures |
| Widgets in their own group at the right end | Widgets anywhere between apps, Desktops widget, bigger widget panels, Medium and Large widget sizes, and the clipboard, quick toggles, reminders, links, sound, file search, web search, downloads, converter, wind, year progress, emoji, voice memo and My Progress widgets |
| 11 themes | Your own theme colors and `.lumadocktheme` files |
| Trash, Downloads, stacks, file shelf, recent apps | Window previews, ⌥Tab window switcher, Now Playing and agenda |
| Badges, gestures, fit to screen width | Launcher, floating dock and taskbar mode, recent files |
| ⌃⌥D and one dock (Home) | Backup and iCloud Drive, AppleScript and the `lumadock` command |

When the trial ends, nothing you made is lost. Your other docks, folder names and looks, widget places and theme stay saved and come back as soon as you activate a key.

**How to buy:** LumaDock Pro costs **14.99 €**, paid once, with no subscription. Click **Buy LumaDock Pro** in **Settings › About** or go straight to the [checkout on Polar](https://buy.polar.sh/polar_cl_xZYfDNinxnIr88n3EPIvIcmgaAfoixkG5P06h1qgoTQ). Your license key (it starts with `LUMA-`) arrives by email right after the payment. Paste it in **Settings › About › LumaDock Pro license** and Pro is unlocked.

One key works on one Mac. To move it to another Mac, click **Deactivate on This Mac** on the old one first.

*One download includes both the free and the Pro features.*

## Follow LumaDock

News and tips on Facebook: [LumaDock on Facebook](https://www.facebook.com/profile.php?id=61596785024731)

## Requirements

- macOS 13 Ventura or later.
- A Mac with Apple Silicon or Intel.

## Install

1. Download `LumaDock.dmg` from [Releases](../../releases/latest).
2. Open it and drag **LumaDock** onto **Applications**.
3. Start LumaDock from Applications. It lives in the menu bar (a small dock icon at the top right) and has no icon in the Dock.

Coming from Docking? Install LumaDock and move the old Docking to the Trash. Your docks, folders, widgets, settings, permissions and license come along.

### Opening an app that is not notarized

LumaDock is not notarized by Apple, so the first time you open it macOS says it can't check it.

- **macOS 13 and 14:** right-click **LumaDock** in Applications › **Open** › **Open**.
- **macOS 15 and later** (right-click › Open no longer works there):
  1. Try to open LumaDock once and close the warning.
  2. Open **System Settings › Privacy & Security**.
  3. Scroll down to the message about "LumaDock" and click **Open Anyway**.
  4. Confirm with your password or Touch ID.

You only have to do this once.

## First launch and permissions

On the first launch LumaDock offers to bring over the apps from your macOS Dock, in the same order. Then its dock appears and Apple’s Dock steps aside.

The dock, folders, widgets and themes need no permission at all. Two permissions are optional and only needed for some features. On the first launch LumaDock explains both, one at a time, with a button to allow each; you can skip and come back via **Settings › About › Permissions**:

| Permission | Why LumaDock needs it |
| --- | --- |
| **Accessibility** | To bring windows forward, minimize and close them, for the ⌥Tab switcher, and to read badges (like unread mail) |
| **Screen & System Audio Recording** | To show pictures of windows in the previews and the switcher. Nothing is recorded or saved. macOS applies it after LumaDock restarts |

Turn them on in **System Settings › Privacy & Security**. Some widgets ask for their own permission the first time you use them: the Calendar widget asks for your calendars, the Music widget for control of the Music app, the Reminders widget for your reminders, recent files and the Recent downloads widget for your Downloads folder, and the Voice memo widget for the microphone (only while you record).

## Getting started

- **Add an app:** drag it from Finder or the Launcher onto the dock, or right-click the dock › **Add App…**. Open apps also appear on the right; right-click › **Keep in Dock** to keep one.
- **Move or remove:** drag an icon to a new place, or drag it up off the dock and let go. Dropping a dock icon on the Trash also removes it from the dock (the app itself stays).
- **Make a folder:** drag one app onto the middle of another and let go. Right-click the folder to name it and change its color or look (Pro).
- **Widgets:** **Settings › Widgets** turns them on and puts them in order. With Pro you can drag them anywhere on the dock.
- **Several docks:** **Settings › Dock › Profiles** adds a dock for work, school or games. Switch from the menu bar, with **⌃⌥1** … **⌃⌥9**, or let a schedule, a desktop or a display choose (Pro).
- **⌃⌥D** switches between LumaDock and the original macOS Dock at any time.
- **⌥Tab** opens the window switcher: hold ⌥, press Tab to go on, type to search (Pro).
- **⌃⌥Space** opens the Launcher (Pro).
- **Look:** **Settings › Appearance** has themes, size, magnification and position. Every shortcut can be changed in **Settings**.

The full illustrated guide opens from the menu bar icon › **LumaDock Guide**.

## Updates

From version 2.1.9 LumaDock updates itself. It checks the [latest release](../../releases/latest) on GitHub as soon as the Mac is online, after you unlock it, after waking from sleep and every few hours (at most every 30 minutes), downloads the new version in the background and checks it (its SHA-256 checksum and that it is signed like your copy). When an update is ready, a notification tells you (Install Now or Later) and a blue arrow appears at the end of the dock. Click it for **Install Now** or **Later**. Later lasts up to 12 hours; then the arrow turns orange and LumaDock installs the update by itself the next time the Mac is idle (nothing playing), or when you quit LumaDock. LumaDock then opens again and shows "LumaDock updated to …" for a few seconds. Your docks and settings stay as they are. If anything goes wrong, the old version is put back.

To stop automatic installs, turn off **Automatic updates** in **Settings › About › Updates**; a ready update then installs only when you click the arrow. **Check for Updates** there installs a new version at once.

If you have version 2.1.8 or older, download and install 2.1.9 by hand once ([LumaDock.dmg](../../releases/latest/download/LumaDock.dmg)); from then on updates come by themselves. All versions are on the [Releases](../../releases) page.

## Uninstall and getting the original Dock back

Quit LumaDock from the menu bar icon › **Quit** (or **Settings › General › Quit LumaDock**). The original Dock comes back exactly as it was. Then move LumaDock to the Trash.

To remove everything LumaDock saved as well, delete `~/Library/Application Support/LumaDock` and run this in Terminal:

```bash
defaults delete com.dejan.docking
```

## Troubleshooting

- **I don't see the original Dock any more.** Press **⌃⌥D**, or choose **Show Original Dock** in the menu bar icon. If LumaDock was force-quit, open it once and quit it normally: it puts the Dock back.
- **Window previews show no pictures.** Turn LumaDock on in **System Settings › Privacy & Security › Screen & System Audio Recording**, then restart LumaDock (**Settings › Dock › Restart LumaDock**).
- **⌥Tab or badges don't work.** Turn LumaDock on in **Privacy & Security › Accessibility**. If it is already on, turn it off and on again after an update.
- **macOS won't open the app.** See [Opening an app that is not notarized](#opening-an-app-that-is-not-notarized).
- **My other docks or folder names are gone.** The trial has ended. They are only hidden and come back with a LumaDock Pro key.
- **Can I try again after the trial?** No, the trial is once per Mac, also after reinstalling.

## Privacy

All your docks, folders and settings stay on your Mac. LumaDock connects only to:

- GitHub (`api.github.com` and `github.com`), once a day, to check for a new version and download it. You can turn this off.
- Open-Meteo, for the weather widget, with the city you choose or, if you allow Location access (**Use my location**), your position rounded to about 1 km. Your location is never saved; Apple's place-name lookup turns it into the city name. No account.
- Polar (`api.polar.sh`), only if you enter a LumaDock Pro key: when you activate it, about once a day, and when you remove it. It sends the key, your Mac's name (so you can recognise it among your activations), an anonymous Mac ID (a one-way hash) and the app version.

There are no analytics and no accounts, and nothing else is ever sent.

## Also by Dejan Njegić

**Also by Dejan: CoreWatt** (formerly My Battery), a menu bar app that shows how your MacBook's battery and power are really doing. [CoreWatt on GitHub](https://github.com/DejanVukovar/MyBattery)

## Contact

Dejan Njegić · dejan.njegic@hotmail.com · [dejanvukovar.github.io](https://dejanvukovar.github.io/)

## License

Copyright (c) 2026 Dejan Njegić. All rights reserved. The app is free to download and use; the source code is not public.

---

## Srpski

**LumaDock** je dock za macOS sa folderima kao na iPhone-u, widgetima, pregledom prozora i više dokova za kuću i posao. Dok je LumaDock uključen, Apple-ov Dock se sklanja, a **⌃⌥D** ga vraća u svakom trenutku. (Do verzije 2.0.1 aplikacija se zvala Docking.)

**Šta dobijaš**

- **Folderi kao na iPhone-u:** prevuci jednu aplikaciju na drugu. Folder može da dobije ime, boju, simbol ili tvoju sliku.
- **Widgeti na dock-u:** sat, vreme, tajmer, alarm, štoperica, kalendar, baterija, procesor i memorija, muzika, beleška, ne-spavaj i radne površine. Sa Pro i pretraga fajlova i interneta, nedavna preuzimanja, konverter valuta i jedinica, vetar sa kompasom, protok godine, emodži, glasovne beleške i Moj napredak (tvoji zadaci sa imenom: rad, pauza, pa opet; više njih odjednom).
- **Tri veličine widgeta:** mala (kao ikonica), srednja (2× šira) i velika (4× šira), u **Podešavanja › Widgeti** ili desnim klikom na widget. Srednja i velika su Pro.
- **Više dokova:** Kuća i Posao, menjaju se ručno, po rasporedu, po radnoj površini ili po ekranu. Aplikacije, foldere i widgete sa glavnog doka kopiraš u druge: **Podešavanja › Dock › Profili › ⋯ › Kopiraj sa glavnog doka…**, ili desni klik na stavku › **Kopiraj u dok**. Klik na dugme profila na kraju doka prelazi na sledeći dok, a desni klik prikazuje sve.
- **Više dokova na ekranu odjednom** (Pro): svaki sa svojim prečicama, odvojeno od profila (npr. dok za AI): prevuci na njega aplikacije, foldere i widgete iz Findera, Launchera ili sa glavnog doka, spusti aplikaciju na aplikaciju za folder, desni klik › **Ukloni sa ovog doka** (i Finder). Ili neka prikazuje samo otvorene aplikacije. Svaki ima svoje mesto, veličinu, temu i automatskim sakrivanjem, na bilo kojoj ivici bilo kog ekrana (uspravno levo i desno) ili da lebdi. Pritisni na prazno mesto doka i vuci: tek tada se na svim ekranima pojave mesta gde može da stane. Desni klik › **Premesti na** i **Zaključaj položaj**. Dock može i da se skupi u jedno malo dugme koje se otvara kad dođe miš. Uz automatsko sakrivanje svaki dock izlazi samo na svojoj ivici.
- **Prozori ne prekrivaju dock:** uvećan prozor ili prozor pušten preko doka staje na njegovoj ivici (treba Accessibility).
- **Samo aplikacije sa trenutnog desktopa** i, na drugim ekranima, isti dock kao glavni ili (Pro) samo otvorene aplikacije.
- **Folderi u Launcheru:** prevlačenjem ili desnim klikom, sa svojim imenom, bojom, simbolom ili slikom. Aplikaciju izvadiš prevlačenjem preko ivice foldera. Sortiranje: tvoj raspored, A–Z, nedavno instalirane ili najčešće korišćene, uz „Prvo folderi“; red „Nedavno korišćene“ može da se sakrije.
- **Ceo ekran kao macOS Dock:** preko aplikacije na celom ekranu dok se sakrije i pojavi se kad mišem staneš na ivicu ekrana; koliko dugo (0,5 do 5 sekundi) biraš u **Podešavanja › Opšte › Aplikacije na celom ekranu**.
- **Pregled prozora** kad zadržiš miša na aplikaciji, **⌥Tab** za prebacivanje između prozora i **Launcher** sa svim aplikacijama.
- **Memorija na prelaz mišem:** zadrži miša na otvorenoj aplikaciji i pored imena piše koliko memorije troši (isto kao Activity Monitor). Isključuje se u **Podešavanja › Izgled**.
- **Smeće:** prevuci fajl, folder ili aplikaciju na kantu i ide u Smeće; disk prevučen na kantu se izbacuje.
- **Teme, položaj, plutajući dock i taskbar,** rezervna kopija u iCloud Drive, AppleScript i naredba `lumadock`.
- **16 jezika** i uputstvo sa slikama: ikonica u meni traci › **LumaDock uputstvo**.

**Besplatno i Pro**

Sve radi besplatno **15 dana** od instalacije, jednom po Macu. Posle toga LumaDock i dalje radi besplatno, a **LumaDock Pro** ključ otključava ostalo (tabela gore). LumaDock Pro košta **14,99 €**, plaća se jednom, bez pretplate: dugme **Buy LumaDock Pro** u **Settings › About** ili direktno [na Polar-u](https://buy.polar.sh/polar_cl_xZYfDNinxnIr88n3EPIvIcmgaAfoixkG5P06h1qgoTQ). Ključ (počinje sa `LUMA-`) stiže mejlom odmah posle plaćanja i unosi se u **Settings › About**. Jedan ključ važi za jedan Mac; za prebacivanje na drugi Mac prvo klikni **Deaktiviraj na ovom Mac-u** na starom. Kad proba istekne, ništa se ne briše: dokovi, imena foldera i teme se vraćaju čim uneseš ključ.

**Instalacija**

1. Preuzmi `.dmg` iz [Releases](../../releases/latest), otvori ga i prevuci **LumaDock** u **Applications**.
2. Aplikacija nije notarizovana. Na macOS 13 i 14: desni klik › **Open** › **Open**. Na macOS 15 i novijem: pokušaj da je otvoriš, pa u **System Settings › Privacy & Security** klikni **Open Anyway** pored poruke o "LumaDock". To se radi samo jednom.
3. Prelaziš sa Docking-a? Instaliraj LumaDock i baci stari Docking u Otpad. Dokovi, podešavanja, dozvole i licenca ostaju.

**Dozvole (nisu obavezne)**

- **Accessibility:** da se prozori dovode napred, smanjuju i zatvaraju, za ⌥Tab i za brojeve na ikonicama.
- **Screen & System Audio Recording:** za slike prozora u pregledu. Ništa se ne snima niti čuva.

**Ažuriranja:** od verzije 2.1.9 LumaDock se sam ažurira. Proverava GitHub čim je Mac na internetu, posle otključavanja, posle buđenja i na svakih nekoliko sati (najčešće na 30 minuta), u pozadini preuzme i proveri novu verziju, javi ti obaveštenjem i na kraju doka se pojavi plava strelica: klikni za „Instaliraj sada“ ili „Kasnije“. Kasnije traje najviše 12 sati; posle toga LumaDock sam instalira novu verziju kad Mac miruje ili kad ga ugasiš, pa se ponovo pokrene. Automatska instalacija se isključuje u Podešavanja › O aplikaciji › Automatska ažuriranja. Ako imaš 2.1.8 ili stariju, 2.1.9 instaliraj jednom ručno.

**Uklanjanje:** izađi iz LumaDock-a (originalni Dock se vraća) i prebaci ga u Otpad.

**Privatnost:** svi podaci ostaju na tvom Macu. Aplikacija se povezuje samo sa GitHub-om (provera nove verzije), Open-Meteo (vremenska prognoza za grad koji izabereš ili, ako dozvoliš lokaciju, za mesto gde si, zaokruženo na oko 1 km i nikad sačuvano) i Polar-om (samo ako uneseš Pro ključ). Nema analitike ni naloga.

**Prati LumaDock na Facebook-u:** [LumaDock na Facebook-u](https://www.facebook.com/profile.php?id=61596785024731) · **Takođe od Dejana:** [CoreWatt (ranije My Battery)](https://github.com/DejanVukovar/MyBattery)

**Kontakt:** Dejan Njegić · dejan.njegic@hotmail.com · [dejanvukovar.github.io](https://dejanvukovar.github.io/)
