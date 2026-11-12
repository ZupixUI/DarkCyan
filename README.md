# DarkCyan

Ciemny motyw GTK z cyjanowym akcentem: GTK2, GTK3, GTK4, ramki okien Marco/Metacity i Xfwm4
oraz powłoka Cinnamon (panel, menu, powiadomienia).
Powstał jako fork motywu **DarkCold**: niebieski akcent zamieniony na cyjan, do tego kilka poprawek błędów.

**Wersja:** zobacz plik `VERSION`, historia zmian w `CHANGELOG.md`.

*English summary below.*

## Pochodzenie

- **DarkCold**, autor *originalseed*: https://github.com/originalseed/darkcold
- **DarkCold z GTK4**, fork *robson-66*: https://github.com/robson-66/DarkCold
- **DarkCyan**, autor *Zupix*: cyjanowy akcent i poprawki opisane niżej
- **Motyw Cinnamon** (`cinnamon/`) zbudowany na bazie **Mint-Y** z projektu Linux Mint
  (https://github.com/linuxmint/mint-themes, GPL-3.0), z kolorami i grafikami DarkCyan

Licencja: GPL-3.0 (pliki `GPL` i `LICENSE`).

## Co obejmuje

| Katalog | Dla czego |
|---|---|
| `gtk-2.0/` | aplikacje GTK2 (wymaga silnika pixmap: pakiet `gtk2-engines-pixbuf`) |
| `gtk-3.20/` | aplikacje GTK3 od wersji 3.20, czyli praktycznie wszystkie współczesne |
| `gtk-3.0/` | aplikacje GTK3 starsze niż 3.20 (fallback) |
| `gtk-4.0/` | aplikacje GTK4 |
| `metacity-1/` | ramki okien Marco (MATE) i Metacity |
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
- **Cinnamon** (Linux Mint, LMDE): *Motywy* – DarkCyan w polach *Kontrolki* i *Pulpit*.

> **Uwaga:** kopia motywu w katalogu domowym (`~/.themes` lub `~/.local/share/themes`) ma
> **pierwszeństwo** przed `/usr/share/themes`. Jeśli po aktualizacji nic się nie zmieniło,
> najpierw sprawdź, czy nie została tam stara kopia. GTK4 czyta też zawsze
> `~/.config/gtk-4.0/gtk.css`, jeśli taki plik istnieje.

### GTK4

W środowiskach X11 (MATE, Xfce, Cinnamon) aplikacje GTK4 biorą motyw z ustawień sesji,
tak samo jak GTK3. **Zmienna `GTK_THEME` nie jest potrzebna.**

Aplikacje oparte na **libadwaita** (np. większość nowych aplikacji GNOME) celowo ignorują motywy
GTK i rysują własny styl Adwaita. Można je zmusić do użycia DarkCyan przez `GTK_THEME=DarkCyan`,
ale to obejście nieobsługiwane przez autorów libadwaita i część elementów może wyglądać źle.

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
- porządki: zdublowane definicje kolorów, nieużywane zmienne w GTK4.

---

## English summary

*Version: see `VERSION`; changes are listed (in Polish) in `CHANGELOG.md`.*

DarkCyan is a dark GTK theme with a cyan accent (GTK2, GTK3, GTK4, Marco/Metacity and Xfwm4 window
borders, and a Cinnamon shell theme based on Linux Mint's Mint-Y), forked from [DarkCold](https://github.com/originalseed/darkcold) by originalseed via the
[GTK4 fork](https://github.com/robson-66/DarkCold) by robson-66.

Install it by copying the `DarkCyan` folder to `/usr/share/themes/` (or `~/.local/share/themes/`)
and select it in your desktop's appearance settings. On X11 desktops (MATE, Xfce, Cinnamon),
GTK4 apps follow the session theme, so **`GTK_THEME` is not needed**. A copy in your home folder
takes precedence over `/usr/share/themes`.

Changes from DarkCold: blue accent replaced with cyan (CSS and images), horizontal scrollbar slider
fix (GTK 3.20+ and GTK4), MATE panel separator fix, GTK4 colour-function syntax fix (no more parser
warnings), dark selected text on the cyan selection, styled bottom/left/right notebook tabs, readable
disabled widgets, colour-coded info bars, list-row hover, several GTK4 fixes, ~120 undefined colours
inherited from DarkCold replaced with explicit values, and some clean-up. On MATE, Caja forces white desktop icon labels; see the Polish section above for a one-line
user CSS rule that makes selected desktop labels follow the theme.
