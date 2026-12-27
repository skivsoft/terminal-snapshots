# Terminal Snapshots

Reference terminal captures of FAR Manager on Windows, covering startup, drive menus, and the directory tree. Each capture is available as an `.ansi` terminal snapshot and a `.png` preview.

## Folder structure

```text
far-manager/
├── manifest.json     FAR Manager build, Windows runner, and capture workflow
├── scenarios/        JSON scripts defining keystrokes, waits, and capture points
│   ├── 48x9/         Startup
│   └── 120x30/       Startup, drive menus, and directory tree
└── snapshots/        ANSI captures and PNG previews
    ├── 48x9/
    └── 120x30/
```

Folder names give the terminal size in columns × rows.
