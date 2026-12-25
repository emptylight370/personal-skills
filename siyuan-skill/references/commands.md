# SiYuan CLI — Full Command Reference

Auto-generated from `siyuan --help` output (v3.9.1).

---

## Top-Level Flags

These flags are available on every subcommand (global flags):

| Flag | Description |
|------|-------------|
| `-f, --format <table\|json>` | Output format (default: `table`) |
| `-h, --help` | Show help |
| `-v, --log-level <string>` | Log level: `off` / `trace` / `debug` / `info` / `warn` / `error` / `fatal` (defaults to conf.json system.logLevel) |
| `--version` | Print version |
| `-w, --workspace <path>` | Workspace path (required for all commands except `workspace`) |
| `--dry-run` | Dry run mode: validate and print what would happen without making changes |
| `--home-dir <path>` | Base directory for user configuration (defaults to the system user home) |

> **Note:** All global flags except `-w` (or `--workspace`) are optional. The CLI will use default values if optional flags are not specified.

---

## workspace — Manage Workspaces

```
siyuan workspace [command]
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | | List registered workspaces |
| `info` | | Show current workspace info |

### Example
```bash
siyuan workspace list
siyuan workspace info
```

---

## notebook — Manage Notebooks

```
siyuan notebook [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | | List all notebooks |
| `create` | `--name <name>` | Create a notebook (ID auto-generated) |
| `open` | `--id <id>` | Open a notebook |
| `close` | `--id <id>` | Close a notebook |
| `rename` | `--id <id> --name <name>` | Rename a notebook |
| `remove` | `--id <id>` | Remove a notebook |
| `set-icon --id <id> --icon <icon>` | `--id <id>` `--icon <icon>` | Set a notebook icon (emoji hex codepoint, emoji char, image path, network image URL, or dynamic icon URL) |
| `random-icon [--id <id>]` | `--id <id>` (optional; omit to update all notebooks) | Randomly set notebook icon(s) from built-in emojis |

---

## document — Manage Documents

```
siyuan document [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list --notebook <id>` | `--hpath <path>` `--path <path>` (default: `/`) | List documents in a notebook |
| `get --id <id>` | `--id <id>` | Get document info |
| `info --id <id>` | `--id <id>` | Get document info |
| `create --notebook <id> --title <title>` | `--path <path>` (default: `/`) `--markdown <md>` | Create a document |
| `rename --id <id> --title <title>` | `--id <id>` `--title <title>` | Rename a document |
| `move --id <id> --notebook <id>` | `--hpath <path>` `--path <path>` (default: `/`) | Move a document to another notebook |
| `duplicate --id <id>` | `--id <id>` | Duplicate a document |
| `remove --id <id>` | `--id <id>` | Remove a document |
| `search <keyword>` | | Search documents by keyword |

---

## block — Block Operations

```
siyuan block [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `get --id <id>` | `--id <id>` | Get block info |
| `children --id <id>` | `--id <id>` | Get child blocks |
| `insert --parent <id>` | `--parent <id>` `--data <md>` `--file <path>` `--previous <id>` | Insert block |
| `append --parent <id>` | `--parent <id>` `--data <md>` `--file <path>` | Append block |
| `prepend --parent <id>` | `--parent <id>` `--data <md>` `--file <path>` | Prepend block |
| `stat --id <id>` | `--id <id>` | Get block content statistics |
| `update --id <id>` | `--id <id>` `--data <md>` `--file <path>` `--lock-type` | Update block |
| `delete --id <id>` | `--id <id>` | Delete block |
| `move --id <id> --parent <id>` | `--id <id>` `--parent <id>` `--previous <id>` | Move block |
| `dom --id <id>` | `--id <id>` | Get block DOM |
| `kramdown --id <id>` | `--id <id>` `--mode md\|textmark` (export mode, default: `md`) | Get block kramdown |
| `breadcrumb --id <id>` | `--id <id>` | Get block breadcrumb |
| `batch-get --ids <ids>` | `--ids <id1,id2,...>` | Batch get block info |
| `batch-kramdown --ids <ids>` | `--ids <id1,id2,...>` | Batch get block kramdown |

> `--lock-type` rejects the update when the parsed block type of the new content differs from the existing block's type.

### Example
```bash
# Append a paragraph block to a document
siyuan block append --parent 20260605100657-v080a4j --data "Hello SiYuan" -w /path

# Insert from a markdown file
siyuan block insert --parent 20260605100657-v080a4j --file content.md -w /path
```

---

## sql — Execute SQL Query

```
siyuan sql "<statement>" [flags] -w <path>
```

### Flags
| Flag | Description |
|------|-------------|
| `-l, --limit <int>` | Max rows returned (default: 100) |

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `schema` | | Show SQL tables, block types and query examples |

### Example
```bash
siyuan sql "SELECT * FROM blocks WHERE type='document' LIMIT 10" -w /path -f json
```

---

## search — Full-Text Search (Blocks, Semantic, or Asset Contents)

```
siyuan search <query> [flags] -w <path>
```

Search blocks (default), semantic search, or search asset file contents (PDF/Word/Excel/txt etc.) with `--asset`.

### Flags
| Flag | Description |
|------|-------------|
| `--asset` | Search asset file contents (PDF/Word/Excel/txt etc.) instead of blocks |
| `--ext <stringArray>` | Asset file extension filter, repeatable, e.g. `--ext pdf --ext docx` (asset mode only) |
| `--get-asset` | Get the full indexed content of one asset file; the query argument is treated as the asset path, e.g. `assets/foo.pdf` |
| `-m, --method <int>` | Search method: 0=keyword 1=query-syntax 2=sql 3=regex 4=semantic (asset mode ignores 4=semantic; uses 0-3 with same meanings) |
| `-t, --type <stringArray>` | Block type filter, repeatable (blocks mode only) |
| `--subtype <stringArray>` | Block subtype filter, repeatable (blocks mode only): h1-h6, list:o, list:u, list:t, listItem:o, listItem:u, listItem:t |
| `-n, --notebook <stringArray>` | Notebook ID filter (repeatable) |
| `--path <stringArray>` | Path prefix filter (repeatable) |
| `-o, --order-by <int>` | Order — blocks: 0=type 1=created-asc 2=created-desc 3=updated-asc 4=updated-desc 5=content 6=relevance-asc 7=relevance-desc; asset: 0=relevance-desc 1=relevance-asc 2=updated-asc 3=updated-desc |
| `-p, --page <int>` | Page number (default: 1) |
| `-s, --page-size <int>` | Results per page (default: 32) |
| `-g, --group-by <int>` | Group by: 0=none 1=document (blocks mode only) |

> **Note:** `-m 4` (semantic search) requires an embedding model to be configured in SiYuan settings and embeddings to be generated before use. If results are empty or an error occurs, prompt the user to configure the embedding model first.

### Block Types for `-t` (blocks mode only)
`document heading paragraph list listItem codeBlock mathBlock table blockquote superBlock htmlBlock embedBlock databaseBlock audioBlock videoBlock iframeBlock widgetBlock callout tabs tabItem`

### Example
```bash
# Keyword search, JSON output
siyuan search "siyuan" -w /path -f json

# Filter by document type, sorted by update time descending
siyuan search "note" -t document -o 4 -w /path

# Semantic search (requires embedding model configured)
siyuan search "idea" -m 4 -w /path

# Search asset file contents (PDF/Word/Excel/txt etc.)
siyuan search "report" --asset -w /path

# Filter assets by extension
siyuan search "budget" --asset --ext pdf --ext docx -w /path

# Get the full indexed content of a specific asset file
siyuan search "assets/foo.pdf" --get-asset -w /path
```

---

## export — Export Documents

```
siyuan export [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `md --id <id>` | `--output <path>` (default: stdout) | Export as Markdown |
| `html --id <id>` | `--output <path>` (default: stdout) | Export as HTML |
| `docx --id <id>` | `--output <file>` (required) | Export as Word (.docx) |
| `sy --id <id>` | `--output <dir>` (default: print temp path) | Export as .sy.zip |
| `md-zip --id <id>` | `--output <file>` (default: print temp path) | Export as Markdown zip |
| `preview --id <id>` | `--output <path>` (default: stdout) | Export as preview HTML |
| `data` | `--output <file>` (default: print temp path) | Export full workspace data backup |

---

## import — Import Files

```
siyuan import [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `md --file <path> -n <id>` | `--hpath <path>` `--path <path>` (parent internal path, with or without .sy suffix; default: /) `-n, --notebook <id>` | Import Markdown file or directory |
| `sy --file <path> -n <id>` | `--hpath <path>` `--path <path>` (default: /) `-n, --notebook <id>` | Import .sy.zip archive |
| `data --file <path>` | | Import data backup (zip) |

---

## asset — Manage Assets

```
siyuan asset [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `unused` | | List unused assets |
| `clean` | `--path <path>` (optional, single unused asset path to remove) | Clean unused assets |
| `stat --path <path>` | `--path <path>` (asset path relative to data dir, e.g. assets/image/xxx.png) | Show asset file info |
| `upload --id <id> --file <path>` | `--id <id>` `--file <path>` (repeatable) | Upload files to workspace assets |
| `create-html --id <id> --html <html>` | `--id <id>` `--html <html>` (required, max 2 MiB, `-` for stdin) `--name <file>` (default: `component.html`, must end in `.html`/`.htm`) `--parent <id>` (default: the document ID) `--previous <id>` `--next <id>` | Save HTML as an asset and insert a sandboxed IFrame |

---

## attr — Manage Block Attributes

```
siyuan attr [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `get --id <id>` | `--id <id>` | Get block attributes |
| `set --id <id> --attr name=value` | `--id <id>` `--attr name=value` (repeatable) | Set block attributes |
| `batch-get --ids <ids>` | `--ids <id1,id2,...>` | Batch get block attributes |

### Common Attributes for `attr set`
- `icon` - Emoji hex codepoint (e.g. "1f4ca"), emoji character (e.g. "📊"), custom image path (e.g. "1/b3log.png"), network image URL (e.g. "https://example.com/icon.png"), or dynamic icon URL (e.g. "api/icon/getDynamicIcon?type=8&color=%23d23f31&content=SiYuan&id=xxx")
- `title-img` - CSS background-image format (e.g. 'background-image:url("assets/example.jpg")'). DO NOT use a bare asset path.
- `tags` - Comma-separated tag names

### Examples
```bash
# Set icon attribute
siyuan attr set --id 20260605100657-v080a4j --attr icon=1f4ca -w /path

# Set title image
siyuan attr set --id 20260605100657-v080a4j --attr title-img='background-image:url("assets/example.jpg")' -w /path

# Set tags
siyuan attr set --id 20260605100657-v080a4j --attr tags=tag1,tag2 -w /path
```

---

## bookmark — Manage Bookmarks

```
siyuan bookmark [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | | List bookmarks |
| `labels` | | List bookmark labels |
| `rename --old <old> --new <new>` | `--old <old>` `--new <new>` | Rename a bookmark |
| `remove --label <label>` | `--label <label>` | Remove a bookmark |

---

## tag — Manage Tags

```
siyuan tag [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `--keyword <keyword>` (empty = all) | List tags |
| `rename --old <old-label> --new <new-label>` | `--old <old-label>` `--new <new-label>` | Rename a tag |
| `remove --label <label>` | `--label <label>` | Remove a tag |

---

## history — Data History

```
siyuan history [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `--notebook <id>` `--op <op>` `-p, --page <int>` `-t, --type <int>` | List all history |
| `get --path <path>` | `--path <path>` | Get historical file content |
| `search <query>` | `--notebook <id>` `--op <op>` `-p, --page <int>` `-t, --type <int>` | Search history |
| `rollback --path <path>` | `--path <path>` | Rollback a document to historical version |
| `clear` | | Clear all history |

### History Type Values (`-t, --type`)
0=doc-name 1=doc-content 2=asset 3=doc-id 4=database (default 1 = doc-content)

### Operation Filter (`--op`)
delete, update, create

---

## ref — Backlinks and References

```
siyuan ref [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `backlinks --id <id>` | `--keyword <str>` `--sort <int>` | Get backlinks for a block |
| `mentions --id <id>` | `--keyword <str>` `--sort <int>` | Get mentions for a block |
| `refresh --id <id>` | | Refresh backlinks for a block |

### Sort values for backlinks/mentions
0=updated-desc 1=updated-asc 2=created-desc 3=created-asc 4=name-desc 5=name-asc 6=alphanum-desc 7=alphanum-asc

---

## repo — Data Snapshots

```
siyuan repo [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `-p, --page <int>` `--tag` (tagged only) | List snapshots |
| `create` | `--memo <string>` (default: `Create manually`) | Create a snapshot |
| `diff --left <id> --right <id>` | `--left <id>` `--right <id>` | Diff two snapshots |
| `checkout --id <id>` | `--id <id>` | Checkout (rollback to) a snapshot |
| `tag --id <id> --name <name>` | `--id <id>` `--name <name>` | Tag a snapshot |
| `untag --name <name>` | `--name <name>` | Remove a tag |
| `purge` | | Purge old snapshots |
| `search <keyword>` | `-p, --page <int>` | Search files in snapshots |
| `file` | | File-level snapshot operations |

### repo file — Nested Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `export --id <fileID>` | `--id <fileID>` | Export file from snapshot to temp file |
| `get --id <fileID>` | `--id <fileID>` `--output <path>` (default: stdout) | Get file content from snapshot |
| `open --id <fileID>` | `--id <fileID>` | Preview file content from snapshot |
| `rollback --id <fileID>` | `--id <fileID>` | Rollback a single file from snapshot |

---

## sync — Sync with Cloud

```
siyuan sync [flags] -w <path>
siyuan sync [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `pull` | | Download from cloud |
| `push` | | Upload to cloud |
| `status` | | Show sync status |

---

## database — Manage Databases (Attribute Views)

```
siyuan database [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `search <keyword>` | | Search databases by name |
| `get --av <avID>` | `--av <avID>` (required) | Get database content |
| `keys --av <avID>` | `--av <avID>` (required) | List database keys (fields) |
| `render --av <avID>` | `--av <avID>` `-p, --page <int>` (default 1) `-s, --size <int>` (default 50) `--query <string>` (search within view) `--view <viewID>` (default: current view) `--nested <json>` (hierarchy options for nested views, e.g. `{}` for roots) | Render database data |
| `unused` | | List unused databases |
| `clean` | `--av <avID>` (optional, default: clean all) | Clean unused databases |
| `create --parent <blockID>` | `--parent <blockID>` (required) `--name <name>` `--primary-key-name <name>` `--keys <json>` (ordered fields after the primary key, `-` for stdin) `--layout <string>` `--previous <blockID>` `--next <blockID>` | Insert a database under a parent block |

### database key — Nested Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `key add --av <avID> --name <name> --type <type>` | `--av <avID>` `--name <name>` `--type <type>` `--icon <icon>` `--prev <prevKeyID>` | Add a key (field) to database |
| `key remove --av <avID> --key <keyID>` | `--av <avID>` `--key <keyID>` `--remove-relation-dest` (also remove related data in linked databases) | Remove a key (field) from database |

### Key Types (`--type`)
text/number/date/select/mSelect/url/email/phone/location/mAsset/template/created/updated/checkbox/relation/rollup/lineNumber

### database item — Nested Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `item add --av <avID>` | `--av <avID>` `--block <blockID>` (default: auto-generate a new block) `--content <string>` `--detached` `--parent-item <itemID>` (child row) `--group <groupID>` `--previous <prevItemID>` `--view <viewID>` `--ignore-default-fill` | Add a row to database |
| `item update --av <avID> --key <keyID> --item <itemID> --value <json>` | `--av <avID>` `--key <keyID>` `--item <itemID>` `--value <json>` | Update a cell value |
| `item remove --av <avID> --ids <id1,id2,...>` | `--av <avID>` `--ids <ids>` | Remove rows from database |

### database items — Batch Row Operations (Nested Subcommands)
| Command | Flags | Description |
|---------|-------|-------------|
| `items add --av <avID> --items <json>` | `--av <avID>` `--items <json>` (required, `-` for stdin; 1-100 rows, each uses `blockID` for a bound row or `detached=true` + optional `content`; optional `values` array of `{keyID,value}`; max 1000 cells total) | Insert up to 100 rows in one transaction |
| `items update --av <avID> --updates <json>` | `--av <avID>` `--updates <json>` (required, `-` for stdin; 1-1000 cells `{itemID,keyID,value}`; omitted cells stay unchanged) | Update up to 1000 cells in one transaction |
| `items reparent --av <avID> --item-ids <json> --parent-item <id>` | `--av <avID>` `--item-ids <json>` (required, `-` for stdin) `--parent-item <id>` (required; empty string moves to root) | Move rows to a parent or the root |

### database sub-items — Row Hierarchy (Nested Subcommands)
| Command | Flags | Description |
|---------|-------|-------------|
| `sub-items set --av <avID> --sub-items-enabled` | `--av <avID>` `--sub-items-enabled` (boolean flag, explicitly enable or disable; enabling creates the parent and child fields if needed) `--view <viewID>` | Enable or disable sub-items |
| `sub-items display-set --av <avID> --sub-items-display <mode>` | `--av <avID>` `--sub-items-display <flat\|nested>` (required) `--view <viewID>` (required) | Choose flat or nested rows |

### database view — View Management (Nested Subcommands)
| Command | Flags | Description |
|---------|-------|-------------|
| `view add --av <avID> --block <blockID>` | `--av <avID>` (required) `--block <blockID>` (required, database carrier block) `--name <name>` `--layout <string>` | Add a view |
| `view duplicate --av <avID> --block <blockID> --view <viewID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--name <name>` | Duplicate a view |
| `view field-move --av <avID> --block <blockID> --view <viewID> --key <keyID> --previous <keyID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--key <keyID>` (required) `--previous <keyID>` (required; empty string means first) | Reorder a field in this view |
| `view filters-set --av <avID> --block <blockID> --view <viewID> --filters <json>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--filters <json>` (required, `-` for stdin; one root group with `combination` and/or and a `filters` child array; `[]` clears filters) `--revision <string>` (required, from `view get`) | Replace the view filters |
| `view get --av <avID> --block <blockID> --view <viewID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) | Read view settings, field IDs and revision |
| `view group-set --av <avID> --block <blockID> --view <viewID> --group <json>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--group <json>` (required, `-` for stdin; native ViewGroup with `field`, `method`, `order`, `hideEmpty`; `{}` clears grouping outside kanban) `--revision <string>` (required) | Replace the view grouping |
| `view layout-set --av <avID> --block <blockID> --view <viewID> --layout <string>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--layout <string>` (required) `--revision <string>` (required) | Change the view layout |
| `view move --av <avID> --block <blockID> --view <viewID> --previous <viewID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--previous <viewID>` (required; empty string means first) | Reorder a view |
| `view remove --av <avID> --block <blockID> --view <viewID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) | Remove a view |
| `view sorts-set --av <avID> --block <blockID> --view <viewID> --sorts <json>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--sorts <json>` (required, `-` for stdin; ordered list with `column` (key ID) and `order` ASC/DESC; `[]` clears sorts) `--revision <string>` (required) | Replace the view sort rules |
| `view update --av <avID> --block <blockID> --view <viewID>` | `--av <avID>` (required) `--block <blockID>` (required) `--view <viewID>` (required) `--name <name>` `--icon <string>` (empty string clears) `--desc <string>` (empty string clears, omission preserves) | Update view name, icon or description |
| `view visibility-set --av <avID> --block <blockID> --view-ids <json>` | `--av <avID>` (required) `--block <blockID>` (required) `--view-ids <json>` (required, `-` for stdin; complete visible view ID list, keep at least one) | Replace the visible views on one database block |

> View setting changes (`filters-set`, `sorts-set`, `group-set`, `layout-set`) require the `--revision` returned by `view get`. Copy unchanged nodes from `view get` output when replacing filters/sorts.

### Example
```bash
# Update a cell value (--value accepts JSON; format depends on key type)
siyuan database item update --av <avID> --key <keyID> --item <itemID> --value '"updated text"' -w /path

# Add a row bound to an existing block
siyuan database item add --av <avID> --block <blockID> -w /path
```

---

## dailynote — Daily Note Operations

```
siyuan dailynote [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `create --notebook <id>` | | Create today's daily note |
| `append --notebook <id> [--data <md>\|--file <path>]` | `--data` `--file` (`-` for stdin) | Append block to today's daily note |
| `prepend --notebook <id> [--data <md>\|--file <path>]` | `--data` `--file` (`-` for stdin) | Prepend block to today's daily note |

---

## file — Workspace File Operations

```
siyuan file [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list <path>` | `--limit <int>` (maximum entries; nonpositive for unlimited) | List directory contents |
| `read <path>` | `--with-metadata` (read UTF-8 text with revision and byte range) `--line-limit <int>` (default 200, for `--with-metadata`) `--offset <int>` (first line, 1-based, negative from end) `--limit <int>` (maximum lines, plain text read) `--byte-offset <int>` (start byte for `--with-metadata`) `--expected-revision <sha256>` (revision from a previous `--with-metadata` read) | Read file content |
| `write <path>` | `--file <src>` (default: stdin) `--expected-revision <sha256>` (replace text only at this revision) `--if-absent` (create a UTF-8 text file only if absent) | Write file content (stdin or --file) |
| `edit <path>` | `--edits <json>` (required, `-` for stdin; 1-128 exact replacements against the original file) `--expected-revision <sha256>` (required; raw whole-file SHA256 from `file read --with-metadata`) | Apply exact replacements using the revision from `file read --with-metadata` |
| `copy <src> <dst>` | | Copy file or directory |
| `rename <old> <new>` | | Rename or move file |
| `delete <path>` | | Delete file or directory |
| `find <path>` | `--include <glob>` `--limit <int>` (default: 200; 0 or negative = unlimited) | Find files under a path |
| `grep --pattern <regex> --path <path>` | `--pattern <regex>` `--path <path>` `--context <int>` `--include <glob>` `--limit <int>` (default: 200; 0 or negative = unlimited) | Search file contents with regex |
| `stat <path>` | | Show file or directory info |

---

## inbox — Manage Cloud Inbox

```
siyuan inbox [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `-p, --page <int>` (default: 1) | List cloud inbox shorthands |
| `get --id <id>` | `--id <id>` (required) | Get a cloud inbox shorthand with full markdown |
| `convert --ids <ids> --notebook <id>` | `--ids <id1,id2,...>` (required) `--notebook <id>` (required) `--path <hPath>` (default: `/`, the notebook root) `--remove-after` (default: true) | Convert cloud inbox shorthands into local documents |

---

## outline — Document Outline

```
siyuan outline [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `get --id <id>` | `--id <id>` | Get document outline (heading tree) |

---

## system — System Information

```
siyuan system [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `current-time` | | Show current server time |
| `fonts` | `--lang <lang>` (font display name language, BCP 47 or legacy SiYuan language code; default: `en`) | List system fonts as JSON without opening a workspace |
| `version` | | Show kernel version |
| `workspace` | | Show current workspace, version and container |

---

## template — Manage Templates

```
siyuan template [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `search [keyword]` | | Search templates (empty keyword lists all) |
| `get --path <path>` | `--path <path>` | Read template content (JSON includes the revision) |
| `create --name <name>` | `--name <name>` `--data <md>` `--file <path>` (`-` for stdin) `--overwrite` | Create a template from markdown content |
| `update --path <path>` | `--path <path>` `--revision <string>` (required, from `template get --format json`) `--data <md>` `--file <path>` (`-` for stdin) | Update an existing template using the revision from `template get --format json` |
| `save-as --id <id> --name <name>` | `--id <id>` `--name <name>` `--overwrite` | Save a document as a template |
| `render --path <path> --id <id>` | `--path <path>` `--id <id>` | Render a template against a block (preview) |
| `remove --path <path>` | `--path <path>` | Remove a template |

> `--path` accepts absolute path or path relative to `data/templates/` in the workspace.

---

## bazaar — Manage Bazaar Packages

```
siyuan bazaar [command] -w <path>
```

> Plugins can execute third-party code. Common flags: `--frontend <client>` (target client: `desktop` | `desktop-window` | `mobile` | `browser-desktop` | `browser-mobile`; required for `install`, `install-local`, `update`, `update-all` and `enable`), `--pkg-type <type>` (`plugins` | `widgets` | `themes` | `icons` | `templates`; required except for `updates`, `update-all`, local installation), `--package-name <name>` (exact package name for readme/install/uninstall/update/enable/disable).

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `--frontend` `--pkg-type` (required) `--keyword <string>` `--limit <int>` (default 20, range 1-50) `--offset <int>` | Search the public Bazaar |
| `installed` | `--frontend` `--pkg-type` (required) `--keyword` `--limit` `--offset` `--enabled` (installed plugins only) | List installed packages |
| `readme` | `--frontend` `--pkg-type` (required) `--package-name` (required) | Show a package README |
| `install` | `--frontend` (required) `--pkg-type` (required) `--package-name` (required) | Install a package |
| `install-local` | `--frontend` (required) `--path <zip>` (required, workspace-relative ZIP, do not unzip first) `--overwrite` `--expected-package-hash <sha256>` `--expected-installed-revision <string>` (hash/revision required for managed artifacts) | Install a local ZIP |
| `uninstall` | `--frontend` `--pkg-type` (required) `--package-name` (required) | Uninstall a package |
| `update` | `--frontend` (required) `--pkg-type` (required) `--package-name` (required) | Update a package |
| `update-all` | `--frontend` (required) `--packages <json>` (required, `-` for stdin; explicit targets from `updates`) | Update exact package revisions returned by updates |
| `updates` | `--frontend` `--pkg-type` `--keyword` `--limit` `--offset` | Check for available updates |
| `enable` | `--frontend` (required) `--pkg-type` (required) `--package-name` (required) | Enable a plugin |
| `disable` | `--frontend` `--pkg-type` (required) `--package-name` (required) | Disable a plugin |

---

## flashcard — Manage Flashcards and Review Sets

```
siyuan flashcard [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list-review-sets` | `--limit <int>` (default 30, range 1-100) `--offset <int>` | List flashcard review sets with their IDs and names |
| `get-review-set --review-set <id>` | `--review-set <id>` (required) `--limit <int>` `--offset <int>` | Get a review set and a page of its cards |
| `get-stats` | `--days <int>` (default 30, range 1-365) `--review-set <id>` (optional) | Get flashcard counts, review history and the next 30 days of scheduled reviews |
| `query-cards` | `--text <string>` (match text in card source) `--card <id>` (exact flashcard ID) `--notebook <id>` (source notebook ID) `--limit <int>` `--offset <int>` | Search flashcards and return source block IDs, titles and review state |
| `add-cards --review-set <id> --cards <json>` | `--review-set <id>` (required) `--cards <json>` (required, `-` for stdin; 1-30 forward flashcards) `--operation <string>` (required, unique retry identifier, up to 128 bytes) | Create 1-30 forward flashcards in an existing review set (plain-text Q&A stored as blocks in the AI Flashcards notebook; identical Q&A pairs reuse their card) |
| `update-card --card <id> --action <action>` | `--card <id>` (required) `--action <suspend\|resume\|setFlag\|setPriority>` (required) `--flag <int>` (0-7, 0 clears, for setFlag) `--priority <string>` (exam/learning/retaining/paused/unset, for setPriority) `--changed-at <int>` (required, Unix ms) `--operation <string>` (required) | Update a card's flag, priority or suspension status (edit Q&A via source blocks) |
| `remove-cards --card-ids <json>` | `--card-ids <json>` (required, `-` for stdin; up to 30 flashcard IDs) `--changed-at <int>` (required, Unix ms) `--operation <string>` (required) | Soft-delete up to 30 flashcards, retaining source blocks and review history |

---

## http-request — Send HTTP Requests

```
siyuan http-request <method> -w <path>
```

### Subcommands
`get`, `post`, `put`, `patch`, `delete`

### Flags (shared by all methods)
| Flag | Description |
|------|-------------|
| `--url <string>` | The request URL (must start with `http://` or `https://`) (required) |
| `--headers <json>` | Optional request headers as a JSON object (`-` for stdin), e.g. `{"Authorization":"Bearer ...", "Content-Type":"application/json"}`. Values must be strings, numbers or booleans; null, arrays and nested objects reject the request |
| `--body <string>` | Optional request body for post/put/patch (`-` for stdin) |

---

## image — Document Images

```
siyuan image [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list --document <id>` | `--document <id>` (required, document or descendant block ID) | List local images referenced by a document |
| `analyze --document <id> --asset-path <path>` | `--document <id>` (required) `--asset-path <path>` (required, local `assets/...` path from `list`) `--detail <auto\|low\|high>` (default auto) | Prepare an image for analysis and return base64 data without calling a model |
| `generate --document <id> --prompt <text>` | `--document <id>` (required) `--prompt <text>` (required, `-` for stdin) `--size <string>` (e.g. 1024x1024) `--quality <string>` `--output-format <png\|jpeg\|webp>` | Generate an asset using the configured image provider (may incur charges) |

---

## pdf — Images Embedded in Referenced PDFs

```
siyuan pdf [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list --document <id> --path <pdf>` | `--document <id>` (required, source document or descendant block referencing the PDF) `--path <path>` (required, local `assets/...` PDF path) `--pages <json>` (1-based page list, `-` for stdin; omitted = all pages) `--limit <int>` (default 20, 1-100) `--offset <int>` `--revision <string>` (required for paginated continuation) | List embedded images and the PDF revision |
| `preview` | `--document <id>` `--path <path>` `--revision <string>` (all required) `--page <int>` (required, 1-based page from list) `--object <int>` (required, image object number from list) | Return a selected image as base64 data |
| `extract --document <id> --path <path> --revision <string> --id <id> --images <json>` | `--document <id>` `--path <path>` `--revision <string>` `--id <id>` (target document or descendant block) `--images <json>` (1-20 selections from list, `-` for stdin; all required) | Save selected images to the target document's notebook |

---

## skill — Manage Workspace Skills

```
siyuan skill [command] -w <path>
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `list` | `--source <builtin>` (omit for existing workspace/user resolution) | List skills |
| `load --name <name>` | `--name <name>` (required; `<skill-name>` for instructions, `<skill-name>/<relative-resource-path>` for a bundled text resource) | Read a skill or bundled resource |
| `install --url <url>` | `--url <url>` (required; `owner/repo` shorthand, full GitHub URL, raw SKILL.md URL, or release zip URL) | Install a skill from a URL or GitHub repository |
| `save --name <name> --content <string>` | `--name <name>` (required) `--content <string>` (required, full SKILL.md with YAML frontmatter, `-` for stdin) | Save a workspace skill |
| `status --name <name>` | `--name <name>` (required, exact workspace directory name from `list`); returns changed file paths when a file baseline is available | Compare a skill with its installation digest |
| `rename --name <name> --new-name <new>` | `--name <name>` (required) `--new-name <new>` (required) | Rename a workspace skill |
| `remove --name <name>` | `--name <name>` (required) | Remove a workspace skill |
| `check-update` | `--name <name>` (optional; omit to check all GitHub installations) | Check tracked installations for GitHub updates |

---

## unzip — Extract a ZIP Archive Inside the Workspace

```
siyuan unzip --zip-path <path> --dest-path <dir> -w <path>
```

### Flags
| Flag | Description |
|------|-------------|
| `--zip-path <path>` | Workspace-relative path to the `.zip` file to extract (required) |
| `--dest-path <dir>` | Workspace-relative destination directory to extract into (required) |

---

## web — Configured Web Providers

```
siyuan web [command] -w <path>
```

> External requests may incur charges.

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `fetch --url <url>` | `--url <url>` (required, must start with `http://` or `https://`) `--content-format <markdown\|text>` (default `markdown`) | Fetch a page as Markdown or text |
| `search --query <string>` | `--query <string>` (required, search keywords) | Search the web |

---

## serve — Start Kernel HTTP Server

```
siyuan serve [flags]
```

Starts the SiYuan kernel HTTP server. All serving-related options below are passed to the kernel boot.

### Flags
| Flag | Description |
|------|-------------|
| `-w, --workspace <path>` | Workspace path (optional, defaults to default workspace if not specified) |
| `--accessAuthCode <string>` | Access auth code |
| `--attach-ui` | Attach kernel lifecycle to desktop UI process (used by Electron) |
| `--enable-pprof` | Register unauthenticated /debug/pprof/ endpoints exposing process memory dumps (dev only, never enable on a network-exposed instance) |
| `--fixed-port` | Enable the extra port 6806 proxy for browser extensions (does not change `--port`) (default: true) |
| `--lang <string>` | Language: ar/de/en/es/fr/he/hi/id/it/ja/ko/nl/pl/pt-BR/ru/sk/sr/sv/th/tr/uk/zh-CN/zh-TW |
| `--mode <string>` | Run mode: dev/prod (non-prod values must not be used on network-exposed instances) (default "prod") |
| `--port <string>` | Port of the HTTP server (default "0" = auto) |
| `--readonly <string>` | Read-only mode (default "false") |
| `--ssl` | Enable HTTPS and WSS |
| `--safe-mode` | Boot in safe mode |
| `--wd <string>` | Working directory of SiYuan (defaults to the installed SiYuan resources directory) |

> **Note:** `serve` does not require `-w` flag; it starts the kernel which then loads the workspace.

---

## completion — Generate Shell Completion

```
siyuan completion [command]
```

### Subcommands
| Command | Flags | Description |
|---------|-------|-------------|
| `bash` | `--no-descriptions` | Generate the autocompletion script for bash |
| `fish` | `--no-descriptions` | Generate the autocompletion script for fish |
| `powershell` | `--no-descriptions` | Generate the autocompletion script for powershell |
| `zsh` | `--no-descriptions` | Generate the autocompletion script for zsh |

Generate the autocompletion script for the specified shell. `--no-descriptions` disables completion descriptions in the generated script.
