# NFS: ProStreet (Xbox 360): survey and first recompile

This is the work-in-progress record of bringing *Need for Speed: ProStreet*
(EA Black Box, 2007) to this tree as a third game, `SB_GAME=prostreet`. It
covers the static survey, the first clean recompile, the boot (round 2) and
the first graphics and threading fixes (round 3).

All numbers come from the author's own USA disc. No game data is in the
repository: `game-prostreet/` and `ppc-prostreet/` are gitignored.

## The disc

| | |
|---|---|
| Image | `Need for Speed - ProStreet (USA) (En,Es).iso`, 7.5 GB, 57 files, 5,495,112,692 bytes |
| `default.xex` | 4.6 MB, SHA-256 `4f8b623a2a1ed06555b57da4e70411574ac962bce4b81bb100629ecc518275c2` |
| Title ID | `0x45410822` (from the XEX; `runtime/install/manifest_prostreet.inc`) |
| Other modules | none: no `.xexp` or extra `.xex`. `$SystemUpdate/su20076000_00000000` is the dashboard update, not game code. |
| Movies | `Movies/*.vp6`: EA's VP6 is decoded by the game itself, not the XDK's XMV player as in MW and Carbon (`.wmv`). So the XMV movie-pacing hooks have nothing to attach to. |
| Data | `NFS/*`: `.BIN`/`.BUN`/`.LZC` archives, the same EA asset family as Carbon's |

## The image (`survey/xexsurvey.cpp`)

XenonRecomp's loader decrypts and decompresses the XEX with no changes. The
image is at base `0x82000000`, size `0x01140000`, entry point `0x82A679C8`.

| Section | Start | End | Size |
|---|---|---|---|
| .rdata | 0x82000400 | 0x820F1354 | 0xF0F54 |
| .pdata | 0x820F1400 | 0x821344C0 | 0x430C0 |
| .text | 0x82140000 | 0x82ADCED4 | 0x99CED4 (9.6 MB; Carbon's is 10.1 MB) |
| .data | 0x82AE0000 | 0x8309C790 | 0x5BC790 |
| .XBMOVIE, .tls, .idata, .XBLD, .reloc | | | small |

These ranges are in `survey/games.py` under `prostreet`.

## Compiler helpers: all found

The XDK CRT layout is the same as Most Wanted's and Carbon's: restgpr =
savegpr + 0x50, and vmx_64 = vmx_14 + 0x94.

| Helper | Address | How it was found |
|---|---|---|
| savegprlr_14 / restgprlr_14 | 0x82A280A0 / 0x82A280F0 | xexsurvey byte pattern, one hit |
| savefpr_14 / restfpr_14 | 0x82A28720 / 0x82A2876C | pattern |
| savevmx_14 / restvmx_14 | 0x82A2A2A0 / 0x82A2A538 | pattern |
| savevmx_64 / restvmx_64 | 0x82A2A334 / 0x82A2A5CC | pattern |
| longjmp | 0x82A26C50 | The only `.pdata` function that loads r14 to r31 (18 `ld`, from r7). It uses `mtcrf` and calls RtlUnwind (thunk 0x82ADBA24). |
| setjmp | 0x82A28DB0 | A leaf. It has Carbon's prologue: hook check (`lis r4,0x830A` / `lwz` / `bnectr`, hook pointer 0x8309C704), then `mflr`/`mfcr` and 19 `std` into r3. |

## Imports

There are 349 distinct imports: 154 from xam.xex and 180 functions plus 15
data imports from xboxkrnl.exe. The recompiled code references 334 of them.
The counts below come from `scripts/gen_import_stubs.py`.

| | Count |
|---|---|
| Implemented by the runtime already | 208 |
| Stubbed already (`kernel/import_stubs.cpp`, shared with MW) | 101 |
| Stubbed for ProStreet (`kernel/import_stubs_prostreet.cpp`) | 25 |
| Data imports | 15, all handled generically by `kernel/module.cpp` |

None of the runtime's data imports is new. These function imports are ones
that neither MW nor Carbon uses:

- `IoDismountVolume`, `IoDismountVolumeByFileHandle`
- `MmLockAndMapSegmentArray`, `MmUnlockAndUnmapSegmentArray`
- `NtDeviceIoControlFile`, `NtReadFileScatter`, `NtWriteFileGather`. Scatter/gather reads are likely on the streaming path, so they are likely needed early.
- `StfsControlDevice`, `StfsCreateDevice`: save-game devices
- `XAudioGetSpeakerConfig`
- `XamTaskSchedule`, `XamTaskCloseHandle`, `XamTaskShouldExit`: XAM worker tasks
- `XeCryptSha`, `XeKeysConsolePrivateKeySign`, `XeKeysConsoleSignatureVerification`: save signing

The full network stack (NetDll, XNet, QoS) is imported, as in Carbon. The
offline stack from Carbon (`kernel/imports_net.cpp`) covers it.

## Recompile (phase 3)

The pipeline is the order in `config/prostreet/prostreet.toml`'s header:
XenonAnalyse, then `fix_switch_tables.py`, recompile, `find_missing_tables.py`,
`fix_switch_tables.py`, `leaf_switch_bounds.py --write`, recompile, and
`find_entry_points.py --write`.

| Pass | Fatal problems |
|---|---|
| First pass: .pdata only, XenonAnalyse's tables | 4,619. Almost all were jump tables in leaf functions without bounds, plus 3 unknown opcodes. |
| With leaf bounds (166) and inline tables (39) | 61 |
| With 2 hand-added tables and 2 stub bounds | 30, all from the 3 unknown opcodes |
| With XenonRecomp patch 0010 | **0** |

The result:
- 84,148 functions and 789 switch tables (5 dropped as borrowed bounds checks, 2 added by hand).
- 6 secondary entry points; Carbon also has 6.
- 173 MB of C++ in `ppc-prostreet/`.

Hand fixes, all in `survey/games.py`, each the same kind Carbon needed:

- **Two `b +4` tail-call stubs.** Without an explicit size XenonRecomp treats the `b` as internal and swallows the next function along with its jump tables.
  - 0x823C37C8, 0x10 bytes
  - 0x824BBC90, 0x28 bytes
- **Two byte-offset jump tables** that XenonAnalyse misses. Each is `lbzx r0,table,rI; add r12,base,r0; bctr` with no bounds check.
  - 0x8286ECE4: table 0x82071B70, index r10, 9 cases
  - 0x82898F34: table 0x820719B0, index r3, 12 cases

**New PPC instructions** (XenonRecomp patch 0010, `patches/xenonrecomp/0010-*.patch`):

| Instruction | Sites | Implementation |
|---|---|---|
| `vcmpgtuw` / `vcmpgtuw.` | 8 | Unsigned word compare: xor the sign bit, then signed compare |
| `vpkuwus` | 12 | Clamp to 0xFFFF, then `packus_epi32` |
| `vslo` | 10 | Whole-vector octet shift as a `pshufb` on XenonRecomp's reversed vector layout |

These are tested by `tests/instr/prostreet_*.s` (41 checks against the
independent Python model in `tests/gen_instr_tests.py`). The full suite is 395
tests: Xenia's, MW's, Carbon's and ProStreet's. All pass.

## Build wiring (`SB_GAME=prostreet`)

- **Engine paths.** A ProStreet build defines `SB_GAME_PROSTREET` and also
  `SB_GAME_CARBON`, so it takes Carbon's engine paths: the smaller Auto
  resolution budget, no Most Wanted PAL tables, MW-only settings hidden, and
  no MW 1600-pitch shadow target. Carbon's HDR grade is keyed by a Carbon
  shader hash, so it stays inert.
- **Identity.** ProStreet has its own app name, folders, installer subfolder
  and manifest (`game_info.h`, `user/paths.h`, `install/placement.h`,
  `install/manifest.cpp`).
- **Left out of the build:**
  - every game's hooks (`runtime/game/*.cpp`, `runtime/game/carbon/`), since they patch other games' addresses;
  - `debug/d3d_waits.cpp`;
  - `apu/ea_cpu_budget.cpp`, which hooks MW's or Carbon's EA mixer by address.
- **Its own game folder.** `runtime/game/prostreet/` holds no-hook stubs of the
  engine's game interface (`game/*.h`), as Carbon's `hfr.cpp`/`language.cpp`
  do. Nothing there patches a guest address yet.

## Boot (round 2): it boots and races

The game runs on macOS arm64 from intro to a race at 50-60 fps, with sound
and a PS4 pad. That took four runtime changes, each found from a crash or
a hang report:

| Symptom | Cause | Fix |
|---|---|---|
| Abort opening `NFS\ZDIR.BIN` | `NtQueryInformationFile` class 27, `XFileXctdCompressionInformation` | Answered as Xenia does: `STATUS_INVALID_PARAMETER` with a zeroed buffer, so the file is treated as not XCTD-compressed. Class 26 (sector, a path hash) was added too. |
| Exit at boot | `XamUserCreateAchievementEnumerator` was a stub | An empty enumerator |
| Exit at boot | `XAudioGetSpeakerConfig` was a stub | XCONFIG's user audio flags, the same word `ExGetXConfigSetting` gives |
| Black screen after the intro (hang report: the main thread in `SwitchToThread` loops) | The game's `GetExitCodeThread` (XAPI, `sub_82A6C9B8`) reads the KTHREAD's `SignalState` (+4) and exit status (+0x140). Runtime handles are host objects, so the loader thread looked alive forever. | Guest threads record their exit code. ProStreet's `GetExitCodeThread` is replaced (`game/prostreet/xapi_threads.cpp`). |

Most Wanted and Carbon never call these. Carbon, rebuilt from this tree,
still boots and renders.

## Graphics and threading (round 3): smoke, occlusion, flashes

Found from play reports and `Cmd+D` draw logs (one frame's draws with
their render state). Each fix is general, not a ProStreet address.

| Symptom | Cause | Fix |
|---|---|---|
| No tire smoke or dust near the player's car (distant opponents' dust drew) | ProStreet draws near particles in a quarter-size pass (320x180) whose depth is at EDRAM base 2000, inside the scene's 4x MSAA depth (base 1024, 1024 tiles). It never clears that depth itself: the scene's clear does, on the console. Here each layout is its own image, so it stayed at zero and every particle failed LEQUAL. | A depth clear also clears the other depth targets based inside the EDRAM tiles it covers (`ClearOverlappedDepth`, `gpu/renderer.cpp`). |
| Smoke drew through the car; opponents showed through walls until the game culled them | Pixel shader depth export (`oDepth`, export 61) was parsed but never written. Three shaders use it: the particle pass rebuilds its depth from the scene's resolved depth (`ps_fdcbf02e693d08f7`), its composite restores the scene depth with ALWAYS (`ps_9f1db8741c340c92`), and `ps_de0a7e1e097a427a`. | `gl_FragDepth = clamp(o_depth.x, 0, 1)` in shaders that export depth (`gpu/shader_translator.cpp`). Each such shader is logged once. |
| Single wrong frames ("blinks") in busy scenes: crowds, many cars. Not in empty areas, and at any internal resolution. | Lock-free handoffs between the game's threads rely on stores becoming visible in program order, as on the 360 and x86. ARM64 doesn't guarantee that. | `SB_GUEST_TSO`, on by default for ProStreet: guest loads are acquires and stores releases (`runtime/cpu/guest_tso.h`). A play test had no blinks, at the same 60 fps. Not yet narrowed to the handoff(s) that need it. |

Ruled out on the way: tile skipping, scaled resolution (the front buffer
never fell back to 1x in a race: `[front]` log lines), the shadow map, point
sprites and memexport.

## Feature parity (round 4)

Carbon's game hooks, found again in ProStreet by fingerprinting Carbon's code
(each site matches instruction for instruction; the evidence is in each
file's header). Shared code: Carbon's `game/carbon/frame_time.cpp` and
`d3d_waits.cpp` take their addresses as macros, and ProStreet's files include
them with ProStreet's.

| Feature | ProStreet sites | Notes |
|---|---|---|
| Game time in whole vblanks | main loop sub_825B6778, frame call 0x825B68A8 (GameFrameTime), quantiser sub_825CC498 (its call returns to 0x825B63B0), world sub_822A9E10 (WorldStepCount 0x822A9E98, WorldNoStep 0x822A9E64) | Same constants as Carbon. A smoke run: 0 frames without a world step. |
| D3D GPU waits | hang check sub_8286B308, fence wait sub_82853E70; device +10896 / +10908 | The device grew 128 bytes. Waits back off instead of spinning. |
| EA mixer budget | over-budget step sub_827F5860 (mixer 0x83073158) | Carbon's budget with the divisor baked into one float. |
| Fill Screen (Hor+/Vert+) | UltrawideProjection 0x821DECCC (views 1, 2, 5, 6, 40), UltrawideFrontEnd 0x82284124, matrix cache 0x82BFD5C4, mirror/PIP sub_82276488 | On only while 3D views are drawn (VP6 movies have no aspect to patch, so they stay 16:9). |
| Language | SetCurrentLanguage sub_824379D8 (boot call returns to 0x824372CC), speech lookup sub_8234D918 | 15 text languages on the disc; speech English only. |
| Shadow Resolution | the 1600x1600 shadow map (base 48) | Offered, as in Most Wanted. |

Not ported, and why:
- **Nitrous light trails:** ProStreet's RenderFlares (sub_82698F20) has no
  ring of three matrices, so its trails can't shrink at 60 fps.
- **HDR highlights:** ProStreet's scene targets are 8-bit (format 0), so
  there is no light above white to recover. HDR output is the presenter's.
- **Movie pacing, split screen:** not wanted for now.

Checked: the 5 dropped switch tables. Four were decoded again as inline
tables; the fifth (0x824418F8) is unreferenced dead code whose switch the
recompiler emitted correctly. The third depth-exporting shader
(`ps_de0a7e1e097a427a`) is correct by construction since the depth-export fix.

## Round 5 (2026-11-27): fixes from the OotP port

The Harry Potter: Order of the Phoenix port (`hp5-ootp-x360-port`, built from Undercover's
copy of this tree) found general runtime and XenonRecomp bugs. Each was checked on ProStreet
(2x, a throwaway `HOME`, the first career race, driving with RT held) before it was taken.

| Fix | ProStreet evidence | Taken |
|---|---|---|
| XenonRecomp 0011-0014; a branch to an address that starts no function is FATAL (0014) | 27 FATAL = the released build's 27 `// ERROR` drops (below) | yes, then 0 FATAL |
| `ExGetXConfigSetting`: AV region fell into the user category; `USER_COUNTRY` is 1 byte | ProStreet asks only for category 3 settings 0x0009 and 0x000A (`[xconfig]` log) | yes (general kernel bug, no effect here) |
| Write watch: wait for GPU reads of the other guest pages before opening a 16 KB host page | Old rule (`NFSMW_GUARD_NEIGHBOURS=0`): 161 guest pages opened with a GPU read pending, **0 changed while open** (`NFSMW_GUARD_RACE=1`), 0 glitches (`NFSMW_GLITCH_WATCH=1`). New: 206 waits, 0 gave up, 0 glitches; 43.5 against 44.5 fps, guard stalls the same | yes (same code, latent here) |
| `PropagateDrawClear` (`gpu/draw_clear.h`): a 4x MSAA clear rectangle also clears the aliased 1x layouts | Fires every frame: colour base 0 and depth base 1312 at pitch 640 over 1280, depth base 48 at pitch 800 over 1600 (~16,000 by frame 14,600); no visible difference, 45.6 fps | yes, with `NFSMW_DRAW_CLEAR=0` to turn it off (A/B) |
| Edge snap (`gpu/edge_snap.h`): a light line on the top/left edge at 2x/3x | None at 2x: menus row 0 108.3 / row 1 108.4, column 0 137.1 / column 1 137.4, the same as 1x; black frames 0.0. The title movie's darker row 0 (78 against 113) is in the 1x run too | no |

**What the 27 dropped branches were.** With 0014 the config gave 27 FATAL to 17 targets, all
in the XDK/XAPI library (0x82A34FE4-0x82A6C544):
- 25 sat in **bogus functions made of the 8 bytes before each C++ exception-handling function**
  (the language handler's address and its data; the function's `.pdata` entry has the
  ExceptionFlag). XenonRecomp's leftover scan reached those bytes first, decoded them as code
  and ran on into the real function (`sub_82A6BD48` over the real `sub_82A6BD50`), cutting
  fragments after it (`sub_82A6C3D0`, `sub_82A6C408`, ...). The real functions had no drop;
  nothing called the bogus ones. `survey/eh_data_ranges.py` writes the 59 headers as
  `data_ranges` (patch 0011). `find_entry_points.py` then keeps 8 `__try` scope-table handlers
  callable (until then function starts only through the split). Its parse of the configured list
  also read the `in .pdata fn 0x...` comment addresses (Undercover's finding); fixed, same 15 entries.
- 2 in a tree-iterator leaf at 0x82A4DBB8 (no `.pdata`) split into three functions: its `b` to
  its own `blr` (r3 already set) became a `return` (same effect), and a dead `b` after it.
  Manual bounds 0x82A4DBB8, 0xC0 bytes (`survey/games.py`).

Result: 0 FATAL, 0 `// ERROR` markers, 61 bogus or fragment function starts gone (none
referenced by the runtime or the generated code), no new ones.

## Round 6 (2026-11-27, v0.1.1): fixes from the HBP port

The Half-Blood Prince port (`hp6-hbp-x360-port`, from the OotP tree) found three more general
runtime bugs; all are in, none changed what ProStreet shows. Runs: 240 s each, a throwaway
`HOME`, the disc extracted fresh, a new career into the first race (`NFSMW_INPUT_SCRIPT=`
`20-90/4:START,93:LR,95:A,100-150/2:A,121-131/10:START,155~470:RT`),
`NFSMW_GLITCH_WATCH=1`. A: the build before (43f7d54); B: the fixes with
`NFSMW_TILE_PREDICATE=0`; C: the fixes. All three: no crash or hang, `[perf]` at 60.0 fps in
100 of 115 / 103 of 115 / 102 of 118 lines, the same 7 `[glitch]` frames at the same scripted
moments (scores -92.4, -80.5, 14.2, -21.0, -20.7, -22.2, -14.8 in A; C one more, 41.5, at a
menu change), menus and the race look the same in shots at the same times.

| Fix | ProStreet evidence | Taken |
|---|---|---|
| Wait order (`kernel/wait_queue.h`): a semaphore's count or an auto-reset event's signal goes to the threads already waiting, oldest first | boots, menus, saves and races as before | yes (general kernel bug) |
| Rectangle lists in both corner orders (`gpu/rect_list.h`) + `draw_clear.h` `EdramBounds` | menus, the race and the drawn clears look the same | yes |
| Predicated tiling with per-tile bin masks (`gpu/tile_predicate.h`) | `NFSMW_LOG_PREDICATE=1`: three tiles (selects `80000003`, `C`, `30`); scene draws carry mask `FFFFFFFF` in tile 0 and `8000003F` in tiles 1 and 2; masks `3`, `C`, `30` are each tile's own copy (about 15 draws a frame each). Draws only the new rule runs: 0 | yes (latent here), `NFSMW_TILE_PREDICATE=0` turns it off |

`ctest -j3`: 102 of 102 passed.

## Round 7 (2026-11-28, v0.1.2): fixes from the Deathly Hallows - Part 1 port

The Deathly Hallows - Part 1 port (`hp7-dh-part1-x360-port`, from the HBP tree) found a
recompiler bug and more general runtime bugs. Runs: 360 s each, a throwaway `HOME`, the disc
extracted fresh, a new career into the first race (the round 6 script), `NFSMW_GLITCH_WATCH=1`,
on a machine shared with another agent's builds (load average 10-13). A: the v0.1.1 build
(2f8bccc, recompiled with 0001-0014); B: the fixes. Both: no crash or hang, the same
`[glitch]` frames at the same scripted moments (title movie and menu changes: A 8, B 7), menus,
the countdown and the race look the same in shots at the same times. Race (170-360 s): A 50.1
fps mean (17 of 77 `[perf]` lines at 60), GPU busy 16.4 ms; B 59.0 fps (78 of 93 at 60), GPU
busy 13.8 ms. Audio: 222,068 and 217,680 XMA frames decoded.

| Fix | ProStreet evidence | Taken |
|---|---|---|
| XenonRecomp 0019: `bdzlr`/`bdnzlr` don't end a function (XenonAnalyse took them as `blr`) | One function changed: the CRT `memset` `sub_82A28680` (no `.pdata`, 1462 call sites) ended at its first `bdzlr`, so a length 2 or 3 bytes past a word left the last 1-2 bytes unset (DH1's heap corruption). Its two tail fragments `sub_82A28710`/`sub_82A28718` are gone (nothing referenced them); 0 FATAL, 0 `// ERROR` | yes |
| `NtSuspendThread`/`NtResumeThread` write the previous suspend count | general kernel bug; boots and races as before | yes (`KeInitializeDpc` from the same commit: not imported by ProStreet) |
| XNotify listeners are waitable; a wait on a non-waitable handle is logged once | no `[kernel] wait on handle` line in any run | yes |
| `MmQueryStatistics` leaves the runtime's 64 MB heap out of the title's pages | its one caller is XAPI's `GlobalMemoryStatus`; ProStreet runs with the old count | no: it would change the game's memory sizing for no seen bug |
| `XamContentGetCreator`/`GetDeviceState` complete their XOVERLAPPED, return `ERROR_IO_PENDING` | career created and saved ("Saving ..."), the race started as before | yes |
| Bounded pipeline waits after a loading screen (`gpu/pipeline_wait_budget.h`) | first race load, fresh cache: draws skipped while pipelines compile, as before | yes |
| XMA through XAudio's registers (`cpu/guest_mmio.h`) | 0 register kicks, locks or clears in 360 s with it built in: EA's audio uses the `XMA*` imports | no (not needed) |
| tfetch filter overrides (`gpu/texture_filters.h`) | 0 fetch constants changed in a 260 s run (temporary counter) | yes (latent here) |
| Front buffer at the display scaler's shape (`gpu/scaler.h`) | `[video] display scaler: source 1280x720, output 1280x720 (front buffer 1280x720)`: shown as before | yes (no effect here) |
| Pixel parameter generation (`gpu/param_gen.h`) | ProStreet sets it: 9,120 draws in the race's first 25 s (temporary counter). Shots with `NFSMW_PARAM_GEN=0` and without at the countdown and the first corners: no difference seen | yes |
| Pipeline warm-up (`pipelines.list`) and the pipeline cache made on its own thread | first run: `pipeline cache: 0 KB loaded (0.0 s, in the background)` | yes |
| Dispatcher: one condition variable per wait (`kernel/wait_queue.h`) | the race's frame rate above (A/B under the same load) | yes, `NFSMW_WAKE_ALL=1` for the broadcast |
| Repeated resolves skipped, resolves that write a page or texture whole (`gpu/resolve_repeat.h`, `resolve_cover.h`) | 0 repeats skipped; 14 stores a frame into textures written whole; `NFSMW_AB=3` in-run: 43.4 against 43.6 fps | yes |
| Occlusion: a provisional END report (`gpu/zpd_report.h`) | one query a frame in the race, each END reported provisionally first | yes, `NFSMW_OCCLUSION_PROVISIONAL=0` to turn it off |
| `draw_clear`: a depth-only rectangle clear with alpha test on is a clear | 0 such clears in 260 s (temporary counter) | yes (latent here) |

Not taken: DH1's own hooks, keyboard layout, `XGetGameRegion`, frame-rate and cutscene hooks,
XenonRecomp 0015-0018 (no FATAL here without them) and 0020 (speed; needs a per-game list).
The pipeline warm-up commit moved Carbon's HDR grade check into `NewShader` (`MarkHdrGradeShader`),
so a shader made by the warm-up gets it too.

`ctest -j3`: 112 tests, 109 passed; `swapchain_use_test` passed alone; `game_identity_test` and
`game_identity_carbon_test` pass on a clean export of the commit (they fail in this checkout only
because of uncommitted deletions under `scripts/ios/`). `tests/run_instr_tests.sh`: 395, 0 failed.

## Round 8 (2026-11-28): fixes from the Deathly Hallows - Part 2 port

Taken: XAM `XamShowMessageBoxUIEx` / `XamShowKeyboardUI` answered instead of stubs that end
the game, and `XamUserGetSigninState` signs in user 0 only (ProStreet imports all three; not
called in these runs); the GPU diagnostics (`NFSMW_DUMP_SHADERS`, `NFSMW_LOG_PS_TEXTURES`,
`NFSMW_GPU_EXP` 32/64/128); plain vertex shaders for every draw but rectangle lists
(`NFSMW_VS_PLAIN`): paired `NFSMW_AB=4` in the first race at 2x (3,400-8,600 draws a frame),
GPU busy 11.5 -> 11.2 ms, 37 of 55 window pairs faster; untouched pages of a scaled resolve left
unfilled (`NFSMW_RESOLVE_UNTOUCHED`): latent, 0 such pages a frame (paired `NFSMW_AB=8`: no
difference). Picture: the race at 165 s with `NFSMW_VS_PLAIN=0` and without (lap time 7.18 /
7.21 s): the same. Runs: a new career into the first race (the round 6 script), 2 x 240 s and
2 x 172 s at 2x, the disc extracted fresh, a throwaway `HOME`: no crash, no new log lines.
`ctest -j4`: 111 tests, 109 passed; `game_identity_test` and `game_identity_carbon_test` fail
only because of the uncommitted `scripts/ios/` deletions, as in round 7.

## Risks and next round

1. **Imports on the boot path.** Implement the new imports the boot actually
   hits, found with the kernel trace. Scatter/gather file I/O and the STFS
   device are the likely first ones.
2. **The 5 dropped tables.** These are the "borrowed bounds check" tables
   from `fix_switch_tables.py`. Check that they are not real switches.
   XenonRecomp raised no error for them.
3. **GPU.** ProStreet is a later, heavier renderer (2007). Expect new Xenos
   features in `shader_translator.cpp` and `renderer.cpp`. The method is
   `NFSMW_DUMP_SHADERS`, then `survey/xenos_survey.cpp`.
4. **Game hooks to find again.** Carbon's are the fingerprints, since the
   engine lineage is the same:
   - the frame-time lock
   - the D3D GPU-wait busy-spin (`game/carbon/d3d_waits.cpp`)
   - the render-queue barriers
   - the EA mixer budget
5. **Movies.** VP6, decoded in software by the game, so there is no XMV
   pacing to port. Its cadence may still need a look.
