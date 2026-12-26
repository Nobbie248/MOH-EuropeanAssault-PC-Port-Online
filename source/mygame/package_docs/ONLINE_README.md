# Medal of Honor European Assault Online

This experimental Windows x64 build supports local split-screen and online matches for 2–4 people. See launcher/version.txt for the installed version.

1. Extract the entire ZIP into a writable games folder. Keep the launcher folder and its contents together.
2. Copy your own extracted USA Xbox game into game so that game/DEFAULT.XBE, game/EAGLRM.O and game/DATA are present.
3. Run Launcher.exe and press Play. Initial setup builds the online menus and maps locally.
4. Select Online and choose LAN or Dedicated. See [NETPLAY.md](NETPLAY.md) for hosting instructions. Use matching versions for players, servers and simulation workers.

The launcher checks runtime files before Play. If verification fails, check Windows Security and verify the downloaded archive against the published SHA-256. Re-extract a verified copy into a clean folder. Keep antivirus protection enabled.

Thanks to the upstream PC port contributors. See LICENSE.txt, NOTICE.txt and SOURCE.txt.
