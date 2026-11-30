<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=RPCS3+%2F%2FCONFIG+MANAGER;PER+GAME+%2F%2F+CPU+SPU;PATCHES+%2F%2F+ROLLBACK" alt="rpcs3 config">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+READING+GAME+CONFIGS...;%3E+SPU+MODE+CHECKED;%3E+PATCH+LIST+SCANNED;%3E+PROFILE+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ one title // one honest config ✦</h2>

<p align="center">
  a free windows manager for rpcs3 settings. every game with its own cpu, spu and graphics set, patches checked against the installed build, saves moved safely and a note on what the title actually needed.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

rpcs3 runs a hundred games on a hundred different settings, and a global config is a compromise that suits none of them. the manager keeps a profile per title id: cpu threads and precision, spu block size and recompiler mode, graphics api, resolution scale and the frame limit. a title launched without a profile runs on the default, which is exactly what a default should be for.

patches get a check rather than an assumption. the patch file is read against the installed build, entries that no longer match are flagged, and a title that needs a patch which is missing is marked before it boots.

portability is the other half: saves and profiles exported together, so a second machine starts where the first one stopped. one free build, windows 10 or 11, run as administrator.

<details>
<summary>📑 Contents</summary>

1. [Profiles](#-profiles)
2. [Patches](#-patches)
3. [Portability](#-portability)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About RPCS3](#-about-rpcs3)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-PROFILES-00C853?style=for-the-badge"> PROFILES

- 🎛️ **per-title config** — cpu, spu, graphics and audio stored by title id, applied on launch without touching the global set.
- 🧮 **cpu and spu sets** — threads, precision and recompiler mode kept as one block, so a change never lands half-applied.
- 📊 **frame set** — frame limit, vsync and resolution scale grouped, with the resulting load noted.
- 🔁 **duplicate profile** — a working config cloned for a similar title instead of rebuilt from memory.

### <img src="https://img.shields.io/badge/02-PATCHES-00B8D4?style=for-the-badge"> PATCHES

- 📄 **patch scan** — the patch file is read against the installed build, and stale entries are named.
- ⚠️ **missing patch flag** — a title that expects a patch which is not loaded is marked before boot.
- 🧩 **per-patch toggle** — entries enabled or disabled one by one, with the version they were written for.
- 📝 **patch notes** — what a patch changes, kept next to the toggle so a fix does not have to be remembered.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-PORTABILITY-7C4DFF?style=for-the-badge"> PORTABILITY

- 💾 **save transfer** — saves copied with a hash check, and the original left in place.
- 📦 **bundle export** — a title's profile, patches and saves exported as one item.
- ↩️ **config rollback** — the previous profile restored in one press after a bad change.
- 🧹 **orphan cleanup** — profiles for titles that are no longer installed listed for removal.

<p align="center">
  <img src="https://img.shields.io/badge/SAVE-HASH-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/PROFILE-BUNDLE-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/ROLLBACK-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Title List | Lists installed games with their profile | F1 |
| CPU Set | Threads, precision and recompiler mode | F2 |
| SPU Set | Block size and SPU mode as one block | F3 |
| Graphics Set | Api, resolution scale and frame limit | F4 |
| Duplicate Profile | Clones a config for a similar title | F5 |
| Patch Scan | Reads patches against the build | F6 |
| Missing Patch Flag | Marks titles expecting an absent patch | F7 |
| Patch Toggle | Enables entries one by one | F8 |
| Save Transfer | Copies saves with a hash check | Mouse4 |
| Bundle Export | Profile, patches and saves in one item | Mouse5 |
| Rollback | Restores the previous profile | INSERT |

## 🚀 why choose rpcs3 config

- ✅ a profile per title, so no game runs on a compromise set.
- ✅ patches are compared with the build instead of trusted.
- ✅ saves move with a hash check and stay where they were.
- ✅ every module is open on a free install, with no paid tier.

## 💡 why use it

- 🎮 the second title no longer inherits the settings that fixed the first.
- 🔍 a stale patch is named instead of crashing quietly.
- 🧭 a bundle carries a working setup to a new machine in one file.
- ⚡ rollback undoes the experiment that made the game unplayable.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 about rpcs3

| Field | Details |
|-------|---------|
| Project | RPCS3 |
| Type | PlayStation 3 emulator |
| Started | 2011 |
| Graphics | Vulkan, OpenGL, older backends |
| Platforms | Windows, Linux, macOS |
| Setup | Firmware, per-game configs, patch files |

rpcs3 is the longest-running ps3 emulator, and its per-game config system is the reason a library of titles can behave differently on the same machine.

## ❓ FAQ

**do i need to run it as administrator?**
yes — admin rights are required for the config and save writes.

**does it include the emulator or games?**
no, it manages configs and saves for an rpcs3 installation you already have.

**is it free?**
yes, every module downloads at no cost and nothing sits behind a paid version.

**will it overwrite the global config?**
no, profiles are applied per title and the global set stays as it was.

**does it run on windows 11?**
yes, it targets windows 10 and 11 on 64-bit builds.

## 🔎 SEO KEYWORDS

rpcs3 config, rpcs3 settings, rpcs3 per game config, rpcs3 cpu settings, rpcs3 spu block size, rpcs3 patches, rpcs3 patch manager, rpcs3 save transfer, rpcs3 profile backup, ps3 emulator config, rpcs3 windows tool, rpcs3 free tool, rpcs3 rollback, rpcs3 compatibility notes, rpcs3 graphics settings, rpcs3 title config, ps3 emulator settings, rpcs3 config windows, rpcs3 profile export, rpcs3 config download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;RPCS3+CONFIG;PROFILE+%2F%2F+PATCH+%2F%2F+SAVE" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ get rpcs3 config</a>
</p>
