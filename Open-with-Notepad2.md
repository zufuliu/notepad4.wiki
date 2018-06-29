# Add "Open with Notepad2" to Windows Explorer's Context Menu

Please edit Notepad2.reg with Notepad2 or other Editor, change the path for Notepad2.exe in last line. please note that directories is spited by double backslash.
```
[HKEY_CLASSES_ROOT\*\shell\Notepad2\command]
@="D:\\Tools\\Notepad2\\Notepad2.exe \"%1\""
```