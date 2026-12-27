# SNum v2.0 — Simple Numbered Notation

English | [Simplified Chinese](README-cn.md) | [Project and MIDI export](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/README.md)

## 1. Start with `1 2 3`

```text
1 2 3
```

That's do, re, mi. Type this line into the parent project's [interactive player](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/README.md#interactive-snum-player) and press Enter to hear three rising notes. Each lasts one beat. Separate notes with spaces. Extra spaces do not make a note longer.

SNum uses fixed do. The default register starts at middle C on the piano:

| Number | `1` | `2` | `3` | `4` | `5` | `6` | `7` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Syllable | do | re | mi | fa | sol | la | si |
| Pitch | C4 | D4 | E4 | F4 | G4 | A4 | B4 |

Try going up to `5` and back down to `1`:

```text
1 2 3 4 5 4 3 2 1
```

## 2. Change octaves with `.` or `'` after the number

Listen to the same phrase in three registers. Play each line separately:

```text
1. 2. 3.
1 2 3
1' 2' 3'
```

Each `.` lowers the preceding note by one octave. Each `'` raises it by one octave. Neither changes the duration. Do not mix the two suffixes on one note.

| Notation | `1..` | `1.` | `1` | `1'` | `1''` |
| --- | --- | --- | --- | --- | --- |
| Pitch | C2 | C3 | C4 | C5 | C6 |

The next white key above `7` is `1'`. The white key just below `1` is `7.`. Try crossing both boundaries:

```text
6. 7. 1 2 3 4 5 6 7 1'
```

## 3. Change semitones with `b` or `#` before the number

`b` lowers a note by one semitone and `#` raises it by one semitone. Listen for the change in the middle note:

```text
1 2 3
1 b2 3
1 #2 3
```

`2` is D4, `b2` is D-flat 4 and `#2` is D-sharp 4. On a piano, `#1` and `b2` share a black key. An accidental affects only the note immediately after it. In `#4 4`, the second note is still F4. Write `#4 =4` to mark the natural explicitly.

Put the **accidental before the number and the octave after it**: `b7.` is B-flat 3 and `#4'` is F-sharp 5. Try going up in semitones:

```text
1 #1 2 #2 3 4 #4 5 #5 6 #6 7 1'
```

There is no extra note between `3` and `4` or between `7` and `1'`. Each pair is already a semitone apart.

## 4. Count beats with rests, holds and barlines

Each line lasts four beats. Count along and listen to what happens on beat four:

```text
1 2 3 3
1 2 3 0
1 2 3 -
```

- `3 3`: play `3` again on beat four.
- `3 0`: rest on beat four. `0` takes one beat.
- `3 -`: sustain `3` through beat four without striking it again. `3 - -` lasts three beats.

Separate measures with `|`. A barline takes no time. Join the last two phrases and compare their endings:

```text
1 2 3 0 | 1 2 3 - |
```

## 5. Play several notes in one beat: in sequence or together

Parentheses `()` split a beat equally among the notes inside. Brackets `[]` play them simultaneously. Compare the same three pitches:

| Notation | How to play it | Total beats |
| --- | --- | --- |
| `1 3 5` | One note after another, one beat each | 3 |
| `(1 3 5)` | One note after another, a third of a beat each | 1 |
| `[1 3 5]` | All three together as a chord | 1 |

You can shorten `[1 3 5]` to `[135]`. Write the pitches rather than a chord name. Chords can include accidentals and different octaves, as in `[1 b3 5]` and `[5. 7. 2]`, but not rests, groups or holds.

Now try both kinds of brackets in one measure:

```text
1 (2 3) [135] - |
```

Play `1` on beat one. Split beat two between `2` and `3`. On beat three, play `1`, `3` and `5` together and sustain them through beat four.

## 6. Turn a melody into a score

The interactive player accepts a melody on its own. In a `.snum` file, start the line with a voice label. Use `rh:` for the built-in right-hand piano part and copy the previous example:

```snum
rh: 1 (2 3) [135] - |
```

Add `lh:` for the left hand. Both lines start together and corresponding measures have the same beat count. The left hand does not automatically play an octave lower, so keep the `.` on the bass notes:

```snum
rh: 1  (2 3) [135] - |
lh: 1. -     5.    - |
```

Finally, set the key, meter and tempo at the top and add a pedal line, `ped:`. Press the pedal with `^`, hold it with `-` and release it with `_`. In both measures below, press on beat one and release on beat four.

```snum
@key: C
@meter: 4/4
@tempo: 96

rh:  1  (2 3) [135] - | [135] - (3 2) 1 |
lh:  1. -     5.    - | 1.    - -     - |
ped: ^  -     -     _ | ^     - -     _ |
```

### File structure and headers

Use one declaration or track per line. Spaces and tabs separate events. LF and CRLF are accepted; the final newline is optional. A line whose first non-space character is `#` is a comment. Inline comments are not supported: `rh: #4` plays a raised fourth.

Place all declarations before the first track. Each metadata field may appear once.

| Field | Default | Meaning | Examples |
| --- | --- | --- | --- |
| `@key` | `C` | Descriptive only; no playback effect. Uppercase A–G, optional `#` or `b`, optional `m` for minor | `@key: Bb`, `@key: F#m` |
| `@meter` | `4/4` | Positive numerator and denominator. One beat is `1/denominator` of a whole note. | `@meter: 6/8` |
| `@tempo` | `120` | Positive integer, in meter beats per minute | `@tempo: 84` |
| `@grace` | automatic | Fraction of the local slot for the entire ornament, strictly between 0 and 1 | `@grace: 1/4` |
| `@gracevol` | `75` | Grace velocity as a percentage of the principal's velocity (1–100) | `@gracevol: 70` |
| `@legato` | `25` | Legato overlap in milliseconds (nonnegative; 0 disables shaping) | `@legato: 18` |

In `6/8` at 120 BPM, one top-level beat is an eighth note lasting half a second. A six-beat measure lasts three seconds.

### Global tempo track

`tempo:` is reserved and needs no `@voice` or MIDI channel. Use at most one per system, without derived voices or `//`. Match bar lengths and repeat markers to the other tracks. Each command occupies one beat, in the same units as `@tempo`.

| Command | Meaning |
|---|---|
| `96` | Switch immediately to 96 beats per minute (positive integers only) |
| `144~120 - -` | Slow down over three beats; reverse to `120~144 - -` to speed up |
| `-` | Extend the immediately preceding ramp, even across bars; otherwise hold the current tempo |
| `=` | Restore the header tempo or its default |

BPM changes linearly in beat position, sampled 24 times per beat. Omitting the track keeps the previous system's ending tempo without extending a ramp. Example:

```text
rh:    1       2 3 | 4 5 6 |
tempo: 120~90  - - | = - - |
```

### Voices

Declare a voice with `@voice id: attribute=value, ...`. IDs are case-sensitive. Start with an ASCII letter or `_`, then use letters, digits, or `_`. A declaration needs at least one attribute. Attribute order does not matter; duplicate attributes are errors.

| Attribute | Default | Values and effect |
| --- | --- | --- |
| `inst` | `piano` | GM program `0`–`127`, Chinese or English name, or alias, e.g. `小提琴`, `violin`, `40` |
| `oct` | `0` | Signed octave offset for melodic notes, added to note suffixes |
| `vol` | `90` | MIDI velocity `0`–`127` |
| `pan` | `0` | `-100` left, `0` center, `+100` right |
| `type` | `melodic` | `melodic`, `pedal`, or `perc` |
| `bind` | Empty | Pedal only: comma-separated melodic voice IDs, e.g. `bind=right,left` |
| `cc` | `64` | Pedal only: sustain `64`, sostenuto `66`, soft `67` |
| `map` | Empty | Percussion only: unique digits `1`–`9` mapped to drum names, e.g. `map={1:kick, 2:snare}` |

- **No declarations:** `rh` and `lh` are piano voices with `oct=0`. `ped` controls both. Declaring any voice disables these presets.
- **Derived voices:** `right.1` and `right.2` inherit `right` without separate declarations. Each has its own timeline. A pedal bound to `right` controls both.
- **Unknown voices:** Using an undeclared ID creates a default piano voice and records a warning. An unknown instrument name is not a piano fallback; the renderer reports an error.

Instrument names ignore case, spaces, underscores and hyphens. `三角钢琴`, `钢琴`, `Acoustic Grand Piano`, `piano` and `0` select the same program. Do not quote names. Voice IDs and drum `map` syntax are unchanged. Run `stack run SimpleNumericMusicalNotion-exe -- --list-instruments` in the parent project for the full catalog.

#### Example: two lines on one instrument

```snum
@key: G
@voice right: inst=piano, vol=88
@voice left: oct=-1, vol=76
@voice sustain: type=pedal, bind=right,left

right.1: (2'' 7') 6' (5' 6') 7' | 6' - - 0 |
right.2: 7 2' 3' 2'             | [1' #4'] - - 0 |
left:    5 - 3 -                | 6 - 2 - |
sustain: ^ - - _                | ^ - - _ |
```

### The key label does not transpose notes

Changing or omitting `@key` never changes pitches in MIDI or Euterpea. For example, here is the opening of Chopin's Waltz in A minor, B. 150:

```snum
@key: Am
@meter: 3/4
rh: 3 | (6 7) 1' 1' | (2' 3') 4' - |
```

The pickup `3` is E4, followed by A4, B4, C5, C5. To migrate older movable-do scores, rewrite the pitches rather than changing the key label. For example, the old `5.` in A minor becomes `3`, and the old `7` in G major becomes `#4'` (F-sharp 5).

## 7. Advanced rhythm: nested groups, holds and ties

Each top-level note, chord, rest, group, or hold occupies one beat by default. A group divides its allotted duration equally among its direct time units. Nested groups repeat this rule, with no fixed nesting limit.

| Expression | Durations in beats, in order |
| --- | --- |
| `(5 3)` | `1/2`, `1/2` |
| `(6. [135])` | `1/2` for the low note, `1/2` for the entire chord |
| `(1 2 3)t` or `(1 2 3)3:2` | `1/3`, `1/3`, `1/3` |
| `(1 (3 (5 7)))` | `1/2`, `1/4`, `1/8`, `1/8` |
| `(1 - 2 3)` | `1/2` for `1`, then `1/4` each for `2` and `3` |

The parser checks that `t` marks three children and that `m` in `m` or `m:n` matches the child count. `n` must be positive. These annotations do not rescale the group a second time.

- `-` adds one unit at the current level. `5--` equals `5 - -`. A hold can also extend a rest.
- `~` takes no time. It joins adjacent notes or chords with identical sounding pitches without another attack, including across a barline. `3~ | 3`, `3 ~ | 3`, and the paired spelling `3~ | 3~ 1` are supported. A rest or an omitted measure breaks adjacency.

### Shortening and dotting durations

Each `<` halves the duration. The first `>` adds half the base duration, the second adds another quarter, and so on. Write the halves before the dots. A period `.` still lowers the octave.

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

```text
@meter: 2/4
rh: 1> 3< | 1>> 3<< | 1<> 2<< 3 |
lh: 1 -   | 1 -     | 1 -       |
```

The first bar pairs a dotted quarter with an eighth (1½ and ½ beats); the second pairs a double-dotted quarter with a sixteenth (1¾ and ¼ beats). The third bar lasts ¾ + ¼ + 1 beats.

Attach suffixes to notes, chords, rests or entire groups, after velocity and gate but before `-` or `~`: `#1'!80%90>`, `[135]<`, `0<`, `(1 2)<`. In `1<-`, the half beat is extended by one full beat. Inside a group the durations act as weights: `(1> 3<)` splits one beat into ¾ and ¼. The prefix in `>[135]` still means a roll; `>[135]>` is a dotted roll.

### Minimum duration and MIDI resolution

The grammar does not cap the number of `<` marks. Applying `n` marks scales the current duration by `1/2ⁿ` using exact rational arithmetic. MIDI export uses 960 ticks per quarter note, or `3840/d` ticks per beat for meter denominator `d`. The exporter rounds the absolute attack and release positions separately to the nearest tick. If both land on the same tick, export fails with `note duration is below MIDI resolution`.

At the start of a 4/4 score, `1<<<<<<<<<<` (10 marks) takes 0.9375 ticks and exports as 1 tick. `1<<<<<<<<<<<` (11 marks) takes 0.46875 ticks and fails. At the same starting position, 10 marks already fail in 3/8, while 11 still work in 2/2. Nested groups, grace notes and `%` can also change the sounding duration.

### Halving note lengths with nested rests or duration suffixes

Parentheses divide time into equal parts. They do not automatically halve it. Since `(4)` contains only one note, `4`, `(4)` and `((4))` each last a full beat at the top level. Add a rest `0` at each level to give the note or inner group the first half and leave the second half silent.

Option 2 shortens `4` directly and fills the rest of the beat with a single rest. For example, `0<>>` is a double-dotted half beat: 1/2 + 1/4 + 1/8 = 7/8 of a beat.

| Option 1: Nested rests | Option 2: Duration suffixes | Length of `4` (beats) | Rest after `4` (beats) | Total (beats) |
| --- | --- | --- | --- | --- |
| `4` | `4` | 1 | 0 | 1 |
| `(4 0)` | `4< 0<` | 1/2 | 1/2 | 1 |
| `((4 0) 0)` | `4<< 0<>` | 1/4 | 3/4 | 1 |
| `(((4 0) 0) 0)` | `4<<< 0<>>` | 1/8 | 7/8 | 1 |

Enter either line in the interactive player. The notes start one beat apart, but each lasts half as long as the previous one:

```text
4 (4 0) ((4 0) 0) (((4 0) 0) 0)
4 4< 0< 4<< 0<> 4<<< 0<>>
```

At the default 4/4 and 120 BPM, the last `4` is a thirty-second note (62.5 ms) followed by 437.5 ms of silence. Option 1 uses three rests for that silence; option 2 uses a single `0<>>`.

### Common one-beat patterns

Each row lasts one beat. With a quarter note as the beat, count four equal slots. A `-` fills a slot by sustaining the previous note, while `0` fills it with silence. Use holds for dotted rhythms too: a `.` after a note lowers it by an octave.

| Pattern | Four slots | Equivalent grouping | Note lengths (beats) |
| --- | --- | --- | --- |
| Two eighths | `(1 - 2 -)` | `(1 2)` | 1/2, 1/2 |
| Eighth, two sixteenths | `(1 - 2 3)` | `(1 (2 3))` | 1/2, 1/4, 1/4 |
| Two sixteenths, eighth | `(1 2 3 -)` | `((1 2) 3)` | 1/4, 1/4, 1/2 |
| Dotted eighth, sixteenth | `(1 - - 2)` | — | 3/4, 1/4 |
| Sixteenth, dotted eighth | `(1 2 - -)` | — | 1/4, 3/4 |
| Four sixteenths | `(1 2 3 4)` | `((1 2) (3 4))` | 1/4 each |

Each line below is one bar of 4/4. Paste one line at a time into the interactive player.

**Straight and swung eighths.** Both lines use the same pitches. The first splits each beat evenly. The second divides it into thirds, giving two to the first note and one to the second. Tap the beat and listen for the later second note.

```text
(1 3) (2 4) (3 5) (4 6) |
(1 - 3) (2 - 4) (3 - 5) (4 - 6) |
```

**Onbeats and offbeats.** Moving the rest from the end of each beat to the beginning delays each chord by half a beat without changing its length.

```text
([135] 0) ([135] 0) ([461'] 0) ([572'] 0) |
(0 [135]) (0 [135]) (0 [461']) (0 [572']) |
```

**Two against three.** `//` plays the two parts simultaneously. Here each side spans four beats. The upper part plays two notes per beat while the lower part plays three. They attack together at the start of each beat, then alternate until the next beat.

```text
(1 5) (1 5) (1 5) (1 5) // (1. 3. 5.) (1. 3. 5.) (1. 3. 5.) (1. 3. 5.) |
```

### Syncopation

One common way to syncopate a rhythm is to start a note on a weak beat or subdivision and sustain it across a stronger one without another attack. Option 1 shows beat boundaries with groups and holds. Option 2 gives each note its duration directly.

| Pattern | Option 1: Groups and holds | Option 2: Duration suffixes | Note lengths (beats) |
| --- | --- | --- | --- |
| Two-note syncopation | `(1 2) -` | `1< 2>` | ½, 1½ |
| One-beat syncopation | `(1 2 - 3)` | `1<< 2< 3<<` | ¼, ½, ¼ |
| Two-beat syncopation | `(1 2) (- 3)` | `1< 2 3<` | ½, 1, ½ |
| Four notes with consecutive syncopations | `(1 2) (- 3) (- 4)` | `1< 2 3 4<` | ½, 1, 1, ½ |

In the two-beat pattern, `2` starts halfway through beat one and lasts a full beat. Option 1 uses `-` to sustain it through the first half of beat two. Option 2 writes `2` as a full beat. You can also write `(1 2~) (2 3)` to tie the two half beats together.

```text
Count:   1   &   2   &
Attack:  1   2   -   3
```

In 4/4 at 960 MIDI ticks per beat, starting at tick 0, `2` begins at tick 480 and ends at tick 1440. There is no new attack on beat two (tick 960).

#### Syncopation across a barline

```snum
@meter: 4/4
rh: (1 (3 (5 7))) (1 2 3)t 0 (5 3~) | (3 1) - (2 3 4)3:2 5 |
lh: 1. - 5. -                        | 6. - 4. - |
```

The last half-beat of measure one and the first half-beat of measure two form one sustained `3`. In option 2, the right hand's `(5 3~) | (3 1) -` becomes `5< 3<~ | 3< 1>`. Keep the tie across the barline.

#### Syncopated chords and accents

```snum
rh: (0 [135]!85%95~) ([135] [246]!58) (0 [357]!88%95~) ([357] [4 6 1']!60) |
lh: 1.               5.               3.               6.                 |
```

The left hand marks each beat. The right hand accents the offbeats after beats one and three, sustaining each chord across the next beat. Write `!85%95` only at the start of the tie: it sets velocity 85 and a gate of 95% of the combined duration.

Option 2 writes the right-hand chord durations directly. The left hand stays the same:

```snum
rh: 0< [135]!85%95 [246]!58< 0< [357]!88%95 [4 6 1']!60< |
```

### Dynamics tracks

`dyn:` controls all voices, `dyn.rh:` overrides the right hand and its children, and `dyn.rh.1:` overrides just that child. `dyn` is reserved. Targets must be melodic or percussion voices in the score. Align bars and repeats with other tracks. Dynamics tracks take no MIDI channels and cannot use `//`.

```text
rh:     1     2 3 4 | 5 4 3 2 |
dyn:    pp~90 - - - | f - = - |
dyn.rh: -     - - - | p - = - |
```

`ppp pp p mp mf f ff fff` correspond to `24 36 54 72 90 105 116 127`. Mix marks with numbers `1`–`127`. Each item lasts one beat. `~` interpolates linearly over its beat and consecutive `-` beats, even across bars. Other holds and omitted tracks preserve state. `=` removes the current override; global `=` restores `mf`.

Melodic GM programs 40–44, 48–49 and 56–79 with dynamics use continuous CC11 sampled 48 times per beat; `vol` or `!` sets velocity. Other parts round `vol × level / 90` at each attack and clamp to 1–127 (`vol=0` stays silent); `!` takes precedence. Automated derived parts use separate MIDI channels.

### Velocity and gate

```text
lh: (1.!62%105 5.!48 1!45) (3!51 1!46 5.!43%90) [135]!60%85- |
```

Append `!1`–`!127` to override the voice velocity, then optionally `%1`–`%200` to set the sounding duration as a percentage of the written duration (default 100). Either modifier can stand alone. Attach them directly to a note or a whole chord, including percussion, before `-` or `~`. Use separate voices for different dynamics within a chord.

Put modifiers only on the first attack of a tie. Gate applies after holds and ties are merged, before pedal sustain. It never shifts later attacks: `%85` leaves space and `%105` overlaps the next note. An extended pitch releases no later than its next attack on the same channel. A final overlap can extend playback beyond the last bar.

### Timing offsets

Offsets require `@`. `3@-5` plays one note 5 ms early. `3-5` means `3- 5`: the space between a hold and the next note is optional.

`@+5%` and `@-5%` play 5% of a beat late or early. The tempo at the original onset determines the delay in milliseconds, regardless of note length. In `2%90@+5%`, `%90` is the gate and `@+5%` is the offset. Each attack accepts one offset in whole milliseconds or whole percentages of a beat.

Write a signed whole number of milliseconds after velocity and gate but before duration suffixes. `1 2@+30 3@-20 4` plays `2` 30 ms late and `3` 20 ms early. `2-` holds for an extra beat; `2@-30-` also plays 30 ms early. `1!85%95@-20<` plays a half-beat note 20 ms early. Only the first attack of a tie accepts an offset.

After resolving holds, ties, gate and legato, the player shifts both endpoints by the same number of milliseconds, preserving duration even through tempo changes. Offsets do not affect bar alignment. Dynamics follow actual attacks; pedal events stay in place. A same-channel restrike of the same pitch clips an overlap. Attacks before the start of the score are errors.

`[135]@+20` delays the whole chord. `>15[135]@+20` keeps the roll spacing at 15 ms. `{2@+10}3@-5` shifts the grace and principal independently. Inside groups, mark individual attacks, not entire groups or rests.

### Slides

`1&5`, `1&80&5` and `1&25%&5` span two local units with one attack, arriving at the second pitch on its beat. The default is 80 ms capped at the first note. Explicit positive integer milliseconds or percentages of a beat must fit the first note. Use isolated melodic notes without overlapping voices on the same channel. MIDI and REPL use RPN 0 and pitch bend; plain Euterpea `Music` retains only the attack and combined duration.

### Technique tracks

`art.v: arco pizz trem spic` selects the original program, GM 45, GM 44, then a short bow on the original program (default `%42`). `-` holds, `=` inherits. Melodic targets only, one beat per mark.

### Vibrato

Melodic voices accept `vibrato=5.5/18/120` (rate above 0 through 20 Hz, depth 0–100 cents, nonnegative delay in ms). `vib.v: 0 12~20 - =` overrides depth for v with the same alignment and reset rules as dynamics. Default `5.5/0/0`. Channel pitch bends are sampled at 120 Hz.

### Legato phrases

Attach `/` to the first event and `\` after the last event's modifiers: `rh: /(1 2) {3}4 | 5 -\ /6 7\`. This does not change the beat grid or merge attacks like `~`. A phrase follows one melodic lane across bars and systems. It cannot nest. Keep the markers balanced through repeats; `//` still separates parallel lanes.

The player and MIDI exporter overlap adjacent keys by `@legato` milliseconds, capped at a quarter of each neighboring duration. A repeated key releases half that interval early, as does the last note at a phrase ending. Automatic overlap never bridges rests. An explicit `%` overrides shaping for that attack, including `%100`. Pedal resonance is independent.

At 120 BPM, assume one beat (500 ms) per note, different adjacent pitches and no pedal:

| Gate | Sounding duration | Transition to the next note |
| --- | ---: | --- |
| `%50` | 250 ms | 250 ms gap |
| `%90` | 450 ms | 50 ms gap |
| `%100` | 500 ms | No gap or overlap |
| `%105` | 525 ms | 25 ms overlap |
| `%110` | 550 ms | 50 ms overlap |

### Grace notes, turns, trills and rolled chords

| Ornament | SNum notation |
| --- | --- |
| Short grace note 短倚音 | `{2}3` |
| Long grace note 长倚音 | `{1/2:2}3` |
| Upper mordent 上波音 | `{3 4}3` |
| Lower mordent 下波音 | `{3 2}3` |
| Turn 回音 | `{4 3 2}3` |
| Inverted turn 逆回音 | `{2 3 4}3` |
| Chromatic ornament 半音装饰音 | `{#4 5 #4}5` |

```snum
rh: {2}3 {1/2:2}3 {4 3 2}3 {3 4}*4:3 |
rh.1: 1 {5 6}>7 (3 4)*4 >[135] |
```

Each expression occupies one slot, even inside a group. Write individual pitches inside braces, separated by spaces. The principal may be a note or a chord.

- `{2}3` starts on the beat and delays `3`. `{1/2:2}3` gives half the slot to each note. `{4 3 2}3` plays a turn; `{3 4}3` plays an upper mordent.
- `{5 6}>7` takes time from the preceding note or rest in the same lane, keeping `7` on the beat. It can cross a barline but cannot erase the preceding event. Only this form accepts `1/1`, for example `1 - {1/1:5 6}>7`. Put ornaments on the first attack of a tie.
- `{3 4}*4:3` repeats the pair four times **within the grace duration**, then plays `3`. In contrast, `(3 4)*4` divides the **whole slot** into eight equal notes. The count is total plays (1–1024), not an extension of the bar.

The local fraction overrides `@grace`. Otherwise automatic timing starts at a quarter slot, allowing 50 ms per grace note when possible, capped at half a slot. Grace notes share this time equally. `!` and `%` apply independently: `{5!45 6%85}7!80` plays the second grace at velocity 60 with the default `@gracevol`.

#### Grace duration and individual timing

In `{1/2:2}3`, `1/2` is the fraction of the current slot reserved for the entire grace group, `:` separates the fraction from the notes, `2` is the grace note and `3` is the required principal. In a half-beat slot the grace takes ¼ beat. In `1 {1/2:2}>3`, the fraction still refers to the slot of `3`, but the time comes from the end of `1`.

Each row takes one beat, with `3` starting halfway through. `%` changes only the release. To move the attacks, use ordinary groups and holds.

| Notation | Sounding length of `1` | Onset of `2` | Sounding length of `2` |
| --- | --- | --- | --- |
| `{1/2:1 2}3` | ¼ beat | ¼ beat | ¼ beat |
| `{1/2:1%50 2%100}3` | ⅛ beat | ¼ beat | ¼ beat |
| `((1 2 -) 3)` | ⅙ beat | ⅙ beat | ⅓ beat |
| `((1 - 2) 3)` | ⅓ beat | ⅓ beat | ⅙ beat |

Individual grace notes inside braces cannot take `<`, `>` or `-`. Ordinary groups do not apply `@gracevol`; set velocities explicitly with `!`, as in `((1!55 2!60 -) 3!80)`.

#### Roll direction and spacing

| Notation | Attack order | Time between attacks |
| --- | --- | --- |
| `[135]` | Simultaneous | 0 ms |
| `>[135]` | Low to high | Automatic |
| `<[135]` | High to low | Automatic |
| `>20[135]` | Low to high | 20 ms |
| `<20[135]` | High to low | 20 ms |

The prefix orders notes by sounding pitch, so `>[531]` and `>[135]` are equivalent. Without a number, the interval is one quarter of the slot divided by the chord size. An explicit interval is a positive integer in milliseconds, independent of tempo and grouping. The last attack must fit inside the chord's own slot, excluding subsequent holds or ties, or playback and MIDI export report an error.

Suffixes still set duration: `<20[135]<` lasts half a beat, with `5`, `3` and `1` starting at 0, 20 and 40 ms. All notes share the written end before individual gate scaling. MIDI export rounds each onset to the nearest tick.

## 8. Systems and local polyphony

A blank line starts a new system. Within a system, list each track at most once. Tracks must have the same number of measures. Corresponding measures must have equal beat counts, but a pickup need not fill the meter. A final `|` is optional. Omitted tracks rest for the entire system.

`//` starts another simultaneous lane in the current measure only. All lanes must last equally long. Use derived voices instead for independent lines that span many measures.

### Repeats

Place `|:` before the first measure and `:|` after the last measure of a section. The section plays twice by default. Append `*N` directly to `:|` to specify the **total number of plays**, including the first. `:|*1` plays once, `:|*2` equals `:|`, and `:|*3` plays three times. Zero and negative counts are invalid.

```snum
@meter: 2/4
rh:  5 6 |: 1 2 | 3 4 :|*3 5 - |
lh:  0 0 |: 1. - | 4. - :|*3 1. - |
ped: 0 0 |: ^84 _ | ^72 _ :|*3 ^96 _ |
```

The first and last measures play once. The middle pair plays three times, for eight measures total. Every written track in a system must use the same boundaries and counts, including pedal and percussion tracks. Omitted tracks remain silent. Repeat markers replace ordinary barlines; they cannot split a measure or an individual `//` lane.

Repeats may nest or span systems. Inner repeats restart on every outer pass. This example plays `1 2 2 3` twice:

```snum
@meter: 1/4
rh: |: 1 |: 2 :|

rh: 3 :|
```

The formatter keeps repeats compact and normalizes `:|*2` to `:|`. `SNum.playbackBars` expands the written systems for both Euterpea and MIDI, just as if the measures were copied in playback order.

### Example: pickup and two parallel lanes

```snum
rh: (5 6) | 5' - - - // 3' 2' 1' 2' | [135]--- |
lh: 0     | 4.. (1. 4. 6.) 1 4      | 1.. [5. 1 3] - - |
```

The pickup is one beat. In measure two, each lane lasts four beats. Writing `(5' - - -) // (3' 2' 1' 2')` would make each lane one beat and conflict with the left hand.

### Example: sparse trio with a delayed string entrance

```snum
@key: A
@meter: 3/4
@tempo: 112
@voice p: inst=piano, vol=84
@voice v: inst=40, oct=1, pan=-30
@voice c: inst=cello, oct=-1, pan=30

p: [6 #1' 3'] - - | [#4 6 #1'] - - |

v: #1' - 3'       | (#4' 3') #1' - |
c: 6 - -          | #4 - #1 |
p: [6 #1' 3'] - - | [#4 6 #1'] - - |
```

Program `40` is violin. The violin and cello enter after six beats, not at the beginning of the file.

## 9. Pedal and percussion

On a pedal track, write `^` immediately followed by a decimal integer from 0 to 127. Each command occupies one unit and takes effect at its start unless delayed. Only melodic voices can be bound to a pedal.

| Command | MIDI sustain controller (CC64) |
| --- | --- |
| `^` or `^127` | Fully pressed (127) |
| `^1` through `^126` | Exact intermediate depth, e.g. `^64` |
| `_` or `^0` | Fully released (0) |
| `-` or bare `0` | No controller message; retain the previous depth |
| `^+40`, `^96+40` | Wait 40 ms, then set depth 127 or 96 |
| `_^`, `_^+60`, `_^96+60` | Release immediately, then press again; defaults to 40 ms and depth 127 |
| `^0~127 -` | Press linearly over two beats; reverse to `^127~0 -` to release |

Delays must be positive integer milliseconds shorter than the slot. A re-press needs nonzero depth. Ramps include consecutive holds and sample 24 times per beat. A new command at the endpoint wins. Use `@voice mid: type=pedal, cc=66, bind=rh` for sostenuto, which catches only keys already down. `cc=67` selects soft pedal, approximated at 75% attack velocity in interactive playback. MIDI retains controller values without modifying velocities.

```snum
@meter: 3/4
rh:  (1 2) 3 3 | 5 - 0 |
lh:  1. [135] [135] | 5. [572'] 0 |
ped: ^96 ^72 (^48 _) | ^112 - (^80 ^56 ^24 ^0) |
```

Groups allow multiple depth changes within a beat. Each value is a discrete change, not an automatic ramp. MIDI export preserves all values. A piano that supports continuous CC64 can reproduce partial pedaling; switch-only players and `toMusic` treat 0–63 as released and 64–127 as pressed. See [Chopin B. 150](examples/piano/chopin-b150.snum) for a full example.

On a percussion track, each nonzero digit selects a mapped drum rather than a scale degree. Do not use accidentals or octave suffixes. `[13]` strikes two drums together. Common names include `kick`, `snare`, `hihat`, `open_hihat`, `crash`, `ride`, and `clap`.

### Example: drum pattern in 6/8

```snum
@meter: 6/8
@tempo: 144
@voice bass: inst=electric_bass, oct=-2
@voice kit: type=perc, map={1:kick, 2:snare, 3:hihat, 4:crash}, vol=95

bass: 1 - 5 6 - 5              | 4 - 1 5 - - |
kit:  [14] 3 (3 3) [23] 3 3   | [13] 3 3 [23] 3 (3 (3 3)) |
```

See also the [full band score](examples/piano/band.snum).

## 10. Grammar

Compact EBNF: `{ x }` repeats zero or more times; `[ x ]` is optional. Quoted punctuation is literal. The grammar omits optional horizontal whitespace around delimiters, comment lines, and header blank lines. `gap` is one or more spaces or tabs. `eol` also accepts EOF on the final line. The voice-specific constraints above apply after parsing.

```ebnf
score      = { header, eol }, system, { blank, { blank }, system } ;
header     = "@key:", key | "@meter:", uint, "/", uint | "@tempo:", uint
           | "@grace:", uint, "/", uint | "@gracevol:", uint | "@legato:", uint
           | "@voice", gap, id, ":", attr, { ",", attr } ;
key        = ("A" | "B" | "C" | "D" | "E" | "F" | "G"), ["#" | "b"], ["m"] ;
attr       = "inst=", (instrument | uint) | ("oct=" | "vol=" | "pan="), int
           | "vibrato=", uint, [".", uint], "/", uint, "/", uint
           | "type=", ("melodic" | "pedal" | "perc")
           | "cc=", ("64" | "66" | "67")
           | "bind=", id, { ",", id } | "map={", pair, { ",", pair }, "}" ;
instrument = ? English or Chinese name or alias, optionally including digits, spaces, underscores and hyphens ? ;
pair       = uint, ":", id ;
system     = track, { track } ;
track      = artTrack | vibTrack | dynTrack | tempoTrack | id, [".", uint], ":", { "|:" }, measure, { boundary, measure }, { close }, ["|"], eol ;
artTrack   = "art.", id, [".", uint], ":", { "|:" }, artBar, { boundary, artBar }, { close }, ["|"], eol ;
artBar     = artMark, { gap, artMark } ;
artMark    = "arco" | "pizz" | "trem" | "spic" | "-" | "=" ;
vibTrack   = "vib.", id, [".", uint], ":", { "|:" }, vibBar, { boundary, vibBar }, { close }, ["|"], eol ;
vibBar     = vibMark, { gap, vibMark } ;
vibMark    = uint, ["~", uint] | "-" | "=" ;
dynTrack   = "dyn", [".", id, [".", uint]], ":", { "|:" }, dynBar, { boundary, dynBar }, { close }, ["|"], eol ;
dynBar     = dynMark, { gap, dynMark } ;
dynMark    = level, ["~", level] | "-" | "=" ;
level      = uint | "ppp" | "pp" | "p" | "mp" | "mf" | "f" | "ff" | "fff" ;
tempoTrack = "tempo:", { "|:" }, tempoBar, { boundary, tempoBar }, { close }, ["|"], eol ;
tempoBar   = tempoMark, { gap, tempoMark } ;
tempoMark  = uint, ["~", uint] | "-" | "=" ;
boundary   = "|", { "|:" } | "|:", { "|:" } | close, { close }, ["|"], { "|:" } ;
close      = ":|", ["*", uint] ;
measure    = sequence, { "//", sequence } ;
sequence   = event, { gap, event } ; (* gap is optional between a hold and the next note *)
event      = ["/"], ((group | [grace], strike | roll, chord, expression | "0"), duration, { "-" | "~" } | "-" | slide), ["\"] | "~" | pedal ;
slide      = note, "&", [uint, ["%"], "&"], note ;
roll       = (">" | "<"), [uint] ;
duration   = { "<" }, { ">" } ;
strike     = (chord | note), expression ;
expression = ["!", uint], ["%", uint], ["@", ("+" | "-"), uint, ["%"]] ;
grace      = "{", [uint, "/", uint, ":"], note, expression, { gap, note, expression }, "}", ["*", uint], [">" | ":"] ;
pedal      = "^", [uint], ["+", uint] | "^", uint, "~", uint | "_" | "_^", [uint], ["+", uint] ;
group      = "(", sequence, ")", ["t" | uint, [":", uint]], ["*", uint] ;
chord      = "[", note, { [gap], note }, "]" ;
note       = ["#" | "b" | "="], nonzero, [octave] ;
octave     = "'", { "'" } | ".", { "." } ;
id         = (letter | "_"), { letter | digit | "_" } ;
int        = ["+" | "-"], uint ;
uint       = digit, { digit } ;
digit      = "0" | nonzero ;
nonzero    = "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
letter     = ? ASCII A-Z or a-z ? ;
gap        = ? one or more spaces or tabs ? ;
blank      = [gap], eol ;
eol        = ? LF or CRLF ? ;
```

## 11. Formatter

The standalone `snum` Stack project includes `snum-format` and `SNum.Format.formatScore`. Neither requires Euterpea or the MIDI application. Stack uses Hpack to generate `snum.cabal` from [package.yaml](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/snum/package.yaml). Edit the YAML file to change dependencies. Run these commands from `snum/`:

```sh
stack build
stack test
stack run snum-format -- ../examples/piano/piano-trio.snum
stack run snum-format -- --check score.snum
stack run snum-format -- --in-place score.snum
```

Without a file, the formatter reads stdin. By default it writes to stdout. `--check` exits with a nonzero status if the file needs formatting. `--in-place` replaces the file only after parsing succeeds. Each system gets its own alignment for track labels, beats, parallel lanes, and barlines. Headers, comments, and blank lines stay in place.

```text
p_rh: [1 3 5] -      -      | [6. 1 3] -     -     |
p_lh: 1       [5 1'] [5 1'] | 6.       [3 6] [3 6] |
ped:  ^       -      _      | ^        -     _     |
```

## 12. Parser API and diagnostics

From the repository root, run `stack build snum`. The [Alex lexer](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/snum/src/SNum/Lexer.x) and [Happy grammar](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/snum/src/SNum/Parser.y) produce the [AST](https://github.com/HaskellZhangSong/SimpleNumericMusicalNotion/blob/master/snum/src/SNum/AST.hs) through `SNum.parseScore :: String -> Either String Score`. Read `warnings` on a successful score. Syntax errors include a one-based line and column. Track validation identifies the track and, for beat mismatches, the measure.

| Invalid input | Reason | Correction |
| --- | --- | --- |
| `rh: 1 (2 3` | Missing `)` at line 1, column 11 | `rh: 1 (2 3)` |
| `rh: 1 // 2 3` | Parallel lanes last one and two beats | `rh: 1 // (2 3)` |
| `rh: (1 2)3:2` | Three children declared, two supplied | `rh: (1 2 3)3:2` |
| `rh: 1~ 2` | Different pitches cannot be tied | `rh: 1~ 1` |

The parser checks structure, attributes, voice types, and alignment. The renderer checks ties, instrument and drum names, and pitch range. MIDI export additionally checks channel availability, meter encoding, tempo, and tick resolution.

## Example scores

| Example | SNum | MIDI |
| --- | --- | --- |
| After Rain: original piano miniature with flowing 6/8 arpeggios and a two-voice reprise | [Score](examples/piano/after-rain.snum) | [MIDI](examples/piano/after-rain.mid) |
| Once More: original piano miniature with a refrain passed between the hands | [Score](examples/piano/once-more.snum) | [MIDI](examples/piano/once-more.mid) |
| Lamplight Waltz: original piano waltz in A minor with a contrasting A major middle section | [Score](examples/piano/lamplight-waltz.snum) | [MIDI](examples/piano/lamplight-waltz.mid) |
| Piano solo with pedal and local polyphony | [Score](examples/piano/piano-solo.snum) | [MIDI](examples/piano/piano-solo.mid) |
| Sunlit Window: a full-length expansion of the four-bar piano solo above, with the theme passed between hands | [Score](examples/piano/piano-solo-full.snum) | [MIDI](examples/piano/piano-solo-full.mid) |
| Piano, violin, and cello with a piano introduction | [Score](examples/piano/piano-trio.snum) | [MIDI](examples/piano/piano-trio.mid) |
| Electric piano, bass, and drums | [Score](examples/piano/band.snum) | [MIDI](examples/piano/band.mid) |
| Piano with two derived right-hand voices | [Score](examples/piano/derived-voices.snum) | [MIDI](examples/piano/derived-voices.mid) |
| Mozart: Minuet in G major, K. 1e (two repeated sections with pickups) | [Score](examples/piano/mozart-k1e.snum) | [MIDI](examples/piano/mozart-k1e.mid) |
| Petzold: Minuet in G major, BWV Anh. 114 (Anna Magdalena Bach’s notebook) | [Score](examples/piano/petzold-bwv-anh-114.snum) | [MIDI](examples/piano/petzold-bwv-anh-114.mid) |
| J. S. Bach: Cello Suite No. 1 in G major, BWV 1007 — Prelude only | [Score](examples/piano/bach-bwv1007-prelude.snum) | [MIDI](examples/piano/bach-bwv1007-prelude.mid) |
| J. S. Bach: The Well-Tempered Clavier, Book I, No. 1 in C major, BWV 846 — Prelude only | [Score](examples/piano/bach-bwv846-prelude.snum) | [MIDI](examples/piano/bach-bwv846-prelude.mid) |
| Mozart: Twelve Variations on “Ah, vous dirai-je, Maman”, K. 265 | [Score](examples/piano/mozart-k265.snum) | [MIDI](examples/piano/mozart-k265.mid) |
| Boccherini: Minuetto e Trio, G. 275 (violin, viola, pizzicato strings and cello) | [Score](examples/violin/boccherini-g275.snum) | [MIDI](examples/violin/boccherini-g275.mid) |
| Beethoven: Für Elise, Bagatelle in A minor, WoO 59 | [Score](examples/piano/beethoven-woo59.snum) | [MIDI](examples/piano/beethoven-woo59.mid) |
| Chopin: Waltz in A minor, B. 150 (Op. posth.) | [Score](examples/piano/chopin-b150.snum) | [MIDI](examples/piano/chopin-b150.mid) |
| Chopin: Étude in E major, Op. 10 No. 3 “Tristesse” ([Noctave edition after the Paris first edition](https://noctavepiano.com/en/sheet-music/chopin-etude-op10-3/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) | [Score](examples/piano/chopin-op10-no3.snum) | [MIDI](examples/piano/chopin-op10-no3.mid) |
| Pachelbel: Canon in C, piano reduction with violin I melody and block triads ([edition by Michael Fischer v. Mollard](https://www.mutopiaproject.org/cgibin/piece-info.cgi?id=2047), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) | [Score](examples/piano/canon-in-c.snum) | [MIDI](examples/piano/canon-in-c.mid) |
| Chopin: Fantaisie-Impromptu in C-sharp minor, Op. 66 (legato, shifting melodic accents, rubato and left-hand cantabile in the coda) | [Score](examples/piano/chopin-op66.snum) | [MIDI](examples/piano/chopin-op66.mid) |

The Mozart example follows the [public-domain score on BeatNote](https://beatnoteplay.com/en/sheet-music/twinkle-variations-k265-mozart/). It includes the theme, all twelve variations, and the coda. Repeat barlines mark 25 identical passages. Variation I keeps both passes of section A because their endings differ. Playback uses a steady 120 BPM and uniform velocity, without ornament or articulation playback. The finale has three beats per measure, though the MIDI meter remains 2/4 throughout.

The Chopin example follows [BeatNote’s public-domain score](https://beatnoteplay.com/en/sheet-music/waltz-in-a-minor-chopin/) at 88 BPM in 3/4. Both repeats are written out because the second passes use different pedal depths. With `@grace: 1/4`, grace pairs such as `{3' 4'}3'` in measure 4 take a quarter of an eighth-note slot (1/8 beat). Measure 55 uses `(3' 4')*4` for a one-beat trill. The added pedal part is an interpretation, not a transcription of Chopin's pedal markings.
