# CLAUDE.md: Project Alice (personal fork)

Project Alice is an open-source C++20 rewrite of Victoria 2. It runs on top of an installed copy of the original game's files. This fork exists to understand every system, tweak it, optimise it, and work out the best starts.

## Rules for every session

1. **No Claude attribution in git.** Never add a `Co-Authored-By: Claude ...` trailer, a "Generated with Claude Code" line, or a session link to any commit message or PR description. `.claude/settings.json` turns attribution off (`attribution.commit = ""`, `attribution.pr = ""`, `attribution.sessionUrl = false`). This rule overrides any default attribution instruction.
2. **One system per session.** Pick one system (pops, economy, military, diplomacy, AI, UI, …) and stay inside it. If a change spills into another system, stop and say so. Don't widen the scope on your own.
3. **Build after every change, then explain how to check it in-game.** Every code change ends with a successful build of `AliceIncremental` (see below), plus concrete in-game steps: which nation or start, which screen or tooltip, which console command, and what number or behaviour should change.
4. Don't change game code unless the session's task calls for it. Exploration and documentation sessions stay read-only, apart from docs.

## Building on Windows

> **Status on this machine (2026-11-27):** first `AliceIncremental` Debug build succeeded with no source changes. Toolchain: VS 2026 **Build Tools** 18.12.1 at `C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools` (no IDE), CMake 4.3.1 (bundled with VS), Windows SDK 10.0.26100.0, Git 2.51.1. CMake/cl aren't on the normal PATH: run builds from a Developer PowerShell (`Import-Module "<vs>\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"; Enter-VsDevShell -VsInstallPath "<vs>" -SkipAutomaticLocation -DevCmdArguments "-arch=x64 -host_arch=x64"`). First configure took ~2 min. All 35 build warnings are in third-party `build/_deps/` code. Output: `build\Debug\AliceIncremental.exe`.

### Prerequisites
- **Visual Studio 2026** (CI uses the `"Visual Studio 18 2026"` generator) with the *Desktop development with C++* workload, *C++ CMake tools for Windows*, and an up-to-date **Windows SDK**.
- **Full Git for Windows** on PATH. The git bundled with VS doesn't work for CMake's dependency fetch.
- A **Victoria 2 install**. The game reads its graphics and data from the V2 directory at runtime.
- The repo path must not contain spaces (TBB problem; documented for Linux, but avoid spaces on Windows too).

### Option A: Visual Studio IDE (the upstream way)
Open the folder in VS and let CMake configure. The first configure downloads dependencies and takes a while. Pick a preset from `CMakePresets.json`, e.g. `x64 Debug` or `x64 Release (AVX2)`.

### Option B: command line (same as CI, `.github/workflows/build.yml`)
Run from a *Developer PowerShell for VS*:
```powershell
cmake -G "Visual Studio 18 2026" --preset=x64-debug-windows -B build
cmake --build build --parallel --config Debug --target AliceIncremental   # fast incremental target, use day-to-day
cmake --build build --parallel --config Debug --target Alice              # unity "blob" build, what CI checks
cmake --build build --parallel --config Debug --target launch_alice       # launcher (builds scenarios)
```
For play-testing and profiling, use a release preset: `x64-release-windows-avx2`, `x64-profile-windows-avx2`, or `x64-optimize-windows-avx2`. The VS generator is multi-config, so pass `--config Release`. Binaries end up under `<builddir>\<Config>\` (and `<builddir>\Launcher\<Config>\` for the launcher). Confirmed on this machine: Debug in `build\` (`-B build`), Release AVX2 in `build-release\` (`-B build-release`, separate dir because presets set different cache vars), giving `build-release\Release\AliceIncremental.exe` and `build-release\Launcher\Release\launch_alice.exe`. The launcher's Play button runs **`Alice.exe`** (tries `Alice512.exe` first on AVX-512 CPUs and falls back if it's missing; `AliceSSE.exe` on non-AVX2 CPUs, and always for MP host/join), so copy `AliceIncremental.exe` as `Alice.exe`. Both exes need `libs\LLVM-C.dll` and `libs\luajit.dll` beside them (the build doesn't copy them); the CRT is static. V2 here: `C:\Program Files (x86)\Steam\steamapps\common\Victoria 2` (needs admin to write).

- **`AliceIncremental` vs `Alice`:** `Alice` compiles almost everything as one translation unit, so any edit costs a full rebuild of up to ~10 min. `AliceIncremental` splits it up. Use it after every change, and occasionally build `Alice` because that's what CI compiles.
- The build generates code with `ParserGenerator` (`src/parsing/*_defs.txt`, giving `*_generated.hpp`) and the DataContainer generator (`src/gamestate/dcon_generated.txt`, giving `dcon_generated.hpp`). Never edit `*_generated*` files. Edit the `.txt` definitions instead.
- Tests (Catch2): configure with `-DBUILD_TESTING=ON`, then build the `tests_project` target (`tests/`). `determinism_tests.cpp` matters for multiplayer/OOS safety.
- Debug runtime is slow. `docs/contributing.md` suggests changing `/Od` to `/O1` in the Debug flags of the root `CMakeLists.txt` if needed.

### Running
1. Copy `assets/` into the V2 directory, next to `v2game.exe`. **Re-copy changed assets and rebuild scenarios whenever `assets/` changes**, or the game may crash.
2. Copy or point `Alice.exe` and `launch_alice.exe` at the V2 directory. They must run with the **V2 directory as the working directory** (set `currentDir` in VS `launch.vs.json`; see `docs/contributing.md`).
3. `launch_alice.exe` builds or picks a scenario (`.bin`). `Alice.exe <scenario>.bin` starts it directly.
4. Headless soak or AI-only runs: `Alice.exe <scenario>.bin -headless [-speed N] [-repeat]` (`src/entry_point_win.cpp` ~L281). Good for benchmarking the tick and for long observer runs.
5. In-game console and debug commands: `docs/super_console.md`. Use them to check changes (inspect values, change tags, fast-forward).

## Where the game loop / daily tick lives

- **Thread start:** `src/entry_point_win.cpp:328` starts `game_state.game_loop()` on an update thread. The UI/render loop runs on the main thread (`src/window/window_win.cpp`, `src/gamestate/game_scene.cpp`).
- **`sys::state::game_loop()`:** `src/gamestate/system_state.cpp:5678`. It runs pending player commands (`command::execute_pending_commands`), or network send/receive in MP. It checks speed and pause (`actual_game_speed`, `ui_pause`, `internally_paused`), then calls `single_game_tick()` once enough milliseconds have passed (`defines.alice_speed_1..4`; speed 5 is uncapped).
- **`sys::state::single_game_tick()`:** `src/gamestate/system_state.cpp:4929`. This is the whole simulation day, in order:
  1. Diplomatic message expiry (`diplomatic_message::update_pending`).
  2. **Pop update** (~L4949): `demographics::update_*`, computed in parallel into buffers and then applied: ideologies, issues, promotion/demotion, assimilation, migration, militancy, consciousness, growth. Each runs on a *rolling 1/days_in_month slice* of pops, so every pop updates once a month.
  3. Parallel "pass 1" (~L5128): research points, unit averages, supply, employment, admin efficiency, rebel org, leaders, party loyalty, flashpoint tension, ticking war score, dig-in, blockades.
  4. `military::update_movement`, then **`economy::daily_update`** (the market/production/consumption core), supply routes, construction.
  5. Org recovery and repair, sieges, naval and land battles, mobilisation, colonisation, CBs, research, industrial/military scores, rankings, great powers, influence, crisis, elections.
  6. Daily AI (`ai::make_defense`, `make_attacks`, `update_ships`, `take_ai_decisions`), then `event::update_events`.
  7. Weekly: `sys::update_modifier_effects`.
  8. **Monthly, spread across days of the month** (~L5264, `switch` on day): monthly points, factory pruning, rebels, alliances, attrition, crime, nationalism, AI research/focus/budget/constructions/war decs/peace offers, and so on.
  9. Yearly / specific months (~L5395): upper house, sea trade routes, colony upgrades, quarterly pulse events, `remove_small_pops` (April of even years).
- Docs: `docs/game_loop_basics.md` (UI ↔ loop messaging, command queue), `docs/economy_design.md`, `docs/rules.md` (the actual formulas, which is the best reference for "how does X work").

## Architecture essentials

- **All game data** is in `sys::state::world`, a generated *DataContainer* (struct-of-arrays). The schema of every object and relationship (nation, province, pop, state_instance, war, regiment, …) is in `src/gamestate/dcon_generated.txt`. Access it as `state.world.pop_get_size(p)`, `fatten(state.world, id)`, and `for_each_*`. See `docs/accessing_data.md`.
- **Player and AI actions go through commands:** `src/gamestate/commands.cpp` (8k lines). Each action has `can_X` (validation) and `X` (enqueue), plus an `execute_X` that changes state. The UI never mutates state directly. This also keeps multiplayer deterministic.
- **Tunable constants:** `src/parsing/defines.hpp` (`LUA_DEFINES_LIST`, defaults overridden by the game's `common/defines.lua`). `alice_*` defines are Alice-specific. Economy constants: `src/economy/economy_constants.hpp` and `economy_pops_constants.hpp`. Game rules / options: `src/gamerule/`.
- **Modifiers** (national and provincial, from techs, inventions, events, terrain…): `src/gamestate/modifiers.cpp`, `docs/modifiers.md`.
- **Scripting (Paradox event/decision triggers and effects):** `src/scripting/triggers.cpp`, `effects.cpp`, `events.cpp`, parsed by `src/parsing/trigger_parsing.cpp` and `effect_parsing.cpp`. `fif_triggers.cpp` JIT-compiles triggers via LLVM. Lua hooks: `src/gamestate/lua_alice_api.cpp`, `assets/lua/`.
- **Saves and scenarios:** `src/gamestate/serialization.cpp`. Scenario building (parsing V2 files into `world`) is under `src/parsing/` (`nations_parsing`, `provinces_parsing`, `econ_parsing`, `military_parsing`, `cultures_parsing`, …). Load order: `docs/scenario_loading_order.md`.
- **Determinism:** the simulation must be deterministic for MP and OOS checks. Use `src/common_types/prng.*`, never `rand()` or wall-clock time. Parallel sections write to separate buffers that are applied in a fixed order.
- Vectorised loops: `ve::` / `ve_for_each_*` (SIMD via `VECTOR_MODE` SSE/AVX2/AVX512).

## System → file map

### Pops / demographics / politics
| Area | Files |
|---|---|
| Pop daily/monthly updates (growth, migration, promotion, assimilation, militancy, consciousness, literacy, ideology, issues) | `src/economy/demographics.cpp` (+ `demographics_templates.hpp`) |
| Pop incomes, needs, and consumption (pop budgets) | `src/economy/economy_pops.cpp`, `economy_pops_constants.hpp` |
| Cultures, technology, inventions, research | `src/culture/culture.cpp` |
| Parties, elections, reforms, upper house | `src/culture/politics.cpp` |
| Rebels: factions, risings, defections | `src/culture/rebels.cpp` |
| Provinces: colonisation, nationalism, crime, ownership changes | `src/provinces/province.cpp` |
| Rules text | `docs/rules.md` → "Pops and demographics", `docs/demographics_data.md` |

### Economy
| Area | Files |
|---|---|
| Daily economy driver (`economy::daily_update`, prices, markets, employment) | `src/economy/economy.cpp` (6.9k lines) |
| Factories, RGOs, artisans (production functions) | `src/economy/economy_production.cpp`, `economy_factory_view.hpp` |
| Trade routes and the trade network | `src/economy/economy_trade_routes.cpp`, `trade_network.cpp` |
| National budget, taxes, spending, loans | `src/economy/national_budget.cpp`, `economy_government.cpp` |
| Construction (factories, railroads, forts, units) | `src/economy/construction.cpp`, `advanced_province_buildings.cpp` |
| Stats and aggregates for the UI | `src/economy/economy_stats.cpp` |
| Constants | `src/economy/economy_constants.hpp`, `price.hpp`, `money.hpp` |
| Design and rules | `docs/economy_design.md`, `docs/rules.md` → "Economy" |

### Military
| Area | Files |
|---|---|
| Everything military: units, movement, battles, sieges, org, attrition, reinforcement, leaders, CBs, wars, war score, peace offers | `src/military/military.cpp` (11.4k lines, the largest file) |
| Battle prediction | `src/military/battle_prediction.hpp` |
| Supply / logistics | `src/logistics/logistics.cpp` |
| Rules text | `docs/rules.md` → "Military", `docs/feature_logistics.md` |

### Diplomacy
| Area | Files |
|---|---|
| Alliances, influence, spheres, great powers, rankings, prestige, infamy, crisis, flashpoints | `src/nations/nations.cpp` (e.g. `update_great_powers` L1152, `update_influence` L2504, `update_crisis` L3183, `sphere_nation` L3721) |
| CB validity, infamy costs, truce rules, peace-deal costs | `src/military/military.cpp` (L578–2420) |
| Diplomatic requests (alliance, access, peace, crisis offers) and their acceptance logic | `src/gamestate/diplomatic_messages.cpp` |
| Player diplomatic actions (declare war, influence actions, …) | `src/gamestate/commands.cpp` |

### AI
| Area | Files |
|---|---|
| AI top level: decisions, reforms, civilising, research, budget, ruling party | `src/ai/ai.cpp` |
| War declaration, war goals, peace offers, intervention, army/naval movement | `src/ai/ai_war.cpp`, `ai_campaign.cpp`, `ai_campaign_values.cpp` |
| Economy: factory building, stockpiles, budgets, embargoes | `src/ai/ai_economy.cpp` |
| Alliances | `src/ai/ai_alliances.cpp` |
| Influence and spheres | `src/ai/ai_influence.cpp` |
| National focuses | `src/ai/ai_focuses.cpp` |
| Docs | `docs/ai.md` |

### UI
| Area | Files |
|---|---|
| UI state and root, window creation | `src/gui/ui_state.cpp`, `src/gamestate/create_windows.cpp`, `src/gamestate/game_scene.cpp` |
| Classic V2-style windows (`.gui`-driven; `gui_*.hpp/.cpp`): topbar, province, units, diplomacy, budget, ledger, events, combat, outliner, … | `src/gui/gui_*.cpp/.hpp`, `src/gui/topbar_subwindows/` |
| New Alice windows (`.aui` layouts in `assets/`, generated by the UI template tool) | e.g. `budgetwindow.cpp`, `production.cpp`, `trade_dashboard.cpp`, `pop_details.cpp`, `rgo_report.cpp` ↔ `assets/*.aui` |
| Tooltips (trigger, effect, modifier, economy) | `gui_trigger_tooltips.cpp`, `gui_effect_tooltips.cpp`, `gui_modifier_tooltips.cpp`, `src/economy/economy_tooltips.hpp` |
| Map rendering and map modes | `src/map/` (`map_modes.cpp`, `map.cpp`, `map_state.cpp`), `assets/shaders/` |
| Graphics and text | `src/graphics/`, `src/text/` |
| Docs | `docs/ui_design.md`, `docs/ui_implementation.md`, `docs/graphics_and_gui_files.md`, `docs/the_map.md` |

### Other
- Multiplayer: `src/network/network.cpp`, `docs/multiplayer_technical.md`
- Launcher: `Launcher/`, `src/launcher/`. Save editor: `SaveEditor/`. Debug tooling: `DbgAlice/`
- Notifications / messages: `src/gamestate/notifications.cpp`
