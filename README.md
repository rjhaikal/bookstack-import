# bookstack-import

Imports a directory of markdown files to Bookstack

This was created to allow an automated migration from a folder of Markdown-Documents to BookStack. In our case the source-files were created by the excellent [theohbrothers/ConvertOneNote2MarkDown](https://github.com/theohbrothers/ConvertOneNote2MarkDown) from a OneNote notebook.

## Running a migration

To run a migration the following environment variables are needed:

```bash
export BOOKSTACK_URL=http://127.0.0.1
export BOOKSTACK_TOKEN_ID=
export BOOKSTACK_TOKEN_SECRET=
export BOOKSTACK_IMPORT_PATH=./

./bookstack-import
```

## Import Modes

This tool supports two import modes:

### Folder Mode (default)

The default mode expects a folder structure like `Book/Chapter/Page.md`.

```bash
export BOOKSTACK_IMPORT_MODE=folder
```

### Notion Mode

Use this mode to import Notion exports. The folder name becomes the book name, subfolders become chapters, and markdown files become pages.

```bash
export BOOKSTACK_IMPORT_MODE=notion
export BOOKSTACK_BOOK_NAME="My Book"  # Optional, defaults to folder name
```

**Notion mode features:**
- Automatically removes Notion's UUID suffix from page names
- Files in root folder are placed in a "General" chapter
- Subfolders become chapters
- Removes YAML frontmatter if present
- Handles URL-encoded paths and special characters

## Limitations

Since Bookstack is limited to four hierarchy levels (shelves, books, chapters and pages) a 1:1 migration is not possible. We decided not to import shelves and start at books for the import.

| Source file  | Imported as |
|--------------|-------------|
| Introduction.md | Book: Introduction |
| More/Test.md | Chapter "Test" in Book "More" |
