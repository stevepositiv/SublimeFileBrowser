# Line structure: invisible separators and flags

Item lines in a dired view contain invisible separators and a flags segment.
The syntax uses them to highlight items by their properties (link, hidden,
excluded, ...), and Python uses them to read a line back without guessing
from its visible text.


## Line layout

Written with stand-ins, `|` for COL and `,` for SEG:

```
  '            Item           |Size|Mtime|Attrs'
  'Indent,Flags,Icon,Name,Note|Size|Mtime|Attrs'
```

| Character             | Code point | Name in code        | Role                              |
| --------------------- | ---------- | ------------------- | --------------------------------- |
| ZERO WIDTH SPACE      | `U+200B`   | `SEGMENT_SEP` (SEG) | separates segments, not aligned   |
| INVISIBLE SEPARATOR   | `U+2063`   | `COLUMN_SEP` (COL)  | starts an aligned stats column    |
| ZERO WIDTH JOINER     | `U+200D`   | `BIT_ON`            | a set bit in the flags segment    |
| ZERO WIDTH NON-JOINER | `U+200C`   | `BIT_OFF`           | an unset bit in the flags segment |
| WORD JOINER           | `U+2060`   |                     | spare, `BIT_OFF` for debugging    |
| FUNCTION APPLICATION  | `U+2061`   |                     | spare                             |
| INVISIBLE TIMES       | `U+2062`   |                     | spare                             |
| INVISIBLE PLUS        | `U+2064`   |                     | spare, `BIT_ON` for debugging     |

**Debugging the bits:** with `"draw_unicode_white_space": "all"`, Sublime
draws markers for `U+200B`, `U+200C` and `U+2063`, but not for `U+200D`, so
set bits stay invisible.  To see every bit, temporarily use `U+2064` for
`BIT_ON` and `U+2060` for `BIT_OFF`: in `common.py` (`BIT_ON`, `BIT_OFF`,
`RX_ITEM_PREFIX`) and in `dired.sublime-syntax` (`on`, `off`).  To read the
characters of the current line without changing anything, run in the console:
`[hex(ord(c)) for c in view.substr(view.line(view.sel()[0].a))]`


- The item column always has five segments (`ITEM_SEGS`), the note can be
  empty.  Header and parent (`⠤`) lines are plain text.
- Padding goes before a separator and belongs to the preceding segment or
  column.
- A line has either all three stats columns or none.
- Attrs shows the flags as letters (`FLAG_LETTERS`), e.g. `d--h--o-` for an
  expanded hidden directory.
- In the source, the characters are written as `chr(0x...)` or `\x{...}`,
  never literally.  They are invisible in the view because of
  `"draw_unicode_white_space": "none"` (`dired.sublime-settings`).

**Compatibility:** `U+200B` used to separate the stats from the name.  The
stats now use `U+2063`.


## Flags

The flags segment has `FLAG_WIDTH` (8) characters, character `i` is bit `i`.

| Bit | Constant        | Meaning                                          | Set in |
| --- | --------------- | ------------------------------------------------ | ------ |
| 0   | `FLAG_DIR`      | expandable item: directory, drive, link to a dir | scan   |
| 1   | `FLAG_LINK`     | symlink, junction or mount point                 | scan   |
| 2   |                 | reserved for `EXEC`, see below                   | (scan) |
| 3   | `FLAG_HIDDEN`   | hidden by the platform's convention              | scan   |
| 4   | `FLAG_SYSTEM`   | Windows system attribute                         | scan   |
| 5   | `FLAG_EXCLUDED` | matches a configured pattern                     | filter |
| 6   | `FLAG_OPEN`     | expanded directory                               | render |
| 7   |                 | spare                                            |        |

The bit order is internal to `common.py` and `dired.sublime-syntax` and can
change as long as both change together.  Color schemes only use scopes.

Scans are cached and shared across views, so each flag is set in the first
stage that has the data for it:

| Stage  | Function       | Data                               |
| ------ | -------------- | ---------------------------------- |
| scan   | `_do_scandir`  | file system, shared across views   |
| filter | `_our_scandir` | the view's settings                |
| render | `format_items` | the view's state (what's expanded) |

Collapsing a directory in place (`apply_change_into_view`) updates OPEN, the
icon and the attrs column without a new render.

### Executable files (reserved)

**EXEC** is an idea for identifying executable files. It could be used
for highlighting but also for adding a file-launcher mechanism. It's
not implemented, and the bit can be dropped if it's not wanted.


### Hidden and excluded items

**HIDDEN** follows the platform's file manager:

- Windows: the hidden attribute
- Linux: a leading `.`
- macOS: a leading `.` or `UF_HIDDEN`

**EXCLUDED** means that the item matches `dired_hidden_files_patterns`, or,
for directories, an entry without `/` in `folder_exclude_patterns`.

`dired_show_hidden_files` shows or hides both, `dired_show_system_files`
does the same for SYSTEM.

**Behaviour change on Linux and macOS:** dotfiles are now hidden when
`dired_show_hidden_files` is off.  Before, this needed a pattern in
`dired_hidden_files_patterns`, which is empty by default.


## Reading lines in Python

The helpers are in `common.py`:

- **Lines:** `split_line`, `name_field`, `visible_len`
- **Flags:** `encode_flags`, `decode_flags`, `flags_text`
- **Points in the view:** `_get_flags_point`, `_get_icon_point`,
  `_get_name_point`
- **Regexes for `view.find_all`:** `RX_ITEM_PREFIX`, `RX_EXPANDED_DIR`

Renaming raises `LineStructureError` if an edited line no longer matches the
layout, e.g. because a new name contains a separator.


## Syntax highlighting

`dired.sublime-syntax` checks each scoped flag by its bit index.  If it is
set, its scope covers the rest of the line, from the flags on.  LINK, HIDDEN,
SYSTEM and EXCLUDED have scopes, see the
[README](README.md#important-color-scopes).

Directories and files have the line scopes `dired.item.directory` and
`dired.item.file`.

Color scheme rules should also include the name's scope, e.g.
`dired.fileattr.hidden string.name`.  Otherwise, a scheme's general `string`
rule wins.  `string.name` also matches the stats columns.  Longer selectors
only match the names, and also win over a scheme's own `string.name.*` rules
(see `dired.hidden-tmTheme`).

Selectors can combine flags.  In `dired.hidden-color-scheme.example.json`,
EXCLUDED only applies to items that are neither hidden nor system:

```
dired.excluded string.name - dired.fileattr.hidden - dired.fileattr.system
```


## Open questions

- **`file_exclude_patterns`:** should matching files (e.g. `*.pyc`) be
  EXCLUDED too?  It would match Sublime's sidebar, but change behaviour.
- **Links:** show `LNK` instead of `DIR` in the size column?
- **Configurable icons:** DIR and OPEN already contain what the icon shows.
  If the code reads them instead of the icon, the icons could be configurable.
