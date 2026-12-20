# AMS2 Custom Event Hub

Configure custom events and launch AUTOMOBILISTA2 with 1-click.

### Installation
Download and install the latest version from [here](https://github.com/dahas/AMS2CustomEventHub/releases/latest/download/AMS2CEHub-win-Setup.exe). 

### Updates
Available updates are installed automatically in the background when starting the app.

### Windows SmartScreen
This app has no code-signing certificate. Therefore Windows SmartScreen will likely show a warning when you install or run it for the first time. To run it anyway, click "More info" and then "Run anyway".

### Antivirus / Windows Defender False Positive:
The App uses the AMS2Broker to launch the game. Since the AMS2Broker uses DLL injection to communicate with AMS2 and is not digitally signed, antivirus software (including Windows Defender) may flag or quarantine Launcher.exe or PatcherAPI.dll as a false positive.

If files disappear or fail to launch:

Open Windows Security → Virus & threat protection → Protection history and restore the quarantined files.
Go to Manage settings → Exclusions and add the entire AMS2Broker folder as an exclusion.
