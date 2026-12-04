# Alif DK-B1 and DK-E8: the IIO device app (libiio)

One firmware serves whichever Click is in the socket as an IIO device, over the console UART.
Nothing is printed: the UART carries the IIO protocol, and a libiio client on the host
(`iio_info`, `iio_attr`) reads the values. Use this app **only when the user asked for it** (named
IIO, libiio, `iio_info`, `iio_attr` or Scopy). Do not go on to IIO by yourself.

The facts are in `$CAPI_WORKSPACE/no-OS-click/examples/iio/README.md`: which IIO device and
channels each Click gives, the presets, the build output and its harmless warnings, the validated
boards, and the failure table. Read its general part and its "Alif DK-B1 and DK-E8"
section before 2. The board facts are in the board README, as in `SKILL.md`; the Click facts in
the Click README (the table in `SKILL.md` "Where the facts are").

This file lists only what differs from this skill's `SKILL.md`. Follow it for the questions (2: the
board; the Click question does not apply, the firmware finds the Click), the checks and
`tools-config` (3), and the flash (5), with the changes below. If something in the example README differs
from what the board does, trust the board.

## 1. What differs

- **You close the serial connection.** Nothing may read the port except the IIO client: a second
  reader eats part of the protocol and the client times out. Leave line 5 out of the setup message
  in `SKILL.md` 3 (the one that starts `serial-log`). The flash step pauses the user's `serial-log`
  with `~/.serial-log.pause`, which stays in place for the IIO session. Before the first `iio_info`
  (and before Scopy) run `bash SKILL_DIR/../datax-no-os/scripts/free-port.sh /dev/ttyACM0` (use
  the resolved port): it closes any other serial reader and prints `port free`. Never ask the
  user to stop `serial-log`.
- **The app is not generated.** It is the example `no-OS-click/examples/iio`, built as it is. It
  exists only on the `feature/iio` branch of `no-OS-click`, so check that the workspace has it
  checked out: `ls $CAPI_WORKSPACE/no-OS-click/examples/iio`. If it is missing, the setup is
  incomplete: say so, do not fetch. `git -C $CAPI_WORKSPACE/no-OS-click status --short drivers`
  must print nothing: do not edit the drivers to get past a build error.
- **Arm toolchain first on `PATH`.** The example README says why. Add to the environment of every
  build and flash command (in addition to `SKILL.md` 3):

  ```bash
  export PATH=/opt/arm-gnu-toolchain/bin:$PATH
  export LIBIIO_DIR=$CAPI_WORKSPACE/libiio     # the CAPI port of libiio; it contains capi/
  ```

  `ls /opt/arm-gnu-toolchain/bin/arm-none-eabi-gcc` must exist, else the setup is incomplete. Do not
  put this in the shell startup files: other builds on this host may rely on the system compiler.

## 2. Build

```bash
cd $CAPI_WORKSPACE/no-OS-click/examples/iio
cmake --preset <preset> --fresh
cmake --build <build dir>
```

`<preset>` and `<build dir>` are the ones the board README says to build (the example README
repeats them). Check the output files and the configure output against the example README's
"Build" part. If the configure output says `cloning`, the workspace is missing a checkout: stop
and say so. Remove any build dir the board README says must not exist before flashing. On a
build error, look it up in the example README's failure table, fix the environment as it says,
and configure again with `--fresh`.

## 3. Flash

As `SKILL.md` 5. After "flash done", the cleanup of the leftover serial bridge matters more than
for other apps: it holds the port, and no IIO client can connect until it is gone. Run the
cleanup from `SKILL.md` 5 **without** its last line (`rm -f ~/.serial-log.pause`): leave the pause
file in place for the whole IIO session.

## 4. Run and read the Click

**Gate** (`SKILL.md`, "The confirmation gate"): "Move **<switch> to <console position>** and press
**RESET** once, then choose Done. The firmware probes the Click once at start-up; nothing is
printed, which is normal here." Wait for the answer, then read it yourself. The first call after a RESET often times out, so retry with one bounded command that
stops at the first success:

```bash
URI=serial:/dev/ttyACM0,115200,8n1
for i in $(seq 6); do
  iio_info -u $URI > /tmp/iio.out 2>&1 && { echo "iio ok"; break; }
  sleep 5
  [ "$i" = 6 ] && echo "no answer after 30 seconds"
done
cat /tmp/iio.out
```

`iio_info` and `iio_attr` must be libiio 1.0 with the serial backend, installed in `/usr/local`.
If `iio_info -V` says 0.26, `/usr/local/bin` is not first on `PATH`. If `/dev/ttyACM0` is not
the console (two ports appear on some boards), use `/dev/ttyACM1`. On "no answer after 30
seconds" go to 6.

If the user said they want to run `iio_info` themselves, give them the line below and let them run it first; run yours only after they have, or if they ask. One client at a time: do not run yours while the user's is running. **Tell the user how to run it
themselves**, do not only run it for them: the point is that they read the board over serial with
a standard IIO tool. Give them this line for their own terminal (the tools are on their `PATH`):

```bash
iio_info -u serial:/dev/ttyACM0,115200,8n1
```

Explain the URI in one sentence: `serial:` backend, the board's port, 115200 baud, 8 data bits, no
parity, 1 stop bit. Then show the one-value form, with a device and channel `iio_info` listed
(the example README's table maps each Click to its device and channels). These commands only
read: never give `iio_attr` a value to write unless the user asks.

```bash
iio_attr -u $URI -c <device> <channel> raw      # -c <device> <channel> <attribute>
```

Show the device list and one converted reading, (raw + offset) x scale, and compare it with the
rough checks in the example README and the Click README. Devices the example README says to
ignore (listed without their Click) are not a result. READY needs the device the Click should
give in the `iio_info` output and one value read with `iio_attr`.

Then prompt the user to open Scopy: follow "Show an IIO device in Scopy" in the `datax-no-os` skill,
with `<device>` and `<channel>` from the `iio_info` output and the baud rate above.

## 5. Change the Click

No rebuild and no reflash: the same firmware serves every Click in the example README's table.
Each of these is a gate (`SKILL.md`, "The confirmation gate"): ask the gate (`Done`) and wait for the
answer before the next one. In order:

1. "Let any `iio_*` command finish, then unplug the board's USB cable." Do not swap a Click on a
   powered board.
2. "Pull the Click out and press the new one in fully, notch matching the socket." Add any Click
   jumper setting the new Click's README names.
3. "Plug the USB cable back in and press RESET once. <switch> stays on <console position>."

Then run the bounded `iio_info` command from 4 again: the new device is listed. A RESET or power
cycle is needed after any Click change, because the probe runs only at start-up.

## 6. If something fails

Look the symptom up in the example README's failure table first, then in the Click README and the
board README, and tell the user the fix as an instruction, as in `SKILL.md` 7. If the
environment from `SKILL.md` 3 or 1 above is missing in a shell (`CAPI_DIR not set`, the system
compiler in use), set it and configure again with `--fresh`.

## Leave the workspace as you found it

Do not edit `no-OS-click/drivers`, do not commit in the CAPI repos, and do not put the Arm
toolchain on `PATH` in the shell startup files.
