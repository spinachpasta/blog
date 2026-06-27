# Personal Notes on Configuring Windows in 2025

February 20, 2025

Following procedures worked fine in Feb. 2025 in my Dell Inspiron laptop.

## OOBE/BypassNRO: Setup without Microsoft Account in 2025.

1. In the FIRST SCREEN, Shift+F10 to open command prompt
2. Run oobe\bypassnro

Reference: "does oobe/bypassnro still work", bluetones69, https://www.reddit.com/r/WindowsHelp/comments/1hw4jnz/does_oobebypassnro_still_work/

## Disable Bing Search in Start Menu

Edit following registry keys to DWORD:0 in regedit.
I had to make new ones because they did not exist.
They took effect immediately after all keys are set even without reboot.

Under HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Search

- BingSearchEnabled
- AllowSearchToUseLocation
- CortanaConsent

Reference: (Deleted), https://answers.microsoft.com/en-us/windows/forum/all/how-to-turn-off-web-searching-when-i-use-the-start/bd7960ab-635a-4965-9677-4cdb7f164664

## Disable Search and Widget in Task Bar
Available in Settings -> Personalization -> (Bottom of the list. May require scrolling.)

Disable Unnecessary Startup Apps from:

1. Settings -> Apps -> Startup
2. Task Manager

## Hide Recent files in Start Menu
Settings->Personalization->Start

Reference: "Hide Recent Files in the Start Menu | Simple Windows 11 Guide", TroubleChute, https://www.youtube.com/watch?v=lzhXZQucQFA


## Disable Sticky Key Shortcut (Shift 5-times Popup
Settings->Keyboard->Sticky Keys
Set all toggle buttons to disabled

Reference: "Hardcore tip: Disable the Windows sticky keys shortcut", PM_Cheeseburgers, https://www.reddit.com/r/diablo4/comments/13rsmeg/hardcore_tip_disable_the_windows_sticky_keys/

