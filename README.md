# ClearSpace

### A lightweight Windows cleaner built with Python and CustomTkinter

[![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Python](https://img.shields.io/badge/Language-Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![CustomTkinter](https://img.shields.io/badge/Interface-CustomTkinter-245C9C?style=flat-square)](https://github.com/TomSchimansky/CustomTkinter)

ClearSpace is a graphical Windows utility that previews and cleans temporary
and custom folders while protecting common Windows system locations.

> [!WARNING]
> Permanent deletion cannot be undone. Choose **Move to Recycle Bin** unless
> you intentionally want files removed without Recycle Bin recovery.

## Features

- Select built-in temporary folders or add custom folders.
- Preview files, estimated reclaimable size, and inaccessible items.
- Perform a fresh filesystem scan immediately before cleanup.
- Move items to the Recycle Bin or delete them permanently.
- Skip symbolic links and reparse points instead of following them.
- Cancel cleanup after the currently running filesystem operation.
- View, filter, copy, or save a report for the latest cleanup.
- Request Windows administrator privileges through UAC when needed.
- Save custom paths and cleanup activity in local JSON files.

## Default locations

- `C:\Windows\Prefetch`
- `C:\Windows\Temp`
- The current user's Local AppData temporary directory

Custom folders can be added or removed from the interface. Protected locations
such as drive roots, Windows system directories, and the user profile are rejected.

## Requirements

- Windows
- Python 3.10 or newer
- CustomTkinter
- `send2trash`, for Recycle Bin mode

Tkinter is normally included with the standard Windows Python installation.

## Installation

```powershell
python -m pip install customtkinter send2trash
python os_cleaner.py
```

The application checks for administrator privileges and asks Windows to relaunch
through UAC when elevation is available. It can still open in standard mode.

## Usage

1. Select one or more folders.
2. Choose **Preview cleanup**.
3. Review the preview and close it when finished.
4. Choose **Move to Recycle Bin** or **Delete permanently**.
5. Use **Cancel cleanup** if you need to stop an active operation.
6. Open **View last report** to inspect deleted and skipped items.

`Ctrl+P` starts a preview and `Escape` closes a preview or cancels cleanup.
A locked or inaccessible item may be skipped. Files can change after preview.

## Local files

| File | Purpose |
| --- | --- |
| `custom_directories.json` | Stores custom cleanup locations. |
| `logs.json` | Stores application, preview, cleanup, and error events. |

Both files are stored beside the Python source files and use atomic writes.

## Project files

- `os_cleaner.py` launches the application.
- `cleaner.py` performs scanning, validation, cleanup, and logging.
- `ui.py` provides the CustomTkinter interface.
- `requirements.md` contains a short dependency and launch guide.
- `diagram organisation.md` contains earlier project planning notes.

## Disclaimer

Use custom folders carefully. Preview is read-only, but cleanup removes items
from the selected folders, and permanent mode does not use the Recycle Bin.

## License

ClearSpace is a personal project created for learning and experimentation.
