# Requirements

Install the required packages:

```powershell
python -m pip install customtkinter
python -m pip install send2trash
```

`send2trash` is required for **Move to Recycle Bin** mode; it is optional only if you choose **Delete permanently**.
Without this library, Recycle Bin mode returns an error and does not remove items.

Start the application:

```powershell
python os_cleaner.py
```
