# DarkCyan

A dark GTK theme with a cyan accent: GTK2, GTK3, GTK4, libadwaita apps (Linux Mint),
Marco/Metacity, Muffin (Cinnamon), Xfwm4 and Openbox window borders, and a Cinnamon shell theme (panel, menus, notifications).
It started as a fork of the **DarkCold** theme: the blue accent replaced with cyan, plus a number of bug fixes.

**Version:** see the `VERSION` file; the change history is in [`CHANGELOG.en.md`](CHANGELOG.en.md)
(the Polish original: [`CHANGELOG.md`](CHANGELOG.md)).

**Every change with before/after screenshots:** [zupixui.github.io/DarkCyan](https://zupixui.github.io/DarkCyan/)
– every version since 0.1.0, with a description and a slider showing the state before and after the change.

![DarkCyan on MATE: gtk3-widget-factory and Pluma with the Marco window frame](https://zupixui.github.io/DarkCyan/screenshots/mate.png)
*MATE (Marco): gtk3-widget-factory and Pluma.*

*Polish version below: [Polski](#polski).*

## Origin

- **DarkCold** by *originalseed*: https://github.com/originalseed/darkcold
- **DarkCold with GTK4**, a fork by *robson-66*: https://github.com/robson-66/DarkCold
- **DarkCyan** by *Zupix*: the cyan accent and the fixes described below
- **Cinnamon theme** (`cinnamon/`) built on **Mint-Y** from the Linux Mint project
  (https://github.com/linuxmint/mint-themes, GPL-3.0), with DarkCyan colours and images
- **libadwaita style sheets** (`libadwaita-1.5/`, `libadwaita-1.7/`, `libadwaita-1.9/`) taken from the **Mint-L** theme
  (https://github.com/linuxmint/mint-l-theme, GPL-3.0; it is the unmodified libadwaita style sheet, LGPL-2.1+),
  with DarkCyan colours and a window that looks like the Marco/Muffin frame

Licence: GPL-3.0 (the `GPL` and `LICENSE` files).

## What it covers

| Folder | For |
|---|---|
| `gtk-2.0/` | GTK2 apps (needs the pixmap engine: the `gtk2-engines-pixbuf` package) |
| `gtk-3.20/` | GTK3 apps from version 3.20, i.e. practically all current ones |
| `gtk-3.0/` | GTK3 apps older than 3.20 (fallback) |
| `gtk-4.0/` | GTK4 apps |
| `libadwaita-1.5/`, `libadwaita-1.7/` | libadwaita apps on Linux Mint 22 (1.5) and LMDE 7 (1.7) |
| `libadwaita-1.9/` | libadwaita apps on Linux Mint 27 (1.9, a single `gtk.css` file) |
| `labwc/` | window frame for the labwc compositor (Wayland, e.g. MATE-Wayland) – `themerc` + PNG buttons |
| `metacity-1/` | Marco (MATE) and Metacity window borders; Cinnamon (Muffin) borders are drawn by `gtk-3.20/` with the same images |
| `xfwm4/` | Xfwm4 (Xfce) window borders – the same images as Marco (since 0.16.0) |
| `openbox-3/` | Openbox title bar, window borders and menu – gradients in the Marco colours (since 0.18.0) |
| `cinnamon/` | Cinnamon shell: panel, menus, calendar, notifications, Alt+Tab |

## Screenshots

### GTK3
![GTK3: gtk3-widget-factory](https://zupixui.github.io/DarkCyan/screenshots/gtk3.png)
*gtk3-widget-factory, page 1 – a window that draws its own title bar (CSD) gets the same frame as Marco.*

### Smooth buttons
![Buttons fading under the pointer](https://zupixui.github.io/DarkCyan/screenshots/buttons.webp)
*Buttons fade under the pointer (200 ms) in GTK3, GTK4 and libadwaita header bars – since 0.17.0.
Slow motion and a comparison with the previous version: [zupixui.github.io/DarkCyan](https://zupixui.github.io/DarkCyan/#v0170).*

### GTK4
![GTK4: gtk4-widget-factory](https://zupixui.github.io/DarkCyan/screenshots/gtk4.png)
*gtk4-widget-factory, page 1.*

### GTK2
![GTK2 test window](https://zupixui.github.io/DarkCyan/screenshots/gtk2.png)
*Old GTK2 apps (and Qt apps using the GTK2 style): the author's test window (Polish labels) under Marco.*

### libadwaita (Linux Mint)
![libadwaita 1.9 test window](https://zupixui.github.io/DarkCyan/screenshots/libadwaita.png)
*libadwaita 1.9 as in Linux Mint 27, under Muffin – the window is drawn with the Marco frame images (test window with Polish labels).*

### Cinnamon
![Cinnamon: main menu, panel and Pluma](https://zupixui.github.io/DarkCyan/screenshots/cinnamon.png)
*Cinnamon shell theme (main menu, panel) and a Muffin window frame identical to Marco.*

### Xfce (Xfwm4)
![Xfwm4 window frames](https://zupixui.github.io/DarkCyan/screenshots/xfce.png)
*Xfwm4 window frames, made from the Marco images: an inactive window and Pluma.*

### Openbox
![Openbox title bar, window borders and menu](https://zupixui.github.io/DarkCyan/screenshots/openbox.png)
*Openbox (e.g. Mabox): the title bar, window borders and the menu, made of gradients only (since 0.18.0).*

### labwc (Wayland)
![labwc window frames](https://zupixui.github.io/DarkCyan/screenshots/labwc.png)
*labwc (e.g. MATE-Wayland): an inactive window and Pluma.*

## Installation

System-wide, for all users:

```bash
sudo cp -r DarkCyan /usr/share/themes/
```

or just for yourself: `~/.local/share/themes/DarkCyan` (or the older `~/.themes/DarkCyan`).
Ready-made packages are available under [Releases](https://github.com/ZupixUI/DarkCyan/releases):
`sudo tar xzf DarkCyan-X.Y.Z.tar.gz -C /usr/share/themes/`.

Then select **DarkCyan** in your appearance settings:

- **MATE:** *Appearance → Theme* – clicking the DarkCyan thumbnail sets the controls and window border, but also
  the `mate` icons and the `mate` cursor (this is how full themes work in MATE). To keep your own icons and cursor,
  choose *Customize* instead and set DarkCyan only on the *Controls* and *Window Border* tabs.
- **Xfce:** *Appearance* (style) and *Window Manager* (theme).
- **Cinnamon** (Linux Mint, LMDE): *Themes* – DarkCyan in the *Applications* (controls and window borders)
  and *Desktop* fields.
- **Openbox** (e.g. Mabox): `obconf` or lxappearance → *Window Border*. The glow of the title bar comes in five strengths: the package
  `DarkCyan-openbox-X.Y.Z.tar.gz` under Releases has `DarkCyan_OB1` (weakest) to `DarkCyan_OB5` (strongest); DarkCyan itself contains number 3.

> **Note:** a copy of the theme in your home folder (`~/.themes` or `~/.local/share/themes`) takes
> **precedence** over `/usr/share/themes`. If nothing changed after an update,
> first check whether an old copy is still there. GTK4 also always reads
> `~/.config/gtk-4.0/gtk.css` if that file exists.

### GTK4

On X11 desktops (MATE, Xfce, Cinnamon), GTK4 apps take the theme from the session settings,
just like GTK3. **The `GTK_THEME` variable is not needed.**

Without a full desktop (Openbox and other window managers) GTK4 reads the theme name from `xsettingsd`, if it is running,
otherwise from `~/.config/gtk-4.0/settings.ini` (`[Settings]`, `gtk-theme-name=DarkCyan`) – not from the GTK3 file.

### libadwaita (Linux Mint, LMDE)

Apps based on **libadwaita** (e.g. Disks, Text Editor, many new GNOME apps) normally
ignore GTK themes. **Linux Mint 22, LMDE 7 and Linux Mint 27** ship a patched libadwaita that reads the
`libadwaita-1.5`, `libadwaita-1.7` or `libadwaita-1.9` folder of the selected theme – DarkCyan has them, so these apps
get DarkCyan colours without any settings, and their windows look like windows framed by Marco/Muffin
(a thin 24 px title bar, frame sides and bottom, the same window buttons).

- Do not set `GTK_THEME` – with this variable Mint's libadwaita ignores the theme.
- **Flatpak** apps have their own, unpatched libadwaita and still look like Adwaita.
- On other distributions (without Mint's patch) the libadwaita folders change nothing.
- Test without switching themes: `ADW_DEBUG_THEMES=1 ADW_DEBUG_THEME_NAME=DarkCyan gnome-text-editor`
  (the terminal shows which folder was loaded).

### labwc (Wayland, e.g. MATE-Wayland)

labwc does not take its frame theme from the Appearance settings – the name goes into its `rc.xml` file, in the `<theme>` section:

```xml
<name>DarkCyan</name>
<cornerRadius>0</cornerRadius>
<titlebar><layout>menu:iconify,max,close</layout></titlebar>
```

`cornerRadius 0` gives square corners, and `layout` puts the menu button on the left, as in Marco (both optional).

- **MATE-Wayland** starts labwc from the `/etc/xdg/mate-wayland-desktop` folder, or – if
  `~/.config/mate-wayland-desktop/rc.xml` exists – from that user copy (it takes precedence, needs no administrator
  rights and is not overwritten by updates). Copy the whole folder, because it also contains `autostart`, `environment`
  and `menu.xml`:

  ```
  cp -r /etc/xdg/mate-wayland-desktop ~/.config/
  sed -i 's|<cornerRadius>[0-9]*</cornerRadius>|<name>DarkCyan</name>\n    <cornerRadius>0</cornerRadius>|; s|<layout>icon:iconify,max,close</layout>|<layout>menu:iconify,max,close</layout>|' ~/.config/mate-wayland-desktop/rc.xml
  ```

  and log out (switching to the user copy takes effect from the next login; later changes to it
  only need `labwc --reconfigure`).
- **Other labwc sessions:** the same snippet in `~/.config/labwc/rc.xml`, then `labwc --reconfigure`.

labwc draws the title bar with a gradient (no images), so its frame is a simplified version of the Marco frame: the same
buttons, a bar with a grey sheen and a cyan glow from below, a 1 px border. The title bar font is set in `rc.xml` (MATE-Wayland: Noto Sans 10).

### MATE: Caja desktop

Caja forces white icon labels on the desktop (its own `caja-desktop.css` style sheet with a priority
higher than the theme), so a **selected** desktop icon has a white label on cyan instead of a dark one.
The theme cannot change that, but you can in your user CSS file:

```bash
mkdir -p ~/.config/gtk-3.0
grep -q 'caja-desktop.caja-canvas-item:selected' ~/.config/gtk-3.0/gtk.css 2>/dev/null || cat >> ~/.config/gtk-3.0/gtk.css <<'EOF'

/* Caja: label of a selected desktop icon in the theme's selection text colour */
.caja-desktop.caja-canvas-item:selected {
    color: @theme_selected_fg_color;
}
EOF
caja -q   # the MATE session restarts Caja
```

The rule takes its colour from the active theme, so it does not break other themes.

### Cinnamon: Nemo desktop

Nemo, like Caja, has its own style sheet with a priority higher than the theme and gives hovered
desktop icons a black background. DarkCyan lays cyan (50%) over it, so a hovered icon has
a light cyan glow and a clicked one the full selection. Nothing needs to be set.

## Palette

| Role | Colour |
|---|---|
| text, accent, links | `#65d0f0` |
| selection background | `#3299bb` |
| selection text | `#060a0f` (dark on cyan, contrast 6.1:1) |
| view background (deep black) | `#060a0f` |
| window background | `#252525` |

The PNG images were recoloured by shifting the hue in HLS space (from blue ~211° to cyan ~195°),
keeping lightness, saturation and transparency, so the original texture is unchanged.

## Changes from DarkCold

- blue accent → cyan: colours in CSS (GTK2/3/4) and PNG/XPM images, including Marco and Xfwm4 window borders,
- **horizontal scrollbar** (GTK 3.20+ and GTK4): the slider was 32 px instead of 16 px, with an empty middle,
- **MATE panel separators**: a thin line instead of a thick bar, correct on vertical panels too
  ([darkcold#19](https://github.com/originalseed/darkcold/issues/19)),
- **colour function syntax**: no space before the parenthesis (`mix(...)`, `shade(...)`), which removes
  the `Theme parser error` warnings in GTK4,
- **selection text**: a dark `#060a0f` on cyan instead of white (contrast 3.3:1 → 6.1:1);
  along the way the colours referenced by the selection rules, which were missing, are now defined,
- **bottom and side notebook tabs** (GTK3 and GTK4): previously without a background or an active tab highlight,
- **insensitive elements**: a dimmed cyan instead of an almost invisible grey (1.8:1 → 2.9:1),
  including the disabled combo box, which was not dimmed at all before,
- **info bars** (GTK3 and GTK4): coloured text readable on a dark background – information, warning,
  question and error have their own colours (in GTK4 they were all white before),
- **list row under the pointer**: a subtle cyan glow (previously no highlight),
- **GTK4**: spin button with a background and border, spacing in the menu bar; the selected folder in the file chooser
  sidebar is readable in GTK3 too,
- **undefined colours inherited from DarkCold** (about 120 places) replaced with explicit values,
- `index.theme` in the full format – DarkCyan shows up in *Appearance → Theme*,
- **window borders in Cinnamon** and (since 0.16.0) **Xfwm4 (Xfce)** with the same images as Marco, **Marco window buttons** also
  in windows with their own title bar (GTK3, GTK4, libadwaita),
- **libadwaita** (Linux Mint, LMDE): the `libadwaita-1.5`, `libadwaita-1.7` and (since 0.14.0) `libadwaita-1.9` folders in DarkCyan colours,
  libadwaita windows with the same frame as Marco and Muffin (since 0.9.0),
  including in-window dialogs (About, Preferences, questions) – since 0.12.0; only the first line of the title
  in the 24 px bar (a title with a subtitle, the “New Event” button in Calendar),
- **GTK3/GTK4 windows with their own title bar (CSD)**: the same Marco frame and thin bar (since 0.10.0), also apps
  built on libhandy, e.g. Disks (since 0.13.0); buttons and text fields in the GTK3 title bar fitted regardless of its layout,
- **GTK3 message dialogs** drawn by the app (CSD, Linux Mint 27): the same Marco frame with an empty 24 px bar (since 0.14.0),
- **switch** (GTK3, GTK4) without ON/OFF labels – the state is shown by the glass knob: grey on the left
  (off), cyan on the right (on), the same size in both states (since 0.11.0),
- **a brighter, more cyan accent** (since 0.15.0): hovered, pressed and checked buttons, active tabs,
  the switch, the highlighted menu item – with dark text on the bright cyan; since 0.15.1 also GTK2, Cinnamon,
  sliders and scrollbars, and the title bar glow of the active window; since 0.15.2 also the path bar in the GTK3
  file chooser and status bar buttons,
- **smooth button transitions** (since 0.17.0): under the pointer the background, border, label and icon fade together over 200 ms
  in GTK3, GTK4 and libadwaita header bars (window buttons change at once, as in Marco),
- **Openbox title bar, window borders and menu** (since 0.18.0) as close to Marco as Openbox allows without images,
- **GTK2 arrows** (since 0.15.1): flat like in GTK3 – cyan on a dark background, dark on bright cyan
  (previously golden, inherited from the base theme),
- clean-up: duplicate colour definitions, unused variables in GTK4.

---

# Polski

**DarkCyan** – ciemny motyw GTK z cyjanowym akcentem: GTK2, GTK3, GTK4, programy libadwaita (Linux Mint),
ramki okien Marco/Metacity, Muffin (Cinnamon), Xfwm4 i Openboxa oraz powłoka Cinnamon (panel, menu, powiadomienia).
Powstał jako fork motywu **DarkCold**: niebieski akcent zamieniony na cyjan, do tego kilka poprawek błędów.

**Wersja:** zobacz plik `VERSION`, historia zmian w `CHANGELOG.md`.

**Zmiany z porównaniami zrzutów przed/po:** [zupixui.github.io/DarkCyan/pl](https://zupixui.github.io/DarkCyan/pl/)
– każda wersja od 0.1.0, z opisem i suwakiem pokazującym stan przed zmianą i po niej.

![DarkCyan w MATE: gtk3-widget-factory i Pluma w ramce Marco](https://zupixui.github.io/DarkCyan/screenshots/mate.png)
*MATE (Marco): gtk3-widget-factory i Pluma.*

*English version above.*

## Pochodzenie

- **DarkCold**, autor *originalseed*: https://github.com/originalseed/darkcold
- **DarkCold z GTK4**, fork *robson-66*: https://github.com/robson-66/DarkCold
- **DarkCyan**, autor *Zupix*: cyjanowy akcent i poprawki opisane niżej
- **Motyw Cinnamon** (`cinnamon/`) zbudowany na bazie **Mint-Y** z projektu Linux Mint
  (https://github.com/linuxmint/mint-themes, GPL-3.0), z kolorami i grafikami DarkCyan
- **Arkusze libadwaita** (`libadwaita-1.5/`, `libadwaita-1.7/`, `libadwaita-1.9/`) wzięte z motywu **Mint-L**
  (https://github.com/linuxmint/mint-l-theme, GPL-3.0; to niezmieniony arkusz libadwaita, LGPL-2.1+),
  z kolorami DarkCyan i oknem jak ramka Marco/Muffina

Licencja: GPL-3.0 (pliki `GPL` i `LICENSE`).

## Co obejmuje

| Katalog | Dla czego |
|---|---|
| `gtk-2.0/` | aplikacje GTK2 (wymaga silnika pixmap: pakiet `gtk2-engines-pixbuf`) |
| `gtk-3.20/` | aplikacje GTK3 od wersji 3.20, czyli praktycznie wszystkie współczesne |
| `gtk-3.0/` | aplikacje GTK3 starsze niż 3.20 (fallback) |
| `gtk-4.0/` | aplikacje GTK4 |
| `libadwaita-1.5/`, `libadwaita-1.7/` | aplikacje libadwaita w Linux Mint 22 (1.5) i LMDE 7 (1.7) |
| `libadwaita-1.9/` | aplikacje libadwaita w Linux Mint 27 (1.9, jeden plik `gtk.css`) |
| `labwc/` | ramka okien kompozytora labwc (Wayland, np. MATE-Wayland) – `themerc` + przyciski PNG |
| `metacity-1/` | ramki okien Marco (MATE) i Metacity; ramki Cinnamon (Muffin) rysuje `gtk-3.20/` tymi samymi grafikami |
| `xfwm4/` | ramki okien Xfwm4 (Xfce) – te same grafiki co Marco (od 0.16.0) |
| `openbox-3/` | pasek tytułu, ramki okien i menu Openboxa – gradienty w kolorach Marco (od 0.18.0) |
| `cinnamon/` | powłoka Cinnamon: panel, menu, kalendarz, powiadomienia, Alt+Tab |

## Zrzuty ekranu

### GTK3
![GTK3: gtk3-widget-factory](https://zupixui.github.io/DarkCyan/screenshots/gtk3.png)
*gtk3-widget-factory, strona 1 – okno rysujące własny pasek (CSD) dostaje tę samą ramkę co Marco.*

### Płynne przyciski
![Przyciski przenikające pod kursorem](https://zupixui.github.io/DarkCyan/screenshots/buttons.webp)
*Przyciski przenikają pod kursorem (200 ms) w GTK3, GTK4 i pasku programów libadwaity – od 0.17.0.
Zwolnione tempo i porównanie z poprzednią wersją: [zupixui.github.io/DarkCyan/pl](https://zupixui.github.io/DarkCyan/pl/#v0170).*

### GTK4
![GTK4: gtk4-widget-factory](https://zupixui.github.io/DarkCyan/screenshots/gtk4.png)
*gtk4-widget-factory, strona 1.*

### GTK2
![Okno testowe GTK2](https://zupixui.github.io/DarkCyan/screenshots/gtk2.png)
*Stare programy GTK2 (i programy Qt ze stylem GTK2): okno testowe pod Marco.*

### libadwaita (Linux Mint)
![Okno testowe libadwaita 1.9](https://zupixui.github.io/DarkCyan/screenshots/libadwaita.png)
*libadwaita 1.9 jak w Linux Mint 27, pod Muffinem – okno rysowane grafikami ramki Marco.*

### Cinnamon
![Cinnamon: menu główne, panel i Pluma](https://zupixui.github.io/DarkCyan/screenshots/cinnamon.png)
*Motyw powłoki Cinnamon (menu główne, panel) i ramka okna Muffina identyczna z Marco.*

### Xfce (Xfwm4)
![Ramki okien Xfwm4](https://zupixui.github.io/DarkCyan/screenshots/xfce.png)
*Ramki okien Xfwm4 z grafik Marco: okno nieaktywne i Pluma.*

### Openbox
![Pasek tytułu, ramki okien i menu Openboxa](https://zupixui.github.io/DarkCyan/screenshots/openbox.png)
*Openbox (np. Mabox): pasek tytułu, ramki okien i menu, zrobione z samych gradientów (od 0.18.0).*

### labwc (Wayland)
![Ramki okien labwc](https://zupixui.github.io/DarkCyan/screenshots/labwc.png)
*labwc (np. MATE-Wayland): okno nieaktywne i Pluma.*

## Instalacja

Systemowo, dla wszystkich użytkowników:

```bash
sudo cp -r DarkCyan /usr/share/themes/
```

albo tylko dla siebie: `~/.local/share/themes/DarkCyan` (lub starsze `~/.themes/DarkCyan`).
Gotowe paczki są w [Releases](https://github.com/ZupixUI/DarkCyan/releases):
`sudo tar xzf DarkCyan-X.Y.Z.tar.gz -C /usr/share/themes/`.

Następnie wybierz **DarkCyan** w ustawieniach wyglądu:

- **MATE:** *Wygląd → Motyw* – kliknięcie miniatury DarkCyan ustawia kontrolki i ramkę okien, ale też
  ikony `mate` i kursor `mate` (tak działają motywy pełne w MATE). Żeby zachować swoje ikony i kursor,
  wybierz zamiast tego *Dostosuj* i ustaw DarkCyan tylko w zakładkach *Kontrolki* i *Krawędź okna*.
- **Xfce:** *Wygląd* (styl) oraz *Menedżer okien* (motyw).
- **Cinnamon** (Linux Mint, LMDE): *Motywy* – DarkCyan w polach *Programy* (kontrolki i ramki okien)
  i *Pulpit*.
- **Openbox** (np. Mabox): `obconf` albo lxappearance → *Obramowanie okien*. Poświata paska ma pięć stopni: paczka
  `DarkCyan-openbox-X.Y.Z.tar.gz` w Releases zawiera `DarkCyan_OB1` (najsłabsza) … `DarkCyan_OB5` (najmocniejsza); w samym DarkCyan jest numer 3.

> **Uwaga:** kopia motywu w katalogu domowym (`~/.themes` lub `~/.local/share/themes`) ma
> **pierwszeństwo** przed `/usr/share/themes`. Jeśli po aktualizacji nic się nie zmieniło,
> najpierw sprawdź, czy nie została tam stara kopia. GTK4 czyta też zawsze
> `~/.config/gtk-4.0/gtk.css`, jeśli taki plik istnieje.

### GTK4

W środowiskach X11 (MATE, Xfce, Cinnamon) aplikacje GTK4 biorą motyw z ustawień sesji,
tak samo jak GTK3. **Zmienna `GTK_THEME` nie jest potrzebna.**

Bez pełnego środowiska (Openbox i inne menedżery okien) GTK4 bierze nazwę motywu z `xsettingsd`, jeśli działa,
a w przeciwnym razie z `~/.config/gtk-4.0/settings.ini` (`[Settings]`, `gtk-theme-name=DarkCyan`) – nie z pliku GTK3.

### libadwaita (Linux Mint, LMDE)

Aplikacje oparte na **libadwaita** (np. Dyski, Edytor tekstu, wiele nowych aplikacji GNOME) normalnie
ignorują motywy GTK. **Linux Mint 22, LMDE 7 i Linux Mint 27** mają poprawioną libadwaitę, która czyta katalog
`libadwaita-1.5`, `libadwaita-1.7` lub `libadwaita-1.9` z wybranego motywu – DarkCyan je ma, więc takie programy
dostają kolory DarkCyan bez żadnych ustawień, a ich okna wyglądają jak okna z ramką Marco/Muffina
(chudy pasek 24 px, boki i dół ramki, te same przyciski okna).

- Nie ustawiaj `GTK_THEME` – przy tej zmiennej libadwaita Minta pomija motyw.
- Programy z **Flatpaka** mają własną, niepoprawioną libadwaitę i nadal wyglądają jak Adwaita.
- W innych dystrybucjach (bez łatki Minta) katalogi libadwaita nic nie zmieniają.
- Test bez przełączania motywu: `ADW_DEBUG_THEMES=1 ADW_DEBUG_THEME_NAME=DarkCyan gnome-text-editor`
  (w terminalu widać, który katalog został wczytany).

### labwc (Wayland, np. MATE-Wayland)

labwc nie wybiera motywu ramki z ustawień Wyglądu – nazwę podaje się w jego pliku `rc.xml`, w sekcji `<theme>`:

```xml
<name>DarkCyan</name>
<cornerRadius>0</cornerRadius>
<titlebar><layout>menu:iconify,max,close</layout></titlebar>
```

`cornerRadius 0` daje kanciaste rogi, a `layout` – przycisk menu z lewej, jak w Marco (oba opcjonalne).

- **MATE-Wayland** uruchamia labwc z katalogu `/etc/xdg/mate-wayland-desktop`, a jeśli istnieje
  `~/.config/mate-wayland-desktop/rc.xml` – z tej kopii użytkownika (ma pierwszeństwo, nie wymaga uprawnień
  administratora i nie nadpisze jej aktualizacja). Kopiuje się cały katalog, bo są w nim też `autostart`, `environment`
  i `menu.xml`:

  ```
  cp -r /etc/xdg/mate-wayland-desktop ~/.config/
  sed -i 's|<cornerRadius>[0-9]*</cornerRadius>|<name>DarkCyan</name>\n    <cornerRadius>0</cornerRadius>|; s|<layout>icon:iconify,max,close</layout>|<layout>menu:iconify,max,close</layout>|' ~/.config/mate-wayland-desktop/rc.xml
  ```

  i wylogowuje się (przełączenie na kopię użytkownika działa od następnego logowania; późniejsze zmiany w niej
  wystarczy przeładować poleceniem `labwc --reconfigure`).
- **Inne sesje labwc:** ten sam fragment w `~/.config/labwc/rc.xml`, potem `labwc --reconfigure`.

labwc rysuje pasek gradientem (bez grafik), więc ramka jest uproszczoną wersją ramki Marco: te same przyciski, pasek
z szarym połyskiem i cyjanową poświatą od dołu, ramka 1 px. Czcionkę paska ustawia `rc.xml` (MATE-Wayland: Noto Sans 10).

### MATE: pulpit Caja

Caja wymusza biały kolor podpisów ikon na pulpicie (własny arkusz `caja-desktop.css` z priorytetem
wyższym niż motyw), więc **zaznaczona** ikona na pulpicie ma biały podpis na cyjanie zamiast ciemnego.
Motyw nie może tego zmienić, ale można to zrobić w swoim pliku CSS użytkownika:

```bash
mkdir -p ~/.config/gtk-3.0
grep -q 'caja-desktop.caja-canvas-item:selected' ~/.config/gtk-3.0/gtk.css 2>/dev/null || cat >> ~/.config/gtk-3.0/gtk.css <<'EOF'

/* Caja: podpis zaznaczonej ikony na pulpicie w kolorze tekstu zaznaczenia z motywu */
.caja-desktop.caja-canvas-item:selected {
    color: @theme_selected_fg_color;
}
EOF
caja -q   # sesja MATE uruchomi Caja ponownie
```

Reguła bierze kolor z aktywnego motywu, więc przy innych motywach nic nie psuje.

### Cinnamon: pulpit Nemo

Nemo, podobnie jak Caja, ma własny arkusz z priorytetem wyższym niż motyw i pod kursorem daje
ikonom na pulpicie czarne tło. DarkCyan kładzie na nie cyjan (50 %), więc najechana ikona ma
lekką cyjanową poświatę, a kliknięta – pełne zaznaczenie. Nic nie trzeba ustawiać.

## Paleta

| Rola | Kolor |
|---|---|
| tekst, akcent, linki | `#65d0f0` |
| tło zaznaczenia | `#3299bb` |
| tekst zaznaczenia | `#060a0f` (ciemny na cyjanie, kontrast 6,1:1) |
| tło widoków (głęboka czerń) | `#060a0f` |
| tło okien | `#252525` |

Grafiki PNG przemalowano przesunięciem odcienia w przestrzeni HLS (z niebieskiego ~211° na cyjan ~195°),
z zachowaniem jasności, nasycenia i przezroczystości, więc faktura oryginału jest bez zmian.

## Zmiany względem DarkCold

- akcent niebieski → cyjan: kolory w CSS (GTK2/3/4) i grafiki PNG/XPM, w tym ramki okien Marco i Xfwm4,
- **poziomy pasek przewijania** (GTK 3.20+ i GTK4): suwak miał 32 px zamiast 16 px i pusty środek,
- **separatory na panelu MATE**: zamiast grubej belki cienka linia, poprawna także przy panelu
  pionowym ([darkcold#19](https://github.com/originalseed/darkcold/issues/19)),
- **składnia funkcji kolorów**: bez spacji przed nawiasem (`mix(...)`, `shade(...)`), co usuwa
  ostrzeżenia `Theme parser error` w GTK4,
- **tekst zaznaczenia**: ciemny `#060a0f` na cyjanie zamiast białego (kontrast 3,3:1 → 6,1:1);
  przy okazji zdefiniowane kolory, do których reguły zaznaczenia się odwoływały, a których brakowało,
- **karty na dole i z boków** (GTK3 i GTK4): wcześniej bez tła i bez podświetlenia aktywnej karty,
- **wyłączone elementy**: przygaszony cyjan zamiast prawie niewidocznego szarego (1,8:1 → 2,9:1),
  także wyłączona lista rozwijana, która wcześniej w ogóle nie była przygaszana,
- **paski informacyjne** (GTK3 i GTK4): kolorowy tekst czytelny na ciemnym tle – informacja, ostrzeżenie,
  pytanie i błąd mają własne kolory (w GTK4 wcześniej wszystkie były białe),
- **wiersz listy pod kursorem**: delikatna cyjanowa poświata (wcześniej brak podświetlenia),
- **GTK4**: pole liczbowe z tłem i ramką, odstępy w pasku menu, zaznaczony folder w pasku bocznym
  okna plików czytelny także w GTK3,
- **niezdefiniowane kolory odziedziczone po DarkCold** (ok. 120 miejsc) zastąpione jawnymi wartościami,
- `index.theme` w pełnym formacie – DarkCyan pojawia się w *Wygląd → Motyw*,
- **ramki okien w Cinnamon** i (od 0.16.0) **Xfwm4 (Xfce)** z tymi samymi grafikami co Marco, **przyciski okna** z Marco także
  w oknach z własnym paskiem (GTK3, GTK4, libadwaita),
- **libadwaita** (Linux Mint, LMDE): katalogi `libadwaita-1.5`, `libadwaita-1.7` i (od 0.14.0) `libadwaita-1.9` w kolorach DarkCyan,
  okna libadwaity z tą samą ramką co Marco i Muffin (od 0.9.0),
  także okna wewnętrzne (dialogi „O programie”, Preferencje, pytania) – od 0.12.0; w pasku 24 px tylko
  pierwszy wiersz tytułu (tytuł z podtytułem, przycisk „Nowe wydarzenie” w Kalendarzu),
- **okna GTK3/GTK4 z własnym paskiem tytułu (CSD)**: ta sama ramka Marco i chudy pasek (od 0.10.0), także programy
  na libhandy, np. Dyski (od 0.13.0); przyciski i pola tekstowe w pasku GTK3 dopasowane niezależnie od układu paska,
- **okna komunikatów GTK3** rysowane przez program (CSD, Linux Mint 27): ta sama ramka Marco z pustym paskiem 24 px (od 0.14.0),
- **przełącznik** (GTK3, GTK4) bez napisów ON/OFF – stan widać po szklanej kostce: szara po lewej
  (wyłączony), cyjanowa po prawej (włączony), w obu stanach tego samego rozmiaru (od 0.11.0),
- **jaśniejszy, bardziej cyjanowy akcent** (od 0.15.0): przycisk pod kursorem, wciśnięty i zaznaczony, aktywne karty,
  przełącznik, podświetlona pozycja menu – z ciemnym tekstem na jasnym cyjanie; od 0.15.1 także GTK2, Cinnamon,
  suwaki i paski przewijania oraz poświata paska tytułu aktywnego okna; od 0.15.2 także pasek ścieżki w oknie
  wyboru plików GTK3 i przyciski paska stanu,
- **płynne przejście przycisków** (od 0.17.0): pod kursorem tło, obwódka, napis i ikona przenikają razem przez 200 ms
  w GTK3, GTK4 i pasku programów libadwaity (przyciski okna zmieniają się od razu, jak w Marco),
- **pasek tytułu, ramki okien i menu Openboxa** (od 0.18.0) tak bliskie Marco, jak Openbox pozwala bez grafik,
- **strzałki GTK2** (od 0.15.1): jednolite jak w GTK3 – cyjanowe na ciemnym tle, ciemne na jasnym cyjanie
  (wcześniej złote, po motywie bazowym),
- porządki: zdublowane definicje kolorów, nieużywane zmienne w GTK4.
