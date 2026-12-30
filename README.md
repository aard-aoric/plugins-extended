# plugins-extended

Bug-fixed and improved copies of community MUSHclient plugins for [Aardwolf](https://www.aardwolf.com).
They also run in [MUSHclient](https://github.com/nickgammon/mushclient) as drop-in replacements:
put the files in `MUSHclient/worlds/plugins/` over the old ones and reload the plugin.

| Plugin | Original author | What changed |
|---|---|---|
| `Aardwolf_Clock.xml` | Crowley, with help from Fiendish | Redrew its whole window 4 times a second, a big share of client lag. Now redraws only when needed, default once a second; `aardclock rate <0.25-5>` sets it. 5.05: keeps a bigger size you drag it to (it snapped back at every load), the face centred |
| `Aardwolf_Consider_Miniwin.lua` (+ the unchanged `.xml`) | Blainer | Right-click on the title bar now opens its Bring to Front / Send to Back menu (it never did), plus Change Font... (saved per client; for systems without the Dina font); `consider all` no longer repeats on every state change or several times for one event; a consider the game dropped (a failed `run` flushes the command queue) no longer stops every later one |
| `Galabans_Moons.xml` | Galaban, Szzilleriel | 1.3: "up in" was one tick short; moon rise/fall lines recalculate the conjunctions at once; alerts no longer wait for the next game line; a `Variable()` typo |
| `RNameToGMCP.xml` (RnameWithGMCP) | Crowley | 1.4, on his 1.1: every room you enter also goes to a `steps` tab of the chat window (time, room id you can click to walk back, name, area; shorter lines in a narrow window); `rntab` makes the tab. `roomids` / `roomarea` could not be switched back on after a reload; they can now |

Our edits are marked in the files (`aard-aoric+` comments, or a note in the header).

## Credit and permission

These plugins belong to their original authors; only the changes are ours, and you are free to use them
the same way the originals are shared in the Aardwolf community. If you are one of the authors and would
like a plugin changed or taken down, please open an issue.
