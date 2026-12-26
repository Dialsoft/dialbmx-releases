# DIALBMX release notes

> Berm Burners: multiplayer BMX racing in 3D ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip and
Setup.exe) and is shipped in the package as DIALBMX\DIALBMX.RLN.

## v0.1.2 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALBMX now places the cursor again before a line gets that
  long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.
- No more stray letters after a screen transition. An update could stop
  halfway, and what it left out stayed on the screen.

Nothing else has changed. Riders, records and your settings stay as they
are.

## v0.1.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALBMX.MSG. The old file is saved in
  DIALBMX\BACKUP as well.
- Uninstall from Windows Settings > Apps. Players and records stay unless
  you tick the box to delete them.
- The game itself is the same as v0.1.

## v0.1 (2026-12-25) First release

> Sixteen dirt tracks, twenty tricks, 128 stars

The riding
- A 3D world in ANSI, seen from above and to the side. The camera follows
  you over ramps and round banked berms. Bikes and riders are 3D models, so
  flips, spins and tailwhips really turn.
- 16 tracks, each with its own scenery and its own big gap: a kiddie pool,
  a shark tank, a train that never stops, a saw as big as a barn, a lava
  tube, and the Moon with its low gravity.
- Pedal, brake, change lanes, hop over rocks, pop off ramps, soak up
  rollers, take the high line. Watch your legs, they get tired.
- Riders push and block each other. Crashes hurt, but only your time.

Tricks
- 20 tricks in five levels of difficulty, done with one or two arrow keys
  in the air. Several in one jump make a combo.
- The trick book shows each one being done. Every level brings a point to
  learn new ones.
- Tricks fill the hype meter; hype burns for a rocket start.

Goals
- Eight on every track: top three, win, target time, trick score, the
  letters B-M-X, the ring of fire, the golden sprocket, a clean ride.
- 24 badges, 50 levels, a shop with 46 bikes, parts, helmets and jerseys.

Together or alone
- Up to 64 callers in the game and 6 in a race. Computer riders fill the
  empty places at the gate.
- Race, trick jam, or a ghost run against the record holder of the board,
  who rides just as in the record ride.
- Yell in your race or use the PA to everybody. Records and news.

The picture and the sound
- Works on any 16-color ANSI terminal; 256 colors for terminals that have
  them. Only what changes is sent, never more than the line can take.
- Computer riders race behind the title screen. Ten transitions.
- Twelve original tunes and 31 sound effects for terminals that can play
  them: DialComm, SyncTERM, and ANSI music in others, where effects play
  over the tune. Terminals are asked first. For those that don't answer,
  S on the title screen is a sound check by ear.

For the sysop
- 47 settings on three setup screens inside the game (keys 1, 2 and 3 on
  the title screen). Changes work at once, also for people in a race.
- 0 on the title screen begins a new season: records are cleared, players
  keep what they have.

Safety
- Every setting and every loaded player is range-checked. The record file
  is written through a temporary file and checked with a CRC; a damaged
  one is set aside as DIALBMX.WLD.BAD.
- A DIALBMX.MSG from another version turns the game off with an audit
  trail note instead of reading wrong settings.
- Hanging up saves the player and gives the line back clean.

Testing
- Every build first runs the test suite: hours of racing on all tracks,
  a check that every goal can be reached, thousands of screens replayed on
  an independent terminal, and the real module on a stand-in BBS with
  eight callers.
- Not yet run on a live board.
