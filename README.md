# Thrustmaster T248 Linux FFB fixes for Euro Truck Simulator 2

Only the modified `hid-tmff2` driver source files are included here, relative to
upstream `Kimplul/hid-tmff2` commit
`431d0b63e2b7bbd51251f07a5a65adb67b980564`.

## What is fixed

- ETS2 controls hardware centering through `FF_AUTOCENTER` events: it writes
  `2` when it opens the evdev device and `0` once the driving session starts.
  Both wiped the user's Oversteer autocenter setting, so the wheel would not
  self-center in game. On the T248 the driver now ignores `FF_AUTOCENTER`
  events from games entirely; hardware centering is owned by the `autocenter`
  sysfs attribute below (including `0` to disable it).
- Added a writable/readable `autocenter` sysfs attribute for the T248, default
  100%, so Oversteer can show and edit the real hardware spring value.
- Carries the T248 pedal remap/inversion and inverted FFB direction correction
  needed on Linux.

The hardware `autocenter` is a fixed firmware spring. It works alongside ETS2
force feedback, but is not scaled by ETS2's centering sliders. ETS2's overall
gain, high/low-speed centering, internal friction, bumps, collisions, terrain,
engine, gearbox, understeer and assist sliders still control the game's
constant-force FFB. Lower Oversteer's `Autocenter strength` (or set it to 0) if
you want ETS2 to own centering completely.

## Build and install

```sh
git clone https://github.com/Kimplul/hid-tmff2.git
cd hid-tmff2
git checkout 431d0b63e2b7bbd51251f07a5a65adb67b980564
cp -r /path/to/this/src/* src/
make
sudo make install
```

For the T248, make its sysfs attributes writable by the desktop user so
Oversteer can drive them:

```sh
sudo chmod 666 /sys/bus/hid/devices/*044F:B696*/{range,gain,autocenter,spring_level,damper_level,friction_level}
```

Or install a udev rule containing:

```udev
ACTION!="unbind", ACTION!="remove", SUBSYSTEM=="hid", ATTRS{idVendor}=="044f", ATTRS{idProduct}=="b696", \
  RUN+="/bin/sh -c 'cd %S%p; chmod 666 range gain autocenter spring_level damper_level friction_level'"
```

## Suggested settings

Oversteer profile:

```ini
[DEFAULT]
range = 900
ff_gain = 100
autocenter = 50
spring_level = 100
damper_level = 100
friction_level = 100
range_overlay = never
center_wheel = 0
start_app_manually = 0
```

ETS2 active profile `controls_linux.sii`:

```text
constant c_ff_gain 10.000000
constant c_ff_hi_spd 1.000000
constant c_ff_lo_spd 1.000000
constant c_ff_fricton 1.000000
```

And `config_local.cfg`:

```text
uset g_steer_autocenter "1"
```

Maximum gain shrinks the T248 motor's center deadzone; lower the in-game
sliders if the wheel feels too heavy for your setup.
