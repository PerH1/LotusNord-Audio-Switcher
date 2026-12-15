LotusNord Audio Switcher — A Windows app that automatically switches your microphone and audio output when joining or leaving Microsoft Teams meetings in Chrome.

UPDATE: Exit the old tray app first (Avsluta). Run Install.cmd. Reload the existing installed Chrome extension at chrome://extensions, then restart Chrome completely. Choose Auto in tray.
LotusNord Audio Switcher 0.3 - Windows 11 / Chrome
1. Extract the entire ZIP. Run Install.cmd as your normal Windows user.
2. In Chrome open chrome://extensions, turn on Developer mode, click Load unpacked.
3. Select %LOCALAPPDATA%\LotusNord\AudioSwitcher\extension (opened by installer).
4. Restart Chrome. In Teams device settings choose system default where offered.
5. Test joining and leaving a meeting, including muted microphone. Tray menu: Auto, Normal, Poly, Avsluta.
Normal: Fosi Audio BT30D PRO + Web Camera. Meeting: Poly Blackwire 8225 output/input. All three Windows default roles are set. No volume settings changed.
Detection is based on visible Teams prejoin and hang-up controls, not microphone activity. Teams UI changes can break detection. A lost heartbeat restores normal after 15 seconds; Chrome throttling can cause false restoration. Explicitly pinned app devices may ignore Windows defaults. User reported successful testing on Windows 11 after restarting Chrome on 2026-12-15. Local HTTP listener may fail due to Windows URL permissions; errors are shown. Log: %LOCALAPPDATA%\LotusNord\AudioSwitcher\switcher.log.
Uninstall: exit tray app, remove Chrome extension, delete LotusNord Audio Switcher.lnk from shell:startup and delete %LOCALAPPDATA%\LotusNord\AudioSwitcher.

Version 0.3: Corrected IMMDeviceCollection IID (E_NOINTERFACE).
