# Ableton Extensions SDK: what it can't do yet

Limits met while building Ready Set and
[Session Notes](https://github.com/swwallowws/ableton-session-notes), with what each one would make
possible. Found in SDK 1.0.0-beta.0, so check the newest version before relying on an entry. Add new
ones in the same shape.

## The set

| Missing | What it would allow | What we do now |
|---|---|---|
| Making or opening a set | Starting a song in a clean set | The song goes into the open set. Its tempo is set only when no track has a clip |
| Making a group track, moving tracks into one, folding it | One tidy group per song | Every track's name starts with the song's, to select and group by hand |
| Tempo changes and time signature changes | Songs that change speed or meter | One tempo. The website's `.als` file keeps the changes |
| Reading the arrangement's time signature | Placing lyrics by bar and beat outside 4/4 | Session Notes assumes 4/4 |

## Sound

| Missing | What it would allow | What we do now |
|---|---|---|
| Loading presets, racks, kits or plug-ins | Better instruments and a real drum kit | Built-in devices at their default settings, plus drum samples we synthesize |
| Pitch bend and MPE on notes | Slides, bends and vibrato | They become plain notes. The website's `.als` file keeps them |

## Control

| Missing | What it would allow | What we do now |
|---|---|---|
| Making MIDI mappings | One hardware knob that transposes the song | Mapped by hand |
| Selecting tracks, running menu commands | Grouping the new tracks for the user | Nothing |
| Reading the playhead and whether the set is playing | Lyrics that follow the song, a marker dropped at the playhead | Nothing |
| Reading the arrangement's zoom and visible range | Lyrics split to fit the space they have | Long names are cut off |

A macro only reaches devices inside its own rack, so one macro can't transpose every track.

Not checked: whether an extension can write automation.

## The window

`showModalDialog` gives back one answer and closes, and a page in it can't fetch from other sites.
`extension/src/windowServer.ts` gets around both: the window loads from a small server on this
computer and asks it for everything. A panel that stays open beside the set is still missing.

## While developing

- **Reloading needs a restart of Ableton Live.** `extensions-cli run` doesn't pick up a new build. Started
  again, it often stops with "Extension Host bring-up timed out", because the old host still holds the
  connection. Switching Developer Mode off and on helps only sometimes.
- **A whole song belongs in the arrangement**, with `track.createMidiClip(start, length)`. One long clip
  per track in Session slots loops at different lengths, so the tracks drift apart.
- **Set `detune` on each oscillator in the preview.** One shared `ConstantSourceNode` driving them all
  was unreliable in the window.
