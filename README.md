# WMMMouse

How it works:
- Tray icon: a single click or double-click opens Settings. The right-click menu has Options and Exit.
- Settings window: click a box, then press and release the keys you want. Whatever is held when you let go of the first key is saved. There are Clear buttons, Save/Cancel, and Close and Quit Application.
- Defaults: Ctrl+Alt locks horizontal, Ctrl+Shift locks vertical. Settings open automatically the first time it runs.
- Storage: settings are saved in the registry under HKCU\Software\WMMMouse, so no settings file sits next to the exe. Running the exe a second time does nothing (only one copy can run).
- Low overhead: it always watches the keyboard, but only watches the mouse while a lock combination is held. That means no extra work on mouse movement the rest of the time. Left and right Ctrl/Shift/Alt/Win count as the same key.

Limitations:
- Programs that read raw mouse input (many games, some 3D apps) see the actual hand movement even though the cursor stays locked.
- Like any program that isn't run as administrator, it can't lock the mouse over windows that are.
- Ctrl+Alt also acts as AltGr on some non-US keyboards, so typing those characters briefly triggers the lock. You can change the keys in Settings.
