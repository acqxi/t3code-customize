# t3code-customize

[English](README.md) | [繁體中文](README.zh-TW.md)

Your 5 hour and weekly usage, context and tokens per second, right under the T3 Code composer.

Unofficial. Not affiliated with T3 Tools. For T3 Code (Nightly, Beta or Release) on Linux (AppImage), macOS and Windows, including Windows Desktop with a WSL runtime.

## What you get

- **Usage meters** for your 5 hour and weekly limits, from the limits T3 already gets from your providers. Every provider that reports limits is shown with its icon and accent color, the current thread's first; or only the current one, if you prefer. One the thread or its subagents used that reports no limits, such as Antigravity, says "Not reported", and counts down to the reset after it runs into a limit.
- **Context** used in the thread. Hover it for the window size, the auto-compaction threshold and a Compact now button.
- **Tokens per second** for the last response, with turn time and token details on hover.
- **Cache rate** for the last turn.
- **Performance metrics**: time to first token and to first answer, live, average and peak tokens/s, token and cache usage, tool time and turn time, plus the provider, model, effort and speed of each turn. Show them under each reply, under the composer (current and previous turn, on one line), in the Thread details panel, or any combination. Estimated values show `≈` and unavailable ones `—`; which metrics exist depends on the provider. Codex, Claude Code and ACP agents such as Antigravity are timed from their streams. Switch the detail grid between the last turn, the whole thread and each model it used; the Usage dashboard's model breakdown adds tok/s, TTFT and TTFA per model. See [docs/performance-metrics.md](docs/performance-metrics.md).
- **Subscription switch** when you have more than one signed-in subscription that offers your model. If the current one is on pace to run out before its 5 hour or weekly window resets, a chip like **Opus 5.5 on Personal →** switches the thread to the same model on the one with the most room. It also points out a subscription whose weekly allowance resets within a day mostly unused. Hover it for the reasoning.
- **WSL host bridge** (Windows Desktop with a WSL backend): agents in WSL hand work that needs Windows, such as a browser, Computer Use, GUI apps or PowerShell, to the Windows backend on the same computer through T3's own Linked environments. The Desktop carries it over `wsl.exe` stdio, so the Windows backend needs no network access. Turn it on from the **Host bridge** link on the Environments map, or in **Settings > Connections > Local host bridge**. See [docs/wsl-host-bridge.md](docs/wsl-host-bridge.md).
- **Antigravity limits** under **Usage → Limits** again (Gemini, and Claude & GPT shared; 5-hour and weekly). T3 Code 0.1.13 stopped reading them from Google's internal APIs (0.1.12 still did) and 0.1.14 reads them itself, so its set leaves this out. This reads them with `agy -p "/usage" --output-format json`, the way Google supports, which spends no tokens. They are the limits of the account signed in to the `agy` CLI (`~/.gemini/antigravity-cli`), which may differ from the account signed in to T3; run `agy` once in a terminal to sign in. Read at most every five minutes.
- **Credits** next to the limits, in Thread details, **Usage → Limits** and the composer's limits banner: the Codex credit balance ("58,547 credits"), Claude extra usage spent this month against its cap ("$12.34 / $50.00 this month"), and the Antigravity AI credit balance. Antigravity's comes from `agy -p "/credits" --output-format json`, which Google documents as a read-only command that spends no quota; a result that shows a spent turn stops these reads until T3 restarts. Not on 0.1.12.
- **One Antigravity account across machines**: the same Google account signed in to Antigravity on two machines shares one row in **Usage → Limits** and Thread details, as Codex and Claude accounts already do. The account is named by a hash of the email agy keeps in its sign-in file; only the email is read, never the token.
- **Ctrl+Enter means one thing, and shortcuts can be found by keys**: on Windows and Linux an idle Ctrl+Enter just sends; send-and-go-to-next-thread moves to Ctrl+Alt+Shift+Enter, and sending the first queued message takes Ctrl+Enter only in the composer, so side-thread rows and comment boxes keep their own. Older keybinding files whose newer defaults were put first are put back in order once; rules you changed are left alone, and the official build still reads the file. **Settings → Keybindings** gets **Record keys**: press a combination to list everything bound to it, with when each one wins, including the shortcuts built into the app; overlaps that only happen in some contexts are marked too. 0.1.13 and 0.1.14 have none of the Ctrl+Enter defaults, so their set brings only the order repair and the lookup; not on 0.1.12.
- **The newest Claude CLI from Claude Desktop on macOS**: with the Claude binary path left at its default, each new Claude process runs the newest version of the Claude Code CLI that Claude Desktop installed, read from its bundles, whichever slot holds it. A CLI Desktop is still writing is skipped, a binary path set in Settings is used as is, and without a Desktop CLI T3 finds Claude as before. Sign in to Claude Code through T3 if that CLI is not signed in yet.
- **Codex from the Codex app on Windows**: the Codex app from the Microsoft Store does not put `codex` on PATH, and its folder changes with every app update. When the Codex binary path is left at `codex` and `codex` is not on PATH, or when it points into a Codex app folder that an update removed, T3 runs the CLI inside the newest installed Codex app. A `codex` on PATH and any other binary path are used as before.
- **One account across T3 Code versions in Limits**: when one machine reports an account's email together with its credential, a machine that reports only that credential (for example one still on an older T3 Code) joins the same row instead of showing as a second account.
- **Your own transcription server** (0.1.18): **Settings → Voice → External transcription server** sends dictation to an OpenAI-compatible server (`/v1/audio/transcriptions`) instead of a speech model on the environment. Enter its address and pick one of the models it offers. It is set per environment, and only that environment needs to reach the server. **Share with other devices** lets every device that transcribes with that environment use it, the mobile app included; when off, only the T3 Code app that runs the environment does, and the others get its own speech model. While you speak, the words so far appear above the composer; when you stop, the whole recording is transcribed once more and that text joins your draft. To show them, the current stretch of speech is sent again about every 1.2 seconds, which a server that charges by the minute would bill each time; turn off **Settings → Voice → Streaming transcription** to send only the finished recording. Live words need the customized desktop or web app; the mobile app shows the finished transcript. If the server fails, T3 says which one and why, and does not switch to another model.
- **Sub threads** in Thread details: the threads this thread's agent started and you can talk to, on this machine and on connected ones such as Windows over the host bridge. Only those that have asked for your approval or an answer, now or before, are listed, with the ones waiting for you first; the rest only carried on with their task and fold away under **Never asked you**. They used to mix with agents under **Lineage**, and idle ones were often missing. Hide the section in the Thread details menu and they go back there.
- **Commands on approval cards**: an Antigravity approval shows the command it asks to run instead of only "Ran command". If an agent sends no command, the card says so. What needs approval does not change.
- **Customized build controls**: window titles and **Settings > About** say "(Customized)"; **Settings > About > Restart** reloads the window, restarts T3 Code or hard-restarts it when a backend hangs; the WSL backend shows each step while its runtime installs and starts.
- **Official updates stay on**: T3 Code and provider updates are offered and installed as in stock T3 Code. A T3 Code update replaces the official app, so the app tells you first what opens afterwards; on Windows with a WSL runtime it rebuilds the customization and then opens it.

The official app's native dependencies and public T3 Connect configuration are
reused. Windows signature changes and platform restrictions are described below.

## Supported T3 Code versions

There are two versions, and they are independent:

- the **T3 Code version**, such as 0.1.13, is the official release you have installed;
- the **patch version**, such as 1.0.0, is the release of these patches. One patch release
  covers every supported T3 Code version, so updating the patches gives you the latest
  ones for the T3 Code you have.

**Settings > About** shows both, for example `0.1.12 (Customized 1.0.0)`, and so does
`t3code-customize status`. Patch releases are tagged `release-<patch version>`;
a version such as `1.0.1-alpha.1` is still being tried out.

Each supported T3 Code version has its own set in `patches/<T3 Code version>/`; the tool
reads your installed T3 Code's upstream commit and picks the matching one. The newest five
stable releases are kept up to date. An older release, such as 0.1.12, gets its set from the newest release tag that still has it (`release-1.2.0` for 0.1.12).

| T3 Code | Patch set | Differences |
| --- | --- | --- |
| 0.1.18 | `patches/0.1.18` | Omits the same patches as 0.1.17 (0020, 0021 and 0023). 0008 shows GitHub Copilot's monthly plan limits in the composer and Thread details. Restart and update handoff work with Keep running in tray enabled. The only set with 0030 and 0032, which build on this release's voice code. |
| 0.1.17 | `patches/0.1.17` | Omits 0020 and 0021 as in 0.1.16, plus 0023. T3 Code now matches Antigravity limits to the active account across machines (pingdotgg/t3code#55404). 0008 keeps collapsible limit groups in Thread details, 0017 waits for update preparation before handoff, and 0024 keeps shortcut search in any order. |
| 0.1.16 | `patches/0.1.16` | Leaves out 0020 and 0021, as 0.1.14 does. This release shows Antigravity's command on approval cards itself, so 0016 adds only the note for a command the agent did not send. Its new **Show usage consumed** setting also turns the composer and Thread details rows from 0008 to used. |
| 0.1.15 | `patches/0.1.15` | Leaves out 0020 and 0021, as 0.1.14 does. |
| 0.1.14 | `patches/0.1.14` | Leaves out 0020 and 0021: this release ships both (pingdotgg/t3code#47750, #47811), as `upstream.txt` in the set lists. |
| 0.1.13 | `patches/0.1.13` | |

A release without its own set is built from the closest older set. If those patches
no longer apply, see [When a nightly breaks the patches](#when-a-nightly-breaks-the-patches);
a finished port is saved as a new set and the older ones stay.

## Install

Install T3 Code (Nightly, Beta or Release) first. You need Git, Python **3.10+**, an
internet connection and at least approximately **6 GB** of free space. The tool
uses the exact Node version upstream pins in `engines.node`; if your Node differs,
it downloads a private, checksum-verified copy for the host.
The first build takes approximately 5 to 15 minutes, depending on the machine.

> The 0.1.13 patches, the WSL runtime and the macOS `boot.cjs` route are on the
> `wsl-runtime` branch for now; `main` still has an older version. The commands below
> name the branch.

### Windows (PowerShell)

Install Git for Windows and Python, with `git` and `python.exe` on PATH. Clone
this repository, then run Python directly; Git Bash and administrator access are not
required:

```powershell
git clone --branch wsl-runtime https://github.com/acqxi/t3code-customize.git
cd t3code-customize
python .\t3code-customize build
```

For a nonstandard installation location, pass the **installed executable**,
not the NSIS installer:

```powershell
python .\t3code-customize build --app 'C:\Apps\T3 Code\T3 Code (Nightly).exe'
```

Alternatively, run the checked-out `install.ps1`; it clones this repository into the
tool's private data directory and builds it. Use `-App` for an explicit executable
and `-Branch wsl-runtime` for now. It does not change execution policy.

### Windows Desktop with a WSL runtime (no Windows Python/Git/Node needed)

If your Windows T3 Code runs its backend in WSL, run the tool **inside WSL**, with
Windows interop (`powershell.exe`) available. The JavaScript and the Linux runtime
are built in WSL; copies, hashes, the executable's integrity resource and the
Start menu shortcut go through Windows PowerShell:

```sh
git clone --branch wsl-runtime https://github.com/acqxi/t3code-customize.git
cd t3code-customize
python3 ./t3code-customize build --target windows
```

It finds the Windows install under your Windows `%LOCALAPPDATA%\Programs`
(pass `--app '/mnt/c/.../T3 Code (Beta).exe'` otherwise). WSL needs `git`,
`python3` and internet, on x64. The build copies your app to `%LOCALAPPDATA%\t3code-customize\builds`,
rebuilds `resources/wsl-runtime.tar.gz` and its `.sha256` from the same patches,
and adds **T3 Code (Customized)** to the Start menu. Your installed app and its
WSL runtime are not modified. On first launch the customized app installs its
runtime into its own `~/.t3/wsl-runtime/sha256-…` folder next to stock's.

Both apps share the same T3 profile (account, settings, projects, threads), so
quit stock fully before opening the customized one. `t3code-customize check`
reports, read-only, the runtime running in the current distro, your project and
thread counts, and the latest finished turn per provider; run it before and
after switching to compare.

### Linux and macOS

```sh
export T3_CUSTOMIZE_BRANCH=wsl-runtime
bash -c "$(curl -fsSL https://raw.githubusercontent.com/acqxi/t3code-customize/wsl-runtime/install.sh)"
```

Or clone this repository and run `python3 ./t3code-customize build`. AppImages in
`~/Applications`, `~/Downloads` and the other standard tool search directories
are discovered automatically. For other paths, pass
`--app /path/to/T3-Code.AppImage`. The old `--appimage` option still works.

### Enable the stats

After the build succeeds, **quit T3 Code fully**. Open **T3 Code (Customized)**
from the Windows Start menu, the Linux app launcher or Spotlight on macOS.
Enable **Settings > Appearance > Stats for nerds**.

The customized app opens the normal T3 Code main screen; it does not show a
separate setup wizard. Open Settings manually and search for **Stats for nerds**
if you cannot find the switch. It is off by default. Once enabled, the stats
appear below the chat composer and under each reply; which values are available
depends on the provider and the conversation. The same settings section has a
switch for each metric and for each place it appears. The customized app's
window title ends with "(Customized)", so you can tell it from stock.

**Settings > About > Restart** reloads the window, restarts T3 Code or hard-restarts it
when a backend hangs. Built from WSL, a restart opens the newest customized build; copies
built with Windows Python or on Linux restart the build that is already running. While the
WSL runtime installs and starts, the WSL backend row in Settings and its card
in the Environments map show the current step.

The command wrapper lives in `~/.local/bin` on Linux, or
`%LOCALAPPDATA%\t3code-customize\bin` on Windows. If it is not on PATH, add that
directory or use `python t3code-customize <command>` from the checkout
(`python3` on Linux).

On macOS, open **T3 Code (Customized)** from Spotlight, Launchpad or `~/Applications`. See the [macOS guide](docs/macos.md) for setup, day-to-day use and why it loads the patches into your app instead of rebuilding it. It looks for `T3 Code (Nightly).app`, `T3 Code (Beta).app` and `T3 Code.app` in `/Applications` and `~/Applications`; point it elsewhere once with `--app "/path/to/T3 Code (Beta).app"`. Releases since 25 Nov 2026 block the launcher's startup hook; for those the tool adds one line to the app's `boot.cjs` instead, and T3 Code is customized however you open it, without the separate launcher ([details](docs/macos.md#releases-with-the-inspect-fuse-off)).

## Update

### 1. Find your case

Do this for each machine on its own. Run the commands on the machine you want to update:
T3 Code can show several (its Environments map lists them, for example two PCs that each
have their own WSL distro), and each has its own T3 Code version, checkout and build.

Look at the T3 Code version in **Settings > About** and at the patch sets under
[Supported T3 Code versions](#supported-t3-code-versions) (now **0.1.13** to **0.1.18**).

| Installed T3 Code | Case |
| --- | --- |
| Older than every patch set, or you want a newer T3 Code release | **A**: update the official app, then the patches |
| Has a patch set | **B**: update the patches only |

A T3 Code older than every patch set cannot get new patches; use case A. If you want a T3
Code newer than the newest patch set, see [When a nightly breaks the patches](#when-a-nightly-breaks-the-patches).

Before either case:

- **Quitting or restarting T3 Code ends the sessions its backends are running.** Wait for
  them to finish.
- Run the tool in a terminal **outside T3 Code**; T3 Code's own terminal closes with it.
- Building does not touch a running T3 Code. You only have to quit it where the steps say so.

Provider updates (Codex, Claude Code and others) do not touch the customization: install
them in T3 Code whenever it offers them, with nothing to rebuild.

### 2. Follow the steps for your host

#### Windows Desktop with a WSL runtime

**A. T3 Code and patches**

In T3 Code (Customized), when it offers the update:

1. Download it and press **Install**, in the sidebar's update button or **Settings > About**.
   The dialog says that the customization is rebuilt afterwards.
2. T3 Code closes, the official installer runs and a console window rebuilds the
   customization (a few minutes). Leave that window open; closing it opens stock T3 Code.
3. T3 Code (Customized) opens by itself on the new version. If the rebuild fails, the console
   window stays open for two minutes with the error, a notice repeats it and stock T3 Code
   opens with your data. The error is also saved in `last-error.txt` next to the launcher and
   at the end of the build log. Run `t3code-customize` in the WSL distro to try again.
   Starting a Windows program from WSL can fail for a moment when WSL is short of memory;
   the tool tries such calls again before it gives up.

If you updated stock T3 Code instead, close it and open **T3 Code (Customized)** from the
Start menu: it asks whether to rebuild now.

By hand, for example from a customized build that does not offer updates yet:

1. Close every T3 Code window, stock and customized.
2. In Windows, install the official release: download `T3-Code-<version>-x64.exe` from the
   [T3 Code releases](https://github.com/pingdotgg/t3code/releases) and run it. If it
   opens stock T3 Code afterwards, close it again.
3. Open Windows Terminal, in the WSL distro you built from (`wsl -l -v` lists them).
4. Run `t3code-customize` and wait for `Done in … min: T3 Code <version> …`.
5. Run `t3code-customize status`. **Customized build** must show the new version and
   **Next launch opens** must say `customized build`.
6. Open **T3 Code (Customized)** from the Start menu. The first start installs the new WSL
   runtime.

**B. Patches only**

1. Open Windows Terminal, in the WSL distro you built from.
2. Run `t3code-customize`. It ends with `Done in … min`, or `Already up to date` if there
   was nothing new.
3. Run `t3code-customize status`. **Customized build** must show the new build time and
   **Next launch opens** must say `customized build`.
4. When running work has finished, in T3 Code (Customized) open **Settings > About >
   Restart**, press **Restart** next to **Restart T3 Code** and confirm. It closes T3 Code
   and opens the new build by itself; the first start installs the new WSL runtime.

   Use **Hard restart** there if a backend hangs. Do not use **Reload**: it only reloads
   the window and keeps the old build. If stock T3 Code is running, it has no Restart group:
   close every T3 Code window and open **T3 Code (Customized)** from the Start menu.

#### Windows (PowerShell)

If `t3code-customize` is not on PATH, use
`& "$env:LOCALAPPDATA\t3code-customize\bin\t3code-customize.cmd"` in its place.

**A. T3 Code and patches**

1. Let T3 Code update itself, in the customized or the stock app. Stock T3 Code opens
   afterwards.
2. Close every T3 Code window.
3. Open PowerShell, run `t3code-customize` and wait for `Done in … min: T3 Code <version> …`.
4. Run `t3code-customize status` and check the version and `customized build`.
5. Open **T3 Code (Customized)** from the Start menu.

**B. Patches only**

1. Open PowerShell and run `t3code-customize`.
2. Run `t3code-customize status` and check the build time and `customized build`.
3. Close every T3 Code window. **Restart** in Settings is not enough here: it opens the build
   that is already running.
4. Open **T3 Code (Customized)** from the Start menu.

#### macOS

If `t3code-customize` is not on PATH, use `~/.local/bin/t3code-customize` in its place.

**A. T3 Code and patches**

1. Let T3 Code update itself as usual. It starts stock until the next steps are done; on the
   `boot.cjs` route the update removes the added line.
2. Open Terminal, run `t3code-customize` and wait for `Done in … min: T3 Code <version> …`.
3. Run `t3code-customize status` and check the version and `customized build`.
4. Quit T3 Code fully (Cmd+Q) and open it again the way the tool's last lines say: as usual
   on the `boot.cjs` route, otherwise with **T3 Code (Customized)**.

**B. Patches only**

1. Open Terminal and run `t3code-customize`.
2. Run `t3code-customize status` and check the build time and `customized build`.
3. Quit T3 Code fully (Cmd+Q) and open it again the way the tool's last lines say.

See the [macOS guide](docs/macos.md) for permissions and problems.

#### Linux desktop (AppImage)

**A. T3 Code and patches**

1. Let T3 Code update itself, or close it and replace the AppImage.
2. In a terminal, run `t3code-customize` and wait for `Done in … min: T3 Code <version> …`.
3. Run `t3code-customize status` and check the version and `customized build`.
4. Close T3 Code and open **T3 Code (Customized)** from the app launcher.

**B. Patches only**

1. In a terminal, run `t3code-customize`.
2. Run `t3code-customize status` and check the build time and `customized build`.
3. Close T3 Code and open **T3 Code (Customized)** from the app launcher.

#### Hosts that only run a T3 Code backend (SSH, VPS)

Not supported: the tool patches the desktop app and the WSL runtime inside it. Update T3
Code there the way you installed it; that backend stays stock, so values that the patched
server measures are missing for its threads.

### 3. Check in T3 Code

- **Settings > About** shows the version with "(Customized)".
- With a WSL runtime, `t3code-customize check` (read-only) shows
  `Running runtime: … (customized, …)` and `Windows desktop: customized`.

### If something is off

- **Stock T3 Code opened:** the official app was updated after the last build. Run
  `t3code-customize` again. Nothing is lost.
- **The patches are still the old ones:** compare `Patches here` with `Customized build` in
  `t3code-customize status`. If they differ, build again and restart T3 Code (Customized).
- **`Already up to date`, but you expected new patches:** the checkout follows another
  branch. `cat ~/.local/bin/t3code-customize` shows where the checkout is (`install.sh` uses
  `~/.local/share/t3code-customize/repo`, `install.ps1` uses
  `%LOCALAPPDATA%\t3code-customize\repo`). If it was cloned from this repository, run there:

  ```sh
  git fetch origin
  git switch wsl-runtime
  ```

- **No update offered, or "Automatic updates are disabled":** the build or its launcher is
  older than this change. Run `t3code-customize` once, then close T3 Code and open T3 Code
  (Customized) from the Start menu. To update by hand instead, see the manual steps under
  your host.

## When a nightly breaks the patches

Upstream moves fast, and sometimes a nightly changes the code the patches touch. When that happens:

- If you have Claude Code or Codex installed, it offers to port the patches for you right there.
- Otherwise, wait for this repo to catch up, then run `t3code-customize` again.
- Or point any coding agent at this repo and ask it to follow [AGENTS.md](AGENTS.md).

Your current T3 Code keeps working the whole time.

## How it works

T3 Code is open source (MIT). This repo holds one patch per feature ([listed below](#the-patches)) and one script. The script:

1. reads your installed application: its exact upstream commit and the public config T3 Connect needs,
2. applies the patches to that commit and runs their tests,
3. rebuilds the web, server and desktop JavaScript,
4. on Linux and Windows, lays it over a copy of your app, checking unchanged archive entries byte for byte,
5. on Windows, updates Electron's embedded archive integrity metadata in that copy,
6. built from WSL for Windows, also rebuilds the WSL runtime archive, keeping its native entries.

Windows builds with a `server.asar` sidecar have both archives patched. Linux uses the merged
`app.asar`. Native libraries and unpacked payloads are copied from the installed app, without
compiling replacement binaries.

On macOS nothing is copied or re-signed, so your app keeps its signature, keychain access, passkeys and updates. The launcher opens your own T3 Code app with a startup hook, loads the rebuilt bundles into it before any app code runs, and closes the hook again. Opening T3 Code any other way gives you stock. Releases with the inspect fuse off get one line in `boot.cjs` inside `app.asar` instead, which loads the same bundles; it is the only change to the app and `uninstall` removes it.

Everything runs on your machine. Your T3 data is never modified by the build, and neither is your
installed app, except for that one `boot.cjs` line on macOS releases with the inspect fuse off. The customized app uses the same T3 profile as stock; quit stock before switching.

## The patches

The sets in `patches/<T3 Code version>/` hold the same patches, applied in this order. Each patch adds its own
tests (listed in `checks.json`) and its strings in every web locale; later patches
build on earlier ones.

| Patch | Feature | Mainly changes |
| --- | --- | --- |
| 0001 | Stats for nerds: the stats line under the composer, response tokens/s and its switch | Claude and Codex adapters, composer |
| 0002 | Usage limits: background polling, merging across resets, fetch-time ordering | server providers, provider-core |
| 0003 | Context window: auto-compaction threshold and **Compact now** | composer |
| 0004 | Subscription switch chip | composer |
| 0005 | Performance metrics: the turn timing contract and tracker for Claude, Codex and ACP | contracts, provider-core, adapters |
| 0006 | Performance metrics under the composer, under each reply and in the detail grid | web |
| 0007 | Stats for nerds settings in Appearance, where stats show, **Turn performance** in Thread details | web settings, Thread details |
| 0008 | Usage limits of every provider in the composer and Thread details, shown as left or used, with collapsible groups on 0.1.17 and later, including Copilot monthly quotas on 0.1.18 | web |
| 0009 | Last turn, whole thread and per-model views of the performance grid | web |
| 0010 | Performance columns in the Usage dashboard's model breakdown | server, web |
| 0011 | "(Customized)" title marker | desktop, web |
| 0012 | Restart group in **Settings > About** | desktop, web |
| 0013 | WSL runtime status in Connections and on the Environments map | desktop, web |
| 0014 | WSL host bridge: helper, native link path and Desktop supervisor | server, desktop, shared |
| 0015 | WSL host bridge controls in Connections and on the Environments map | web, client-runtime (0.1.17–0.1.18) |
| 0016 | Approval cards show the command the agent asks to run; remove it once upstream fixes [#39824](https://github.com/pingdotgg/t3code/issues/39824) | provider-acp, Antigravity adapter, web |
| 0017 | Official updates from the customized build: what opens afterwards, and the handoff that rebuilds first on Windows with WSL | desktop, web |
| 0018 | Mentioned machines and link cards use an existing link, such as the WSL host bridge | server, web, client-runtime |
| 0019 | Sub threads in Thread details, across connected machines | web, client-runtime, server, contracts |
| 0020 | Antigravity limits from the agy CLI's `/usage`, which Google supports, instead of Google's internal APIs, which 0.1.12 reads and 0.1.13 stopped reading; 0.1.14 shows them again and leaves it out | server, shared |
| 0021 | Codex threads start, resume and fork at the selected reasoning effort; Codex ignores a turn's effort above the one its thread loaded with. 0.1.14 ships the fix and leaves it out | server |
| 0022 | Credits next to the limits: the Codex credit balance, Claude extra usage spent against its monthly cap and the Antigravity AI credit balance (`agy -p "/credits"`, accepted only when it spent no turn); not in 0.1.12 | web, server, contracts, provider-core, shared |
| 0023 | One Antigravity account across machines: the limits carry a hash of the signed-in email from agy's sign-in file. 0.1.17 matches the active login itself and omits this patch | server |
| 0024 | Keybindings: an idle Ctrl+Enter only sends on Windows and Linux, migrated keybinding files keep the defaults' order, conditional overlaps are flagged, and Settings → Keybindings finds shortcuts by recording keys, built-in ones included; Ctrl+Enter defaults from 0.1.15, not in 0.1.12 | web, server, shared |
| 0025 | Claude on macOS: the default binary is the newest CLI that Claude Desktop installed | server |
| 0026 | Codex on Windows: run the CLI inside the installed Codex app when `codex` is not on PATH or the configured app folder is gone | server |
| 0027 | Usage limits: a machine that reports only an account's credential joins the row of the email that credential belongs to | shared |
| 0028 | Usage limits: a provider check that fails before it reads the login keeps the account's email with the kept limits, and a report without an email joins the only login known in its workspace | provider-core, shared |
| 0029 | Preview: a project script's preview URL on another machine on the local network (10/8, 172.16/12, 192.168/16) is checked too, with 3 seconds to answer, and a configured URL that gives no answer stays listed as Not responding instead of disappearing; not in 0.1.12 | web, server, contracts, shared |
| 0030 | Voice: an environment can send recordings to an OpenAI-compatible transcription server of your own, and share it with your other devices or keep it to its own app; the model is picked from the ones the server lists; only in 0.1.18 | web, server, client-runtime, contracts |
| 0031 | WSL host bridge: a link kept while the bridge is off is recognized, so enabling it again needs no pairing | web |
| 0032 | Voice: the words heard so far appear above the composer while you speak, also with your own transcription server; needs 0030, so only in 0.1.18 | web, server, contracts |

Metric definitions are in [docs/performance-metrics.md](docs/performance-metrics.md), the
host bridge design in [docs/wsl-host-bridge.md](docs/wsl-host-bridge.md).

## Commands

```
t3code-customize             update the patches and build for your installed T3 Code
t3code-customize status      show what the next launch opens
t3code-customize check       read-only: running runtime, your data counts, latest stats per provider
t3code-customize off | on    switch between stock and the customized build
t3code-customize uninstall   remove it, its launcher, builds and caches
```

## Good to know

- **Bugs:** before reporting anything to T3 Code, run `t3code-customize off`, reopen and check it happens on stock too. Report customization problems here.
- **macOS:** the customization applies when T3 Code starts from the launcher. If T3 Code is already running, the launcher just brings it forward. Releases that turn off the startup hook (`--inspect-brk`) get the `boot.cjs` line instead, as long as their asar integrity check stays off; otherwise the build stops and says so.
- **Windows signatures:** updating embedded archive hashes changes the copied
  executable, so it no longer has the official Authenticode signature. This is
  a local customized copy, not a signed distributable installer.
- **Windows WSL environments:** built from WSL (`--target windows`), both the
  native Windows server and the embedded WSL runtime are patched. Built from
  Windows Python, only the native server is patched and the WSL runtime stays
  stock (a Linux single executable cannot be built there).
- **Architectures:** the private Node downloader supports x64 and arm64.
  Build on the same architecture as the installed app, and on the same platform,
  except Windows Desktop, which can also be built from WSL.
- **Files on Linux and macOS:** data/builds in `~/.local/share/t3code-customize`,
  source/logs in `~/.cache/t3code-customize`.
- **Files on Windows:** data/builds in `%LOCALAPPDATA%\t3code-customize`,
  source/logs in its `cache` subdirectory. Built from WSL, builds and launcher
  state are there too, while source, logs and config stay in WSL
  (`~/.cache/t3code-customize`, `~/.config/t3code-customize`) and the command is
  `~/.local/bin/t3code-customize`.

## Development checks

```sh
python -m unittest discover -s tests -v
python t3code-customize verify            # every patch set
python t3code-customize verify --patch-set 0.1.13
```

Use `python3` on Linux. The first command tests layouts, split/merged
archives, update fallback, locks, command shims and integrity metadata with
fixtures. Windows also exercises the real PE resource API. The second command
applies all patches to their base and runs every test and typecheck in
`checks.json`; it downloads upstream sources and dependencies.

CI runs the platform tests on Linux, macOS and Windows, plus upstream patch
verification on Linux and macOS. Fixture tests are separate from real desktop startup
and provider integration checks.

## License

MIT, same as T3 Code.
