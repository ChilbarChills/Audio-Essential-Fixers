========================================================================
                          AUDIO ESSENTIALS FIXES
                                  v1.1.0
                              Made by Silvar
========================================================================

Welcome to Audio Essentials Fixes! This lightweight, standalone utility 
forces your microphone's volume back to 100% when active, and automatically 
fixes common audio loops/echo issues when screen sharing on Discord.

------------------------------------------------------------------------
                               CORE FEATURES
------------------------------------------------------------------------

1. ACTIVE ENFORCEMENT ONLY
   The program ONLY locks the volume of a microphone when it is actively 
   capturing audio (in use). When the microphone is idle (not recording), 
   the lock is suspended, allowing you to freely adjust the volume.

2. DISCORD SCREEN SHARE ECHO FIX
   Automates the muting of Discord application audio on selected virtual 
   microphones (e.g. SteelSeries Sonar) and speaker/playback devices.
   * Background monitor runs every 500ms to detect and mute Discord streams.
   * Instantly unmutes Discord on those devices when unchecked or when 
     exiting the application.
   * Persistence saves your preferred devices to the registry automatically.

3. INDIVIDUAL MICROPHONE TOGGLES (EXCLUSIONS)
   Beside each microphone in the list, there is a checkbox:
   [X] Checked/Toggled: The app will lock this mic at 100% when active.
   [ ] Unticked/Excluded: The app will completely ignore this mic, 
       allowing its volume to stay at whatever level you set.
   * Your selection is automatically saved and restored on startup.

4. INTERACTIVE VOLUME SLIDERS
   The volume progress bars inside the app double as interactive sliders. 
   When a microphone is idle or excluded from volume locking, you can 
   click and drag the bar to adjust its volume level directly.

5. DYNAMIC POLLING (ZERO PERFORMANCE IMPACT)
   The application runs with virtually 0% CPU and battery drain:
   * Idle Mode (no active mics): Checks only once per second (1000ms) 
     to let your CPU enter deep low-power sleep states.
   * Active Mode (mic in use): Instantly speeds up to real-time 
     enforcement (configurable from 50ms to 1000ms).

6. SYSTEM TRAY & RUN-AT-STARTUP
   * Minimize to Tray: Minimizing or closing the window hides it in 
     your system tray to keep your taskbar clean.
   * Start with Windows: A registry toggle to start the app minimized 
     when your PC boots.
   * Single-Instance Wake-up: If the app is hidden in the tray and you 
     try to open it again, it will wake up the running instance instead 
     of running multiple duplicates.

------------------------------------------------------------------------
                            HOW TO USE & HELP
------------------------------------------------------------------------

* Tray Icon Location:
  Windows hides new tray icons inside the hidden icons menu by default. 
  Click the "^" arrow next to your clock, find the microphone icon, and 
  drag it onto the taskbar to keep it always visible.

* Restore the App:
  Double-click the tray icon, right-click the tray icon and select "Show 
  Control Center", or simply launch the executable again.

* Fix Discord Screen Share Echo:
  - Check the "Fix Discord screen share echo" checkbox to enable the monitor.
  - "Select Mic only" (Microphone): Choose your virtual mic/mixer device.
  - "Select Speaker to Mute": Choose your physical speakers/audio output.
  - Note: These choices are saved in real-time, and will automatically unmute
    Discord on the devices when disabled or closed.

* Settings Options:
  - "Enforce volume on all active microphones":
    When checked, all active mics are locked. When unchecked, only your 
    primary Windows default mic is locked.
  - "Enforcement interval":
    Sets how fast the app corrects volume when active (recommended: 200ms).

------------------------------------------------------------------------
                           TECHNICAL SPECIFICATIONS
------------------------------------------------------------------------
- Binary Type: Standalone, single-file native Windows executable (~830 KB).
- Dependencies: Standard .NET Framework 4.0/4.8 (built-in on Windows 10/11).
- RAM usage: ~25-35 MB.
- CPU usage: ~0.00% (Idle) / ~0.01% (Active).
========================================================================
