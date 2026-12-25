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

The fix is to give SDL the missing mapping through the `SDL_GAMECONTROLLERCONFIG` environment variable. The trick is getting that variable into DST when it's launched from Steam on macOS.

## The wrapper

Save this as `dst-controller-wrapper` somewhere like `~/bin/dst-controller-wrapper`, and make it executable (`chmod +x`). Use a shell that isn't protected by SIP in the shebang — Homebrew's bash (`/opt/homebrew/bin/bash` on Apple Silicon, `/usr/local/bin/bash` on Intel) or Nix's bash. `/bin/bash` will strip the `DYLD_*` variables Steam needs.

```bash
#!/opt/homebrew/bin/bash
# Launch a game with extra SDL controller mappings.
# Steam Launch Options: /path/to/dst-controller-wrapper %command%

mapping_file="$HOME/.config/dst-controller/mappings.txt"
if [ ! -f "$mapping_file" ]; then
  echo "dst-controller-wrapper: missing $mapping_file" >&2
  exit 1
fi

mappings="$(cat "$mapping_file")"
if [ -n "${SDL_GAMECONTROLLERCONFIG:-}" ]; then
  export SDL_GAMECONTROLLERCONFIG="${SDL_GAMECONTROLLERCONFIG}
${mappings}"
else
  export SDL_GAMECONTROLLERCONFIG="${mappings}"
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

Create `~/.config/dst-controller/mappings.txt` with the mapping line for the controller. This is the macOS entry from [SDL_GameControllerDB](https://github.com/gabomdq/SDL_GameControllerDB) for the Xbox Series controller:

```text
030000005e040000130b000022050000,Xbox Series Controller,a:b0,b:b1,back:b10,dpdown:h0.4,dpleft:h0.8,dpright:h0.2,dpup:h0.1,guide:b12,leftshoulder:b6,leftstick:b13,lefttrigger:a5,leftx:a0,lefty:a1,rightshoulder:b7,rightstick:b14,righttrigger:a4,rightx:a2,righty:a3,start:b11,x:b3,y:b4,platform:Mac OS X,
```
Then in Steam, open DST's Properties → General → Launch Options and set:

```text
/Users/you/bin/dst-controller-wrapper %command%
```
Launch the game. The Input Device setting should now offer the controller, and the buttons should work.

## Adapting it to another controller

The wrapper isn't Xbox-specific — it just adds lines to SDL's controller database at launch. For another controller:

1. Find its line in [SDL_GameControllerDB](https://github.com/gabomdq/SDL_GameControllerDB), or create one with SDL's `controllermap` utility. Make sure the line ends with `platform:Mac OS X,`.
2. Put the line in `~/.config/dst-controller/mappings.txt`. You can put multiple lines there, one per controller.
3. Point Steam's Launch Options at the wrapper.

The same approach works for other older SDL games on macOS that bundle a controller database predating your gamepad: set `SDL_GAMECONTROLLERCONFIG` before the game starts. The mapping is matched by GUID, so a controller can have a different mapping on macOS than on Windows or Linux.

## The Nix version

I manage my Mac with Nix, so the wrapper and a helper that patches DST's Steam `localconfig.vdf` with the launch option are in my dotfiles: [`dst-controller.nix`](https://github.com/bonds/dotfiles/blob/main/.config/nix/modules/home/dst-controller.nix) and [`dst-controller-steam.py`](https://github.com/bonds/dotfiles/blob/main/.config/nix/modules/home/dst-controller-steam.py). The Nix package embeds all the macOS Xbox mappings from SDL_GameControllerDB, not just the one my controller needed, so future Xbox firmware revisions are covered too.
