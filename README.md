<div align="center">

# Dota 2 FPS Enhancer: Uncap Frames, Cut Latency — Game Enhancer for Windows 10/11

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://haianhavi0-glitch.github.io/dota-2-fps-enhancer/)

[![status](https://img.shields.io/badge/Status-Maintained-2ea44f?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Installer-6366f1?style=social&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Windows-818cf8?style=social&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/Stars-4.6%2F5-f59e0b?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/Pulls-93K-4f46e5?style=social&labelColor=0d1117)]()

</div>

---

Dota 2 FPS Enhancer strips the launch caps and background overlays that quietly tax your frame rate, giving your rig the headroom it already paid for. It uncaps frame rate, trims input latency, and clears the overlay clutter so your inputs land when you press them, not a frame later. Quiet, file-based, and built for the live client, it keeps your settings intact match after match. If you know your hardware deserves better than default caps, this is the accessible, no-nonsense booster your setup has been waiting for.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Frame rate uncapped** — strips the engine's built-in frame limiter and your launch-option ceiling in one pass, so your GPU actually gets to decide how fast Dota runs. 300+ fps on midrange hardware stops being a myth.
- **Launch caps removed** — kills the `-fps_max` clamp and vsync bleed Valve bakes into the default launch string, no localconfig.vdf hand-editing required.
- **Input latency cut** — trims the render queue and disables the extra buffering frames the client slips in by default, so your clicks land the frame you made them.
- **Background overlays off** — audits Steam, Discord, and capture overlays running alongside the client and lets you shut down what's eating GPU in the background.
- **Renderer benchmarked, not guessed** — runs the offline demo across DX11 and Vulkan and reports which API your card actually prefers, instead of hearsay from a forum thread.
- **Curated cvar profile** — applies the vetted `r_dota_*` override set for shadows, particles, and overdraw into autoexec, versioned per patch so it survives client updates.
- **Panorama throttle** — caps the hero picker and shop panes to 30 Hz, clawing back the 5-10% GPU the menus quietly burn while you wait in queue.
- **Frametime logger** — records p1 and p0.1 lows across a session and exports CSV, so you can prove the gains instead of feeling them.
- **Patch-resilient configs** — snapshots your autoexec before every match launch and offers a one-click restore if Valve wipes it on patch day.
- **Replay auto-prune** — clears stale demos by age while keeping tournament saves, releasing tens of GB without you touching the folder.
- **Portable and reversible** — one standalone `.exe`, no registry writes, no services, no kernel drivers; "Restore defaults" writes back every file it touched.
- **Admin-boosted affinity** — pins the client to your fastest core cluster via a signed launch wrapper, clearing the cross-CCD stutter spikes on high-core chips.

Every toggle is independent — the app never force-applies anything. Enable the modules you want, hit Apply, and launch through Steam like you always do.

## How it works

The FPS Enhancer runs on a single, transparent principle: it works **with** Dota 2's own config surface, not against it. No process injection, no memory writing, no runtime hooks — just surgical edits to the files Valve already reads and the launch string Steam already parses. Here's the breakdown.

**Launch-cap removal.** Dota quietly clamps your frame rate through a stack of hidden defaults — engine-level caps, menu-refresh thresholds, and the ever-present vsync fallback. The Enhancer strips the launch caps first, then writes an explicit `fps_max` ceiling that matches your monitor's actual sweet spot. You get frames the engine was already capable of producing but was politely hiding from you.

**Renderer selection, decided empirically.** `-dx11` versus `-vulkan` isn't a philosophical debate — it's a measurable win or loss on your specific card. The renderer profiler runs the built-in offline demo for a short window on each API and reports the 1% low frametimes, not the marketing average. You pick the API that won.

**Input-latency trimming.** The Enhancer applies the vetted low-latency cvar set: in-engine vsync off, frame-queue depth reduced, the panorama UI throttled to a sane refresh so the shop and hero picker stop hogging GPU you'd rather spend on teamfights. Menus render at a calmer cadence; the game itself renders at full tilt.

**Background overlay neutralization.** Steam overlay, Discord, and whatever third-party client is quietly compositing over your swapchain — the startup audit enumerates them, and the cleanup disables the ones you approve. Less composition overhead, fewer surprise frametime spikes on the first smoke explosion of a teamfight.

**Config integrity.** Every value the Enhancer writes lands in `autoexec.cfg` and the launch-arg string — files Dota trusts and re-reads at boot. A watcher snapshots your active config before each match launch, so when a patch nukes your settings, restoring them is a single click, not a research project.

**Reversibility by design.** One "Restore defaults" pass rewrites the pre-first-run backups of every file touched and clears the launch-arg edits. Nothing is permanent, nothing is buried, and nothing requires a reboot.

The through-line: every toggle here operates on documented, Valve-exposed settings and file paths — the same levers a pro would pull by hand, applied consistently and versioned per patch. That's why it holds up across client updates and why you can always walk it back.

## Supported Games

Dota 2 FPS Enhancer is built for the retail Steam client and nothing else — that's the point. Every module is tuned against the live `.exe` build, verified patch day, and locked to the config paths Valve actually ships.

**Primary target**

- **Dota 2 — Steam retail client (Windows).** Full module coverage: frame-rate uncapping, launch-cap removal, input-latency trimming, background overlay suppression, renderer benchmarking, cvar profiles, and config integrity.

**Also works with**

- **Dota 2 — offline demo / local lobby.** The renderer benchmark and frametime logger run entirely offline on the built-in demo map. No matchmaking, no network, no scoreboard.
- **Dota 2 — Reborn-era client builds.** Config paths (`autoexec.cfg`, `game/dota/cfg/`, `localconfig.vdf`) are stable across the modern client. If a path shifts, the auto-detect scan picks it up.

**Not supported**

- **Linux / Proton.** Dota runs fine under Proton, but the affinity APIs and config resolution differ enough that this is a separate project. Windows-only, full stop.
- **macOS.** No native client, no support.
- **Non-Steam builds.** If it didn't come through Steam, the launch-arg injector and `localconfig.vdf` writer have nothing to talk to.
- **Other Source 2 titles.** Deadlock, CS2, and friends share the engine but not the cvars. The `r_dota_*` profile is Dota-specific — don't point it elsewhere and expect results.

**Per-game module coverage**

| Module group | Dota 2 retail | Offline demo | Proton |
|-|-|-|-|
| Frame-rate / latency | ✅ | ✅ | ❌ |
| Renderer & cvar profiles | ✅ | ✅ | ❌ |
| Cache & storage hygiene | ✅ | ✅ | ❌ |
| Config integrity | ✅ | — | ❌ |
| Diagnostics | ✅ | ✅ | ❌ |

One game, done properly. If you're running the retail client on Windows, every module applies. If you're anywhere else, this build isn't for you — and it won't pretend otherwise.

## Configuration

Everything lives in a single `config.toml` next to the executable — the app writes it on first run with sane defaults, and you never touch the source. Open the **Settings** tab in the GUI, or edit the file by hand and hit **Reload**. All keys are hot-swappable; nothing requires a restart of Dota unless you flip the renderer.

### Core keys

| Key | Default | What it does |
|-|-|-|
| `fps_cap` | `0` | `0` = uncapped. Any positive integer clamps the frame-rate limiter — set it to your monitor's refresh sweet spot, not a vsync value. |
| `renderer` | `auto` | `auto`, `dx11`, `vulkan`, or `dx12`. `auto` runs the short offline bench once and sticks with the winner. |
| `affinity_mode` | `p_cores` | `p_cores`, `all`, or a manual mask like `0x00FF`. On Ryzen this pins to your fastest CCD; on Intel it hugs the P-cores. |
| `process_priority` | `high` | `normal`, `high`, or `realtime`. Realtime is a trap — leave it unless you know exactly why. |
| `latency_trim` | `true` | Kills the in-engine vsync bleed and the extra input buffer frames. |
| `panorama_hz` | `30` | Menu/shop refresh cap. `0` disables the throttle. |
| `overlay_blocklist` | `["discord","obs","overwolf"]` | Background overlay processes the launcher parks before Dota starts. |

### cvars block

Vetted overrides go under `[cvars]` and get written into `autoexec.cfg` on every apply, so patch-day resets are a one-click restore. Example shape:

```toml
[cvars]
r_dota_shadow_quality = 1
r_dota_particle_quality = 2
fps_max = 0
engine_no_focus_sleep = 0
```

Anything you add here is versioned against the current client build — if Valve renames or drops a cvar, the app flags it in **Diagnostics** instead of silently writing garbage.

### Profiles

`sync-profile` bundles your full config into a single portable file you can copy between rigs. Drop it into the app's `profiles/` folder, select it from the dropdown, apply. Teammates with the same hardware class can share one — nothing account-bound lives in it.

### Restore

Every apply snapshots the files it touched first. **Restore defaults** writes those back verbatim and clears the launch-arg edits — your client ends up exactly where it started, no leftover state. Keep a copy of `config.toml` if you want your tweaks back after a reset.

One rule: don't stack this with another cvar manager. Two tools writing `autoexec.cfg` is how you get mystery stutters and a config that fights itself. Pick one owner.

## FAQ

**Q:** Does Dota 2 FPS Enhancer touch the game's memory or inject anything into the process?

**A:** No. Every adjustment is file-based — launch options, autoexec.cfg entries, and renderer selection. Nothing is injected and nothing hooks the running client. That's also why it stays resilient across VAC updates: you're tuning settings Valve already ships, not patching the executable.

**Q:** Is this safe for my account?

**A:** It only writes cvars and launch options that Valve's own console exposes. Setting `-novid`, `-high`, or capping `fps_max` through Steam is what everyone does; the Enhancer just does it cleanly for you. That said — community tooling, use at your own risk.

**Q:** My autoexec keeps getting wiped after patches. Does this fix that?

**A:** The config-integrity module snapshots your active autoexec before every launch. If Valve resets it on patch day, you get a one-click restore the next time you start the tool.

**Q:** Do I need to be in a match to use the renderer comparison?

**A:** No. It runs a built-in offline demo on a local map — no network, no scoring. Budget about 90 seconds per API, so roughly 5 minutes for a full DX11/Vulkan/DX12 comparison.

**Q:** Can I undo everything?

**A:** Yes. "Restore defaults" writes back the pre-first-run backups of every file it touched and clears the launch-arg changes it wrote.

**Q:** Does it work on a laptop with hybrid graphics?

**A:** It reads your GPU list and asks which adapter to target. On Optimus or switchable-graphics laptops, pick the same GPU the game uses — otherwise the affinity module pins to the wrong cluster.

**Q:** Does it remove cosmetics or skins?

**A:** No. It exposes the render-layer cvars Valve already ships for low-spec mode — particle density, overdraw, shadow LOD. You're reducing overdraw, not deleting entities.

**Q:** Is the archive password-protected?

**A:** Yes, standard for community builds distributed outside official channels. It keeps the file from being re-flooded by automated mirrors and gives a fixed string to point users at. The password is listed in the extraction warning.

**Q:** Is there a Linux or macOS build?

**A:** No — Windows only. Dota runs on Linux via Proton, but the config paths and affinity APIs differ enough to make it a separate effort.

## Disclaimer

Dota 2 FPS Enhancer is a client-side performance utility, and nothing more. It writes config values, launch arguments, and folder housekeeping rules that Valve's own client already reads. It does not inject into the running process, does not touch game memory, does not alter matchmaking, and does not affect what any other player sees on their screen. Everything it changes is either visible in your own console or reversible from the built-in restore button.

Use it at your own risk. This is community tooling, tested against the live client on every patch day, but Valve ships changes without notice and a config profile that works today can need a re-apply tomorrow. The restore function exists precisely for that reason — press it if anything feels off, then re-apply the modules you actually want.

The enhancer is not a competitive advantage. It does not read game state, does not automate input, does not predict or assist with gameplay decisions, and will never ship features along those lines. If a build ever claims to do more than tune your own client's rendering and process behavior, it is not this build — treat it as an unofficial copy and discard it.

Distribution happens through one official channel only. If a download arrives from anywhere else, it is a modified or repackaged copy and should not be trusted. Stick to the official release, verify the archive against the published hash, and report anything suspicious.

Account risk sits with you. Tuning cvars that Valve's console exposes — frame caps, renderer selection, particle density — is standard practice and outside the scope of anti-tamper enforcement, but no third-party utility can promise immunity from future policy changes. If that trade-off is not acceptable, run vanilla.

Windows-only. No Linux or macOS builds are planned, because the config paths and process controls this tool relies on are specific to the Windows client.