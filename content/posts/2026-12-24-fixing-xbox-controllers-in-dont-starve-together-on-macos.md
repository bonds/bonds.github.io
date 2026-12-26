---
title: "Fixing Xbox Controllers in Don't Starve Together on macOS"
date: 2026-12-24T14:25:00-08:00
tags: [games]
draft: false
---
I'm keeping the dream alive and still playing Don't Starve Together with my family. These days I'm trying to use it to teach my kids about leadership: they have to make a plan, keep us working together, make sure everyone is having fun. But it's hard for me to have fun when I'm playing on my Mac, because my wireless Xbox controller, which works with DST under Windows, does not work as advertised on Mac. I can use the controller to control Steam, but DST doesn't see it.

The DST client log had the clue:

```text
[00:00:01]: Num Joysticks detected: 1
[00:00:01]: Enumerated SDL joystick "Xbox Wireless Controller" ("Xbox Wireless Controller").
[00:00:01]: ...not supported, no mapping available
```
DST bundles SDL 2.0.10 and statically links it. That version's built-in controller database predates the Bluetooth Xbox Series controller GUID (`045e:0b13`, firmware 5.22, SDL GUID `030000005e040000130b000022050000`). SDL sees the joystick, but `SDL_GameControllerMappingForGUID()` returns NULL, so DST decides there's no usable controller. Steam Input doesn't help because DST talks to SDL directly.

The fix is to give SDL a newer controller database. SDL 2.0.10 supports the `SDL_GAMECONTROLLERCONFIG_FILE` environment variable: point it at a mapping database file, and SDL loads the entries for the current platform (`platform:Mac OS X,` on a Mac) at startup. We can use the full [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) database, so every controller it knows about works, not just Xbox ones. The trick is getting that variable into DST when it's launched from Steam on macOS.

That fixed the mapping, but two more problems showed up while playing: turning the controller off and back on mid-game left DST ignoring it until a restart, and an early version of the reconnect fix crashed on quit. The final setup adds a small `SDL_DYNAPI` shim alongside the database.

## The wrapper

Save this as `dst-controller-wrapper` somewhere like `~/bin/dst-controller-wrapper`, and make it executable (`chmod +x`). Use a shell that isn't protected by SIP in the shebang — Homebrew's bash (`/opt/homebrew/bin/bash` on Apple Silicon, `/usr/local/bin/bash` on Intel) or Nix's bash. `/bin/bash` will strip the `DYLD_*` variables Steam needs.

```bash
#!/opt/homebrew/bin/bash
# Launch a game with an SDL controller database and reconnect shim.
# Steam Launch Options: /path/to/dst-controller-wrapper %command%

db_file="$HOME/.config/dst-controller/gamecontrollerdb.txt"
shim_file="$HOME/.config/dst-controller/libdst-sdl-reconnect.dylib"
if [ ! -f "$db_file" ]; then
  echo "dst-controller-wrapper: missing $db_file" >&2
  exit 1
fi

export SDL_GAMECONTROLLERCONFIG_FILE="$db_file"
if [ -f "$shim_file" ]; then
  export SDL_DYNAMIC_API="$shim_file"
fi

# Preserve Steam's DYLD injection if an earlier shell stripped it.
if [ -z "${DYLD_INSERT_LIBRARIES:-}" ] && [ -n "${STEAM_DYLD_INSERT_LIBRARIES:-}" ]; then
  export DYLD_INSERT_LIBRARIES="$STEAM_DYLD_INSERT_LIBRARIES"
fi

target="$1"
if [ -z "$target" ]; then
  echo "dst-controller-wrapper: no command to run (use %command% in Steam launch options)" >&2
  exit 1
fi
shift

if [ -d "$target" ] && [[ "$target" == *.app ]]; then
  exe=$(/usr/bin/defaults read "$target/Contents/Info" CFBundleExecutable 2>/dev/null)
  if [ -n "$exe" ] && [ -x "$target/Contents/MacOS/$exe" ]; then
    target="$target/Contents/MacOS/$exe"
  fi
fi

exec "$target" "$@"
```

Download the full [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) database to `~/.config/dst-controller/gamecontrollerdb.txt`:

```bash
mkdir -p ~/.config/dst-controller
curl -L -o ~/.config/dst-controller/gamecontrollerdb.txt \
  https://raw.githubusercontent.com/mdqinc/SDL_GameControllerDB/master/gamecontrollerdb.txt
```

Then in Steam, open DST's Properties → General → Launch Options and set:

```text
/Users/you/bin/dst-controller-wrapper %command%
```
Launch the game. The Input Device setting should now offer the controller, and the buttons should work.

## Reconnecting and quitting cleanly

DST's `SdlInputManager` opens the joystick once at startup, disables joystick events, and polls that handle forever. If the controller powers off and back on, SDL sees the new device, but DST never rescans or opens it, so the game ignores the controller until you restart DST.

Two SDL 2.0.10 details got in the way of fixing that:

- SDL 2.0.10 schedules its IOHID hotplug callbacks on the run loop of the thread that called `SDL_Init(SDL_INIT_JOYSTICK)`. DST initializes SDL on its main thread but polls `SDL_JoystickUpdate` on its input thread, whose run loop never services the main run loop. Deferring SDL's joystick initialization to the input thread makes the hotplug callbacks fire there.
- SDL 2.0.10's IOKit joystick driver doesn't retain the `IOHIDDeviceRef` it stores, so a removal can free it before SDL's removal callback runs, and the next poll crashes. The shim retains the device reference and pumps the `SDLJoystick` run loop before polling.

`dst-sdl-reconnect` is a small `SDL_DYNAPI` shim loaded through `SDL_DYNAMIC_API`. It fills DST's SDL jump table from DST's own statically linked SDL 2.0.10 (finding its `initialize_jumptable` by a byte pattern in the main executable) and wraps the joystick calls with a proxy handle. When SDL marks the handle detached, the shim closes it and reopens a device with the same GUID when it reappears.

Because the joystick subsystem is now initialized on DST's input thread, `SDL_Quit` on the main thread crashed: DST stops its input thread before quitting, and SDL 2.0.10's IOKit/HIDAPI teardown tries to unschedule the HID manager and devices from the main run loop, which doesn't own them. The shim's `SDL_Quit` hook closes its proxies and clears SDL's cached device references and HID manager pointers before calling the real `SDL_Quit`, so teardown skips the wrong-run-loop unschedule.

Compile it (DST runs as x86_64 under Rosetta on Apple Silicon):

```bash
mkdir -p ~/.config/dst-controller
curl -L -o ~/.config/dst-controller/dst-sdl-reconnect.c \
  https://raw.githubusercontent.com/bonds/dotfiles/main/.config/nix/modules/home/dst-sdl-reconnect.c
clang -arch x86_64 -O2 -dynamiclib -framework CoreFoundation \
  -o ~/.config/dst-controller/libdst-sdl-reconnect.dylib \
  ~/.config/dst-controller/dst-sdl-reconnect.c
```

The wrapper will pick it up on the next launch. The controller has to be connected when DST starts; if it's off at launch, DST has no joystick to proxy. The shim logs to `/tmp/dst-sdl-reconnect.log` (`state=3` means it found all of DST's SDL globals) or to `DST_SDL_RECONNECT_LOG`.

## Adapting it to another controller

The wrapper isn't Xbox-specific — SDL reads the full database and selects the entries for the current platform, so any controller listed in SDL_GameControllerDB should work without editing the wrapper. The reconnect shim matches the controller by SDL GUID too, so it works with other controllers in the database. If your controller isn't in the database yet, add a line for it (SDL's `controllermap` utility can generate one) to `gamecontrollerdb.txt`, ending the line with `platform:Mac OS X,`, and restart the game.

The same approach works for other older SDL games on macOS that bundle a controller database predating your gamepad: use `SDL_GAMECONTROLLERCONFIG_FILE` (available since SDL 2.0.10) to point them at the same database, or set `SDL_GAMECONTROLLERCONFIG` for a single mapping line before the game starts. The mapping is matched by GUID, so a controller can have a different mapping on macOS than on Windows or Linux.

## The Nix version

I manage my Mac with Nix, so the wrapper, the reconnect shim, and a helper that patches DST's Steam `localconfig.vdf` with the launch option are in my dotfiles: [`dst-controller.nix`](https://github.com/bonds/dotfiles/blob/main/.config/nix/modules/home/dst-controller.nix), [`dst-sdl-reconnect.c`](https://github.com/bonds/dotfiles/blob/main/.config/nix/modules/home/dst-sdl-reconnect.c), and [`dst-controller-steam.py`](https://github.com/bonds/dotfiles/blob/main/.config/nix/modules/home/dst-controller-steam.py). The Nix package pins the full SDL_GameControllerDB database, builds the shim and an x86_64 SDL2 fallback dylib, and sets `SDL_GAMECONTROLLERCONFIG_FILE`, `SDL_DYNAMIC_API`, and `DST_SDL_RECONNECT_REAL_SDL` in the wrapper. It covers every controller in that database, including future Xbox firmware revisions.
