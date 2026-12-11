# Rblox-repo

Backup and history for my Roblox games. Studio is the source of truth; this repo holds copies of the scripts plus design notes (no Rojo).

## Layout
- `games/<game>/scripts/` – Luau script copies
- `games/<game>/notes/` – design, balance, monetization notes
- `shared/` – scripts reused across games

## Games
- **Find and Return Rebirth** – find an item, carry it home, repeat until rebirth
- **Launch Yourself for Eggs** – cannon to sky-island nests for eggs
- **Stairs Pit** – incremental stairs down a huge pit
- **+1 Water Level Escape** – click for height, rising water, rebirth

## Workflow
1. Copy changed scripts from Studio into the game's `scripts/` folder.
2. `git add . && git commit -m "what changed" && git push`

`.rbxl` / `.rbxlx` place files are git-ignored; keep those backed up separately.
