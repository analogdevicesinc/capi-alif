---
name: datax-capi-alif
description: Build, flash and run a CAPI app on an Alif DK-B1 or DK-E8 for the Click board in its socket (ISO ADC 2, Surface Temp 2, Accel, Accel 22): a console readout or an IIO device read with libiio. The board and Click facts (switches, jumpers, presets, expected readings, known failures) are read from the READMEs in capi-alif and no-OS-click. Use it when the datax-no-os skill sends you here after the user picked Alif. Do NOT use it on its own: start with datax-no-os, which asks the family first and holds the output contract and the serial-log console viewer.
license: Apache-2.0
compatibility: Linux host (arm64 or x86-64) with a CAPI workspace ($CAPI_WORKSPACE) holding capi, capi-alif and no-OS-click (checkouts that carry the board and driver READMEs), the Alif Ensemble DFP, CMSIS_6 and the Alif SETOOLS (x86-64; through box64 on arm64), plus the Arm GNU toolchain, cmake and ninja. Needs the datax-no-os skill installed next to it. Needs no network access.
metadata:
  displayName: "Alif DK-B1 / DK-E8 with Click boards, CAPI and IIO (ADI DataX™)"
  program: datax
  version: "1.1.0"
  home: "capi-alif/skills/datax-capi-alif"
  owner: "@stolniceanuiustin"
  maintainers: "@stolniceanuiustin @Nicolae-daniel-Deaconescu_adi"
---

# Alif DK-B1 and DK-E8: Click boards

Goal: a CAPI app for the Click in the board's socket is built, flashed to the user's Alif DK-B1
or DK-E8, and its readings show on the board's console. The board has one Click socket, so it
is always one Click. The app is one of two: a Click readout on the console, or an IIO device
(libiio, in `references/alif-iio.md`).

The board plugs straight into this computer (the host) over USB, so nothing needs forwarding.
The workspace is `$CAPI_WORKSPACE`; its environment (`CAPI_WORKSPACE`, `CAPI_DIR`,
`ALIF_SETOOLS_PATH`, `ALIF_CMSIS_DFP_PATH`, `CMSIS_6_PATH`) is expected to be set in the login
shell.

Before each step, tell the user in one plain sentence what it does and why. Assume the user is
not an experienced embedded developer: say exactly which cable, switch, jumper or button, in plain
words, using the names in the board README. Show the commands you run; report outcomes, not raw
output. Change only the app folder you create in `no-OS-click/examples`, its build folder, the
SETOOLS board setting (`tools-config`), temporary files in `/tmp`, and the serial-log files in the
home folder.

The only questions in this family are the hardware (2) and the confirmation gates (below). The
cable, the Click and the jumper you tell the user once, in one message, and then carry on as if
they are done: the checks show when they are not. Find out whether the cable is in, the Click is
seated and the jumper is on from what the checks return, and read what the console shows
yourself from the log files. **A switch move or a RESET press is not assumed: it is a gate.**

`SKILL_DIR` is this skill's folder (normally `~/.claude/skills/datax-capi-alif`). The `datax-no-os`
skill sent you here; the output contract and the `serial-log` console viewer are defined in it
(its `SKILL.md`, installed next to this skill).

## The confirmation gate (switches, RESET, the cable)

The cable, the Click and the jumper are set up once (3) and assumed. **Anything the user has to
do during the run is different: moving a switch, pressing RESET, unplugging and replugging the
cable, reseating the Click.** For each of these, never carry on as if it is done. Use a **gate**:

1. Say in one plain sentence what to do (the switch and its position by name, or the button).
2. Ask **one** multiple-choice question in its own call, with the action in the question, for
   example "Move SW4 to SE, then choose Done." **`Done` is the only real answer, and it is the first
   option** (the user confirms with a single keypress, `1`; whether a number key selects at once or
   needs Enter depends on the harness). The question feature needs at least two options, so add one
   filler, `Say it again`, and no `Problem` option. A user who has a problem types it in the free-text
   answer (the feature offers "Other" itself).
3. **Wait for the answer, then run the next command.** On `Done`, go on. On `Say it again`, repeat
   the instruction in other words and ask again. On a typed answer, read what happened and use 7.

Gates in this skill: SW4 to the flash position (before the identify check in 3); RESET during the
flash (5); SW4 to the console position and RESET (6); every fix in 7 that asks for a physical
action (then run the failed check again); and in `references/alif-iio.md` 4 and 5.

Two cases need care. **The flash RESET:** the flash tool is armed and waits only 120 s for the
press, so post the gate **right after** "armed", never before; whatever the answer, decide whether
the flash worked from the flash log (5), not from the answer. **A gate a user answers late**
(minutes later) is fine anywhere else: nothing times out while you wait.

## Where the facts are

This skill holds the procedure only. Every fact about a board or a Click (USB port, switch
positions, jumpers, presets, build dirs, the SETOOLS setting, required capi-alif commits, bus
settings, the app's code, expected output, known failures, the validated combinations) is in a README.
Read the board's README and, for a Click readout, the Click's README before step 3, and use
their values wherever this file says "board README" or "Click README".

| Choice | README | Console app |
|---|---|---|
| DK-B1 | `$CAPI_WORKSPACE/capi-alif/boards/dk-b1/README.md` | |
| DK-E8 | `$CAPI_WORKSPACE/capi-alif/boards/dk-e8/README.md` | |
| ISO ADC 2 | `SKILL_DIR/assets/apps/ad7091r/README.md` | `ad7091r` |
| Surface Temp 2 | `SKILL_DIR/assets/apps/adt7420/README.md` | `adt7420` |
| Accel 22 | `SKILL_DIR/assets/apps/adxl367/README.md` | `adxl367` |
| Accel (IIO device only) | `$CAPI_WORKSPACE/no-OS-click/drivers/accel/adxl345/README.md` | none |
| IIO device | `$CAPI_WORKSPACE/no-OS-click/examples/iio/README.md` | |

From the board README you need: the USB port to the host, the switch positions for flashing and
for the console, the Click socket I/O jumper, the preset and build dir to build (and any build dir
to remove), the SETOOLS `tools-config` string, the required capi-alif commits, and its "Known
failures" table. From the Click README (the app's page in this skill): the bus, the values and critical code, the
"Healthy output" and its "Known failures" table.

If a README in this table is missing, the workspace checkout is older than this skill: tell the
user the setup is incomplete and stop.

## Output contract

Use the contract line from the `datax-no-os` skill: `ADI DATAX CAPI: READY - <family> <board> <app>, <one reading line>` or `ADI DATAX CAPI: INCOMPLETE - <first step that failed or was skipped>`.

READY only when the app was built and flashed in this run and a reading from the flashed app
appeared in `~/serial.log` after the user set the switch to its console position (board README)
and pressed RESET.

## 1. The apps

- **Click readout:** a console app for one Click, generated for this run from
  `SKILL_DIR/assets/apps/README.md` (the layout every app shares) and the Click README (the
  app's values and critical code). The app code is not shipped.
- **IIO device:** the `no-OS-click` IIO example, built as it is; follow `references/alif-iio.md`.

The console viewer is the `serial-log` command (see the `datax-no-os` skill): it shows the console
in the user's own terminal and appends it to `~/serial.log`.

## 2. Collect the inputs

Ask two multiple-choice questions, **every run**: even when the user already named a board or a
Click in their request. **Do not ask which app to build**: the app is the Click readout on the
console, unless the user's request names IIO, libiio, `iio_info`, `iio_attr` or Scopy, which means
the IIO device app (then skip the Click question: the IIO firmware finds the Click itself). Ask them **one at a time**, each in its own call of the multiple-choice feature with a single
question: a call with several questions ends with a review-and-submit step, and nobody should have
to confirm. When the last answer arrives, start working at once: no recap of the answers, no "shall
I start?", no confirmation. Use your harness's multiple-choice question
feature with exactly these options, and do not ask in free text. If the harness has no such
feature, show each list numbered and ask the user to reply with the number.

- **Board:** `DK-B1`, `DK-E8`.
- **Click:** `ISO ADC 2`, `Surface Temp 2`, `Accel 22` (asked only for the Click readout).

Then read the READMEs for the answers (see "Where the facts are"), and follow the app: the **Click
readout** (the default) continues below; the **IIO device** (only when the user asked for it)
follows `references/alif-iio.md`, which reuses 3 and 5 of this file and changes the rest.

The connected board wins: if `tools-config` in 3 reports the other board, tell the user which
one answered, switch to that board's README and carry on with that one.

## 3. Set up and check

Shells that do not load the login environment lack it, so set it on every build command (the
configure fails without `ALIF_CMSIS_DFP_PATH`):

```bash
: "${CAPI_WORKSPACE:?is not set}"; export CAPI_DIR=$CAPI_WORKSPACE/capi
export ALIF_SETOOLS_PATH=$CAPI_WORKSPACE/setools/app-release-exec-linux
export ALIF_CMSIS_DFP_PATH=$CAPI_WORKSPACE/alif_ensemble-cmsis-dfp CMSIS_6_PATH=$CAPI_WORKSPACE/CMSIS_6
```

Check these: the workspace `$CAPI_WORKSPACE` holds `capi`, `capi-alif` and `no-OS-click`;
`ALIF_SETOOLS_PATH`, `ALIF_CMSIS_DFP_PATH` and `CMSIS_6_PATH` are set; `arm-none-eabi-gcc`,
`cmake` and `ninja` are on PATH; capi-alif includes the commit each supported board README lists
as required, checked for each with
`git -C $CAPI_WORKSPACE/capi-alif merge-base --is-ancestor <commit> HEAD`. If one is missing,
tell the user the setup is incomplete and stop: do not pull or install anything.

**Tell the user the physical setup once, then assume it is done.** Send one message like this,
with the values from their board README, and carry on without waiting for a reply (the switch
is not in it: it is the first gate, below):

> Set the board up like this. I will carry on and tell you if something does not answer.
> 1. Cable from the board's **<USB port>** port (not the other USB port) to this computer.
> 2. The Click pressed firmly into the socket, every pin in its hole.
> 3. The socket jumper **<jumper> on pins <pins>** (<voltage>), with where to find it if the
>    board README says.
> 4. In a second terminal, type `serial-log` and leave it running.

Leave line 4 out for the IIO device app: it uses the serial port exclusively, and you close the
serial connection yourself (`references/alif-iio.md`).

`serial-log` is the console viewer from the `datax-no-os` skill; it shows the console and appends
it to `~/serial.log`. If the user's terminal says `command not found` (an older setup, or a shell
opened before the alias existed), tell them to run the full script path instead.

**Gate: the flash position.** Before the identify check, gate: "Move **<switch> to <flash position>**,
then choose Done." (After a previous run it is on the console position.) Wait for the answer.

Then check, in this order, and stop at the first check that fails (go to 7 for the fix):

- **Board on USB.** It appears as the device the board README names, and only through its host
  USB port. One bounded wait that ends by itself (it covers a cable that is plugged in a moment
  later):

  ```bash
  for i in $(seq 30); do
    ls /dev/serial/by-id/*SEGGER*-if00 >/dev/null 2>&1 && { echo "board on USB"; break; }
    sleep 2
    [ "$i" = 30 ] && echo "no board after 1 minute"
  done
  ```
- **Identify the board.** With the switch on its flash position, run
  `cd "$ALIF_SETOOLS_PATH" && ./tools-config -a -c /dev/ttyACM0 </dev/null` (the first try can
  time out; retry), then `grep 'Part#' "$ALIF_SETOOLS_PATH"/utils/global-cfg.db`. The stored
  board says nothing about the board in front of you, so do this after every attach or board
  swap. If `-a` cannot decide, set it by hand with the `tools-config` string in the board README.

### Waiting

Find out whether a step is done from its result. When the result shows up in a file or a device
listing, wait for it with one bounded command that ends by itself (the loops in this file) and
carry on with what it printed. These commands read log files and listings only. Do not open the
serial port yourself: `serial-log` does that and writes `~/serial.log`.

## 4. Build

The app is generated for this run, not copied. Read `SKILL_DIR/assets/apps/README.md` and the
Click's app README (`SKILL_DIR/assets/apps/<app>/README.md`), tell the user in one sentence which app you
are creating and for which Click and bus (from the Click README), then create the files they
describe in `$CAPI_WORKSPACE/no-OS-click/examples/<app>/`. Follow them literally: the CMake order,
the preset names and build directories, the I3C defines and the printed strings all matter. Do
not copy another folder as a shortcut, and do not leave out a critical segment because it looks
optional. Then build, with the preset and build dir the board README says to build:

```bash
cd $CAPI_WORKSPACE/no-OS-click/examples/<app>
rm -rf build-alif
cmake --preset <preset>
cmake --build <build dir>
```

If the app folder already exists there, ask whether to overwrite it (yes or no). The app has
to sit under `no-OS-click/examples/`, because its CMake uses `../../drivers` and `../../util`.
If the build fails, read the first error, compare your files with the READMEs, and fix them to
match. Do not edit the drivers.

Build only the core the board README says. If it names a build dir that must not exist (another
core's), make sure it is gone before flashing: the flash writes every core that has a build dir.

## 5. Flash

Flashing writes the board's MRAM, as the user asked by choosing a board and a Click.

1. Start the flash:

   ```bash
   touch ~/.serial-log.pause            # serial-log releases the port
   cmake --build <build dir> --target flash > /tmp/flash.log 2>&1 &
   ```

   Tell the user: "I am starting the flash. In about 20 seconds I will ask you to press RESET
   once. Wait for my question: a press before it is ignored." Never pipe the flash itself through
   `tail`, because that hides prompts.
2. Wait until it is ready for the RESET press, with one bounded command:

   ```bash
   for i in $(seq 30); do
     grep -a -q "PRESS THE RESET" /tmp/flash.log && { echo "armed"; break; }
     grep -a -q -E "Part Revision mismatch|ERROR|error:|FAILED" /tmp/flash.log && { echo "failed early"; break; }
     sleep 2
     [ "$i" = 30 ] && echo "not armed after 1 minute"
   done
   ```

   On "armed", **gate**: "Press **RESET** once, now (the write then takes about a minute), then
   choose Done." A second press during the transfer restarts the board and corrupts the write
   (`ISP_CHECKSUM_ERROR`), so say "once". The tool waits up to 120 s for the press. When the
   answer arrives, go on to 3 at once whatever it was: the flash log decides.
3. Wait for the end, with one bounded command that needs no reply from the user:

   ```bash
   for i in $(seq 90); do
     grep -a -q "Part Revision mismatch" /tmp/flash.log && { echo "revision mismatch"; break; }
     grep -a -q -E "ERROR|error:|FAILED" /tmp/flash.log && { echo "flash FAILED"; break; }
     grep -a -q "\[flash\] done" /tmp/flash.log && { echo "flash done"; break; }
     sleep 2
     [ "$i" = 90 ] && echo "still running after 3 minutes"
   done
   ```
4. React to what it printed:
   - **"flash done"**: the flash worked, even if the log also says "timed out waiting for a
     reset". Clean up and unpause:

     ```bash
     ps -eo pid,args | awk '$2 ~ /python3$/ && $0 ~ /alif_seuart_bridge|alif_flash_multicore/ {print $1}
                            $2 ~ /app-write-mram|maintenance/ {print $1}' | xargs -r kill
     rm -f ~/.serial-log.pause
     ```

     The flash leaves its serial bridge running, and it swallows the console until it is
     killed. Kill by PID as shown: `pkill -f` matches your own shell and kills it.
   - **"revision mismatch"** (`Part Revision mismatch ... Expected: X Detected: Y [y/n]?`): the
     tool waits forever. Kill the flash, run `./tools-config` in `$ALIF_SETOOLS_PATH` with the
     part string from the board README and the detected revision, tell the user you switched
     it, and flash again from step 1. Never answer `y`. Each SETOOLS config holds one part and
     revision, so switching boards or revisions means switching it.
   - **"flash FAILED"** or **"failed early"**: read the end of the log
     (`tr '\r' '\n' < /tmp/flash.log | tail -8`), tell the user the most likely fix (7), say
     that you will ask for RESET again only after the flash is armed, and flash again from
     step 1.
   - **"still running after 3 minutes"** or **"not armed after 1 minute"**: treat it as failed.

If the flash fails twice with the same error, stop and report the first error. Do not erase or
change boot settings.

## 6. Run and show the readings

You read the console result yourself from `~/serial.log`; the user does not report it. Note where
the log ends, then tell the user what to do:

```bash
wc -l < ~/serial.log > /tmp/serial.mark
```

**Gate:** "Move **<switch> to <console position>** and press **RESET** once, then choose Done. I
will read the console myself." Wait for the answer, then wait for the app to boot, with one bounded command that only looks at
lines written after the mark. `<CHIP>` is the upper-case chip name the app prints (see the Click
README's "Healthy output"):

```bash
N=$(cat /tmp/serial.mark)
for i in $(seq 45); do
  tr -d '\r' < ~/serial.log | tail -n +$((N + 1)) \
    | grep -a -q -E "Hello, World|\*\*\*|found|failed|<CHIP>" && { echo "app booted"; break; }
  sleep 2
  [ "$i" = 45 ] && echo "no boot line after 90 seconds"
done
```

On "app booted", wait about 5 seconds for a few readings and read the new lines once:

```bash
N=$(cat /tmp/serial.mark)
tr -d '\r' < ~/serial.log | tail -n +$((N + 1)) | grep -a -E "\*\*\*|found|failed|<CHIP>|Hello" | tail -15
```

`grep -a` is needed because boot noise can make grep treat the log as binary. Compare what you
read with the "Healthy output" in the Click README, judge for yourself whether it worked, and show the user a few lines.

A probe error in the lines (`failed`, a negative code) is a result too: look it up in the Click
README's and the board README's "Known failures" tables and tell the user the fix. On "no boot
line after 90 seconds", go to 7 ("Console silent after RESET"), tell the user the fix, and run
the wait again with the same mark.

## 7. If something fails

When something fails, do not report it and ask whether the user has done X. Say the most
likely fix as an instruction (for example "Move <switch> to <flash position> now"). A fix that is a
physical action is a **gate** (see "The confirmation gate"): ask the gate (`Done`), wait, then run the
same check or wait again and carry on with what it shows. Give the next fix to try if that does
not work.

Look the symptom up first in the "Known failures" table of the Click README, then in the board
README. These hold on every board:

| Failure | Tell the user |
|---|---|
| `tools-config`: "Device not responding" 3 times | "Move <switch> to <flash position>." If it is already there: "Unplug the USB, wait 5 s, plug it back in." |
| Board missing from `/dev/serial/by-id` | "Plug the cable into the board's <USB port> port", then "unplug, wait 5 s, replug" |
| Console silent after RESET | "Move <switch> to <console position> and press RESET once" |
| Click probe fails | "Unplug the USB, press the Click firmly into the socket, check <jumper> on <pins>, replug" |

| Symptom | Cause and action |
|---|---|
| Console silent | Switch still on its flash position; `serial-log` not running or paused; the flash bridge still holding the port (kill it, see 5); or the banner was missed: tell the user to press RESET once more |
| A setup error a README ties to a capi-alif commit | The setup is incomplete: tell the user so, do not pull |
| A setup error a README ties to the app's code (for example the wrong bus) | Regenerate the app from its Click README |
| Build fails with an undeclared `RTE_I3C_SLAVE_HOT_JOIN_ENABLE` | The app's `CMakeLists.txt` lacks the I3C hot-join defines: regenerate it from `assets/apps/README.md` |
| Flash: "No such file /dev/ttyACM0" | Board not on USB: the cable must be in the board's host USB port; check the cable. With two boards plugged in the port may be `/dev/ttyACM1` |

## 8. Report

Start with the output contract line, then tell the user:

- The board and the part and revision `tools-config -a` reported, the Click and the app.
- The build command and build directory, or the first error.
- Whether the image was flashed and the result, and whether the revision setting was switched.
- A few console lines from the running app.
- The switch positions the board was left in (the console position from the board README) and
  that the console window can stay open.

## Fallback

- A prerequisite in 3 is missing (workspace, SETOOLS, toolchain, a capi-alif commit, a README):
  say which one and stop. Do not install or pull anything yourself. If the host has no Alif
  SETOOLS at all, say so: it is a download from Alif (it needs a login), and the SETOOLS user
  guide (the PDF in the SETOOLS folder) describes the toolkit.
- The board never answers `tools-config -a` after the fixes in 7: report `INCOMPLETE` with the
  step. Never invent a reading.

## Limitations

- Only the Alif DK-B1 and DK-E8, and only the Clicks in "Where the facts are", one Click at a
  time.
- Builds one core per board, the one the board README names.
- Needs the user at the board for the setup, the switch changes and the RESET presses; it assumes
  the setup is done and finds out from the checks.
- Expects the CAPI workspace layout (`capi`, `capi-alif`, `no-OS-click`, the Alif DFP, CMSIS_6
  and SETOOLS) with its environment variables set in the login shell.
- Reads `~/serial.log` and device listings itself; it does not open the serial port, and relies
  on the user running `serial-log`.
- Console output only here; the IIO device app is in `references/alif-iio.md`.
