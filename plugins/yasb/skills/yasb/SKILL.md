---
name: yasb
description: Writes, fixes and packs widgets, themes and layouts for YASB 3, the Qt Quick status bar for Windows. Use when the user asks for a YASB widget or a QML widget for the YASB bar, a YASB theme or layout, the bars and widgets in YASB's config.yaml, or an addon with a manifest.json for yasb-addons. Not for YASB 2 widgets, which are Python and CSS.
license: MIT
compatibility: YASB 3.0 or newer, on Windows. scripts/check.py compiles QML against the YASB repository or an installed YASB, with Python and PyQt6.
---

# YASB 3: widgets, themes and layouts

YASB runs from the user's config folder, `%USERPROFILE%\.config\yasb`, or the folder in `YASB_CONFIG_HOME`.
`config.yaml` names the bars, the layout and theme each one uses, and the widgets in each of its slots. Widgets, themes
and layouts are QML files in that folder. Python services, from `import Yasb`, read the PC for the widgets.

## Read first, for the job

| Job | Read | Start from |
| --- | --- | --- |
| A widget | [guide-writing-widgets.md](references/guide-writing-widgets.md), then the API file of each type it uses, found in [api.md](references/api.md) | [Widget.qml](assets/Widget.qml) |
| A theme | [guide-themes.md](references/guide-themes.md), [type-theme.md](references/api/type-theme.md) | [theme.qml](assets/theme.qml) |
| A layout | [guide-layouts.md](references/guide-layouts.md), and the Bar, BarBase, IslandBar and WidgetSlot files in [api.md](references/api.md) | [layout.qml](assets/layout.qml), [layout-slots.qml](assets/layout-slots.qml) |
| Options of one of YASB's own widgets | [guide-widgets.md](references/guide-widgets.md) | `yasbc addons install <Widget>` |
| Bars and widgets in config.yaml | [guide-configuration.md](references/guide-configuration.md) | |
| Sharing as an addon | [guide-addons.md](references/guide-addons.md) and Addons below | |
| Something doesn't load | [guide-troubleshooting.md](references/guide-troubleshooting.md) | |

Read only the API files of the types you use. A property or function that isn't in its API file doesn't exist: don't
guess one from general Qt knowledge or from YASB 2.

## Rules

Each one is a mistake that breaks a widget or makes it look wrong.

1. **The bar.** A widget's root declares `required property BarBase bar` (`import Yasb.Bar`), and its theme is
   `bar.theme`. The bar has no `textColor`, `font` or `iconFont`: they are in the theme.
2. **Options.** Every option goes in `component Settings: QtObject { required property Theme theme ... }` at the top of
   the widget, with its default, and colours and fonts default to the theme: `theme.colors.*`, `theme.bar.*`,
   `theme.popup.*`, `theme.menu.*`. No hard-coded colours or font families. Options are never set in `config.yaml`,
   which only lists widget names under each slot.
3. **Popups.** `BackdropPopup` (`import Yasb.Common`) needs `theme:`. Without it the widget doesn't load. Also set
   `font`, `anchor` (the widget, so a click on it closes the popup instead of opening another), `backdropItem`, and
   `enter` and `exit` animations. Place it with its `place()`, as the template's `placePopup()` does, and add
   `Component.onDestruction: popup.hide()`, as the popup is a separate window. A complex popup that draws its own
   shape and motion, like a panel that morphs or grows out of the bar, or one panel shared by several widgets, is a
   `PopupWindow` (`import Yasb.Common`), used like any `Window`, never a plain `Window`, which keeps its graphics
   memory after it hides.
4. **Menus and combo boxes in a popup.** A menu opened from one fixed button, as in the template:
   `popupType: Popup.Window`, `closePolicy: Popup.CloseOnEscape | Popup.CloseOnPressOutsideParent`,
   `onAboutToShow: contentItem.Window.window?.raise()`, and a toggle that lines up the right edges. With the default
   closePolicy a click on its button closes it and opens it again. A menu opened from the rows of a list or at the
   pointer: `popupType: Popup.Item`, as YASB's Network, Launchpad and Taskbar do. A window menu that opens somewhere
   new shows for a moment where it was last, so it flashes. An item menu can't reach past the popup's window and Qt
   doesn't keep it inside the popup's surface: open it below or above the row, from the room left in the surface,
   and close it in the popup's `onVisibleChanged` when the popup hides, or it shows again with it. A `ComboBox` in a
   popup gets `popup.popupType: Popup.Window`. Don't call `requestActivate()` in a menu's `onClosed`: after a click outside, it
   takes the focus back and the popup stays open.
5. **Ids.** Never give an id the name of a property of an item it is used inside. In a `MenuItem`, `display` means
   `MenuItem.display`, not an object with the id `display`. In a `BackdropPopup`, `content` is its own property. qmllint
   reports these as `id-shadows-member`.
6. **Icons.** Glyphs are Segoe Fluent Icons, written in QML as `"\uXXXX"` escape text. Never paste the raw character,
   which is invisible and breaks when the file is edited. A tool that writes files can turn `"\ue70b"` into the raw
   character, so after each write search the file for characters U+E000 to U+F8FF; `scripts/check.py` reports them.
7. **Text.** On the bar use `Label` from QtQuick.Controls, which takes the bar's font. In a popup set each `Text`'s font
   and colour from the settings.
8. **Services cost.** Services that scan or poll have a setting such as `watching` or `active`. Bind it to
   `popup.visible` or `root.visible`, so they work only while seen. Lists from services are models: a delegate declares
   each row field as `required property`, and a function that acts on a row takes that row's field at the moment of the
   call.
9. **Lists.** Show a model with a `ListView`, and groups with `section.property` on a model kept in group order
   (`SortFilterProxyModel` is still a technology preview). Don't filter one model with several `Repeater`s and
   `visible`: a `Column` hidden behind another view isn't told when its rows hide, and keeps their space. A menu
   opened from a row closes before the row is removed, or it's left without a parent and blocks clicks.
10. **Files.** A widget is `widgets\<Name>\<Name>.qml`, folder and file named the same, and `config.yaml` lists `<Name>`.
    An addon is `widgets\<login>.<name>\<Name>.qml`, listed by its id. Other files the widget needs sit beside it and
    are found with `Qt.resolvedUrl("file")`. Never edit YASB's own files in its install folder: `yasbc addons install
    <Widget>` gives the user a copy to change.
11. **Data.** Keep a widget's data with [FileStore](references/api/type-filestore.md) in its
    [DataFolder](references/api/type-datafolder.md) (`import Yasb.Common`): `DataFolder { id: dataFolder }`, then
    `FileStore.read(dataFolder.file("state.json"))`. In a singleton whose root is a `QtObject`, it goes in a property:
    `readonly property DataFolder dataFolder: DataFolder {}`. Don't name its id `data`, which shadows Item's `data`.
    Save every file in the data folder and nowhere else: not in the widget's folder, which an addon update deletes, and
    not in a file of your own in `%LOCALAPPDATA%\YASB`, where another widget can use the same name. yasb-addons doesn't
    accept an addon that does. A script the widget runs saves there too: pass it the path from `dataFolder.file()`. Qt's
    `Settings` writes only INI, and `XMLHttpRequest` can't read local files. Call FileStore directly: no `typeof` checks
    or fallbacks for a YASB without it. Data every bar shows goes in a `pragma Singleton` file with a `qmldir`, as "One
    copy for every bar" in [guide-writing-widgets.md](references/guide-writing-widgets.md) shows.
12. **Paddings.** The FluentWinUI3 style sets each side's padding, so `padding`, `horizontalPadding` and
    `verticalPadding` on a `Button`, `ToolButton`, `CheckBox` or `ItemDelegate` change nothing. Set `leftPadding`,
    `rightPadding`, `topPadding` and `bottomPadding`.
13. **YASB 2.** YASB 2 widgets are Python with CSS, and its config.yaml names widgets with a `type` such as
    `"yasb.clock.ClockWidget"`. None of this skill applies to them, and YASB 3 can't read a YASB 2 config: say so.

## Check your work

1. **Compile.** Run `scripts/check.py` from this skill's folder (in Claude Code,
   `${CLAUDE_SKILL_DIR}/scripts/check.py`). `--yasb` is the YASB repository, with its packages installed
   (`pip install -e <repo>`), or YASB's install folder, such as `C:\Program Files\YASB`, with a Python of the same
   version that has PyQt6 and YASB's other packages:

   ```
   python scripts/check.py <widget folder or .qml file> --yasb <YASB repository or install folder>
   ```

   It compiles every QML file against YASB's types without running it, and checks `manifest.json`, the file names and
   raw icon characters. Without `--yasb` it checks only the manifest and the files. It doesn't run JavaScript, so a
   type a function uses only when called, like `FileStore`, isn't checked.
2. **Run.** While `watch: true` (the default) and YASB runs, saving a widget, theme or layout loads it again. Any QML
   error goes to `yasb.log` in the config folder (`yasbc log` follows it). After saving, read the new lines and fix
   until none name the file. A singleton isn't loaded again when saved, and a file added to a widget's folder while
   YASB runs logs `File name case mismatch`: both need a restart. Ask the user before starting, restarting or closing
   YASB.
3. **Outside a bar.** A test can't create a `BarBase`, which needs a context from YASB's Python. Test a copy of the
   widget whose `bar` is declared as a `QtObject`, and pass one with `theme` and `edge`.
4. **qmllint**, when Qt is installed: `qmllint --json - <file>` lists more than its plain output. Imports from
   `import Yasb` need YASB's generated type information to be checked.

## Addons

An addon is a widget, theme, layout or config shared through yasb-addons or a GitHub repository. Before sharing:

- `manifest.json` beside the QML file: `id` (`<github login>.<name>`, lower case, the name a letter then letters or
  digits), `title` (up to 50 characters), `description` (one line, up to 200), `version` (a whole number from 1, raised
  for each update), `released` (`YYYY-MM-DD`, not in the future), and `type` (`widget`, `theme`, `layout` or `config`)
  for an addon installed from its own repository.
- The QML file is named after the part of the id after the dot, in any case: `amnweb.clock` is `Clock.qml`.
- In a config, an addon it brings along, such as `widgets/amnweb.clock`, may keep its own `manifest.json`, but its `id`
  must be the name of its folder, exactly. yasb-addons rejects the config otherwise.
- No `.exe` or `.dll` files. Files and folders whose names start with a dot are left out.
- Every file the addon or its scripts save goes in its DataFolder, as rule 11 says. yasb-addons tests this.
- For yasb-addons: a ZIP of the folder, a square screenshot of at least 800x800, and an About text for the form,
  as [guide-addons.md](references/guide-addons.md) describes.
- Say in the About what the addon reads, sends or runs, such as a token file or a web service.
