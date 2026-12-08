# DarkCyan

Ciemny motyw GTK z cyjanowym akcentem: GTK2, GTK3, GTK4, programy libadwaita (Linux Mint),
ramki okien Marco/Metacity, Muffin (Cinnamon) i Xfwm4 oraz powłoka Cinnamon (panel, menu, powiadomienia).
Powstał jako fork motywu **DarkCold**: niebieski akcent zamieniony na cyjan, do tego kilka poprawek błędów.

**Wersja:** zobacz plik `VERSION`, historia zmian w `CHANGELOG.md`.

**Zmiany z porównaniami zrzutów przed/po:** [zupixui.github.io/DarkCyan](https://zupixui.github.io/DarkCyan/)
– każda wersja od 0.1.0, z opisem i suwakiem pokazującym stan przed zmianą i po niej.

*English summary below.*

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
| `xfwm4/` | ramki okien Xfwm4 (Xfce) |
| `cinnamon/` | powłoka Cinnamon: panel, menu, kalendarz, powiadomienia, Alt+Tab |

## Instalacja

Systemowo, dla wszystkich użytkowników:

```bash
sudo cp -r DarkCyan /usr/share/themes/
```

albo tylko dla siebie: `~/.local/share/themes/DarkCyan` (lub starsze `~/.themes/DarkCyan`).

Następnie wybierz **DarkCyan** w ustawieniach wyglądu:

- **MATE:** *Wygląd → Motyw* – kliknięcie miniatury DarkCyan ustawia kontrolki i ramkę okien, ale też
  ikony `mate` i kursor `mate` (tak działają motywy pełne w MATE). Żeby zachować swoje ikony i kursor,
  wybierz zamiast tego *Dostosuj* i ustaw DarkCyan tylko w zakładkach *Kontrolki* i *Krawędź okna*.
- **Xfce:** *Wygląd* (styl) oraz *Menedżer okien* (motyw).
- **Cinnamon** (Linux Mint, LMDE): *Motywy* – DarkCyan w polach *Programy* (kontrolki i ramki okien)
  i *Pulpit*.

> **Uwaga:** kopia motywu w katalogu domowym (`~/.themes` lub `~/.local/share/themes`) ma
> **pierwszeństwo** przed `/usr/share/themes`. Jeśli po aktualizacji nic się nie zmieniło,
> najpierw sprawdź, czy nie została tam stara kopia. GTK4 czyta też zawsze
> `~/.config/gtk-4.0/gtk.css`, jeśli taki plik istnieje.

### GTK4

W środowiskach X11 (MATE, Xfce, Cinnamon) aplikacje GTK4 biorą motyw z ustawień sesji,
tak samo jak GTK3. **Zmienna `GTK_THEME` nie jest potrzebna.**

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
- **ramki okien w Cinnamon** z tymi samymi grafikami co Marco, **przyciski okna** z Marco także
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
  suwaki i paski przewijania oraz poświata paska tytułu aktywnego okna,
- **strzałki GTK2** (od 0.15.1): jednolite jak w GTK3 – cyjanowe na ciemnym tle, ciemne na jasnym cyjanie
  (wcześniej złote, po motywie bazowym),
- porządki: zdublowane definicje kolorów, nieużywane zmienne w GTK4.

---

## English summary

*Version: see `VERSION`; changes are listed (in Polish) in `CHANGELOG.md`.*

*Every change with before/after screenshots (in Polish): [zupixui.github.io/DarkCyan](https://zupixui.github.io/DarkCyan/)*

DarkCyan is a dark GTK theme with a cyan accent (GTK2, GTK3, GTK4, libadwaita apps on Linux Mint/LMDE,
Marco/Metacity, Muffin (Cinnamon) and Xfwm4 window borders, and a Cinnamon shell theme based on Linux
Mint's Mint-Y), forked from [DarkCold](https://github.com/originalseed/darkcold) by originalseed via the
[GTK4 fork](https://github.com/robson-66/DarkCold) by robson-66.

Install it by copying the `DarkCyan` folder to `/usr/share/themes/` (or `~/.local/share/themes/`)
and select it in your desktop's appearance settings. On X11 desktops (MATE, Xfce, Cinnamon),
GTK4 apps follow the session theme, so **`GTK_THEME` is not needed**. A copy in your home folder
takes precedence over `/usr/share/themes`.

Changes from DarkCold: blue accent replaced with cyan (CSS and images), horizontal scrollbar slider
fix (GTK 3.20+ and GTK4), MATE panel separator fix, GTK4 colour-function syntax fix (no more parser
warnings), dark selected text on the cyan selection, styled bottom/left/right notebook tabs, readable
disabled widgets, colour-coded info bars, list-row hover, several GTK4 fixes, ~120 undefined colours
inherited from DarkCold replaced with explicit values, and some clean-up. Since 0.8.0: `libadwaita-1.5`
and `libadwaita-1.7` folders for Linux Mint's patched libadwaita (Mint 22, LMDE 7) – do not set
`GTK_THEME`, Flatpak apps are not affected; Cinnamon (Muffin) window borders and the window buttons in
client-side title bars use the same images as the Marco theme. Since 0.9.0 libadwaita windows are drawn
with the Marco frame too (24 px title bar, 6 px borders, identical window buttons). Since 0.10.0 the same
frame is drawn by GTK3/GTK4 windows with client-side title bars (CSD). Since 0.11.0 the switch has no
ON/OFF labels: a grey glass knob on the left means off, a cyan one on the right means on. Since 0.12.0 libadwaita
dialogs inside a window (About, Preferences, alerts) get the same Marco frame too. Since 0.13.0 also GTK3 apps
built on libhandy (e.g. Disks) use it. Since 0.14.0: a `libadwaita-1.9` folder for Linux Mint 27, a `labwc` window frame (Wayland), and GTK3
message dialogs, which Mint 27 draws client-side, get the Marco frame as well. Since 0.15.0 hovered, pressed
and selected buttons, active tabs, the switch and highlighted menu items use a brighter cyan with dark text;
0.15.1 extends this to GTK2, Cinnamon, sliders, scrollbars and the active title bar glow, and GTK2 arrows now
match GTK3 (flat cyan, dark on a cyan background). On MATE, Caja forces white desktop icon labels; see the Polish section above for a one-line
user CSS rule that makes selected desktop labels follow the theme.
