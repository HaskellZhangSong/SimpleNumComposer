# SNum Composer User Guide

English | [简体中文](SNum-使用说明书.md)

Use SNum Composer to write music in SNum text notation and hear it through MIDI playback. Practice each hand separately, add a sustain pedal or a drum beat, then save your work as editable `.snum` text or export a `.mid` file.

| I want to… | Start here |
| --- | --- |
| Hear my first notes | [Start the player](#start-the-player) |
| Learn the notation | [Start with three notes](#start-with-three-notes) · [Syncopation](#syncopation) |
| Add ornaments and control rhythm and touch | [Ornaments](#ornaments) · [Rolled chords](#rolled-chords) · [Tuplets and expression](#tuplets-and-expression) |
| Write repeats, polyphony and pedal parts | [Score file notation](#score-file-notation) |
| Try different sounds | [Choose an instrument](#choose-an-instrument) · [Play drums](#play-drums) |
| Look up a program or drum pad | [128 GM instruments](#128-gm-instruments) · [47 percussion sounds](#47-percussion-sounds) |
| Write, combine and save parts | [Write a short piano piece](#write-a-short-piano-piece) |
| Open a score and hear my edits | [Load and update a score](#load-and-update-a-score) |
| Convert a MusicXML score to SNum or MIDI | [Import MusicXML](#import-musicxml) |
| Create a MIDI file or change key | [Export MIDI](#export-midi) |
| Look up a command or fix a problem | [Command reference](#command-reference) · [FAQ](#faq) · [Troubleshooting](#troubleshooting) |

## Start the player

Open a terminal in the folder containing the executable. **Run the program without arguments to start the interactive player.** On macOS or Linux, run:

```sh
./SimpleNumericMusicalNotion-exe
```

If your system can find the program by name, just run `SimpleNumericMusicalNotion-exe`. In Windows PowerShell, if the executable is named `SimpleNumericMusicalNotion-exe.exe`, run `.\SimpleNumericMusicalNotion-exe.exe`.

When you see `snum>`, the interactive player is ready. **Do not type the prompt itself.** Enter this line and press Enter:

```text
1 2 3 4 5 6 7 1'
```

You should hear a rising scale starting at middle C. Playback needs a MIDI output that produces sound, such as a digital keyboard or a software synthesizer. If you hear nothing, see [Troubleshooting](#troubleshooting). You can write, save and export scores without a synthesizer.

**Where do I type each command?** At `snum>`, enter one line at a time to play notes, change instruments, save or load a score. Commands starting with `./SimpleNumericMusicalNotion-exe` go in your system terminal. Type `quit` to leave the player first.

## Start with three notes

Try each line separately. The defaults are piano, 4/4 time and 120 beats per minute, so each beat lasts half a second.

### Set the default note length and tempo

```text
meter 3/8
tempo 90
1 2 3 | (4 5) 6 7 |
```

In `3/8`, each top-level note is an eighth note, and `(4 5)` splits one eighth note into two sixteenths. Use `meter 2/2` for half notes or `meter 4/4` for quarter notes. The REPL command `tempo 90` means 90 quarter notes per minute: at the same setting, an eighth note in `3/8` lasts half as long as a quarter note in `4/4`.

Enter `meter` or `tempo` on its own to see the current setting. These defaults last until you quit and apply to inline notes, named parts, and loaded scores. A score's own `@meter` or `@tempo` takes precedence. In score files, `@tempo` still counts beats in the score's meter. The REPL converts its quarter-note tempo to that unit (rounding to a positive integer if necessary) and uses the converted value when saving.

### Numbers and octaves

`1 2 3` means do, re, mi. The numbers `1` through `7` are the white keys from C4 through B4. Separate notes with spaces. Extra spaces do not make a note last longer.

```text
1 2 3
1. 2. 3.
1' 2' 3'
```

Put a period `.` after a number to lower it one octave or a straight apostrophe `'` to raise it one octave. Repeat the suffix to go further: `1..` is two octaves below `1` and `1''` is two octaves above it.

### Flats and sharps

Put `b` before a number to lower it one semitone or `#` to raise it one semitone. Listen to the middle note change from D to D-flat to D-sharp:

```text
1 2 3
1 b2 3
1 #2 3
```

An accidental affects only the next note. In `#4 4`, the second note is F natural. You can also write `#4 =4` to mark the natural explicitly. When combining symbols, put the accidental first and the octave last, as in `b7.` or `#4'`.

### Rhythm and chords

| Enter | Listen for |
| --- | --- |
| `1 2 3 0` | Three notes and a rest on beat four |
| `1 2 3 -` | The third note lasts two beats without a second attack |
| `1 (2 3) 4 5` | `2` and `3` share beat two equally |
| `1 (2 (3 4)) 5 -` | On beat two, `2` takes half a beat and `3` and `4` take a quarter each |
| `1 3 5 [135]` | Three notes in sequence, then all three together on beat four |
| `4 (4 0) ((4 0) 0) (((4 0) 0) 0)` | Four evenly spaced attacks, each note lasting half as long as the previous one |
| `1!100 2!60 3%50 4 -` | A stronger first note, a softer second note and a third note that sounds for half a beat |

Parentheses divide time equally among their contents, so `(4)` lasts just as long as `4`. Square brackets play notes together. `[135]` and `[1 3 5]` are the same chord.

Use `|` to separate measures. Here, `5` lasts two beats in the first measure and the second measure starts with a chord:

```text
1 (2 3) 5 - | [135] - (3 2) 1 |
```

### Dotted and shortened notes

In 2/4, play do for a beat and a half, then mi for half a beat:

```text
meter 2/4
1> 3< |
```

`>` adds a dot and `<` halves the duration. When combining them, halve first, then dot.

| Notation | Meaning | Duration (beats) |
| --- | --- | ---: |
| `1` | Unmodified note | 1 |
| `1>` | Dotted | 1.5 |
| `1>>` | Double-dotted | 1.75 |
| `1<` | Halved | 0.5 |
| `1<<` | Halved twice | 0.25 |
| `1<<<` | Halved three times | 0.125 |
| `1<>` | Halved, then dotted | 0.75 |

**Two ways to write the same rhythm:** Both examples in each row sound the same. Option 1 uses parentheses to show how a beat is divided. Option 2 marks each note's duration with suffixes, making dotted rhythms easier to read.

| Option 1 | Option 2 |
| --- | --- |
| `1 (- 3)` | `1> 3<` |
| `(1 - - 2)` | `1<> 2<<` |
| `(1 2)` | `1< 2<` |
| `(1 2 3 4)` | `1<< 2<< 3<< 4<<` |
| `4 (4 0) ((4 0) 0) (((4 0) 0) 0)` | `4 4< 0< 4<< 0<> 4<<< 0<>>` |

In the last row, the notes start one beat apart and halve in length each time. Option 2 fills the rest of each beat with silence. On the last beat, `4<<<` sounds for 1/8 of a beat and `0<>>` rests for 7/8.

#### How many `<` marks can I use?

SNum sets no syntax limit. Each `<` halves the duration, but **the attack and release must be at least one tick apart** after MIDI export rounds their positions. A tick is the smallest time unit in the file. The exporter uses 960 ticks per quarter note.

For a single top-level note at the start of a 4/4 score, with no other modifiers:

| Notation | Number of `<` marks | Written duration | Exact ticks | MIDI result |
| --- | ---: | ---: | ---: | --- |
| `1<<<<<<<<<` | 9 | 1/512 beat | 1.875 | 2 ticks |
| `1<<<<<<<<<<` | 10 | 1/1024 beat | 0.9375 | 1 tick |
| `1<<<<<<<<<<<` | 11 | 1/2048 beat | 0.46875 | Rounds to zero; export fails |

**Ten is not a universal limit.** The exporter rounds the attack and release separately, so the result depends on the starting position, meter, grouping and gate. For example, `1%50<<<<<<<<<<` also fails here. If you see `note duration is below MIDI resolution`, remove a `<`, lengthen the note or increase its gate percentage. Slowing the tempo alone does not add ticks per beat.

### Syncopation

| Rhythm | Option 1: Groups and holds | Option 2: Duration suffixes | Note lengths (beats) |
| --- | --- | --- | --- |
| Two-note syncopation | `(1 2) -` | `1< 2>` | ½, 1½ |
| Two notes and a rest | `(1 2) (- 0)` | `1< 2 0<` | ½, 1, then ½ rest |
| Three notes in one beat | `(1 2 - 3)` | `1<< 2< 3<<` | ¼, ½, ¼ |
| Three notes in two beats | `(1 2) (- 3)` | `1< 2 3<` | ½, 1, ½ |
| Four notes with consecutive syncopations | `(1 2) (- 3) (- 4)` | `1< 2 3 4<` | ½, 1, 1, ½ |

Tap two beats and count “one and two and.” Each syllable lasts half a beat. In all three examples below, play `2` on the first “and” and **hold it as you count “two” without striking it again**. Only the last half beat changes:

| Count | One | And | Two | And |
| --- | --- | --- | --- | --- |
| Two notes: `(1 2) -` | Play `1` | Play `2` | Hold `2` | Hold `2` |
| Two notes and a rest: `(1 2) (- 0)` | Play `1` | Play `2` | Hold `2` | Rest |
| Three notes: `(1 2) (- 3)` | Play `1` | Play `2` | Hold `2` | Play `3` |

Try each line in the player. The first uses two notes per pattern. The second fills the rest with a third note. The third plays the three-note pattern twice as fast:

```text
(1 2) (- 0) (3 4) (- 0) |
(1 2) (- 3) (3 4) (- 5) |
(1 2 - 3) (3 4 - 5) (1 2 - 3) (3 4 - 5) |
```

You can also tie adjacent notes of the same pitch with `~`. `(1 2~) (2 3)` sounds like `(1 2) (- 3)`. Remove the tie and play `(1 2) (2 3)` to hear `2` struck again on beat two.

**Four notes with two consecutive syncopations.** Extend the three-note pattern by holding `3` across the next beat, just as you held `2`, then play `4`. Tap along and count “one and two and three and”:

| Count | One | And | Two | And | Three | And |
| --- | --- | --- | --- | --- | --- | --- |
| `(1 2) (- 3) (- 4)` | Play `1` | Play `2` | Hold `2` | Play `3` | Hold `3` | Play `4` |

No new note starts on beats two or three. Four-note syncopation need not follow a short–long–long–short pattern. Try each row in the player. **Note lengths follow the order `1`, `2`, `3`, `4`.** Rests count toward the total only.

| Variation | Option 1: Groups and holds | Option 2: Duration suffixes | Note lengths (beats) | Total beats |
| --- | --- | --- | --- | --- |
| Fit the pattern into one beat | `(1 2 - 3 - 4 - -)` | `1<<< 2<< 3<< 4<<>` | ⅛, ¼, ¼, ⅜ | 1 |
| Stretch it over two beats | `(1 2 - 3) (- 4 - -)` | `1<< 2< 3< 4<>` | ¼, ½, ½, ¾ | 2 |
| Short–long–long–short | `(1 2) (- 3) (- 4)` | `1< 2 3 4<` | ½, 1, 1, ½ | 3 |
| Four equal notes | `(1 - - 2) (- - 3 -) (- 4 - -)` | `1<> 2<> 3<> 4<>` | ¾, ¾, ¾, ¾ | 3 |
| Rest on beat four | `(1 2) (- 3) (- 4) 0` | `1< 2 3 4< 0` | ½, 1, 1, ½ | 4 |
| Hold the last note to the end of the bar | `(1 2) (- 3) (- 4) -` | `1< 2 3 4>` | ½, 1, 1, 1½ | 4 |
| Return to the beat on four | `(1 2) (- 3) - 4` | `1< 2 3> 4` | ½, 1, 1½, 1 | 4 |
| Rest half a beat, then start every note off the beat | `(0 1) (- 2) (- 3) (- 4)` | `0< 1 2 3 4<` | 1, 1, 1, ½ | 4 |

**Compare the two three-beat patterns.** Tap three steady beats per measure and listen for the second and third notes. In the first measure, `2` starts halfway through beat one. In the second, it starts three quarters of the way through that beat.

```text
(1 2) (- 3) (- 4) | (1 - - 2) (- - 3 -) (- 4 - -) |
1< 2 3 4< | 1<> 2<> 3<> 4<> |
```

**Syncopation across a barline.** Start `4` halfway through beat four and use `~` to tie it into the next measure. Sustain `4` throughout beat one of the new measure, then play `5` on beat two.

```text
(0 1) (- 2) (- 3) (- 4~) | 4 5 6 1' |
0< 1 2 3 4<~ | 4 5 6 1' |
```

### Playing early or late

Append `@+milliseconds` to delay a note or chord, or `@-milliseconds` to play it early. Both attack and release move together. **The duration and the timing of later notes stay unchanged.**

| Notation | Effect |
| --- | --- |
| `2@+30` | Play 30 ms late |
| `2@-30` | Play 30 ms early |
| `2-` | Hold for one extra beat without starting early |
| `2@-30-` | Play 30 ms early and hold for one extra beat |
| `[135]@+40` | Delay the entire chord by 40 ms |
| `2!85%90@-20` | Play 20 ms early at velocity 85 with a 90% gate |
| `2@+5%` | Play 5% of a beat late |
| `2@-5%` | Play 5% of a beat early |
| `2%90@+5%` | Play 5% of a beat late with a 90% gate |

**`3-5` and `3@-5` are different.** `3-5` means `3- 5`: hold `3` for two beats, then play `5` for one beat. `3@-5` plays just `3`, 5 ms early. Try `0 3@-5` in the REPL so the attack does not precede the start of the score.

**The position of `%` matters:** `%90` sets the gate; `@+5%` or `@-5%` shifts the attack. The percentage uses one beat at the original onset tempo, not the note's duration. At 120 BPM, both `2@+5%` and the half-beat `2@+5%<` start 25 ms late. Use one offset per attack, in whole milliseconds or whole percentages.

As tempo changes, `@+30` stays at 30 ms while `@+5%` scales with the length of one beat:

| Tempo | `@+30` | `@+5%` |
| ---: | ---: | ---: |
| 60 BPM | 30 ms | 50 ms |
| 120 BPM | 30 ms | 25 ms |
| 240 BPM | 30 ms | 12.5 ms |

Enter `tempo 120` at `snum>`, then try:

```text
1 2@+30 3@-20 4 |
```

| Notation | Attack | Release | Duration |
| --- | ---: | ---: | ---: |
| `1` | 0 ms | 500 ms | 500 ms |
| `2@+30` | 530 ms | 1030 ms | 500 ms |
| `3@-20` | 980 ms | 1480 ms | 500 ms |
| `4` | 1500 ms | 2000 ms | 500 ms |

Here `2` and `3` overlap by 50 ms. To let the right hand enter a little late while the left hand keeps the beat, try:

```text
let rh = [35]@+25 6@-10 5 3@+15
let lh = 1. 5. 1 5.
play [rh, lh]
```

An attack cannot precede the start of the score. Repeating the same key on the same channel clips an overlap. Pedals can still sustain the sound, and MIDI export rounds times to ticks.

### Slides

Enter `instrument violin` and try `1&200&5 5&25%&1`. Each pair lasts two beats with one attack. Slide from `1` to `5` over the last 200 ms of beat one and hold `5` for beat two. The next pair slides down over 25% of a beat. `1&5` defaults to 80 ms, shortened to fit. `(1&5)` fits both notes into one beat.

Explicit slides must fit the first note. Vibrato can run over a slide. Other notes on the channel must not overlap the bend or destination; use a separate voice. The synth must support MIDI pitch bend sensitivity (RPN 0).

### Switching technique in one part

```text
@voice v: inst=violin
art.v: arco - pizz - | trem - spic arco |
v:     6    - 3    6 | 7    - 6    5    |
```

`arco` restores the original program. `pizz` suspends vibrato and selects GM Pizzicato Strings; `trem` selects Tremolo Strings. Both are ensemble sounds. `spic` approximates spiccato with the original program and a 42% gate unless `%` overrides it. Program changes affect new attacks without retriggering held notes. `-` holds, `=` inherits.

### Vibrato

```text
@voice v: inst=violin, vibrato=5.5/18/120
vib.v: 0 10~24 - 24~0 |
v:     6 -     - -    |
```

`5.5/18/120` means 5.5 Hz, ±18 cents and 120 ms delay per attack. A track alone defaults to 5.5 Hz, zero depth and no delay. Set 0–100 cents, `0` to stop, `-` to continue or `=` to inherit. Chord members share vibrato; each attack restarts it.

### Legato

Start a phrase with `/` and end it with `\`. Adjacent notes overlap slightly without merging attacks as a tie (`~`) would.

```text
@legato: 25

rh: /1 2 3 4 | 5 4 3 2\ | /(1 2) {4}3 2 1\ |
```

`@legato` sets the overlap in milliseconds (default 25; 0 disables it). Fast notes use less overlap. Repeated keys and phrase endings lift slightly early. Rests stay clear, explicit `%` gates take priority, and unmarked passages are unchanged. Attach markers directly to events. Phrases can cross bars and systems but cannot nest or switch `//` lanes.

Use `%` to adjust the release without moving the next attack. At 120 BPM, assume one beat (500 ms) per note, different adjacent pitches and no pedal:

| Gate | Sounding duration | Transition to the next note |
| --- | ---: | --- |
| `%50` | 250 ms | 250 ms gap |
| `%90` | 450 ms | 50 ms gap |
| `%100` | 500 ms | No gap or overlap |
| `%105` | 525 ms | 25 ms overlap |
| `%110` | 550 ms | 50 ms overlap |

At `snum>` paste the entire `rh:` line above or omit the label. Each of these lines plays independently:

```text
/1 2 3 4 | 5 4 3 2\ |
rh: /(1 2) {4}3 2 1\ |
play "@legato: 35\nrh: /1 2 3 4\"
```

Quoted `play` and `let` scores accept both `\` and `\\` at a phrase ending. Immediately before a line break, use `\\\n` (`\\` ends the phrase, `\n` starts the next line).

### Ornaments

Write individual notes inside braces, separated by spaces. The note or chord immediately after `}` is the principal. Try any row at `snum>`. By default, the ornament starts on the beat and shares one beat with the principal.

| Ornament | SNum notation |
| --- | --- |
| Short grace note 短倚音 | `{2}3` |
| Long grace note 长倚音 | `{1/2:2}3` |
| Upper mordent 上波音 | `{3 4}3` |
| Lower mordent 下波音 | `{3 2}3` |
| Turn 回音 | `{4 3 2}3` |
| Inverted turn 逆回音 | `{2 3 4}3` |
| Chromatic ornament 半音装饰音 | `{#4 5 #4}5` |

#### How to read `{1/2:2}3`

`1/2` gives the **whole grace group** half the current slot. The colon separates the fraction from the notes. `2` is the grace note and `3` outside the braces is the principal. `{1/2:2}` alone is incomplete. The fraction is neither a fixed number of beats nor an allowance for each grace note.

At 120 BPM, each example takes one beat (500 ms):

| Notation | Grace timing | Principal onset |
| --- | --- | --- |
| `{1/2:2}3` | `2` takes 250 ms | `3` at 250 ms |
| `{1/2:1 2}3` | `1` and `2` take 125 ms each | `3` still at 250 ms |
| `{1/4:1 2}3` | `1` and `2` take 62.5 ms each | `3` at 125 ms |
| `(5 {1/2:2}3)` | `5` takes half a beat; `2` takes half of the remaining half, or 125 ms | `3` at 375 ms |

#### How to control each grace note separately

**To change only the release**, put `%` after each pitch. In `{1/2:1%50 2%100}3`, each grace note gets 125 ms. `1` sounds for 62.5 ms, leaving a gap. `2` still starts at 125 ms and sounds for 125 ms. `3` still starts at 250 ms.

**To move the second attack**, use an ordinary rhythm group instead. Braces only allow equal subdivisions. Set `tempo 60` and try these lines separately:

```text
{1/2:1 2}3
((1 2 -) 3)
((1 - 2) 3)
```

`3` always starts halfway through the beat. In the first line, `1` and `2` each take ¼ beat. In the second, `(1 2 -)` divides the first half into thirds. The hold extends `2`, so `1` takes ⅙ beat and `2` takes ⅓ beat. The third line reverses those lengths. Ordinary groups do not apply `@gracevol`; try `((1!55 2!60 -) 3!80)` for softer opening notes.

#### Where does the grace time come from?

Listen for whether `3` starts **after** or **on** beat two:

```text
1 {1/4:2}3 5 - |
1 {1/4:2}>3 5 - |
```

The first line gives `2` the first ¼ of beat two, leaving ¾ for `3`. In the second, `}>` borrows time from the preceding note or rest without using it up. You can borrow across a barline, as in `1 - | {1/1:5 6}>7 - |`. Only before-beat ornaments allow `1/1`.

| Notation | What you hear |
| --- | --- |
| `{3 4}*4:3` | Play `3 4` four times within the grace interval, then land on `3`. The colon separates the count from the principal. |
| `(3 4)*4` | A measured trill filling the whole beat: four pairs, eight notes in all. |

Set `@grace: 1/4` in the header to give the entire ornament a quarter of its slot, shared equally among its notes. The fraction must be greater than zero and less than one. A local fraction such as `{1/2:2}3` takes priority. With neither setting, the player allocates ¼ to ½ of the slot based on tempo and note count. `@gracevol: 75` sets the default grace velocity to 75% of the principal's velocity (range 1–100). You can also adjust individual notes: `{5!45 6%85}7!80`.

### Rolled chords

Put `>` or `<` **before** a chord to stagger its attacks. Direction follows the sounding pitches, not the written order. Both `>[531]` and `>[135]` play `1 → 3 → 5`.

| Notation | Effect | Time between attacks |
| --- | --- | --- |
| `[135]` | All notes together | 0 ms |
| `>[135]` | Ascending roll, `1 → 3 → 5` | Automatic |
| `<[135]` | Descending roll, `5 → 3 → 1` | Automatic |
| `>20[135]` | Ascending roll | 20 ms |
| `<20[135]` | Descending roll | 20 ms |

Try this line at `snum>` to compare simultaneous, ascending and descending attacks:

```text
[135] >[135] <[135] 0 | >20[135] <20[135] >80[135] <80[135] |
```

Automatic spacing is one quarter of the chord's duration divided by its note count. To specify a fixed interval, write a positive integer in milliseconds with no space before `[`. In `<20[135]`, the notes start at 0, 20 and 40 ms. By default they end together without delaying the next event. If the last attack would fall at or after the chord's end, reduce the interval or lengthen the chord.

**The prefix sets direction; the suffix sets duration.** `>[135]>` rolls upward over a dotted 1½-beat chord. `<20[135]<` rolls downward over half a beat, still with 20 ms between attacks.

### Tuplets and expression

| Notation | Meaning |
| --- | --- |
| `(1 2 3)`, `(1 2 3)t`, `(1 2 3)3`, `(1 2 3)3:2` | All divide a beat into thirds. `t` requires three direct children. In `m` or `m:n`, `m` must match the child count and `n` must be positive. The label does not rescale the group. |
| `(1 2)*3` | Play `1 2` three times within one group. For groups and ornaments, `*N` specifies the total number of plays (1–1024). |
| `5--`, `5 - -` | Both last three beats. `-` adds one local unit; `~` joins adjacent identical pitches or chords without taking time itself. |
| `1!100`, `[135]!65` | `!1` through `!127` set attack velocity. Put the marking after `]` for a chord. |
| `1%85 2%105 3` | `%1` through `%200` set sounding time (default `%100`). `%85` leaves a gap; `%105` allows overlap. Neither moves the next attack. |

Write modifiers in this order: pitch and octave, velocity, gate, timing offset, halves, dots, then holds or ties. For example: `#4'!80%90@-20<>`. Mark velocity, gate and offset only on the first attack of a tie. Gate applies after holds and ties have been combined, then the offset shifts both endpoints. `%50` ends the sound early; `<` also brings the next note forward.

## Choose an instrument

Look up a sound in the [instrument table](#128-gm-instruments), then select it by number, English name or Chinese name.

```text
list instruments
instrument violin
1 (2 3) 5 -
instrument
instrument default
```

`list instruments` shows all 128 General MIDI (GM) program numbers and English names. `instrument violin`, `instrument 小提琴` and `instrument 40` select the same sound. Type `instrument` alone to check the current setting.

Choosing a melodic instrument changes all melodic parts in snippets and loaded scores during playback. Drums and pedal controls stay unchanged. `instrument default` restores the score's own instruments, or piano for a plain line of notes.

For the full list of English names, Chinese names and aliases, run this in the **system terminal**:

```sh
./SimpleNumericMusicalNotion-exe --list-instruments
```

## Play drums

The [percussion table](#47-percussion-sounds) shows how to select each sound in the player and in score files.

At `snum>`, enter:

```text
instrument drum
1 2 1 2
([13] 3) ([23] 3) ([13] 3) ([23] 3)
```

Listen for the kick and snare alternating, then the added hi-hat. `[13]` plays kick and closed hi-hat together. `[23]` plays snare and closed hi-hat together.

| Number | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sound | Rest | Kick | Snare | Closed hi-hat | Crash | Ride | Open hi-hat | Low tom |

In drum mode, `.` and `'` select different sounds. For example, `1.` is acoustic bass drum, `1'` is pedal hi-hat and `1''` is cowbell. Use `list drum` to see all 47 sounds. Try this groove with a descending four-tom fill on the last beat:

```text
list drum
([1. 7'] 3) ([2 2...] 3) ([1 1''] 6) (6. 5. 4. 2.) |
instrument default
```

`instrument drums` and `instrument 架子鼓` also select drum mode. The mode affects only unlabelled notation you type directly. It does not turn named `let` parts or loaded files into drum tracks. To include drums in a saved composition, see [Put instruments and drums in a file](#put-instruments-and-drums-in-a-file).

## Write a short piano piece

### Step 1: Write the hands and pedal separately

```text
let lh = 1. - 5. - | 1. - - - |
let rh = 1 (2 3) 5 - | [135] - (3 2) 1 |
let ped = ^ - - _ | ^ - - _ |
```

`let` remembers a part without playing it. `lh` is the left hand, `rh` the right hand and `ped` the sustain pedal. On the pedal track, `^` presses the pedal, `-` keeps its current position and `_` releases it. Both hands start in the same register, so use `.` for lower bass notes.

### Step 2: Listen separately, then together

```text
play lh
play rh
play [lh, rh]
play [lh, rh, ped]
```

`play lh` and `play [lh]` do the same thing. Parts in a list start together. They must have the same number of measures, with matching beat counts in corresponding measures. Each part here has two measures of four beats each.

To change the right hand, redefine just `rh`. The left hand and pedal stay as they were:

```text
let rh = 3 (4 5) 6 - | [135] - (2 3) 1 |
play [lh, rh, ped]
```

### Step 3: Save your work

```text
save music.snum [lh, rh, ped]
```

When you see `Saved music.snum.`, look in the folder where you started the player. Open the file in a text editor to see the three aligned parts. To save just the right hand, use `save "right hand.snum" [rh]`.

**Saving replaces an existing file with the same name.** If a part is undefined or the beat counts do not match, the player reports the error and leaves the old file intact. `save` does not store temporary instrument overrides or automatically load the new file.

You can also define several parts on one line by separating `let` commands with semicolons:

```text
let lh = 1. -; let rh = "3 5"; let ped = ^ _
play [lh, rh, ped]
```

Definitions last only for the current session. Save before quitting. Playing a snippet directly does not create a named part you can save.

### Assign and save an instrument for each part

`instrument` is a temporary playback setting. To keep the instrumentation in your score, put `@voice` inside the quoted `let` value and use `\n` before the notes. Enter each command on one line:

```text
instrument default
let v = "@tempo: 96\n@voice v: inst=violin, vol=88\nv: 1 2 3 4"
let p = "@voice p: inst=piano, vol=72\np: [135] - [246] -"
play v
play [v, p]
save duet.snum [v, p]
load duet.snum
play
```

`save` collects the declarations first, then writes tracks in list order. Open `duet.snum` to see the tempo, instruments and velocities:

```snum
@tempo: 96
@voice v: inst=violin, vol=88
@voice p: inst=piano, vol=72

v: 1       2 3       4 |
p: [1 3 5] - [2 4 6] - |
```

If a variable declares only one voice, you can omit the track label, as in `let v = "@voice v: inst=violin\n1 2 3 4"`. Global settings such as tempo apply to the whole ensemble. Identical declarations appear only once. Conflicting tempos or definitions of the same voice prevent playback and saving, leaving any existing file intact.

## Load and update a score

At `snum>`, enter:

```text
load music.snum
play
```

`load` reads and checks the score. Type `play` alone to hear it. Use double quotes around paths with spaces, such as `load "My Songs/music.snum"`. Relative paths start from the folder where you launched the player.

Use `playFrom 12` to start at the first occurrence of written measure 12 and play to the end. Count from 1, including a pickup, without renumbering repeated measures. Playback follows subsequent repeats and preserves tempo, dynamics, pedals and notes held across the boundary. `play` still starts from the beginning.

After editing and saving the file in a text editor, return to the player:

```text
reload
play
```

`reload` reads the last successfully loaded file again and keeps your current instrument setting. If reading or validation fails, you can still play the previous version. Neither `load` nor `reload` creates `let` variables from the file's tracks.

### Put instruments and drums in a file

To keep the instrumentation when you share a piece, save the following as a UTF-8 plain-text file named `band.snum`. This is **file content**, not a sequence of player commands.

```snum
@meter: 4/4
@tempo: 96
@voice melody: inst=violin
@voice bass: inst=electric_bass, oct=-2
@voice drum: type=perc, map={1:kick, 2:snare, 3:hihat}

melody: 1 (2 3) 5 - |
bass:   1 - 5 - |
drum:   ([13] 3) ([23] 3) ([13] 3) ([23] 3) |
```

In the player, enter `instrument default`, `load band.snum` and `play` on separate lines. `@tempo: 96` means 96 beats per minute. A drum track in a file uses the digits in its `map`, not the interactive drum kit's octave suffixes.

## Score file notation

### Shaping dynamics

```text
@voice rh: vol=90
@voice lh: vol=60

rh:     1     2 3 4 | 5   4 3 2!85 |
lh:     1.    - 5. - | 1.  - 5. -   |
dyn:    p~mf  - - - | 105 - = -   |
dyn.lh: mp    - - - | =   - - -   |
```

The right hand crescendos over four beats while the left stays at `mp`. At bar two, `=` returns the left hand to global dynamics. The global `=` on beat three restores each voice's default velocity. The last `2!85` always attacks at 85.

| Mark | ppp | pp | p | mp | mf | f | ff | fff |
|---|---|---|---|---|---|---|---|---|
| Value | 24 | 36 | 54 | 72 | 90 | 105 | 116 | 127 |

Mix numbers `1`–`127` and marks freely. For piano, `mf` preserves velocity and `p` scales new attacks to 60%. Bowed strings and winds use continuous MIDI CC11 instead. `vol` or `!` sets attack velocity without double scaling. Try a swell on a single bow:

```text
@voice v: inst=violin
dyn.v: 40~100 - 100~40 - |
v:     1!85   - -      - |
```

Try this in the REPL:

```text
let rh = 1 2 3 4
let lh = 1. - 5. -
let dyn = pp~ff - - -
let dyn.lh = p - - -
play [rh, lh, dyn, dyn.lh]
```

### Slowing down, speeding up and returning to tempo

```text
@meter: 3/8
@tempo: 144
rh:    3       2 1 | 5  - - | 1 2 3 |
tempo: 144~120 - - | 96 - - | = - - |
```

Slow from 144 to 120 over three beats, switch immediately to 96 in bar two, then use `=` to restore 144 in bar three. Reverse the ramp (`120~144 - -`) to speed up. A `-` extends an immediately preceding ramp; otherwise it holds the current tempo. A system without a tempo track keeps the previous ending tempo.

The global `tempo:` row needs no declaration. Align its bars with the other tracks. Like `@tempo`, it counts meter beats: 144 eighth notes per minute here equals the REPL command `tempo 72`. In the REPL, use `let tempo = 144~120 - -` and `play [rh, tempo]` with a matching three-beat melody.

### Headers, voices and sustain

Put declarations before the first track. `@key: Am` labels the key without changing the pitches. Other examples include `C`, `Bb` and `F#m`. The defaults are `@key: C`, `@meter: 4/4` and `@tempo: 120`. A line beginning with `#` is a comment; `#4` inside a track is still F-sharp.

```snum
@key: Am
@meter: 3/4
@tempo: 90
@voice right: inst=piano, vol=85, pan=15
@voice left: inst=piano, oct=-1, vol=65, pan=-15
@voice sustain: type=pedal, bind=right,left

# Only the left hand plays in the first system
left: 6 3 6 |

right.1:  3' 2' 1' |
right.2:  6 - - |
left:     6 3 6 |
sustain:  ^96 ^72 (^48 _) |
```

- Voice IDs are case-sensitive. Start with an ASCII letter or `_`; digits are also allowed after the first character. `right.1` and `right.2` inherit the settings of `right`, play independently and share its pedal.
- Without `@voice`, you get `rh`, `lh` and a `ped` track controlling both hands. Explicit declarations disable these presets. An undeclared voice produces a warning and defaults to piano.
- Blank lines separate systems. Write each track once per system, with matching measure counts and durations. Omitted tracks rest. A pickup can be shorter than a full bar if the tracks agree. The final `|` is optional.

| Voice attribute | Default | Meaning |
| --- | --- | --- |
| `inst` | `piano` | Instrument name, alias or GM number 0–127 |
| `oct` | `0` | Integer octave shift added to note suffixes |
| `vol` | `90` | Default velocity 0–127 |
| `pan` | `0` | MIDI pan from `-100` (left) through `0` (center) to `+100` (right) |
| `type` | `melodic` | `melodic`, `pedal` or `perc` |
| `bind` | None | Pedal only, e.g. `bind=right,left` |
| `cc` | `64` | Pedal controller: sustain `64`, sostenuto `66`, soft `67` |
| `map` | None | Percussion only, e.g. `map={1:kick, 2:snare}` with unique digits 1–9 |

On a pedal track, `^` means `^127` and `_` means `^0`. Both `-` and a plain `0` leave the current depth unchanged. `(^48 _)` sets depth 48 and then releases the pedal within one beat. MIDI export preserves all CC64 values. Interactive playback treats 0–63 as up and 64–127 as down.

### Pedal changes, delays and ramps

| Notation | Action |
|---|---|
| `^+40` | Press fully 40 ms after the slot starts |
| `^96+40` | Wait 40 ms, then press to depth 96 |
| `_^` | Release now and press fully after 40 ms |
| `_^96+60` | Release now and press to depth 96 after 60 ms |
| `^0~127 -` | Press gradually over two beats |
| `^127~0` | Release gradually over one beat |

Delays are positive integer milliseconds shorter than the current slot. Ramps span their slot and consecutive holds, even across bars. Use sostenuto to keep the bass `1.` ringing under a softer melody:

```snum
@voice p: inst=piano
@voice middle: type=pedal, cc=66, bind=p
@voice soft: type=pedal, cc=67, bind=p

p:      1.    3 5 0 |
middle: (0 ^) - - _ |
soft:   0     ^ - _ |
```

Sostenuto catches only keys already held when pressed, not subsequent notes. Interactive playback approximates the soft pedal with 75% attack velocity. MIDI export retains the original velocities and sends controller messages; the sound depends on your instrument.

### Local polyphony and repeats

```snum
@meter: 2/4
rh: 5 6 |: 1' - // 3 4 | (5 6) 7 :|*3 1' - |
lh: 0 0 |: 1. -        | 5. -    :|*3 1. - |
```

`//` plays equal-length lines simultaneously within one measure. Here the right hand holds `1'` for two beats while playing `3 4`. For independent lines spanning several measures, use derived voices as above.

The section between `|:` and `:|` plays twice by default. `:|*3` means three plays in total, not three more. The example plays eight measures. Counts must be positive integers. Repeats can nest and span systems. Use matching boundaries and counts on all tracks in each system.

See the [SNum notation reference](README.md) for more examples.

## Import MusicXML

Export a **score-partwise** MusicXML file from your notation editor. The CLI selects the conversion by filename extension, ignoring case:

```sh
./SimpleNumericMusicalNotion-exe score.musicxml score.snum
./SimpleNumericMusicalNotion-exe -i score.mxl -o score.snum
./SimpleNumericMusicalNotion-exe score.xml score.mid
```

Choose `.snum` to edit the result, or `.mid` / `.midi` for direct export through the same conversion. `--transpose` applies only to MIDI output. Use a new output path to avoid overwriting an edited score.

Each part becomes a voice (`p1`, `p2`, …) with its GM program, defaulting to piano. Staves and overlapping lines use derived voices such as `p1.1`. Pitches are absolute. The importer follows pickups, chords, ties, tuplets and ordinary repeats; it expands simple first and second endings. It also converts common dynamics, tempo, sustain pedal, grace notes and ornaments. Ornament timing and articulations are interpretations, not page layout or a recording.

Check warnings on stderr. The header uses the initial key and meter; later bars retain their durations. Tempo and dynamic changes between beats move to the next available whole beat or are omitted at the end. Shape hairpins manually. Lyrics, fingering and layout are not copied. Export transposing parts at concert pitch and expand complex endings first. Unpitched percussion, microtones and `score-timewise` are not supported.

## Export MIDI

Type `quit` to return to the **system terminal**. If the executable and your saved score are in the same folder, run:

```sh
./SimpleNumericMusicalNotion-exe music.snum music.mid
```

The first path is the input score and the second is the output MIDI file. Use different filenames. You can also specify the paths explicitly with `--input` and `--output`:

```sh
./SimpleNumericMusicalNotion-exe --input music.snum --output music.midi
```

Use `-i` and `-o` as shortcuts. Double-quote paths containing spaces:

```sh
./SimpleNumericMusicalNotion-exe -i "right hand.snum" -o "right hand.mid"
```

A `.mid` file contains notes, timing and performance controls, not recorded audio. Open it with a MIDI player or music production software. The sound depends on the instrument or synthesizer playing it.

### Transpose a piece

```sh
./SimpleNumericMusicalNotion-exe --transpose=+2 music.snum music-up.mid
./SimpleNumericMusicalNotion-exe --transpose=-3 music.snum music-down.mid
```

The first command raises the melody by two semitones. The second lowers it by three. Twelve semitones make an octave. Transposition affects only melodic pitches in the exported file. It leaves the original score, rhythm, pedals and drums unchanged. The `@key` label describes the key; changing it does not transpose notes.

## Format a score

```shell
./SimpleNumericMusicalNotion-exe --format music.snum
./SimpleNumericMusicalNotion-exe --format --check music.snum
./SimpleNumericMusicalNotion-exe --format --in-place music.snum
```

By default, formatting writes SNum to stdout without changing the source. `--check` exits with an error if formatting is needed; `--in-place` replaces the file only after it has been formatted successfully. You can also specify the source with `--input`, or omit the path to read stdin when not using `--in-place`.

## Command reference

Press `Tab` at an empty `snum>` prompt to list commands, or type the first few letters and press `Tab` to complete a matching command. `list` also completes `drum` and `instruments`; `load` and `save` complete file paths.

After `instrument`, type a prefix and press `Tab` to complete an English or Chinese instrument name, alias, or GM program number. Suggestions are sorted by GM program number and show the number, English name, then Chinese name. Try `instrument 4`, `instrument violi`, or `instrument 小提`.

### In the player at `snum>`

| Command | Action |
| --- | --- |
| `help` | Show available commands |
| `1 2 3` or `play "1 2 3"` | Play a snippet |
| `play "@tempo: 80\nrh: 1 2\nlh: 1. -"` | Use `\n` to enter multiple lines in one command |
| `meter` / `meter 3/8` | Show or set the default time signature |
| `tempo` / `tempo 90` | Show or set the default quarter notes per minute |
| `device` / `device 0` / `device default` | List MIDI devices, select output ID 0, or restore the default output |
| `list instruments` / `list drum` | List English instrument names or drum mappings |
| `instrument` / `instrument 40` | Check or select an instrument |
| `instrument drum` / `instrument default` | Select drums or restore the original instruments |
| `let rh = 1 2` | Define or replace a part |
| `play rh` / `play [lh, rh, ped]` | Play one part or several together |
| `save music.snum [lh, rh, ped]` | Save selected parts as text |
| `load music.snum` / `reload` | Load a file or read it again |
| `play` | Play the currently loaded score |
| `playFrom N` | Play the loaded score from written measure N |
| `↑` / `↓` | Browse previous commands |
| `Ctrl+C` | Stop playback without leaving the player |
| `quit` / `Ctrl+D` | Exit |

### In the system terminal

| Option | Action |
| --- | --- |
| No arguments, `-r` or `--repl` | Start the interactive player |
| `-l`, `--list-instruments` | List GM numbers, English and Chinese names, and aliases |
| `-i`, `--input` | Specify the input score |
| `-o`, `--output` | Specify the MIDI output file or `.snum` for MusicXML import |
| `-t`, `--transpose` | Transpose by semitones during export |
| `--format` | Format SNum instead of exporting MIDI |
| `--check` | With `--format`, fail if the score needs formatting |
| `--in-place` | With `--format`, replace the input file |
| `--help`, `--version` | Show help or the version number |

Starting the player, listing instruments and exporting MIDI are separate operations. Run them as separate commands.

## FAQ

### Does `@+30` scale with tempo?

No. `@+30` always delays the note by 30 ms. At faster tempos, that delay takes up more of the beat.

| Tempo | Beat length | `@+30` as a share of one beat | Actual delay with `@+6%` |
| ---: | ---: | ---: | ---: |
| 60 BPM | 1000 ms | 3% | `@+60` |
| 120 BPM | 500 ms | 6% | `@+30` |
| 180 BPM | About 333 ms | 9% | `@+20` |

Use `@+30` to keep the hands 30 ms apart or `@+6%` to scale the delay with tempo. At a steady tempo, `2@+50%` and `(0 2)` both start halfway through the beat, but the former sounds for a full beat and the latter for only half a beat.

**How many `<` marks can I use?** There is no syntax limit. MIDI export rounds the attack and release separately to whole ticks. At the start of a 4/4 score, `1<<<<<<<<<<<` (11 marks) rounds to zero ticks and triggers `note duration is below MIDI resolution`. Remove a `<` or lengthen the note. Slowing the tempo does not add ticks. See [Dotted and shortened notes](#dotted-and-shortened-notes).

**Does `%105` delay the next note?** No. It extends the current note by 5%. For a 500 ms note followed by a different pitch, that gives 25 ms of overlap. An explicit `%` overrides automatic legato for that note. See [Legato](#legato).

**What does `{1/2:2}3` mean?** The fraction before `:` reserves half the current slot for the whole grace group. Here `2` takes the first half and the principal `3` takes the rest. In `1 {1/2:2}>3`, the grace note borrows from `1` instead, so `3` starts on the beat.

**Can grace notes have different lengths?** Yes, if you mean sounding length: `{1/2:1%50 2}3` releases `1` early without moving `2`. To change the spacing between attacks, use `((1 2 -) 3)`. The first two notes take ⅙ and ⅓ beat, respectively, leaving half a beat for `3`. See [Ornaments](#ornaments).

## Troubleshooting

**`No MIDI output device` or no sound.** Speakers alone are not a MIDI sound source. Connect a keyboard that produces sound or start a software synthesizer that accepts MIDI input. Check that its sound bank is loaded and the volume is up, then restart the player. Enter `device` in the REPL, find the device ID under **Output devices**, then enter `device 0` if its ID is `0`. The selection applies to all REPL playback in the current session and does not affect MIDI export. Use `device default` to restore the default output.

On macOS, if you have a version of FluidSynth that supports DLS and the system sound bank is at the path below, run this in a separate terminal:

```sh
fluidsynth -a coreaudio -m coremidi /System/Library/Components/CoreAudio.component/Contents/Resources/gs_instruments.dls
```

Leave that terminal running and start the player again. If the system sound bank does not load, replace the last path with the path to a GM `.sf2` sound bank.

For example, download [`GeneralUser-GS.sf2`](https://github.com/mrbumpy409/GeneralUser-GS/blob/main/GeneralUser-GS.sf2) from the [GeneralUser GS repository](https://github.com/mrbumpy409/GeneralUser-GS) using GitHub's **Download raw file** button. Then start FluidSynth on macOS with the path to your downloaded file:

```sh
fluidsynth -a coreaudio -m coremidi "$HOME/Downloads/GeneralUser-GS.sf2"
```

**`No score loaded`.** `play` alone plays a loaded file. If you just saved your work, type `load music.snum` first. To hear parts from the current session, use `play rh` or `play [lh, rh, ped]`.

**`Undefined part`.** Check spelling and capitalization. In a new session, define the part with `let` or use `load` to open a previously saved score.

**`Beat count mismatch`.** Compare the parts in the measure named in the error. `(2 3)` takes one beat, while `2 3` takes two. To add a missing beat, use `0` for a rest or `-` to sustain the preceding note.

**File not found.** Check the working folder, filename and extension. Make sure your editor did not save `music.snum` as `music.snum.txt`. Put paths containing spaces in straight double quotes.

## 128 GM instruments

Program numbers start at **0**. For example, `instrument 40`, `instrument Violin` and `instrument 小提琴` all select the violin. In a score file, write `@voice v: inst=40`.

### 0–7 · Piano

| GM | English name | Chinese name |
| ---: | --- | --- |
| 0 | `AcousticGrandPiano` | 三角钢琴 |
| 1 | `BrightAcousticPiano` | 明亮钢琴 |
| 2 | `ElectricGrandPiano` | 电三角钢琴 |
| 3 | `HonkyTonkPiano` | 酒吧钢琴 |
| 4 | `RhodesPiano` | 电钢琴1 |
| 5 | `ChorusedPiano` | 电钢琴2 |
| 6 | `Harpsichord` | 羽管键琴 |
| 7 | `Clavinet` | 击弦古钢琴 |

### 8–15 · Chromatic percussion

| GM | English name | Chinese name |
| ---: | --- | --- |
| 8 | `Celesta` | 钢片琴 |
| 9 | `Glockenspiel` | 钟琴 |
| 10 | `MusicBox` | 八音盒 |
| 11 | `Vibraphone` | 颤音琴 |
| 12 | `Marimba` | 马林巴 |
| 13 | `Xylophone` | 木琴 |
| 14 | `TubularBells` | 管钟 |
| 15 | `Dulcimer` | 扬琴 |

### 16–23 · Organ and accordion

| GM | English name | Chinese name |
| ---: | --- | --- |
| 16 | `HammondOrgan` | 哈蒙德风琴 |
| 17 | `PercussiveOrgan` | 打击风琴 |
| 18 | `RockOrgan` | 摇滚风琴 |
| 19 | `ChurchOrgan` | 教堂管风琴 |
| 20 | `ReedOrgan` | 簧风琴 |
| 21 | `Accordion` | 手风琴 |
| 22 | `Harmonica` | 口琴 |
| 23 | `TangoAccordion` | 探戈手风琴 |

### 24–31 · Guitar

| GM | English name | Chinese name |
| ---: | --- | --- |
| 24 | `AcousticGuitarNylon` | 尼龙弦吉他 |
| 25 | `AcousticGuitarSteel` | 钢弦吉他 |
| 26 | `ElectricGuitarJazz` | 爵士电吉他 |
| 27 | `ElectricGuitarClean` | 清音电吉他 |
| 28 | `ElectricGuitarMuted` | 闷音电吉他 |
| 29 | `OverdrivenGuitar` | 过载吉他 |
| 30 | `DistortionGuitar` | 失真吉他 |
| 31 | `GuitarHarmonics` | 吉他泛音 |

### 32–39 · Bass

| GM | English name | Chinese name |
| ---: | --- | --- |
| 32 | `AcousticBass` | 原声贝斯 |
| 33 | `ElectricBassFingered` | 指弹电贝斯 |
| 34 | `ElectricBassPicked` | 拨片电贝斯 |
| 35 | `FretlessBass` | 无品贝斯 |
| 36 | `SlapBass1` | 击弦贝斯1 |
| 37 | `SlapBass2` | 击弦贝斯2 |
| 38 | `SynthBass1` | 合成贝斯1 |
| 39 | `SynthBass2` | 合成贝斯2 |

### 40–47 · Strings and timpani

| GM | English name | Chinese name |
| ---: | --- | --- |
| 40 | `Violin` | 小提琴 |
| 41 | `Viola` | 中提琴 |
| 42 | `Cello` | 大提琴 |
| 43 | `Contrabass` | 低音提琴 |
| 44 | `TremoloStrings` | 弦乐颤音 |
| 45 | `PizzicatoStrings` | 弦乐拨奏 |
| 46 | `OrchestralHarp` | 竖琴 |
| 47 | `Timpani` | 定音鼓 |

### 48–55 · Ensemble and voices

| GM | English name | Chinese name |
| ---: | --- | --- |
| 48 | `StringEnsemble1` | 弦乐合奏1 |
| 49 | `StringEnsemble2` | 弦乐合奏2 |
| 50 | `SynthStrings1` | 合成弦乐1 |
| 51 | `SynthStrings2` | 合成弦乐2 |
| 52 | `ChoirAahs` | 合唱啊声 |
| 53 | `VoiceOohs` | 人声哦声 |
| 54 | `SynthVoice` | 合成人声 |
| 55 | `OrchestraHit` | 管弦乐重击 |

### 56–63 · Brass

| GM | English name | Chinese name |
| ---: | --- | --- |
| 56 | `Trumpet` | 小号 |
| 57 | `Trombone` | 长号 |
| 58 | `Tuba` | 大号 |
| 59 | `MutedTrumpet` | 弱音小号 |
| 60 | `FrenchHorn` | 圆号 |
| 61 | `BrassSection` | 铜管合奏 |
| 62 | `SynthBrass1` | 合成铜管1 |
| 63 | `SynthBrass2` | 合成铜管2 |

### 64–71 · Reeds

| GM | English name | Chinese name |
| ---: | --- | --- |
| 64 | `SopranoSax` | 高音萨克斯 |
| 65 | `AltoSax` | 中音萨克斯 |
| 66 | `TenorSax` | 次中音萨克斯 |
| 67 | `BaritoneSax` | 上低音萨克斯 |
| 68 | `Oboe` | 双簧管 |
| 69 | `EnglishHorn` | 英国管 |
| 70 | `Bassoon` | 巴松管 |
| 71 | `Clarinet` | 单簧管 |

### 72–79 · Pipes

| GM | English name | Chinese name |
| ---: | --- | --- |
| 72 | `Piccolo` | 短笛 |
| 73 | `Flute` | 长笛 |
| 74 | `Recorder` | 竖笛 |
| 75 | `PanFlute` | 排箫 |
| 76 | `BlownBottle` | 吹瓶声 |
| 77 | `Shakuhachi` | 尺八 |
| 78 | `Whistle` | 口哨 |
| 79 | `Ocarina` | 陶笛 |

### 80–87 · Synth leads

| GM | English name | Chinese name |
| ---: | --- | --- |
| 80 | `Lead1Square` | 方波主奏 |
| 81 | `Lead2Sawtooth` | 锯齿波主奏 |
| 82 | `Lead3Calliope` | 汽笛主奏 |
| 83 | `Lead4Chiff` | 吹管主奏 |
| 84 | `Lead5Charang` | 查朗主奏 |
| 85 | `Lead6Voice` | 人声主奏 |
| 86 | `Lead7Fifths` | 五度主奏 |
| 87 | `Lead8BassLead` | 贝斯主奏 |

### 88–95 · Synth pads

| GM | English name | Chinese name |
| ---: | --- | --- |
| 88 | `Pad1NewAge` | 新时代音垫 |
| 89 | `Pad2Warm` | 暖音垫 |
| 90 | `Pad3Polysynth` | 复音合成音垫 |
| 91 | `Pad4Choir` | 合唱音垫 |
| 92 | `Pad5Bowed` | 弓弦音垫 |
| 93 | `Pad6Metallic` | 金属音垫 |
| 94 | `Pad7Halo` | 光环音垫 |
| 95 | `Pad8Sweep` | 扫弦音垫 |

### 96–103 · Synth effects

| GM | English name | Chinese name |
| ---: | --- | --- |
| 96 | `FX1Rain` | 雨声 |
| 97 | `FX2Soundtrack` | 电影音效 |
| 98 | `FX3Crystal` | 水晶音效 |
| 99 | `FX4Atmosphere` | 氛围音效 |
| 100 | `FX5Brightness` | 明亮音效 |
| 101 | `FX6Goblins` | 妖精音效 |
| 102 | `FX7Echoes` | 回声音效 |
| 103 | `FX8SciFi` | 科幻音效 |

### 104–111 · World instruments

| GM | English name | Chinese name |
| ---: | --- | --- |
| 104 | `Sitar` | 西塔琴 |
| 105 | `Banjo` | 班卓琴 |
| 106 | `Shamisen` | 三味线 |
| 107 | `Koto` | 日本筝 |
| 108 | `Kalimba` | 卡林巴琴 |
| 109 | `Bagpipe` | 风笛 |
| 110 | `Fiddle` | 民间小提琴 |
| 111 | `Shanai` | 印度唢呐 |

### 112–119 · Percussive programs

| GM | English name | Chinese name |
| ---: | --- | --- |
| 112 | `TinkleBell` | 叮当铃 |
| 113 | `Agogo` | 阿戈戈鼓 |
| 114 | `SteelDrums` | 钢鼓 |
| 115 | `Woodblock` | 木鱼 |
| 116 | `TaikoDrum` | 太鼓 |
| 117 | `MelodicDrum` | 旋律鼓 |
| 118 | `SynthDrum` | 合成鼓 |
| 119 | `ReverseCymbal` | 反向镲 |

### 120–127 · Sound effects

| GM | English name | Chinese name |
| ---: | --- | --- |
| 120 | `GuitarFretNoise` | 吉他品噪声 |
| 121 | `BreathNoise` | 呼吸声 |
| 122 | `Seashore` | 海浪声 |
| 123 | `BirdTweet` | 鸟鸣 |
| 124 | `TelephoneRing` | 电话铃声 |
| 125 | `Helicopter` | 直升机 |
| 126 | `Applause` | 掌声 |
| 127 | `Gunshot` | 枪声 |

## 47 percussion sounds

Enter `instrument drum`, then play the notation in the first column. `0` is a rest, not a drum. In a `.snum` file, use the names in the third column to define a kit, for example `@voice kit: type=perc, map={1:kick, 2:snare, 3:hihat}`.

The last column gives the **MIDI note number** on channel 10, not the program number for `instrument`. For example, pad `2` plays the snare on MIDI note 38, whereas `instrument 38` selects a synth bass.

| Pad | Sound | `map` name | MIDI note |
| --- | --- | --- | ---: |
| `1...` | Side stick | `side_stick` | 37 |
| `2...` | Hand clap | `clap` | 39 |
| `3...` | Claves | `claves` | 75 |
| `4...` | High wood block | `hi_wood_block` | 76 |
| `5...` | Low wood block | `low_wood_block` | 77 |
| `6...` | Mute cuica | `mute_cuica` | 78 |
| `7...` | Open cuica | `open_cuica` | 79 |
| `1..` | High bongo | `hi_bongo` | 60 |
| `2..` | Low bongo | `low_bongo` | 61 |
| `3..` | Mute high conga | `mute_hi_conga` | 62 |
| `4..` | Open high conga | `open_hi_conga` | 63 |
| `5..` | Low conga | `low_conga` | 64 |
| `6..` | High timbale | `high_timbale` | 65 |
| `7..` | Low timbale | `low_timbale` | 66 |
| `1.` | Acoustic bass drum | `acoustic_bass_drum` | 35 |
| `2.` | Low floor tom | `low_floor_tom` | 41 |
| `3.` | High floor tom | `high_floor_tom` | 43 |
| `4.` | Low-mid tom | `low_mid_tom` | 47 |
| `5.` | High-mid tom | `hi_mid_tom` | 48 |
| `6.` | High tom | `high_tom` | 50 |
| `7.` | Electric snare | `electric_snare` | 40 |
| `1` | Kick drum | `kick` | 36 |
| `2` | Acoustic snare | `snare` | 38 |
| `3` | Closed hi-hat | `hihat` | 42 |
| `4` | Crash cymbal 1 | `crash` | 49 |
| `5` | Ride cymbal 1 | `ride` | 51 |
| `6` | Open hi-hat | `open_hihat` | 46 |
| `7` | Low tom | `low_tom` | 45 |
| `1'` | Pedal hi-hat | `pedal_hihat` | 44 |
| `2'` | Chinese cymbal | `chinese_cymbal` | 52 |
| `3'` | Ride bell | `ride_bell` | 53 |
| `4'` | Splash cymbal | `splash_cymbal` | 55 |
| `5'` | Crash cymbal 2 | `crash_cymbal_2` | 57 |
| `6'` | Ride cymbal 2 | `ride_cymbal_2` | 59 |
| `7'` | Tambourine | `tambourine` | 54 |
| `1''` | Cowbell | `cowbell` | 56 |
| `2''` | High agogo | `high_agogo` | 67 |
| `3''` | Low agogo | `low_agogo` | 68 |
| `4''` | Cabasa | `cabasa` | 69 |
| `5''` | Maracas | `maracas` | 70 |
| `6''` | Mute triangle | `mute_triangle` | 80 |
| `7''` | Open triangle | `open_triangle` | 81 |
| `1'''` | Short whistle | `short_whistle` | 71 |
| `2'''` | Long whistle | `long_whistle` | 72 |
| `3'''` | Short guiro | `short_guiro` | 73 |
| `4'''` | Long guiro | `long_guiro` | 74 |
| `5'''` | Vibraslap | `vibraslap` | 58 |
