# Side-by-Side Splitscreen for Halo 3 (Ultrawide)

This is an implementation plan for adding a **side-by-side (vertical-divider) 2-player splitscreen layout** to AlphaRing for Halo 3 / MCC, intended primarily for ultrawide monitors where the default top/bottom layout wastes screen real estate.

**Audience:** an agent (or developer) working on Windows with MSVC + CMake who has not seen the prior research conversation. Everything needed should be in this file.

**Branch:** `feature/side-by-side-splitscreen` (already created).

---

## 1. Goal

Add an ImGui toggle under the Halo 3 menu that flips 2P splitscreen viewport layout from default (top/bottom) to side-by-side. When OFF, behavior must be identical to vanilla. Must survive entering/leaving Halo 3 cleanly.

Out of scope for this first cut: Halo 1, 2, 4, Reach, ODST. They each have a separate engine module with their own viewport table at unknown offsets — not exposed by libmcc yet. See §8.

---

## 2. Why this is feasible without reverse engineering

The submodule `dep/libmcc` already exposes the Halo 3 splitscreen layout table:

**`dep/libmcc/include/libmcc/module/halo3/render/view/render_player_view.h`:**
```cpp
namespace libmcc::halo3 {
    enum e_splitscreen_res { };

    struct s_splitscreen_view_config {
        real_rectangle2d bounds;       // {x0, x1, y0, y1} normalized 0..1
        e_splitscreen_res splitscreen_res;
    };

    class c_splitscreen_config {
        std::array<std::array<std::array<s_splitscreen_view_config, 4>, 4>, 2>* m_config_table() {
            return REF<...>(s_data_offset_table::c_splitscreen_config__m_config_table);
        }
    };
}
```

**`dep/libmcc/include/libmcc/module/halo3/native.h`:**
```cpp
MAKE_OFFSET_TABLE_ITEM(c_splitscreen_config__m_config_table, 0x8ADFC0, nullptr);
```

So `halo3.dll` keeps splitscreen layout in a static `[2][4][4]` table at RVA `0x8ADFC0`. We patch entries in this table at runtime — no hooks, no detours, no opcode patches. Just data.

`real_rectangle2d` is defined in `dep/libmcc/include/libmcc/math/geometry.h`:
```cpp
union real_rectangle2d {
    real n[4];
    struct { real x0, x1, y0, y1; };
};
```

Values are normalized screen-space fractions. Default 2P entries are `{0,1,0,0.5}` and `{0,1,0.5,1}` (top/bottom). Side-by-side is `{0,0.5,0,1}` and `{0.5,1,0,1}`.

### Dimension layout — confirmed and unconfirmed

| Dim | Confirmed meaning | Confidence |
|-----|-------------------|------------|
| `[2]` outermost | Aspect bucket (likely 4:3 vs 16:9, possibly primary vs fallback) | Unconfirmed — patch BOTH slots to be safe |
| `[4]` middle | `total_player_count - 1` (index 1 = 2P) | High confidence (matches Halo engine convention) |
| `[4]` innermost | View index within that layout (0 = player 0, 1 = player 1, …) | High confidence |

Because `[2]` is unconfirmed, **§5 includes a diagnostic phase that dumps the table contents to the debug console first**, before changing anything. Run that, copy the output, then proceed. Don't skip it — it confirms our assumptions or tells us what they should be.

---

## 3. Where the patch hooks into AlphaRing's lifecycle

The mod gets `halo3.dll`'s base address via `mcc_impl_2.cpp`'s `game_globals_state_launch_update`. When MCC reaches state `11` for a Halo 3 session, AlphaRing stashes `libmcc::halo3::hModule` and calls `module_manager()->get(_module_halo3)->initialize(hModule)`. By that point the DLL's static initializers have populated the splitscreen table, so it's safe to read/write.

We don't need to add a new module hook. We simply call `apply_splitscreen_override()` whenever the toggle flips, plus once at module-init to apply persisted state. Reading/writing the table is just memory access — no thread-safety concern beyond not racing with engine reads, which only happen during render setup; calling from the render thread (i.e. from inside the existing `player_view_render` hook) is safest. We'll do it via the ImGui toggle (UI thread) plus a one-shot apply on first `player_view_render` after module load — see §5.

---

## 4. Prerequisites (Windows host)

- Windows 10/11 with **Visual Studio 2022** (Desktop development with C++ workload, including MSVC v143 toolset, C++ CMake tools, Windows 10/11 SDK)
- `git` (for submodules — already populated in this clone, but verify with `git submodule status`)
- MCC installed via Steam, **game version 1.3528.0.0** (the offset is hardcoded for this version — different version = different offset, and the mod will likely crash or no-op)
- The Steam version of MCC (mod does not work on Microsoft Store / Game Pass build per release notes)

---

## 5. Implementation

### 5.1 Add option flag

**Edit `src/halo3/halo3.h`** — extend `s_halo3_options`:

```cpp
struct s_halo3_options {
    bool debug_structure;
    libmcc::real_rgba_color debug_structure_color = libmcc::g_real_rgba_white;
    bool debug_instanced_geometry;
    libmcc::real_rgba_color debug_instanced_geometry_color = libmcc::g_real_rgba_blue;

    // Splitscreen layout overrides
    bool splitscreen_side_by_side_2p = false;
    bool splitscreen_dump_table_once = false;   // diagnostic — see §5.3
};
```

### 5.2 New source file: `src/halo3/splitscreen.cpp`

CMakeLists.txt globs `src/**/*.cpp` automatically (line 45 of `CMakeLists.txt`), so no build-system changes needed.

```cpp
#include "halo3.h"

#include <libmcc/module/halo3/render/view/render_player_view.h>
#include <libmcc/module/halo3/native.h>

#include <spdlog/spdlog.h>

#include <array>

namespace halo3 {

    using splitscreen_table_t = std::array<
        std::array<
            std::array<libmcc::halo3::s_splitscreen_view_config, 4>,
            4>,
        2>;

    // Backup of the engine's original 2P entries. Captured the first time
    // we touch the table so we can restore vanilla layout on toggle-off.
    static libmcc::halo3::s_splitscreen_view_config g_original_2p[2][2];
    static bool g_originals_captured = false;

    static splitscreen_table_t* get_table() {
        if (libmcc::halo3::hModule == nullptr) {
            return nullptr;
        }
        return libmcc::halo3::REF<splitscreen_table_t>(
            libmcc::halo3::s_data_offset_table::c_splitscreen_config__m_config_table);
    }

    static void capture_originals_if_needed(splitscreen_table_t* table) {
        if (g_originals_captured) return;
        for (int a = 0; a < 2; ++a) {
            for (int v = 0; v < 2; ++v) {
                g_original_2p[a][v] = (*table)[a][1][v];
            }
        }
        g_originals_captured = true;
    }

    void dump_splitscreen_table() {
        auto table = get_table();
        if (!table) {
            spdlog::warn("[splitscreen] halo3.hModule not set; cannot dump table");
            return;
        }
        spdlog::info("[splitscreen] dumping config table @ {}", static_cast<void*>(table));
        for (int a = 0; a < 2; ++a) {
            for (int p = 0; p < 4; ++p) {
                for (int v = 0; v <= p; ++v) {
                    auto& e = (*table)[a][p][v];
                    spdlog::info(
                        "  [aspect={}][players={}][view={}] bounds=({:.3f},{:.3f},{:.3f},{:.3f}) res={}",
                        a, p + 1, v,
                        e.bounds.x0, e.bounds.x1, e.bounds.y0, e.bounds.y1,
                        static_cast<int>(e.splitscreen_res));
                }
            }
        }
    }

    void apply_splitscreen_override() {
        auto table = get_table();
        if (!table) return;

        capture_originals_if_needed(table);

        if (g_halo3_options.splitscreen_side_by_side_2p) {
            // Patch BOTH outer-aspect slots until §2's [2]-dimension question is resolved.
            for (int a = 0; a < 2; ++a) {
                (*table)[a][1][0].bounds = { 0.0f, 0.5f, 0.0f, 1.0f };
                (*table)[a][1][1].bounds = { 0.5f, 1.0f, 0.0f, 1.0f };
            }
        } else {
            // Restore vanilla
            for (int a = 0; a < 2; ++a) {
                for (int v = 0; v < 2; ++v) {
                    (*table)[a][1][v] = g_original_2p[a][v];
                }
            }
        }
    }

    // Drop-in declarations for callers in other TUs.
    // (Add matching `extern` decls to halo3.h if you'd rather; keeping them
    // free-functions in the halo3 namespace is fine since callers already
    // `using namespace halo3;`)
}
```

**Add forward decls to `src/halo3/halo3.h`** so other TUs can call them without including the header above:

```cpp
namespace halo3 {
    void apply_splitscreen_override();
    void dump_splitscreen_table();
}
```

### 5.3 Diagnostic toggle (run this FIRST)

The `[2]` outer-dim meaning is the only real unknown. Resolve it empirically before judging the patch:

1. Build with the changes from §5.1 + §5.2 + §5.4 below.
2. Launch a Halo 3 mission/match in solo (1P).
3. Open the Halo 3 ImGui menu (added in §5.4) and click **"Dump splitscreen table"**.
4. Switch to the spawned debug console window (AlphaRing already calls `AllocConsole` in `c_mcc_manager::initialize()`).
5. Copy the 30-line dump (10 entries × 3 logged values per entry, roughly).
6. Compare entries `[0][1][*]` vs `[1][1][*]`. If they differ in `bounds`, then `[2]` is selecting between two layouts (likely 4:3 vs 16:9). If identical, `[2]` is something else (duplication for safety, or unrelated dimension).

Paste the dump into a follow-up message / commit and adjust §5.2 if needed (e.g. patch only `[1][1][*]` if `[0]` is the 4:3 path and you don't want to affect that).

### 5.4 ImGui toggle in the Halo 3 menu

**Edit `src/imgui/imgui_render_halo3.cpp`** — extend the `Debug` window since it's the simplest place. Find the `render_debug` function (around line 55) and add inside it, after the existing checkboxes:

```cpp
static void render_debug(s_thread_local_storage* tls, bool* show) {
    do {
        if (!ImGui::Begin("Debug", show)) {
            break;
        }

        auto options = &g_halo3_options;
        ImGui::Checkbox("Debug Structure", &options->debug_structure);
        ImGui::ColorEdit4("Debug Structure Color", options->debug_structure_color.n);
        ImGui::Checkbox("Debug Instanced Geometry", &options->debug_instanced_geometry);
        ImGui::ColorEdit4("Debug Instanced Geometry Color", options->debug_instanced_geometry_color.n);

        ImGui::Separator();
        ImGui::Text("Splitscreen");
        if (ImGui::Checkbox("Side-by-side 2P split", &options->splitscreen_side_by_side_2p)) {
            halo3::apply_splitscreen_override();
        }
        if (ImGui::Button("Dump splitscreen table to console")) {
            halo3::dump_splitscreen_table();
        }

    } while (false);
    ImGui::End();
}
```

(Optional polish: promote it to its own `Splitscreen` menu item alongside `Debug / Engine / Director / Observer` once verified working. For first cut, the Debug window is fine.)

### 5.5 Apply persisted state at module load

If you want the toggle to "stick" across H3 sessions: after `module_manager()->get(_module_halo3)->initialize(hModule)` runs, queue an event that calls `halo3::apply_splitscreen_override()` so the override re-applies whenever halo3 is freshly loaded.

For the first cut this is unnecessary — `g_halo3_options` is process-lifetime (not persisted to disk), and the toggle only matters once the user opens the Debug window. Skip this until you've confirmed the patch works.

---

## 6. Build

From the repo root in **x64 Native Tools Command Prompt for VS 2022**:

```cmd
cmake -S . -B build -A x64
cmake --build build --config Release
```

Output DLL: `build\Release\WTSAPI32.dll` (and a `.pdb` next to it that you can ignore).

If CMake's `install` target doesn't pick up the env var, just copy `WTSAPI32.dll` manually — see §7.

---

## 7. Install & test

1. Close MCC.
2. Copy `build\Release\WTSAPI32.dll` over `C:\Program Files (x86)\Steam\steamapps\common\Halo The Master Chief Collection\MCC\Binaries\Win64\WTSAPI32.dll` (replacing the existing modded one or an empty path — there is no vanilla WTSAPI32.dll shipped by MCC).
3. Launch MCC via Steam.
4. A debug console window should appear (this is AlphaRing's existing behavior).
5. Start a Halo 3 mission or custom game.
6. The top ImGui menu bar should show `Debug | Engine | Director | Observer`. Open `Debug`.
7. Click **"Dump splitscreen table to console"** — verify §5.3 output.
8. Set local player count to 2 via `Splitscreen` menu (existing AlphaRing feature; assign Player 0 to KB/M and Player 1 to Gamepad 0).
9. Confirm vanilla layout is top/bottom.
10. Tick **"Side-by-side 2P split"** → confirm layout flips to left/right immediately.
11. Untick → confirm it restores top/bottom.
12. Test in: H3 campaign mission, H3 multiplayer custom game, theater.

### Expected acceptance criteria

| # | Criterion |
|---|-----------|
| 1 | Toggle OFF: behavior bit-identical to vanilla AlphaRing |
| 2 | Toggle ON: 2P split is left/right with vertical divider at screen midpoint |
| 3 | Toggle round-trip OFF→ON→OFF returns to vanilla without restart |
| 4 | No crash entering/leaving H3 with toggle in either state |
| 5 | Diagnostic dump prints 30 well-formed lines, no garbage values |

### What to expect cosmetically (NOT bugs)

- HUD elements (motion tracker, ammo readout) sit in their original positions and may look cramped or near edges. The H3 HUD wasn't authored for ~10:9 viewports. Not in scope to fix.
- FOV will feel narrower per-player. Tell the user to bump FOV via AlphaRing's existing H3 FOV slider (Dollycam menu / observer FOV) — the engine derives projection from viewport aspect.
- 3P/4P layouts unchanged. Only 2P is patched.

---

## 8. Known unknowns / follow-ups

| Item | Status |
|------|--------|
| `[2]` outer-dim meaning | **Resolve via §5.3 diagnostic before merging** |
| Halo 1 / 2 / Reach / 4 / ODST equivalents | libmcc doesn't expose offsets for those engines. Each requires reverse-engineering the engine module to find its splitscreen config table. Out of scope. |
| 3P side-by-side / triple-vertical split for ultrawide | Easy extension — same table, index `[*][2][0..2]`. Add as future toggles. Default H3 3P has one player on top + two on bottom. |
| Game version drift | Offset `0x8ADFC0` is for MCC `1.3528.0.0`. If MCC updates, the offset may move and this mod will silently no-op or crash. libmcc would need a new pin. |
| Persistence across game launches | Currently in-memory only. Persist via existing `mcc_manager()->write_resource(...)` pattern (see `player_manager` for example) if desired. |
| HUD reflow | Not addressed. Would require finding HUD layout offsets per engine — significant additional RE work. |

---

## 9. Reference: files touched

```
src/halo3/halo3.h                 (modify: add fields + forward decls)
src/halo3/splitscreen.cpp         (new file)
src/imgui/imgui_render_halo3.cpp  (modify: add UI in render_debug)
SIDE_BY_SIDE_SPLITSCREEN.md       (this file)
```

CMakeLists.txt: **no changes** (auto-globs `src/*.cpp`).

---

## 10. Commit / PR

Branch: `feature/side-by-side-splitscreen` (off `dev`).

Suggested commit messages:
- `feat(halo3): add splitscreen config table override scaffolding`
- `feat(halo3): add side-by-side 2P splitscreen toggle`
- `feat(halo3): add diagnostic dump for splitscreen config table`

Open PR against `adamdavies1915/AlphaRing:dev`. (Upstreaming to `wouter51/AlphaRing` is a separate decision.)
