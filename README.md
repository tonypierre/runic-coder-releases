# Runic Coder

Runic Coder is an online 2D isometric action RPG for 64-bit Windows where you compose spells from runes.

## Download and start the game

Follow these steps to download and launch the Windows client:

1. Open the [latest release page](https://github.com/tonypierre/runic-coder-releases/releases/latest).
2. Under **Assets**, download `RunicCoder.exe`.
3. Double-click `RunicCoder.exe` to start the game. The executable runs directly without an installer.
4. If Windows SmartScreen blocks the first launch, click **More info** and then click **Run anyway**.

## Create or sign in to a character

Character progress saves on the online server under your character name and password.

To create a new character, follow these steps:

1. Click **REGISTER NEW WEAVER** at the top of the main menu.
2. Use **<** and **>** to pick a starting skin.
3. Click the name box and enter a unique character name.
4. Enter a password of at least 4 characters, and enter the same password in the confirmation box.
5. Click **CREATE WEAVER & PLAY**.

To sign in to an existing character, keep the **LOGIN** tab selected, enter your character name and password, and click **LOGIN & PLAY**.

## Controls

Use these default controls during gameplay:

- Move your character with `W`, `A`, `S`, and `D`.
- Cast your four bound spells toward the cursor with left-click, `Q`, `E`, `R`, and `T`.
- Use belt consumables with `1`, `2`, `3`, and `4`.
- Interact with portals, shrines, stations, checkpoints, and supply caches with `F`.
- Open a personal town portal with `P`.
- Open the spell composer with `B` or `Tab`.
- Open your inventory and equipment with `I`.
- Open the rune grimoire with `G`, the quest log with `J`, the crafting workbench with `M`, the account stash with `H`, and the world waypoint map with `O`.
- Open chat with `Enter` and open the pause and audio menu with `Esc`.

## Verify the download

Each release includes a `SHA256SUMS.txt` file next to `RunicCoder.exe`. Run this command in PowerShell to compute the SHA-256 hash of your downloaded file and compare the output against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\RunicCoder.exe -Algorithm SHA256
```

## Troubleshoot connection issues

Check these common causes if the main menu shows a connection alert:

- If the server was idle, wait 20 seconds and click **LOGIN & PLAY** again after the server finishes starting.
- If login reports that no Weaver with that name exists, switch to **REGISTER NEW WEAVER** to create the character first.
- If login reports a client version mismatch, download the newest `RunicCoder.exe` from the [latest release page](https://github.com/tonypierre/runic-coder-releases/releases/latest).
