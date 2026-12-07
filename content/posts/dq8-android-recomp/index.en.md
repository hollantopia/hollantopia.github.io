---
title: "PS2 Dragon Quest VIII, Native on Android — With an AI Agent"
date: 2026-12-07
draft: false
tags: ["PS2", "static recompilation", "Android", "Vulkan", "AI agent", "Claude Code"]
summary: "Not an emulator: the game code of the Korean-patched Dragon Quest VIII, recompiled for ARM64 and running on a handheld."
cover:
  image: "01-field-run-vulkan.jpg"
  alt: "Dragon Quest VIII field scene running on an AYN Thor"
  relative: true
  hiddenInSingle: true
ShowToc: true
---

![The hero running across the field](01-field-run-vulkan.jpg "The field, rendered with Vulkan on an AYN Thor")

The Korean-patched PS2 version of **Dragon Quest VIII** now runs on the AYN Thor, an Android handheld. It is not emulated. **The game's MIPS machine code was translated to C++ and then recompiled as a native ARM64 app.** An AI coding agent (Claude Code) did most of the work. My job was to split the work into phases, read the reports, and approve each step.

This post covers the walls I hit along the way, and how I drove the AI agent.

> The game text in the screenshots is Korean, because the whole point was to run the Korean fan translation.

## 1. What I set out to do

### Emulation vs. static recompilation

- An **emulator** is like a simultaneous interpreter. While the game runs, it reads PS2 instructions one at a time and turns them into host instructions on the spot.
- **Static recompilation** is like translating the book ahead of time. Before the game ever runs, all of its code is converted to C++ and compiled like any other program. No interpreter is needed at run time.

Translating ahead of time is fast, and it makes the code easier to modify or render at higher resolutions. The catch is a big assumption: *all of the code has to be visible before it runs.* That assumption turned out to be the first wall.

### Starting point and goal

- **Starting point:** the open-source project [DQ8-Recompiled](https://github.com/Sinan-Karakaya/DQ8-Recompiled) (GPL-3.0). It statically recompiles the North American version of DQ8 for PC. It has no Android build.
- **Input:** a disc image with **Lebungkun (레붕쿤)**'s Dragon Quest VIII Korean patch applied, Japanese-voice edition (this work uses v0.9.12). The North American base image came from a disc I own. The patch is available from [Lebungkun's workshop page](https://lebung.kun1.cloud/resources/dragon-quest-8-ps2/). It translates dialogue, menus, and even text inside images into Korean, and the Japanese-voice edition replaces the event voices with the Japanese recordings from the 3DS version.
- **Goal:** run it with Vulkan on an AYN Thor (Snapdragon 8 Gen 2, Adreno 740 GPU, Android 13).

There was one problem. Upstream supports only the unmodified North American release and refuses to build when file hashes differ. The patched release changes the main executable (ELF), so it could not be used as-is.[^p0]

## 2. First wall: the patch code lived outside the ELF

![First-boot notice in Korean](02-first-boot-korean-notice.jpg "The first Korean screen on Android: proof that the patch code actually ran")

A byte-by-byte comparison of the original and patched ELF showed 3,793 changed bytes, mostly concentrated in the text and message handling functions. Size and layout were identical, so at first it looked like an easy in-place patch.[^p1]

But the changed code was jumping to **addresses that don't exist in the ELF** (`0x01F4xxxx`). Tracing it showed this:

1. The patch author appended about 1.2 MB to the **end of the game's data file (`DATA.DAT`)**.
2. When the game loads a resource, a patched call site jumps into installer code inside that resource.
3. The installer **copies the patch code into memory at run time**.
4. Finally, it **overwrites one instruction of the main code at run time** (self-modifying code).

For static recompilation, that is the worst possible combination: code that is invisible before execution appears during execution, and already-translated code gets modified.

The fix was to reproduce ahead of time what would happen at run time. I parsed the installer table at the end of the data file and rebuilt the memory image as it looks after the copy. That image was packaged as a small separate ELF and recompiled alongside the game (26 functions = 25 entry points + 1 installer, 0 failures). The single self-modified instruction became a conditional branch: "if memory currently holds the patched value, take the patch path."[^p2] At run time, the recompiled installer is used only when the installer code's hash matches the expected value. Otherwise execution falls through to the original path.

<details>
<summary>Going deeper: the "29 entry points" that were really 23</summary>

The first analysis counted 29 branch targets outside the ELF. When the patch code was actually decoded in the next phase, 6 of them turned out to be false positives: **data** in the modified character table that happened to look like jump instructions. There were 23 real entry points. Adding the 2 that the installer creates gave 25, and all 25 were confirmed as function starts.

</details>

## 3. Second wall: stuck on the notice screen

The first Android build got as far as the Korean notice screen and then stopped.[^p3] The log had a single "unregistered branch target" diagnostic.

The cause was **the gaps between functions**. Compilers pad the space between functions with `nop` (do-nothing) instructions, and the Korean patch had written new instructions into that padding to use as detours. The recompiler's function map is based on the original release, so it treated the padding as "not code" and never translated it. The mid-function spots where those detours return had no entry labels either.

Fixing just this one spot would have meant hitting the same bug again later. So I ran an **exhaustive survey** of every branch the patch touched. It found 2 code fragments in padding and 7 mid-function entry points: **9 spots** in total. All 9 were recompiled from the patched instructions exactly as they are and registered only in empty slots. No hacks like forced returns or ignored branches. After that, the diagnostic count was 0.[^p4]

![Korean title screen](03-korean-title.jpg "The Korean title screen, past the second wall")

## 4. Picture and sound

### From the software renderer to Vulkan

The first build used a software renderer that draws on the CPU. Even the menus were "very slow." So I hooked up upstream's SDL3 GPU (Vulkan) renderer on Android. It came up on the Adreno 740. Rendering runs on Vulkan, and the existing GLES presenter handles final display.[^p5]

### Broken videos and FFmpeg

| Before | After |
| --- | --- |
| ![Broken video](04-movie-broken-no-ffmpeg.jpg) | ![Working video](05-movie-fixed-ffmpeg.jpg) |

The opening video came out garbled, like the left image. It wasn't the renderer. The Android build was **missing the video decoder (FFmpeg)**, so the runtime returned empty results and the game put an uninitialized buffer on screen. The decisive clue was that the software renderer showed the exact same garbage.

I built only the parts of FFmpeg 7.1.1 I needed as ARM64 static libraries: the MPEG-2 decoder, color conversion, and utilities, keeping it an LGPL configuration. I linked it into the single video-handling source file. The rebuild was 1 file, 3 steps including linking.[^p5b]

### The 1.14:1 aspect-ratio bug

![Dialogue before the aspect fix](06-dialog-before-aspect-fix.jpg "Before the fix, this was being drawn at about 1.14:1")

There was also a bug I didn't notice for a while. The Android display path drew square pixels, so the 512×448-class frames came out at **about 1.14:1** instead of 4:3. I added an aspect-ratio setting to the presenter with 4:3 as the default, and confirmed 1436×1080 (≈1.33:1) on the device.[^aspect] (The photo at the top of this post is after the fix.)

### Sound

Music sometimes sounds noisy for a moment early on. I've confirmed that output buffer underruns, buffer priming at startup, and sample-rate conversion are not the cause. But a diagnostic dump didn't reproduce it either, so **the cause is still unknown**.[^audio]

## 5. Performance: the 19 fps wall

![Battle command screen](07-battle-command.jpg "Battles get close to 30 fps")

The original game targets 30 fps. Here is where things stand:[^p6e]

| Scene | Game fps |
| --- | --- |
| Walking in the field | 18.4 |
| Field (on a bridge, nearly still) | 13.9 |
| Town dialogue | 18.9 |
| Battle, waiting for command | 28.9 |
| Battle, attacking | 27.5 |

### Finding the bottleneck

My first suspect was the GPU. Measurements showed it at about 54% busy, with room to spare. The thread running game logic (GameThread), on the other hand, was **saturating one CPU core at 88–96%**.[^p6a] Profiling by function showed that the biggest cost inside it was not the game code itself (about 11%) but **VU1 execution (about 55%)**.

> **VU1** is the PS2's vector unit. It handles calculations like transforming and lighting 3D models. In a recompiled game, the CPU has to run that unit's programs too.

### Optimization and verification

The hottest spot in the VU1 code was a short chain of instructions attached to every operation that checks whether the fast path is safe. I replaced it with a shorter instruction sequence. The result: **19.2 → 19.75 fps (+2.9%)** in the dialogue scene, and about 12% less VU1 generated-code cost per frame.[^p6b] Honestly, that's a small win.

> These before/after numbers (19.2 → 19.75 fps) were measured in a **campsite dialogue scene** during Phases 6-A and 6-B. The town dialogue figure in the table above (18.9 fps) comes from a different scene, measured later in Phase 6-E, so the two aren't directly comparable.

Most of the effort went into **proving that faster didn't mean different**:

- The old and new checks were compared across all 256 possible input combinations, with 0 mismatches.
- I built a tool that feeds the same VU1 input to both the recompiled code and the interpreter (a reference implementation that decodes one instruction at a time), then compares all registers, memory, and output packets.[^p6c]
- Synthetic data alone wasn't enough, so I **captured real VU1 states during gameplay**. All 248 inputs from a dialogue scene matched, and so did the later sets of 256 from the field and 247 from battle.[^p6d]

<details>
<summary>Going deeper: 25 mismatches that only appeared with synthetic data</summary>

Verification with synthetic inputs showed 25 state mismatches. All 25 came from synthetic data producing **invalid tags** at the graphics output stage. The interpreter stops there, and the recompiled code keeps going. With real gameplay captures, the count was 0.

However, those entry points were never called in the captured scenes. So their real-world state is recorded as **not yet verified**. I also haven't checked which behavior matches real PS2 hardware.

</details>

**It isn't at 30 fps yet.** The next step is a design study for running the VU1 path in parallel with game logic. An estimate based on measurements puts the expected gain around +10–18%. That's only an estimate, and nothing is implemented yet.[^p7a]

## 6. How I drove the AI agent

### Phases and approvals

The work was split into small phases, from Phase 0 (analysis) to Phase 6-E (a pre-optimization safety net: feature walkthrough, expanded VU1 captures, and per-scene performance baselines). Every phase followed the same loop:

1. I write the **brief**: scope, what not to do, and the definition of done.
2. The agent does the work and writes a **report**: changed files, numbers, and remaining issues.
3. I read it and **approve** before the next phase starts.

Every brief also repeated a few fixed rules. Never modify the original disc image. If an upstream file has to change, keep a separate copy of the patch. Back up saves before touching them.

### [Confirmed] / [Estimated] / [Unverified]

Every sentence in a report had to carry a tag:

- **[Confirmed]**: seen directly in logs, on the device, or in code
- **[Estimated]**: has supporting evidence, but not confirmed
- **[Unverified]**: not checked

This rule worked better than I expected. AI tends to write plausible reasoning as if it were fact. Forcing the tags leaves a visible line in the document that says "this is still a guess." Confirming or overturning those guesses then becomes the natural to-do list for the next phase.

### When the AI got it wrong

- **An fps reading from someone else's app.** Back in the software-renderer days, "game 29.8 fps" showed up on the device screen. It was actually the overlay of **a different app** that was open at the same time. The report corrected this to "fps not measured, feels very slow." After that I used dedicated instrumentation that measures only this app.[^p4]
- **The "basically an interpreter" diagnosis.** The first performance report estimated that the VU1 generated code was "basically an interpreter, since it calls a helper function for every instruction." In the next phase, reading the actual machine code showed those helpers were already inlined, so call overhead wasn't the problem. The real cost was the safety-check instruction chain.[^p6b] Because the first diagnosis was tagged [Estimated], the next step was naturally "confirm it first."
- The **29 → 23 entry points** story above is the same kind of mistake. The number was counted first, and the false positives were weeded out by actually decoding the code in the next phase.

In short, most mistakes were caught by **the next phase's measurements**. Asking the AI to "write down what you don't know" turned out to be faster than asking it to "get the right answer."

## 7. Wrapping up

What's left:

- **30 fps**: the VU1 parallelization design study is in progress.
- **Feature checks**: field movement, battle, menus, shops, saving, and resuming from pause are confirmed. The analog sticks, the remaining overlays such as the casino, actually staying at an inn, and video/voice sync are not checked yet.
- **Early music noise**: cause still unknown.

Next time, I plan to write about how the VU1 parallelization attempt went.

### About distribution

This is a personal research project based on **a disc I own**. I do not distribute game data, disc images, recompiled code, or APKs, and I won't provide them on request. The recompiled code contains the original game's code as-is.

### Credits

- [DQ8-Recompiled](https://github.com/Sinan-Karakaya/DQ8-Recompiled) (Sinan-Karakaya, GPL-3.0) — the starting point for this work
- PS2Recomp — the PS2 static recompiler and runtime used by DQ8-Recompiled
- **Lebungkun (레붕쿤)** — the Dragon Quest VIII Korean patch (Korean translation, fonts, patch code, Japanese-voice edition). Patch page: [Lebungkun's workshop](https://lebung.kun1.cloud/resources/dragon-quest-8-ps2/). This post does not distribute the patch. Please get it only from the original page.
- [FFmpeg](https://ffmpeg.org/) (LGPL-2.1+), [SDL3](https://www.libsdl.org/), [raylib](https://www.raylib.com/), [sse2neon](https://github.com/DLTcollab/sse2neon)
- Built with Claude Code (Anthropic) — the AI coding agent that did most of the implementation

Dragon Quest is a trademark of Square Enix. Copyright in the game screenshots belongs to their respective owners.

[^p0]: Phase 0 report (source analysis and compatibility check)
[^p1]: Phase 1 report (original vs. patched ELF diff: 3,793 bytes in 109 regions)
[^p2]: Phase 2 report (26 functions = 25 patch entry points + 1 installer, 0 stubs or errors)
[^p3]: Phase 3 report (first Android ARM64 build, 0.1.0-alpha)
[^p4]: Phase 4 report (9 padding and mid-entry spots fixed; fps mix-up corrected)
[^p5]: Phase 5 report (Vulkan renderer made the default)
[^p5b]: Phase 5-B report (minimal FFmpeg ARM64 build and integration)
[^aspect]: Project status document, 0.4.1-alpha aspect-ratio fix
[^audio]: Early audio noise diagnostic report
[^p6a]: Phase 6-A report (bottleneck analysis, dialogue scene)
[^p6b]: Phase 6-B report (VU1 check reduction replaced, 0.4.0-alpha)
[^p6c]: Phase 6-C report (VU1 differential testing tool)
[^p6d]: Phase 6-D report (248 dialogue inputs), Phase 6-E report (256 field and 247 battle inputs)
[^p6e]: Phase 6-E report (pre-optimization safety net: feature walkthrough, expanded VU1 captures, per-scene performance baselines)
[^p7a]: Phase 7-A design study (overlap ceiling 16–21% when parallelized, realistic gain +10–18% — estimate)
