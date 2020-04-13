# Add "Open with Notepad2" to Windows Explorer's Context Menu

Please edit *Notepad2.reg* with Notepad2 or other Editor, change the path for Notepad2.exe in last line. Please note that directories is spited by double backslash (`\\`).

```reg
[HKEY_CLASSES_ROOT\*\shell\Notepad2\command]
@="D:\\Tools\\Notepad2\\Notepad2.exe \"%1\""
```

Registry to add "Open with Notepad2" to Windows Explorer's context menu:

```reg
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\*\shell\Notepad2]
@="Open with Notepad2"

[HKEY_CLASSES_ROOT\*\shell\Notepad2\command]
@="D:\\Tools\\Notepad2\\Notepad2.exe \"%1\""
```


Registry to remove "Open with Notepad2" from Windows Explorer's context menu (prefix `HKEY` with dash/minus):

```reg
Windows Registry Editor Version 5.00

[-HKEY_CLASSES_ROOT\*\shell\Notepad2]
@="Open with Notepad2"

[-HKEY_CLASSES_ROOT\*\shell\Notepad2\command]
@="D:\\Tools\\Notepad2\\Notepad2.exe \"%1\""
```