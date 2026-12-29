# DarkCyan – changelog

*English translation of [`CHANGELOG.md`](CHANGELOG.md) (the Polish original).*

Version numbers `X.Y.Z`: **Z** – a small fix, **Y** – a change or new feature in the look,
**X** – a major rework. The current number is in the `VERSION` file.

Versions **0.x** are the development phase: the theme is being polished and things may still change.
**1.0.0** will come when the theme is considered finished; after that `1.0.x` – bug fixes.

> On 12 Nov 2026 the numbering was changed: the releases of 8–12 November were previously numbered
> 1.0.0–1.2.2 (1.0.0 → 0.4.0, 1.0.1 → 0.4.1, 1.1.0 → 0.5.0, 1.2.0 → 0.6.0, 1.2.1 → 0.6.1,
> 1.2.2 → 0.6.2). The contents of the releases did not change.

## 0.18.0 – 2026-12-29

Openbox title bar, window borders and menu in the style of Marco.

### New
- **Openbox** (`openbox-3/`, e.g. Mabox, BunsenLabs): a glass title bar with the cyan glow at the bottom edge, cyan buttons and a red “X”,
  highlighting under the pointer, a greyed inactive window, and the menu and the Alt+Tab window in the same colours. Openbox does not load
  PNG images, so everything is made of gradients with colours taken from the Marco images. To select it: `obconf` or lxappearance → “Window Border”.
- **Five strengths of the title bar glow** – the theme contains the middle one (3); all of them, from the weakest `DarkCyan_OB1` to the strongest
  `DarkCyan_OB5`, are in a separate package, `DarkCyan-openbox-0.18.0.tar.gz`, attached to this release.
- Different from Marco (Openbox limitations): square buttons, the application icon instead of the menu button, an even glow along the whole bar.

## 0.17.0 – 2026-12-29

Buttons fade smoothly under the pointer – in GTK3, GTK4 and libadwaita applications.

### New
- **Smooth button transitions:** when the pointer enters or leaves a button, its background, border, label, icon and arrow change
  together over 200 ms (the same duration and curve as in libadwaita) instead of switching at once. This covers normal and toggle
  buttons, toolbars, combo boxes, spin buttons, the path bar and column headers in GTK3 and GTK4.
- **libadwaita:** in header bar buttons only the background was smooth, while the border, icon and label switched at once – now
  everything changes together (1.5, 1.7 and 1.9).
- Window buttons (minimize, maximize, close) still change at once, as in Marco. In column headers only the border changes at once.
  With animations turned off in the system everything works as before.

### Technical
- The border image of a hovered button has the size of the normal border (79×25 instead of 25×25) – when GTK faded between images
  of different sizes, the side edges disappeared. No visible change at rest or under the pointer.

## 0.16.4 – 2026-12-29

Celluloid (and other plain GTK4 windows with a libadwaita header bar) with the Marco frame.

### Fixes
- **Celluloid** has a plain GTK4 window with a libadwaita header bar inside, and the frame rules covered only libadwaita
  windows – it kept a tall 36 px bar (46 px in older versions) without the glow, with a black strip at the bottom and buttons
  without the bevel. Now the bar is 24 px with the glow and the Marco buttons, like other windows. Celluloid 0.29 (Mint 27),
  0.27 (LMDE 7) and 0.26 (Mint 22).
- **libadwaita dialogs opened as separate windows** (About, Preferences and messages in such applications) – a 24 px title
  bar, the “X” with the left bevel, square corners.
- **Celluloid 0.29 – playlist:** the window buttons, the time and the playback icons no longer show through the panel.
- **Celluloid 0.29 – full screen:** only the buttons over the video, without the grey bar behind them.
- **Header bar buttons in libadwaita applications** (all of them, not only Celluloid): hovered, pressed and with an open menu
  they have the bright cyan glass with a dark icon/label, and in the normal state glass with the glow at the bottom – as in
  GTK3/GTK4 applications. libadwaita rules cleared the button image, so since 0.15.0 the dark icon was on a black background.
- **libadwaita header bar buttons inside a box** (Document Scanner: “Scan” and “⋮”, GNOME Calendar: the title, Clocks: “+”):
  rectangular with a border in every state – they were rounded, rectangular when hovered, and in a “circle” when focused.

## 0.16.3 – 2026-12-13

Grey instead of black windows in Qt 6.5+ applications that take their colours from GTK3 (e.g. VirtualBox 7.2).

### Fixes
- **Window background in Qt 6.5+** (the `gtk3` / `xdgdesktopportal` platform theme, e.g. VirtualBox 7.2 with its own
  Qt 6.8): Qt takes the background of windows, lists and buttons from the named GTK3 colour `insensitive_bg_color`, and in
  the theme (inherited from DarkCold) it was fully transparent, because GTK uses it as the background of disabled
  widgets – Qt drew that as black windows. GTK now has a separate colour for this, `insensitive_bg_transparent` (still
  transparent – GTK looks the same), and `insensitive_bg_color` is the solid window background #252525. Qt5 and Qt 6.4
  applications (e.g. with `qt6gtk2`) do not read this colour – unchanged.

## 0.16.2 – 2026-12-08

libadwaita: dialogs in narrow windows (e.g. GNOME Calculator) with the Marco frame and the application icon in the title bar (Xfce).

### Fixes
- **A dialog in a narrow window** (About, Preferences…): when a window is narrower than about 450 px, libadwaita does
  not show the dialog in the middle but slides it up from the bottom as a sheet. Since 0.12.0 only dialogs in the middle
  of the window had the Marco frame – the bottom sheet was rounded, with a black strip under the title bar and an “X”
  without the left bevel, and it stuck out to the right past the window (e.g. only half of the “X” in Preferences was
  visible; libadwaita warned “exceeds AdwBreakpointBin width”). Now the sheet has the full Marco frame (24 px title bar
  with the glow, sides and bottom) lying on the window frame – like a second window docked at the bottom – square
  corners, the bevelled “X” used in other dialogs and the full window width; the dimming under it also covers the window
  frame. libadwaita 1.5, 1.7 and 1.9 (Mint 22, LMDE 7, Mint 27). Dialogs in wide windows are unchanged.
- **A libadwaita title bar with the application icon** (e.g. GNOME Calculator on Xfce): Xfce passes the Xfwm4 button
  layout on to GTK applications, so there is an application icon on the left of the bar. libadwaita gives it a 9 px gap
  on every side (for its 46 px bar) – in our 24 px bar this stretched the bar to 34 px: the buttons and the content moved
  down and the Marco title bar background ended halfway. Now the icon is 16 px with a 4 px gap and the bar is 24 px
  again. libadwaita 1.5, 1.7 and 1.9; windows without the icon (MATE, Cinnamon) are unchanged. GTK3/GTK4 applications
  without libadwaita were already fine.

## 0.16.1 – 2026-12-08

A fix for a bug from 0.15.0: invisible labels under desktop icons in Xfce.

### Fixes
- **Desktop icon labels in Xfce** (xfdesktop) are white with a black shadow – as on the MATE and Cinnamon desktops.
  The theme had no rules for the Xfce desktop, so xfdesktop used its fallback look, which takes the selected text
  colour – dark since 0.15.0 (for the bright cyan). On a dark wallpaper the labels could not be seen (contrast 1.2:1,
  now 17:1 on #1c1c1c). A selected icon is unchanged (dark label on cyan, 6.1:1), only without the blurred black
  shadow under the label. Tested with xfdesktop 4.20.1 (Linux Mint 27).

## 0.16.0 – 2026-12-08

The Xfwm4 (Xfce) window frame like Marco – the last frame that still looked like DarkCold.

### Appearance
- **Xfwm4 frame made from the Marco images** (`xfwm4/`): title bar corners, sides, bottom and window buttons 1:1 as in
  Marco – a pixel-by-pixel comparison shows 0 differences, also in inactive windows and with a hovered button. A 24 px
  title bar instead of 27 px, the title as in Marco (cyan, dimmed in inactive windows, a 1 px black shadow). Previously
  the bar had no cyan glow (DarkCold's grey sheen and black).
- **Title bar glow** (variant C of three): bright across the bar, fading about 60 px before the buttons. Marco stretches
  the glow across the window width, but Xfwm4 cannot scale images (it only tiles them), so the glow cannot grow with
  the window.
- **A Marco menu button instead of the app icon** (`show_app_icon=false`). Previously the left corner of the bar showed
  the app icon – and an empty white square in apps without an icon.

### Known differences from Marco (Xfwm4 limitations)
- A long title is cut about 120 px earlier (the glow fade takes space in the bar), and the title may be 1 px off.
- After maximising, the buttons sit right at the screen edge (Marco: 2 px from the edge).
- A hovered button in an inactive window looks like a hovered button in an active window (Xfwm4 has no separate image).

### Clean-up
- DarkCold's old XPM images of the Xfwm4 frame removed – the frame is now made of PNG images from `metacity-1`.

## 0.15.2 – 2026-12-08

A fix for a 0.15.0 bug: dark text in buttons that do not get the bright cyan on hover.

### Fixes
- **Path bar in the open/save file dialog (GTK3 – e.g. Firefox, Pluma):** the hovered folder button and the current
  folder button had a grey background with black text (contrast 1.7:1 – almost unreadable). A rule from the base theme
  always kept the plain background on these buttons, while since 0.15.0 the text of a hovered button is dark.
  Now the hovered button and the current folder are bright cyan with dark text and icons (5.2:1) – like every other
  button, the GTK4 path bar and Caja's path bar (variant C). Before 0.15.0 the path bar did not react to the pointer
  at all, and the current folder was not highlighted.
- **Status bar buttons on hover (GTK3 – e.g. “Tab Width” and the language selector in Pluma):** the label stayed cyan
  on bright cyan (2.0:1), because a rule from the base theme colours every label in the status bar. Now dark (5.3:1).

## 0.15.1 – 2026-11-20

Finishing the brighter cyan from 0.15.0 – the places where the old, dark shade was still left.

### Appearance
- **Active window title bar:** the cyan glow at the bottom of the bar is brighter and more cyan in the middle, while
  towards the window edges it still fades to black (variant B – the same recipe as the active tabs). Marco, Muffin
  (Cinnamon), GTK3/GTK4 windows with their own title bar and libadwaita (1.5/1.7/1.9); in labwc the bottom colour of
  the bar gradient #005c82 → #0f91bc. The inactive window bar is unchanged.
- **GTK3 and GTK4:** the knob of a switch that is off (cyan glow), the vertical progress bar (like the horizontal one
  since 0.15.0), the hovered slider knob, the pressed slider and hovered scrollbar arrows, the pane separator handle.
  Images that were already bright do not get brighter than the new button (they do not turn white).
- **GTK2 (old apps, the GTK2 style in qt5ct):** the same as in GTK3 – the bright cyan of hovered and pressed buttons
  (also on toolbars and in combo boxes), the highlighted menu item, column header, progress bar, active tab, sliders
  and scrollbars – with dark text on it (#060A0F). On the progress bar the text over the fill is dark, over the empty
  part cyan. Check boxes, radio buttons and menu bar items stay cyan (dark background).
- **GTK2 arrows like in GTK3/GTK4:** a solid triangle (the shape of the GTK3 arrow icons in MATE, 16 px) – cyan #65d0f0
  on a dark background, dark #060A0F on bright cyan (a hovered combo box and column header, pressed, a highlighted
  menu item), dimmed cyan when insensitive. Since the very beginning of the theme GTK2 arrows were golden and shaded
  (a leftover from the base theme), and insensitive ones always pointed down.
- **Cinnamon:** the highlighted menu item with the same sheen as a button (as in GTK3) and dark text, a hovered window
  list button in bright cyan with dark text, the active window list button with a new glow.

### Fixes
- **GTK2: combo box text on hover** was cyan on bright cyan (hard to read) – the label sits next to the button, not
  inside it, so the dark text rule did not catch it.

## 0.15.0 – 2026-11-20

### Appearance
- **A brighter, more cyan hovered, pressed and checked button** (e.g. a combo box in MATE Tweak, toggle buttons,
  toolbar buttons, column headers; also the progress bar fill) – the `button-hover.png` image in GTK3 and GTK4: gradient
  centre #035170 → #0e83ab, sheen and glow kept (variant B of 4). The previous dark, highly saturated cyan looked blue
  next to the flat #3299BB of the sliders. Text, icons and arrows on this background are dark (#060A0F, as in selected
  rows) – contrast 4.8:1 (cyan text would have ~2.5:1).
  The same in libadwaita (1.5/1.7/1.9): hovered and pressed bar buttons and “Save” – bright cyan, dark label
  (the view switcher in the bar is unchanged – libadwaita draws it with the bar background, so its label stays cyan).
- **The other cyan accents in the same shade:** the glow at the bottom of regular buttons and combo boxes, active
  tabs (top, bottom and side – the label stays cyan) and the switch when on. Only cyan pixels of the images are
  recoloured, smoothly – the fading ends of the gradients stay dark, so the transitions are as before.
- **Highlighted menu item** (the Caja desktop menu, context menus, app menu bars, submenus): the same sheen as a button
  instead of a plain gradient in the old shade, and dark text, submenu arrow, accelerator and check mark (variant M3;
  the cyan text used to have 3.8:1). Popover menus in GTK3/GTK4 are unchanged (flat, 0.7.0).

## 0.14.0 – 2026-11-16

### Linux Mint 27 (libadwaita 1.9, Cinnamon 6.8)
- **New `libadwaita-1.9` folder.** Mint's libadwaita 1.9.1 reads a single file `libadwaita-1.9/gtk.css` from the theme
  (dark mode and high contrast are in it as `@media`), not four like 1.5/1.7. Built from the Mint-L 1.9 style sheet
  with the same rules as 1.5/1.7: DarkCyan colours, the Marco frame, in-window dialogs, Marco window buttons.
  Checked on Mint's libadwaita 1.9.1 with GTK 4.22 (Ubuntu 26.04): windows and dialogs as in 1.7, Calendar 50 and
  File Roller 44.6, the system dark mode unchanged, 0 parser warnings.
- **Window buttons in libadwaita 1.9:** GTK 4.22 gives them the `.image-button` class, so they were caught by the flat
  bar button rules of Mint-L (5–7 classes, clearing the background) and the Marco images disappeared – those rules now
  skip the window buttons.
- **GTK3 message dialogs with the Marco frame.** In Mint 27 message dialogs (e.g. “Move to trash?” in Nemo) draw their
  own frame (CSD) and Muffin does not frame them – they had no frame at all (the same with Mint's themes). Now: a frame
  like a regular window – a 24 px bar with a glow (empty: no title or buttons), 6 px sides and bottom, a version for
  inactive windows, also without a compositor. Previously a white 16 px strip could appear where the bar is. Mint 27's
  GTK3 gives message dialogs an empty header bar (18 px) and adds its own CSS with a higher priority than the theme
  (background in the window colour, `min-height: 0`) – the theme makes that bar transparent (`opacity: 0`) and fills
  it with a margin up to 24 px, so the frame image shows through from below.

### labwc (Wayland – e.g. MATE-Wayland on Ubuntu 26.04)
- **New `labwc/` folder: a window frame for the labwc compositor.** labwc does not support images for the bar or the
  frame, so: the buttons are the Marco images (with hover and inactive versions), the bar is a gradient made of the
  Marco image colours (a grey sheen at the top, a cyan glow from below; no glow in inactive windows), the frame is a
  dark 1 px line, the title cyan / dimmed, the window menu and the window switcher in DarkCyan colours. Square corners
  and a Marco-like button order are set in labwc's `rc.xml` (described in the README): `<cornerRadius>0</cornerRadius>`,
  `<titlebar><layout>menu:iconify,max,close</layout></titlebar>`. Checked on labwc 0.9.3 and in MATE-Wayland.
- **labwc in the README:** how to enable the DarkCyan frame in MATE-Wayland (a copy of `/etc/xdg/mate-wayland-desktop`
  in `~/.config/mate-wayland-desktop`) and in other labwc sessions.

### Fixes
- **A GTK4 window in the background (e.g. File Roller under “About”):** the title bar overlapped the right frame and
  the window buttons sat right at the edge – the bar rule for inactive windows was stronger than the rule moving the bar
  away from the frame. Also affects libadwaita 1.5/1.7.

## 0.13.0 – 2026-11-14

### Appearance (GTK3)
- **libhandy apps with the Marco frame** (e.g. Disks / gnome-disks): a libhandy window is drawn differently from a
  regular GTK3 window – background and frame in the window itself, title bars deep inside the content, sometimes two
  side by side. Now: a 24 px bar with a glow, 6 px sides and bottom, Marco window buttons, 18 px app buttons; the two
  bars form one continuous bar (the separator between them does not cut the bar). Also in inactive windows, maximised
  and without a compositor (no double frame).
- **General GTK3 title bar rules:** app buttons at any depth of the bar (groups, boxes, the title area), excluding
  menus and popovers; **text fields** in the bar (e.g. the Software Manager search) 20 px, a button attached to a field
  of the same height; image buttons from Glade (`set_image`) 18 px like the others – previously the bar grew to 27 px
  and the buttons slid down.

## 0.12.0 – 2026-11-14

### Appearance (libadwaita, Linux Mint 22 and LMDE 7)
- **In-window dialogs with the Marco frame.** Dialogs opened inside a window (e.g. “About”, Preferences, “Save
  changes?” questions, the event editor in Calendar) have a frame like a regular window instead of a rounded sheet:
  a 24 px title bar with a glow, 6 px sides and bottom, square corners, a shadow; an inactive version in an inactive
  window. Questions without a bar get an empty 24 px bar (like a message window in Marco).
- **The “close” button in a dialog** with a left bevel – in Marco the left edge comes from the neighbouring button,
  but in a dialog the “X” stands alone; a separate 37 × 24 px image (`dc-mf-close-solo-*.png`).
- **Only the first line of the title in the 24 px bar:** a title with a subtitle (Adw.WindowTitle, e.g. Text Editor:
  file + folder) and the “New Event” button in Calendar (title + calendar name) stuck out of the bar – now only the
  title stays, and the “Cancel”/“Save” buttons are 18 px like the other buttons in the bar.

### Fixes
- **The window frame is dimmed together with the content** under an open dialog (the frame sides and bottom lie
  outside the area that libadwaita dims, and stayed bright).

## 0.11.1 – 2026-11-14

### Fixes
- **Black background of GTK3 windows with GTK-NoCSD** (a 0.10.0 bug): windows with their own title bar (e.g.
  gtk3-widget-factory) had a black background instead of grey with GTK-NoCSD active. The 0.10.0 frame gave the window
  a transparent background (background and frame were drawn by the `decoration` layer); without that layer, and with a
  window that does not support transparency, black was left. The rule was removed – the window has a normal background,
  and windows with the 0.10.0 frame look the same (verified pixel for pixel).

## 0.11.0 – 2026-11-14

### Appearance
- **Switch (GTK3, GTK4) without ON/OFF labels.** The field next to the knob is black, and the knob shows the state:
  off – a grey glass knob on the left, on – a cyan glass knob on the right (as in other themes).
- **The knob has the same size in both states** (36 × 22 px). The “on” knob was smaller (34 × 20 px) with a black gap
  around it, which broke the switch's grey border at the knob. The glass texture, gradient and light edge are unchanged.
- Insensitive switch: a grey version of the new images (the same method as in 0.5.0).

## 0.10.0 – 2026-11-13

### Appearance
- **GTK3 and GTK4 windows with their own title bar get the Marco/Muffin frame too.** Apps that draw their own bar
  (CSD – e.g. Disks, dialogs with buttons in the bar, gtk3-/gtk4-widget-factory) now look like regular Cinnamon windows:
  a 24 px bar, 6 px sides and bottom, window buttons 1:1 as in Marco, 18 px app buttons in the bar.
  Such a window and a window framed by Muffin are identical pixel for pixel (also inactive and maximised).
  - GTK3 dialogs and windows with a plain title: a single line of title (GTK3 reserved room for a second one – a 34 px bar).
  - Menus and combo box lists do not get a frame.
  - On MATE with GTK-NoCSD nothing changes (windows have the Marco frame there anyway).

### Fixes (libadwaita)
- **File Roller and other windows with a GtkHeaderBar** had a 46 px bar in 0.9.0 and buttons sticking out of the frame – now 24 px.
- **Calendar and windows with a split view:** a 24 px bar also when buttons sit in the title area, in boxes, in groups
  or next to a hidden search field; the bar image is visible above content with its own background (previously a black
  strip); the ☰ button in the sidebar is 18 px like the others.
- **Windows without transparency** (e.g. Cinnamon in VirtualBox): the bar, buttons and content sit exactly on the frame
  (previously they were 4–5 px off).
- After maximising, the window buttons are 2 px from the screen edge, as in Marco.
- Arrows in bar buttons 14 px; icons and labels in menus opened from the bar unchanged.

## 0.9.0 – 2026-11-13

### Appearance
- **libadwaita app windows look like windows framed by Marco/Muffin** (Linux Mint 22 and LMDE 7):
  a thin 24 px title bar, 6 px frame sides and bottom, the same bar with a cyan glow as in MATE and Cinnamon.
  libadwaita draws the window itself (without a window manager frame), so now it draws it with the same images
  as `metacity-1` – on LMDE a libadwaita window's frame is indistinguishable from a regular GTK3 window's.
  - Window buttons (minimise, maximise, close) 1:1 as in Marco, also in inactive windows
    (the grey “inactive” images, no dimming).
  - App buttons in the bar (e.g. +, back, view switcher, Save, the ☰ menu) are 18 px tall and sit in the
    middle of the bar, 3 px from its edge; the icons in them are 14 px.
  - In an inactive window the title is dimmed as in Marco, and the app buttons are semi-transparent.
  - A maximised window or one snapped to a screen edge: no frame sides, as in Marco.
  - Secondary windows of an app (e.g. a helper window, a plain GTK4 window with its own title bar in a
    libadwaita app) get the same frame.
  - Dialogs shown inside the window (e.g. Preferences, the “Save changes?” question) look
    as in 0.8.0.

## 0.8.0 – 2026-11-12

### New
- **libadwaita apps in DarkCyan colours** (Linux Mint 22 and LMDE 7): new `libadwaita-1.5`
  and `libadwaita-1.7` folders, read by Mint's patched libadwaita library (e.g. Disks, Text Editor,
  Settings). Windows, lists and cards as in GTK: window background `#252525`, lists and cards in deep black,
  cyan text, accent `#3299BB` with dark text. The title bar looks like in regular DarkCyan windows
  (glass, 36 px), window corners are square. The accent and the dark text on it are always the same,
  even when the system provides a different accent colour. The theme is dark only, so libadwaita apps are
  dark regardless of the system light/dark setting.

### Appearance
- **Window frames in Cinnamon like in MATE:** Cinnamon (Muffin) does not read frames from `metacity-1`, it
  draws them with the GTK3 style. Now that style uses the same images as Marco – title bar, sides, bottom
  and coloured buttons (blue “minimise” and “maximise”, red “close”). Frames on LMDE
  and in MATE look the same.
- **Marco window buttons** also in windows with their own title bar (GTK3, GTK4, libadwaita) – the same
  coloured images, without the light outline that stood out on the thicker bar.

## 0.7.1 – 2026-11-12

### Fixes
- **Preview in the Cinnamon settings** (*Themes → Applications*): DarkCyan has its own thumbnail
  (a button, a check box and a radio button in the theme's look) instead of a grey rectangle.
  File `gtk-3.0/thumbnail.png`.

## 0.7.0 – 2026-11-12

### New
- **Cinnamon shell theme** (`cinnamon/` folder, Linux Mint / LMDE): panel, main menu,
  context menus, calendar, notifications, tooltips, Alt+Tab. Built on Mint-Y
  with DarkCyan colours; the panel, menu selection and window list buttons use the same glass
  images as GTK and the MATE panel. The main menu in the MATE menu colour (`#252525`), context menus
  black. Supports the old menu (Cinnamon 6.0, Mint 22) and the new one (Cinnamon 6.4+, LMDE 7).
  Select it in *Themes → Desktop*.

### Fixes
- **Popover menus** (GTK3, e.g. the “hamburger” menu in File Roller): the item under the pointer has a cyan background,
  as in GTK4. Previously the dark selection text sat on the dark popover and disappeared.
- **Icons on the Cinnamon desktop** (Nemo): a light cyan glow on hover instead of black.

## 0.6.2 – 2026-11-12

### Fixes
- Disabled icons (GTK3, GTK4) are dimmed with 45% transparency – including colour icons
  from the icon theme (e.g. Iceglass): “Record”, cut/copy/paste, +/− in a disabled spin button.
  Previously they looked active. Grey symbolic icons look the same as in 0.6.1.

## 0.6.1 – 2026-11-12

### Fixes
- Disabled symbolic icons (GTK3, GTK4) are a dimmed grey, like regular grey icons.
  Previously they turned cyan when disabled (e.g. buttons locked with the padlock), although they are
  normally grey. Colour icons from the icon theme unchanged.

## 0.6.0 – 2026-11-10

### Appearance
- **Frames** (GTK3): a plain frame (GtkFrame) has a thin `#3D3D3D` border, like around lists –
  you can see which options form a group. Previously frames had no border at all. Flat frames
  and the status bar unchanged.
- **Headings** (GTK4): the “Large Title”, “Title 1–4”, “Heading”, “Caption” etc. text styles
  have different sizes and weights (as in the default GTK4 theme); previously they looked
  like plain text.
- **Marco window title** in DarkCyan colours, as in Xfwm4: active window `#65D0F0`,
  inactive a dimmed cyan `#427280` (previously white / grey).

### Fixes
- GTK4: ▶/▼ expander arrows in trees, lists with branches and expandable sections
  (Expander). Previously there were none at all – GTK4 takes them only from the theme.

## 0.5.0 – 2026-11-10

### Appearance
- **Insensitive switch** (GTK3, GTK4): grey and muted (60% transparency);
  previously it looked exactly like an active one. The ON/OFF label is still visible (2.1:1).
  New images `darkelements/switch/switcher-{off,on}-disabled.png`.

## 0.4.1 – 2026-11-10

### Fixes
- GTK3: the switch no longer shows grey “I” and “O” symbols. GTK 3.24 drew them itself
  and the “O” overlapped the “OFF” label. The ON/OFF labels are part of the switch image, so the symbols
  were hidden. GTK4 unchanged (it does not draw these symbols).

## 0.4.0 – 2026-11-08

The first release with a `VERSION` file (as 1.0.0, renumbered to 0.4.0). Covers the work of 7–8 November 2026.

### Appearance
- **Selection:** dark text `#060A0F` on the cyan background `#3299BB` (contrast 3.3:1 → 6.1:1),
  in GTK2, GTK3 and GTK4. Previously the text was accidentally white, because the theme did not define its colour.
- **Insensitive elements:** dimmed cyan instead of an almost invisible grey (1.8:1 → 2.9:1);
  the disabled combo box is dimmed too.
- **Bottom and side tabs** (GTK3, GTK4): a background and an active tab highlight, as at the top;
  side tabs with a gradient across the whole width.
- **Info bars:** coloured text readable on a dark background – information `#65D0F0`,
  warning `#F0B040`, question `#A99CF0`, error `#FF6B6B` (in GTK4 previously all white).
- **Error / warning / success labels** in app windows: red, amber, green;
  an accidental underline removed.
- **List row under the pointer:** a subtle cyan glow (previously no highlight).
- **File chooser sidebar:** the selected folder is readable (full selection as in lists).
- **Marco and Xfwm4 window frames:** buttons recoloured to cyan; the inactive Xfwm4 window title
  is readable (dimmed cyan instead of `#303030`).

### Fixes
- GTK4: horizontal scrollbar (the slider was 32 px with an empty middle).
- GTK4: spin button with a background and border; spacing in the menu bar; an open menu item as in GTK3.
- GTK3: a typo in the spin button text colour.
- About 120 references to colours the theme did not define (inherited from DarkCold) replaced with
  explicit values – no visual change, but nothing depends on chance any more.
- Marco: removed an unrelated `metacity-theme-3.xml` file (from the Arc theme) that made Marco report
  a theme loading error on every start.
- `index.theme` in the full format – DarkCyan visible in *Appearance → Theme* (MATE).
- Clean-up: duplicate colour definitions, unused variables, the old `gtk-3.0` fallback in DarkCyan
  colours, a new README.

## 0.3.0 – 2026-10-21
- Colour function syntax without a space before the parenthesis (`mix(`, `shade(`) – no more
  `Theme parser error` warnings in GTK4 apps.

## 0.2.0 – 2026-10-02
- GTK3: horizontal scrollbar (the slider was stretched, with an empty middle).
- MATE panel: separators as a thin line, correct on horizontal and vertical panels
  ([darkcold#19](https://github.com/originalseed/darkcold/issues/19)).

## 0.1.0 – 2026-09-29
- A fork of the DarkCold theme (the GTK4 version by robson-66): the blue accent replaced with cyan
  in CSS and in 143 PNG images, the new name DarkCyan.
