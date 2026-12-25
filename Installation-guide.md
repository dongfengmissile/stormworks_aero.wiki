Download the required files from [Releases](https://github.com/dongfengmissile/stormworks_aero/releases/latest).

<table align="right">
  <tr>
    <td align="center">
      <img width="210" src="images/proxy-folder.png" alt="Stormworks folder"><br>
      <sub><i>Stormworks folder should look like this</i></sub>
    </td>
  </tr>
</table>

### Proxy mod loader

Use this if you want to launch Stormworks directly, without a launcher in the way.

1. Download the [proxy mod loader](https://github.com/dongfengmissile/stormworks_proxy_mod_loader/releases/latest) and place dbghelp.dll in your Stormworks folder.
2. Download aero.dll and/or mechanisms.dll from Releases and copy them into the mods folder. If you don't have a mods folder simply launch the game first or create one yourself.
3. Launch Stormworks normally. If you're on Linux you need to add `WINEDLLOVERRIDES="dbghelp=n,b" %command%` to your launch options.

### SWML

SWML compatibility has had limited testing. If you run into a conflict with another mod, report the enabled mods and their versions along with the log files listed at the bottom.

1. Install [SWML](https://swml.kivts.net/install).
2. Install it through the official community mods tab. Alternatively, if you want the latest additions/changes, open the launcher and click "Add mod" to manually import aero_swml.zip and/or mechanisms_swml.zip from [Releases](https://github.com/dongfengmissile/stormworks_aero/releases/latest).
3. Enable the mods and launch.

### Logs

If something isn't working, check the log files:
* **SWML:** `%LOCALAPPDATA%\swml\logs\mods\`
* **Proxy loader:** `<Stormworks>/UserData/logs/`
