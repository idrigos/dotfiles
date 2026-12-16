# Setting up a new machine

What to install and wire up on a fresh macOS or Windows box so it matches the others. Config for
each tool lives in this repo; the per-tool READMEs say where to point the stub files.

## Both platforms

| Tool | What for | macOS | Windows |
|------|----------|-------|---------|
| Alacritty | terminal; config in [`alacritty/`](alacritty) | `brew install --cask alacritty` | `winget install Alacritty.Alacritty` |
| Raycast | launcher; script commands in [`raycast/`](raycast) | `brew install --cask raycast` | Microsoft Store (`winget install 9PFXXSHC64H3 --source msstore`) |
| linecast | terminal weather/moon/sky/tides/radar; see [`raycast/README.md`](raycast/README.md) | `pipx install linecast` | `uv tool install linecast` |
| yazi | terminal file manager | `brew install yazi` | `winget install sxyazi.yazi` |
| MEGA | cloud storage going forward: desktop sync client + `mega-*` CLI | `brew install --cask megasync megacmd-app` | `winget install Mega.MEGASync`; MEGAcmd is not in winget, download `MEGAcmdSetup64.exe` from mega.nz |
| Neovim + LazyVim | editor; [`nvim/`](nvim) is a LazyVim config, lazy.nvim bootstraps itself on first launch | `brew install neovim` | `winget install Neovim.Neovim` |
| lazygit | git TUI (also LazyVim's `<leader>gg`) | `brew install lazygit` | `winget install JesseDuffield.lazygit` |
| Dia | daily browser (The Browser Company) | `brew install --cask thebrowsercompany-dia` | not in winget; download from diabrowser.com |
| Spotify | | `brew install --cask spotify` | `winget install Spotify.Spotify` |
| Git, gh, ripgrep, fd, jq | dev basics | `brew install git gh ripgrep fd jq` | `winget install Git.Git GitHub.cli BurntSushi.ripgrep.MSVC sharkdp.fd jqlang.jq` |
| Node LTS, pnpm, Python 3.13, uv, Rust | runtimes | `brew install node pnpm python@3.13 uv rustup` | `winget install OpenJS.NodeJS.LTS pnpm.pnpm Python.Python.3.13 astral-sh.uv Rustlang.Rustup` |

yazi's optional helpers (previews, jumping): `fzf`, `zoxide`, 7-Zip, ImageMagick, ffmpeg, poppler.
On Windows: `winget install junegunn.fzf ajeetdsouza.zoxide 7zip.7zip ImageMagick.ImageMagick`
(`Gyan.FFmpeg` and `oschwartz10612.Poppler` if video/PDF previews are wanted).

After installing: register the Raycast script folder, point Alacritty at the shared config, and
sign in to MEGA. Each tool's README has the exact steps.

## macOS only

| Tool | What for | Install |
|------|----------|---------|
| MacShot | screenshots + screen recording (the open-source `sw33tLie/macshot`) | `brew install --cask macshot` |
| Gifox | GIF capture (licence already bought) | `brew install --cask gifox`, then sign in to the licence |
| kitty | older terminal, config in [`kitty/`](kitty) | `brew install --cask kitty` |
| sketchybar, aerospace | menu bar and tiling WM; config in [`sketchybar/`](sketchybar) | `brew install FelixKratz/formulae/sketchybar nikitabobko/tap/aerospace` |
| tmux, zsh config | [`tmux/`](tmux), [`zsh/`](zsh) | `brew install tmux` |

## Windows only

| Tool | What for | Install |
|------|----------|---------|
| Winshot | screenshots + MP4/GIF screen recording (Windows port of MacShot, covers Gifox too) | installer from `github.com/neoyarus/Winshot/releases`; registers its own autostart |
| OneCommander | Finder-like file manager (Miller columns); free for home use, needs .NET 10 desktop runtime | `winget install MilosParipovic.OneCommander` |
| PowerShell 7 | shell Alacritty launches | `winget install Microsoft.PowerShell` |
| PowerToys | Light Switch (auto dark/light theme at sunset), FancyZones, Peek, PowerRename | Microsoft Store (`winget install Microsoft.PowerToys`) |
| HWiNFO64 | hardware sensors and CSV logging | `winget install REALiX.HWiNFO` |
| MSI Afterburner + RTSS | GPU power/clock limits, OSD, frame cap | `winget install Guru3D.Afterburner Guru3D.RTSS` |
| OCCT | stress tests | `winget install OCBase.OCCT.Personal` |
| WinDbg | reading LiveKernelReports / WER dumps | `winget install Microsoft.WinDbg` |
| Chrome | only for the Claude in Chrome extension | `winget install Google.Chrome`; Startup shortcut launches Chrome minimized |

### Windows notes

- Use `py` / `python3.13`; bare `python` can hit the Microsoft Store stub.
- Set `pull.rebase=true` and `init.defaultBranch=main`; `gh auth login` for HTTPS via Git Credential
  Manager. No SSH keys.
- Enable long paths: `Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem LongPathsEnabled 1`
  (admin).
- Not installed by choice: Docker, WSL, VS Code.

## Personal, as needed

Not part of a working setup; install when the machine is also for chat and games.

| App | macOS | Windows |
|-----|-------|---------|
| Discord | `brew install --cask discord` | `winget install Discord.Discord` |
| Telegram | `brew install --cask telegram` | `winget install Telegram.TelegramDesktop` |
| Steam | `brew install --cask steam` | `winget install Valve.Steam` |
| Battle.net | `brew install --cask battle-net` | `winget install Blizzard.BattleNet` |

## World of Warcraft (Windows)

Addons for the WoW Forever client (`C:\Program Files (x86)\World of Warcraft\_forever_\Interface\AddOns`),
installed with WowUp-CF (`winget install WowUp.CF`). Sub-modules in brackets come with the addon.

- All The Things
- Auctionator
- Bagnon (BagBrother, Bagnon Bank, Bagnon Config, Bagnon Guild Bank)
- Better Fishing
- Class Codex
- DungeonJournal (folder `ForeverDungeonJournal`)
- EllesmereUI, core plus modules: Action Bars, AuraBuff Reminders, Bags, Blizzard Skins+, Chat, Cooldown
  Manager, Damage Meters, DataBars, Forever Essentials, Friends, Group Finder, Locales, Minimap, Mythic+
  Tools, Nameplates, Options, Quality of Life, Quest Tracker, Quickdraw, Raid & Party Frames, Resource
  Bars, Unit Frames
- ExplorersMap
- Gargul (Gargul Item Data)
- ItemActions: own addon, built from `C:\Users\marti\repos\ItemActions`, not on any addon site
- Masque
- Murgle
- OpenMap
- Pawn
- Questie (QuestieDB, QuestieTrace)
- RatingBuster (needs StatLogic)
- RCLootCouncil
- Spoken (Bosses, Places, Quests, Readables, Contributions, Spoken: English) plus the audio packs: Bosses,
  Places, Quests All, Quests Alliance, Quests Horde, Quests Shared, Gossip, Readables. The audio packs are
  about 3.5 GB together.
- TellMeWhen (TellMeWhen Options)
- Total RP 3 (Total RP 3: Data)
- Warchive (Warchive Data, Warchive Sync)
- What Can I Train

Left out on purpose: AtlasLoot Forever, Scrap.

Settings live in `_forever_\WTF` (and `_retail_\WTF`). A zip of those folders is kept in the MEGA folder
(`WoW-WTF-backup-<date>.zip`); restoring WTF after installing the addons brings every setting back.
