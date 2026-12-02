# Predictive Input Buffer

Trajectory-based press and release input buffering for Geometry Dash on Android (Geode 6.1,
GD 2.2091).

When you press or release, the mod simulates the next moments with the input applied now versus a
few ticks later. It delays the click only when the delayed trajectory actually avoids a spike,
sawblade or slope. You still make every input.

Ported from **lilWC's** Predictive Input Buffer using **NitroRMX's** 2.2091 reimplementation.
