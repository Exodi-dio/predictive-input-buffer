# Predictive Input Buffer

Trajectory-based press and release input buffering for Geometry Dash, ported to Android,
Geode 6.1 and GD 2.2091.

This is a port of **Predictive Input Buffer** by **lilWC**, using the 2.2091 reimplementation by
**NitroRMX** (`@n1tr0rmx_`). The original is Windows-only and closed-source; this port rebuilds the
behaviour from the open reimplementation and replaces the Windows console / F6 controls with Geode
settings so it works on Android touch screens.

## How it works

Most "jump buffer" mods simply remember a click. This one is predictive: when you press or release,
it clones your player into an invisible simulation and runs the next fraction of a second with the
input applied now versus applied 1..N ticks later. It only delays the click when the delayed
trajectory actually survives a spike, sawblade or slope that the immediate one would hit.

- **Press and release** are both buffered (release matters for Wave and Robot).
- **Ship is never touched.**
- **Wave spam guard** disables buffering after 3 rapid inputs, so normal wave spam stays raw.
- Buffered clicks are still *your* clicks. Nothing fires unless you press.

## Strength stages

One tick is 1/240 s.

| Stage | Normal | Wave | Note |
| ----- | ------ | ---- | ---- |
| 0 | 2 ticks | 2 ticks | subtle, ~8 ms |
| 1 | 4 ticks | 4 ticks | ~17 ms |
| 2 | 8 ticks | 8 ticks | ~33 ms |
| 3 | 16 ticks | 8 ticks | **default**, ~67 ms |
| 4 | OFF | OFF | raw input |

Change it in Geode's mod settings. The HUD shows the current stage and flashes `SAVED +Nt` whenever
the buffer actually saves an input.

## Honest note

This is a cheat in the completion sense: it makes hard timings easier and can let you clear sections
you would otherwise die to. It is fine for personal play, but completions made with it are not
legitimate for leaderboards or verification. It is deliberately separate from ZeroLag.

## Build

Requires the [Geode SDK](https://docs.geode-sdk.org/) (v6.1) and GD 2.2091.

CI builds Android arm32 + arm64 on every push and publishes a universal `.geode` to
[Releases](https://github.com/Exodi-dio/predictive-input-buffer/releases) for every `v*` tag.

```bash
export GEODE_SDK=/path/to/geode-sdk
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

## Credits

- **lilWC** — original Predictive Input Buffer concept and implementation.
- **NitroRMX** (`@n1tr0rmx_`) — open 2.2091 reimplementation this port is based on.
- **Exodi-dio** — Android / Geode 6.1 port, settings and HUD.
