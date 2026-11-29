<p align="center"><img src="assets/wslim.svg?v=1.1.3" width="112" alt="wslim icon"></p>

# wslim

<p align="center">
  <a href="https://github.com/4riful/wslim/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/4riful/wslim?cacheSeconds=300&v=122"></a>
  <a href="https://github.com/4riful/wslim/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/4riful/wslim/total?cacheSeconds=300&v=122"></a>
  <img alt="Windows Home supported" src="https://img.shields.io/badge/Windows%20Home-supported-0d9488">
  <img alt="Size" src="https://img.shields.io/badge/size-189%20KB-0d9488">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/github/license/4riful/wslim"></a>
</p>

wslim is a small Windows app that looks inside your WSL distros for space that can safely be given back: package caches, build caches, old tool versions, old logs, Docker leftovers. It shows what it found, cleans what you tick, and then shrinks the WSL `.vhdx` disk files with `diskpart` so the space actually returns to your C: drive. It works with any WSL 2 distro (Ubuntu, Debian, Fedora, Arch, openSUSE, Alpine and others).

<p align="center"><img src="assets/demo.gif" width="760" alt="wslim scanning a distro and listing what can be cleaned"></p>

## Why it exists

A WSL 2 distro lives in a virtual disk file (`ext4.vhdx`). The file grows as Linux writes data, but it never shrinks
when you delete files inside Linux. After months of `npm install`, `pip install`, Docker builds and editor updates,
the file on your Windows drive can be tens of GB larger than what Linux actually stores.

Windows has no reliable automatic fix for this:

- **Windows Home cannot use `Optimize-VHD`.** The usual compaction command belongs to the Hyper-V PowerShell module,
  which exists only on Pro, Enterprise and Education with Hyper-V turned on.
- **WSL does not compact on its own.** Its sparse-disk mode (`sparseVhd`) is experimental, off by default, and was
  disabled for a while after reports of data corruption. A disk switched to sparse can also no longer be compacted.
- **Deleting files is not enough.** Space freed inside Linux stays inside the `.vhdx` until the file is compacted.
- **Not every cache is junk.** Some folders under `~/.cache` hold logins, tokens, local databases or downloaded AI
  models, so "delete all caches" scripts can do real damage.
- **WSL must be off to compact,** which kills running terminals, editors and containers if done without warning.

`diskpart` works on every Windows edition, including Home. wslim uses it, and asks before it stops WSL.

wslim started from exactly that: a developer machine where the WSL disk on C: had grown to **70 GB while Linux used
40 GB**. Getting the space back by hand meant knowing which caches are safe to delete (and which "caches" hold logins,
databases or models), cleaning them, shutting WSL down, and running `diskpart` as administrator. One wrong `rm -rf`
loses data; skipping the `diskpart` step frees nothing on Windows.

wslim does that whole job, with a rule catalog that knows the difference, and shows you everything before it touches
anything.

## How it works

![How wslim works](assets/how-it-works.png)

1. **Find**: reads the WSL list from the Windows registry: every distro and its `.vhdx` file. No setup.
2. **Scan**: pipes `src/agent.sh` (the rule catalog) into each distro over stdin, so nothing is installed inside Linux.
   It reports each finding with a tier, a size and the exact paths.
3. **Clean**: sends back the exact paths you ticked. A path is deleted only if it was in the scan, you ticked it,
   and the rule still matches it now. Then `fstrim` tells Windows which blocks are free.
4. **Shrink**: asks first, shuts WSL down, and compacts each disk with `diskpart` (`select vdisk` + `compact vdisk`)
   behind one UAC prompt. The disk is never attached to Windows. Before it starts, wslim checks that WSL is really
   stopped and that nothing holds the disk; afterwards it checks the disk is free again, then starts the distros
   that were running. This is the step that returns space to C:.

The diagram source is [docs/how-it-works.excalidraw](docs/how-it-works.excalidraw).

## What a shrink can and cannot give back

The disk file is always somewhat larger than what Linux reports as used: the ext4 journal (often 1 GB), inode tables
and partly filled disk blocks stay in the file whatever is done. wslim's estimate leaves that part out. After the
first successful shrink of a disk it remembers what was left over, so the next estimate is "about X" or
"compact, nothing to give back" instead of a number that can never be reached.

Distros can live on any drive (the Store default under `%LOCALAPPDATA%`, or wherever `wsl --import` or
`wsl --install --location` put them). wslim reads each location from the registry, shows the folder, how the distro
was installed, and the free space on that drive.

## How it decides

- **safe**: rebuilds itself on demand (download caches, build caches, old tool versions, old logs). Checked by default.
- **review**: can be rebuilt, but costs time or bandwidth, or you may still want it (Go modules, Maven, AI models, unused Docker images, old `node_modules`). Unchecked by default, with an explanation.
- **never touched**: your data. Docker named volumes, databases, project source, git data, `~/.config`, SSH/GPG keys, sessions and logins.

The full list of rules is in [docs/RULES.md](docs/RULES.md).

## Install

```powershell
scoop bucket add 4riful https://github.com/4riful/scoop-bucket; scoop install wslim
```

Or download from the [latest release](../../releases/latest):

| File | Size | What |
|---|---|---|
| `wslim.exe` | ~189 KB | The app |
| `wslim-cli.exe` | ~112 KB | The same engine without a window, for terminals and scripts |

- Windows 10 or 11 with WSL 2, any edition including Home.
- .NET Framework 4.8 is built into Windows; nothing else to install. No installer.
- No administrator rights, except the shrink step, which asks once through UAC.

> [!NOTE]
> Use v1.2.2 or later. Versions up to v1.1.3 were withdrawn because their shrink step could leave the WSL disk
> attached to Windows. If that happened to you: `wsl --shutdown`, then
> `Dismount-DiskImage -ImagePath "C:\path\to\ext4.vhdx"` in an elevated PowerShell (no data is lost).
> Full write-up: [incident report](WSLIM_COMPACTION_INCIDENT_REPORT.md).

## Usage

1. Click **Scan**. wslim scans each distro (starting it if needed) and lists what it can clean, with sizes.
2. Review the list. Safe items are ticked; review items are not. Each item says what it is and how it comes back.
3. Optionally click **Preview** to see the exact commands, without changing anything.
4. Click **Clean**. wslim always asks before it stops WSL, and lists which distros are running. Only the exact folders shown in the scan and ticked are removed; anything that appeared after the scan is left alone. Hover an item to see its paths.

**Shrink disks afterwards** (on by default) runs after cleaning. `wsl --shutdown` stops **all** distros, so
terminals, VS Code, Claude Code and containers running in WSL close; save your work first. wslim names the running
distros before it asks, and starts them again when the shrink is verified safe.

Every run ends with one of six results: **Success**, **No space reclaimed**, **Partial success**, **Failed**,
**Cancelled** or **Recovery required**. If wslim cannot verify that a disk is free again, it stops, shows the exact
recovery commands, and blocks further runs until the check passes (`wslim-cli recover`, or the button in the app).

Disks of Docker Desktop, Rancher Desktop and Podman are only shrunk, never cleaned, and are skipped while Docker
Desktop is running. Sparse disks are skipped, because Windows shrinks those itself.

## Command line (no window)

`wslim-cli.exe` uses the same rules, logs and safety checks as the app.

```
wslim-cli scan                          what can be cleaned, per distro
wslim-cli scan --json                   the same, as JSON for scripts
wslim-cli clean --preview               show what a clean of all safe items would do
wslim-cli clean --shrink                clean safe items, stop WSL, shrink the disks
wslim-cli clean --ids npm,gomod         clean exactly these items (review items only this way)
wslim-cli shrink                        only shrink the disks
wslim-cli recover                       after an interrupted shrink: read-only disk check
```

Options: `--distro NAME` limits to one distro, `--yes` skips the confirmation. Without `--yes`, every command that changes
something prints its plan, lists the distros that will be stopped, and asks `[y/N]`. Exit codes: 0 success or no space
reclaimed, 1 failed, partial or cancelled, 2 usage, 3 recovery required.

## What it never touches

- Docker named volumes, running or used containers, images in use
- Databases
- Project source code and git data
- `~/.config`, SSH and GPG keys, sessions, logins and tokens (also the ones some tools keep in `~/.cache`)
- Symbolic links, and any path outside the home folders and the known system cache folders; the agent refuses to delete anything else

## Logs

Everything wslim does is written to `%LOCALAPPDATA%\wslim`:

- `logs\wslim-YYYY-MM-DD.log`: every command run in each distro and its output
- `history.tsv`: one line per clean, with the space freed
- `crash.log`: details of unexpected errors

wslim keeps its own logs small: at every start it keeps today's log and the one before it, the last 50 history lines
and the end of the crash log, and deletes the rest. **Clear logs** in the app deletes everything except today's log.
The **Log folder** link opens this folder.

## Build from source

On Windows, run `build.cmd`. It uses the C# compiler that ships with Windows (.NET Framework 4.8), so no SDK is needed. The result is `bin\wslim.exe`.

Tests: `bin\wslim-tests.exe` (unit tests with a fake machine) and, on CI only, `--integration` on throw-away VHDX
files.

From inside WSL, run `./build.sh`. It copies the sources to a temp folder on C: and runs `build.cmd` there.

`src/App.cs` must stay C# 5 (the built-in `csc.exe` does not support newer syntax).

## Adding a rule

The cleanup rules live in `src/agent.sh`, a POSIX `sh` script that runs inside each distro. See [docs/RULES.md](docs/RULES.md#how-to-add-a-rule).

## Contributing

The most useful contribution is a cleanup rule: tell wslim about a cache it does not know yet. There are
[starter issues](../../issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), and questions are welcome in
[Discussions](../../discussions). If wslim gave you disk space back, a star helps other WSL users find it.

## License

MIT. See [LICENSE](LICENSE).
