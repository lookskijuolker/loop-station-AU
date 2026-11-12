# Plugin development reference for this Mac

Everything learned while building LoopStation, so the next plugin for this machine can
skip the troubleshooting. Each item is marked:

- **[verified]** — tested on the target Mac itself.
- **[CI]** — only seen in the GitHub build, on a newer macOS.
- **[untested]** — expected to be true, but never tried on this system.

The working example of everything below is this repository. To start a new plugin, see
[Starting a new plugin](#starting-a-new-plugin).

## 1. The target system

| | |
|---|---|
| Computer | Intel MacBook Pro (x86_64) |
| macOS | 10.12.6 Sierra |
| Host | Logic Pro X 10.2.3 |
| Plugin format | AUv2 `.component`, 64-bit, x86_64 only |
| `auval` on the Mac | version 1.6.1a1 |
| Python on the Mac | built-in Python 2.7 (used for the load test script) |

Nothing can be built on the Mac itself with a current toolchain. Builds come from GitHub
Actions and are copied over.

## 2. The build recipe that works

| Setting | Value | Why |
|---|---|---|
| Framework | **JUCE 7.0.12**, fetched by CMake | Last JUCE 7. Supports deployment targets back to 10.9. JUCE 8 was not tried. |
| Language | **C++17**, extensions off | JUCE 7 needs it. C++20 library features mostly need a newer macOS. |
| Deployment target | `CMAKE_OSX_DEPLOYMENT_TARGET=10.12` | Must be set **before** `project()`. |
| Architecture | `CMAKE_OSX_ARCHITECTURES=x86_64` | Set as a CMake variable, **not** as an environment variable (see juceaide below). |
| Generator | `Unix Makefiles` | Avoids Xcode project checks on old deployment targets. |
| Formats | `FORMATS AU` only | |
| CI runner | `macos-14` (Apple silicon, cross-compiling) | Has Xcode 15.x, the oldest on GitHub runners. |
| Xcode | Oldest **15.1 or later** on the runner | 15.0.x is refused by JUCE (see section 4). |
| Code signing | None | Not needed on Sierra / Logic 10.2.3. **[verified]** |
| Splash screen | `JUCE_DISPLAY_SPLASH_SCREEN=0` | Allowed because the project is GPLv3. |

Status: binaries built this way load, pass `auval`, and run in Logic on the target Mac.
**[verified]**

Facts about the toolchain:

- **No GitHub runner has an Xcode that officially supports 10.12.** Xcode 14 and later
  officially start at 10.13. Xcode 15 still produces working 10.12 binaries. **[verified]**
- **Fallback if a future build stops working:** build with Xcode 13.2.1 on a Mac running
  macOS 11 or 12, or on a self-hosted runner. **[untested]**
- **juceaide.** JUCE builds a helper tool during the CMake configure step, for the build
  machine's own CPU. That works as long as `CMAKE_OSX_ARCHITECTURES` is passed with `-D`
  or set in `CMakeLists.txt`. **[CI]**
- **Runner retirement.** When GitHub retires `macos-14`, try `macos-15` or
  `macos-15-intel`. Both only have Xcode 16. **[untested]**

## 3. This Mac's CoreAudioKit is broken — never link it

This was the biggest problem, and it is specific to this machine.

- **Symptom:** `auval` and Logic report `FATAL ERROR: OpenAComponent: result: -1` and
  "couldn't be opened".
- **Cause:** the system's `CoreAudioKit.framework` loads Apple's private
  `MobileDevice.framework`. The copy on this Mac is newer than Sierra and needs
  `_xpc_file_transfer_create_with_fd`, which Sierra's `libSystem` doesn't have. So
  CoreAudioKit cannot load at all, and neither can any plugin that links it.
  **[verified]**
- **Rule:** a plugin for this Mac must not link CoreAudioKit. JUCE's AU wrapper links it
  by default but only needs it for hosting other AUs.
- **Consequences:**
  - No hosting of other AUs inside a plugin (`JUCE_PLUGINHOST_AU` must stay off).
  - No Apple generic AU view.
  - Third-party AUs that link CoreAudioKit will also fail on this Mac.
- **Possible system repair:** restore a Sierra-compatible `MobileDevice.framework`
  (normally from the iTunes or device-support package for Sierra). **[untested]** It
  changes system files, so treat it as a separate, deliberate job.

How the build removes it (in `CMakeLists.txt`, right after JUCE is fetched):

```cmake
loopstation_unlink_framework(juce_gui_extra WebKit)
loopstation_unlink_framework(juce_audio_plugin_client_AU CoreAudioKit)
```

The helper deletes the framework from the JUCE target's `INTERFACE_LINK_LIBRARIES`. If
any code really needed the framework, the link would fail with undefined symbols.

Other link rules that keep the framework list short:

- Link `juce::juce_audio_processors`, **not** `juce::juce_audio_utils`. The latter adds
  DiscRecording and modules that aren't needed.
- WebKit has to be removed explicitly. `juce_gui_extra` links it even with
  `JUCE_WEB_BROWSER=0`, and `-Wl,-dead_strip_dylibs` does not drop it. **[CI]**
- Keep `-Wl,-dead_strip_dylibs` on the `_AU` target anyway. Linker options must go on
  `<Name>_AU`, not on the shared-code target, which is a static library.

Frameworks that load fine on this Mac **[verified]** (from `sierra_dlopen_test.py`):
Accelerate, AppKit, ApplicationServices, AudioToolbox, AudioUnit, Cocoa, CoreAudio,
CoreFoundation, CoreGraphics, CoreImage, CoreMIDI, CoreServices, CoreText, CoreVideo,
DiscRecording, Foundation, IOKit, ImageIO, Metal, MetalKit, QuartzCore, Security, WebKit.

Only **CoreAudioKit** failed. Any framework not in this list is unknown: add it to
`scripts/sierra_dlopen_test.py` and run that on the Mac before depending on it.

## 4. Build errors already solved

| Error | Cause | Fix |
|---|---|---|
| `#error Please upgrade to Xcode 15.1 or higher` | JUCE 7.0.12 refuses Xcode 15.0.x, whose linker can produce broken binaries. | The workflow skips `Xcode_15.0*` and picks the oldest 15.1+. |
| WebKit still linked after `-dead_strip_dylibs` | JUCE links it by full path. | Remove it with `loopstation_unlink_framework`. |
| A `run:` step with `\| tee` passes although the command failed | GitHub's default shell has no `pipefail`. | `defaults: run: shell: bash` in the workflow. |
| "Run workflow" button missing | GitHub only shows it for workflows on the default branch. | Merge the workflow into `main`. |
| `git push` 403 from the Claude session | The Claude GitHub App wasn't authorised for the repo. | Authorise it once at claude.ai → connect GitHub. |

## 5. C++ features to avoid (Sierra's libc++ is old)

Code using these can compile and still fail to load on 10.12 with "Symbol not found".

| Avoid | Use instead |
|---|---|
| `std::filesystem` | `juce::File` |
| `std::optional::value()`, `std::get` / `std::visit` on `std::variant`, `std::any_cast` | `has_value()` and `*opt`, `std::get_if`, JUCE types |
| `new` on over-aligned types (`alignas(32)` and up) | `juce::HeapBlock`, or alignment ≤ 16 |
| `std::to_chars` / `std::from_chars` for floating point, `std::format` | `juce::String` |
| `std::atomic::wait/notify`, `std::latch`, `std::barrier`, semaphores, `std::jthread` | `juce::WaitableEvent`, `juce::Thread`, plain atomics |
| `std::pmr` | Preallocated buffers |
| Apple APIs newer than 10.12 without `@available` | Guard them (`-Wunguarded-availability` warns) |

`scripts/check_macos_compat.sh` fails the build if the binary references the runtime
symbols behind these. The list can't be complete, so the real test stays `auval` on the
Mac.

Used without problems in LoopStation **[verified]**: `std::atomic`, `std::vector`,
`std::unique_ptr`, `std::string`, lambdas, `<cmath>`, `<algorithm>`.

## 6. Plugin types in Logic Pro X 10.2.3

| AU type | JUCE settings | Where it goes in Logic | Status |
|---|---|---|---|
| Effect `aufx` | `AU_MAIN_TYPE kAudioUnitType_Effect`, `NEEDS_MIDI_INPUT FALSE` | Audio track → **Audio FX** slot → Audio Units | **[verified]** (step-1 gain plugin) |
| MIDI-controlled effect `aumf` | `AU_MAIN_TYPE kAudioUnitType_MusicEffect`, `NEEDS_MIDI_INPUT TRUE`, `IS_SYNTH FALSE` | Software instrument track → **Instrument** slot → **AU MIDI-controlled Effects**; audio source chosen in the plugin window's **Side Chain** menu | **[verified]** (LoopStation) |
| Instrument `aumu` | `IS_SYNTH TRUE` | Instrument slot → AU Instruments | **[untested]** |
| MIDI effect `aumi` | `IS_MIDI_EFFECT TRUE` | MIDI FX slot | **[untested]** |

What works in Logic 10.2.3 **[verified]**:

- **MIDI into an `aumf` plugin.** Notes and CCs arrive when the instrument track is
  selected or record-armed.
- **Audio into an `aumf` plugin** through the Side Chain menu. LoopStation declares a
  main stereo input *and* a stereo side-chain input bus and adds them together. Which of
  the two Logic uses was never checked, so keep both.
- **Host timing** through `juce::AudioPlayHead::getPosition()`: BPM, time signature,
  playing/stopped, position in quarter notes (ppq), and the last bar start. Bar-locked
  looping built on these works, including when the playhead moves and in cycle mode.
- **A custom JUCE editor window** (sliders, buttons, combo boxes, labels, a 30 Hz timer).
- **Parameters** (`AudioProcessorValueTreeState`, float and choice types) and **state
  saved with the project** (`getStateInformation` / `setStateInformation`), including
  extra data stored as properties on the state tree.
- **Mono and stereo layouts.** `auval` tests both.

Not established:

- An `aufx` effect is not expected to receive MIDI in Logic. That is why LoopStation is
  `aumf`. **[untested]** on this Mac.
- A live input on an audio track only reaches an `aufx` effect while the track is
  record-armed or input monitoring is on. **[untested]**
- OpenGL or Metal rendering in the editor, AUv3, multi-output plugins, and plugins
  producing MIDI. **[untested]**

## 7. Plugin identity rules

- Logic identifies a plugin by **type + subtype + manufacturer** (for example
  `aumf Lsl1 Lsau`) and the bundle ID. Changing any of them makes Logic see a different
  plugin, and saved projects lose it.
- **Manufacturer code:** 4 characters, at least one upper-case letter. This project
  uses `Lsau`.
- **Plugin code:** 4 characters, unique per plugin. Used so far: `Lsg1` (gain test),
  `Lsl1` (LoopStation).
- **Decide the type before real projects use the plugin.** Changing `aufx` to `aumf`
  later means a new plugin.
- **Bump `VERSION`** in `CMakeLists.txt` for every build you hand over, so Logic rescans.
- Use a `PRODUCT_NAME` without spaces. It becomes the `.component` file name and keeps
  Terminal commands simple.

## 8. Install and verify on the Mac

All **[verified]**. `INSTALL.md` has the full version.

```sh
# 1. Install (Logic closed). The artifact is a zip containing a second zip.
rm -rf ~/Library/Audio/Plug-Ins/Components/LoopStation.component
cp -R ~/Downloads/LoopStation.component ~/Library/Audio/Plug-Ins/Components/

# 2. Remove the quarantine flag (the plugin is unsigned)
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/LoopStation.component

# 3. Rescan and validate (type, subtype, manufacturer)
killall -9 AudioComponentRegistrar
auval -v aumf Lsl1 Lsau          # must end with: AU VALIDATION SUCCEEDED.
```

Then open Logic. If it still shows an old result or an old build, open **Logic Pro X ▸
Preferences ▸ Plug-in Manager**, select the plugin, and click **Reset & Rescan
Selection**. Logic remembers a failed validation until you do.

Packaging notes:

- CI zips the bundle with `ditto -c -k --keepParent`, because GitHub's artifact upload
  doesn't keep file permissions. That is why the download is a zip inside a zip.
- Artifacts need a GitHub login and expire after 90 days.

## 9. Troubleshooting on the Mac

| Symptom | Meaning | What to do |
|---|---|---|
| `OpenAComponent: result: -1`, "couldn't be opened" | macOS could not load the binary. | Run `python sierra_dlopen_test.py` (shipped in every artifact). It names the failing framework or symbol. |
| dlopen error: `image not found`, with nothing else | The binary isn't at that path. | Check the bundle is at `…/Components/Name.component/Contents/MacOS/Name` and not nested or renamed. |
| dlopen error: `Symbol not found … Expected in: …` | The binary, or a framework it links, needs something Sierra lacks. | If it names a framework, stop linking that framework. If it names a C++ symbol, see section 5. |
| `CoreAudioKit FAILED` in the script output | Expected on this Mac (section 3). | Ignore it. Only the last line, `ok plugin binary`, matters. |
| Plugin missing in Logic after install | Logic hasn't rescanned, or it failed validation earlier. | Plug-in Manager → Reset & Rescan Selection. |
| `auval -a` doesn't list the plugin | The component registrar hasn't rescanned. | `killall -9 AudioComponentRegistrar`, then try again. |

To load a binary by hand and see the real error:

```sh
python -c "import ctypes; ctypes.CDLL('/full/path/Name.component/Contents/MacOS/Name'); print('loaded OK')"
```

## 10. What CI checks, and what it can't

`.github/workflows/build-au.yml` runs on every push:

1. Unit tests for the plain C++ code, with address and undefined-behaviour sanitizers.
2. The x86_64 build for 10.12.
3. `scripts/check_macos_compat.sh`, which fails the build unless:
   - the binary is x86_64 only;
   - its minimum OS is 10.12;
   - it references no C++ runtime symbols missing on Sierra;
   - it links none of CoreAudioKit, WebKit, DiscRecording, MobileDevice,
     UniformTypeIdentifiers.
4. `auval` under Rosetta. This step cannot fail the build, and it runs on a newer macOS.
5. Packaging and artifact upload.

CI cannot run Sierra or Logic. A green build has still failed to load on the Mac once
(the CoreAudioKit problem), so every new plugin needs `auval` and a Logic check on the
Mac itself.

## 11. Code patterns that worked

- **Keep the audio logic in plain C++ with no JUCE** (`LooperEngine`, `MidiMap`). It can
  then be unit-tested on any machine, which caught bugs before any build reached the Mac.
- **Real-time safety:**
  - allocate all memory in `prepareToPlay`;
  - no locks or allocation on the audio thread;
  - UI → audio through atomics (button presses as an atomic bit mask);
  - audio → UI through atomics, read by a timer.
- **Sample-accurate MIDI:** split the audio block at each MIDI event's sample position.
- **Click-free switching:** 5 ms fades for start, stop and overdub; 2 ms fades at a loop
  seam; a 20 ms smoother for level knobs.
- **Host sync:** compute grid lines from ppq, time signature and last bar start for each
  event. Re-align to the host's position at the start of each block when more than 2 ms
  off.
- **Side-chain input:** declare it as a second input bus and accept mono, stereo or
  disabled in `isBusesLayoutSupported`.

## Starting a new plugin

1. Copy from this repository: `CMakeLists.txt`, `.github/workflows/build-au.yml`,
   `scripts/`, `INSTALL.md`, and this file.
2. In `CMakeLists.txt`, change:
   - the `juce_add_plugin` target name, `PLUGIN_NAME` and `PRODUCT_NAME`;
   - `BUNDLE_ID`;
   - `PLUGIN_CODE` (new and unique);
   - `AU_MAIN_TYPE`, `IS_SYNTH`, `NEEDS_MIDI_INPUT` (section 6);
   - the source file list.

   Keep the two `loopstation_unlink_framework` lines, the deployment target and
   architecture, C++17, and `-Wl,-dead_strip_dylibs`.
3. In the workflow, change the `env:` block (target, component path, zip name, AU type,
   subtype, manufacturer), the unit-test file list, and the artifact name.
4. In `scripts/sierra_dlopen_test.py`, change the plugin path. Add any new framework the
   plugin links.
5. Push, download the artifact, and run section 8 on the Mac **before** writing much
   code. A pass-through version that loads proves the setup.
6. If the plugin needs a framework or feature marked **[untested]** here, test that one
   thing first with a minimal build.
