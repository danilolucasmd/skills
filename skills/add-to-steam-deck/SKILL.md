---
name: add-to-steam-deck
description: Install a game on the user's Steam Deck over SSH, add it to Steam, and set up its save backup in the DeckSync Decky plugin. Use when the user says "add this game to the Steam Deck", "add to steam deck", "install this on the deck", "put this game on my deck", "copy this game to the deck", or asks to set up a game's saves in DeckSync.
---

# Adding a game to the Steam Deck

The job has four parts, in this order: copy the game over, install it, add it to Steam, and register its saves in DeckSync. Finish all four unless the user says otherwise.

## Connecting

- The Deck is `deck@steamdeck.local` (SteamOS defaults). Check access first with `ssh -o BatchMode=yes -o ConnectTimeout=5 deck@steamdeck.local true`. If that fails, ask the user for the host or to set up key access; do not guess IPs.
- `sudo` on the Deck needs the user's password, so never run it yourself. When a step needs root, give the user a one-line `! ssh -t deck@steamdeck.local 'sudo ...'` to paste, and wait for it.
- Run everything else as `deck`. Games, saves and Steam shortcuts all belong to that user.

## Copying the files

- Put each game in its own folder under `/home/deck/Games/<Game>/`. Look at what is already there first and never overwrite an existing folder without asking.
- Copy with `tar -C <source parent> -czf - <folder> | ssh deck@steamdeck.local 'tar -C /home/deck/Games -xzf -'`. It works whether or not `rsync` exists on the local machine. Use `rsync -az` instead only when it is available on both ends and the copy is large or may be resumed.
- Verify after copying: list the folder on the Deck and compare file counts or sizes with the source.

## Installing

Work out what kind of game it is before doing anything, and tell the user which case it is.

- **Native Linux build or AppImage:** `chmod +x` the launcher. Run it once over SSH only if it can start headless; otherwise let the user launch it from Steam.
- **Windows build:** no install step on Linux. It runs through Proton once added to Steam. Tell the user to set a compatibility tool under the shortcut's Properties > Compatibility if Steam does not pick one.
- **Installer (`setup.exe`, `.sh`, `.run`, flatpak):** run it the way its docs say. Prefer an install that stays inside `/home/deck/Games/<Game>/`.
- **ROM or data for a port/emulator:** put it where that port or emulator expects it, and follow the port's build or extract step if it has one.

If any step needs root, use the `sudo` handoff above.

## Adding it to Steam

Use SteamOS's own tool while Steam is running, so nothing has to edit `shortcuts.vdf` behind Steam's back:

```sh
ssh deck@steamdeck.local 'steamos-add-to-steam "/home/deck/Games/<Game>/<launcher>"'
```

Then confirm the shortcut exists and read its app id, which DeckSync needs. Shortcuts live in binary VDF, so read them with:

```sh
ssh deck@steamdeck.local 'python3 - <<EOF
import glob, re, struct
for path in glob.glob("/home/deck/.local/share/Steam/userdata/*/config/shortcuts.vdf"):
    data = open(path, "rb").read()
    for match in re.finditer(rb"\x02appid\x00(.{4})\x01AppName\x00([^\x00]*)", data, re.S | re.I):
        print(struct.unpack("<I", match.group(1))[0], match.group(2).decode())
EOF'
```

Each line is the unsigned app id and the shortcut name. Ask the user to rename the shortcut in Steam if the name Steam gave it is not the game's real title, then read the name again.

## Finding the save folder

Find it, then confirm it with the user before registering anything. Look in this order:

1. The game's docs or the port's README.
2. The convention for native Linux games and ports: a folder named after the app, ignoring case, in `~/.local/share/`, `~/.config/`, or `~/.var/app/*/` for flatpaks. Inside it, prefer a `save/`, `saves/` or `savedata/` subfolder that holds files.
3. For Proton games: `/home/deck/.local/share/Steam/steamapps/compatdata/<app id>/pfx/drive_c/users/steamuser/`, under `AppData/Roaming`, `AppData/Local`, `AppData/LocalLow`, `Documents` and `Saved Games`, plus the game's own folder.
4. If none of that finds it, ask the user to launch the game, save once, and exit. Then list files changed since just before launch: `find /home/deck /run/media -xdev -newermt '<launch time>' -type f`. Ignore shader caches, logs and Steam's own files.

Choose the folder whose contents are the save itself, so that its contents become `save/` in Drive. If the game already has a folder in Drive, compare its `save/` listing with the local folder and pick the level that matches. One level off makes the first backup move every file in Drive into `history/`.

## Registering it in DeckSync

DeckSync keeps its config in `/home/deck/homebrew/settings/DeckSync/settings.json`. Each entry in `games` looks like:

```json
{"id": "<32 hex chars>", "app_id": <unsigned app id>, "name": "<Steam title>", "local_path": "<save folder>", "remote_path": "<Drive folder>", "last_sync": null}
```

Pick `remote_path` from the games already in the file:

- Take the parent folder of every existing `remote_path`.
- **One distinct parent:** use `<parent>/<Game folder name>` without asking. For example, if the only game is under `Saves/Game A`, the new one goes to `Saves/<Game folder name>`.
- **Several distinct parents:** ask the user which one to use with `AskUserQuestion`. List each parent as an option, and let them type another path via "Other".
- **No games yet:** ask where in Drive saves should live, and suggest `DeckSync`.
- Build the folder name from the Steam title the way DeckSync does: replace `:` and the spaces after it with ` - `, drop `\ / * ? " < > |`, and collapse spaces.

Before writing, respect the checks DeckSync enforces, so the entry does not fail on its first sync. The game is not already registered. No other entry's `remote_path` or `local_path` is equal to, inside, or above the new one. The Drive folder is empty, missing, or holds only `save/`, `history/` and `.decksync.json` (check with the user's rclone remote if they have one, or ask). If one of these fails, tell the user rather than working around it.

The running plugin keeps settings in memory and overwrites the file whenever it saves, so:

1. Back up the file to `settings.json.bak` on the Deck.
2. Add the entry with a small Python edit over SSH, generating `id` with `uuid.uuid4().hex` and keeping every other key as it is.
3. Immediately give the user `! ssh -t deck@steamdeck.local 'sudo systemctl restart plugin_loader'` to load it.
4. Ask the user to open DeckSync, check the game shows up with the right folders, and press **Sync** once. A first sync into an existing Drive folder trims its `history/` to the configured size.

## Reporting

Finish with where the game lives on the Deck, the Steam shortcut name, the save folder, and the Drive folder. Call out anything the user still has to do in Game Mode, such as picking a Proton version or the first sync.
