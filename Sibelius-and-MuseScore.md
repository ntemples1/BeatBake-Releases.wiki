# Sibelius and MuseScore

BeatBake can send your grooves, song charts and worksheets to Sibelius, MuseScore,
Dorico or Finale, and bring a drum part back from them. It uses **MusicXML**, a
file format all of those programs understand, so nothing needs installing.

## Sending Something To Sibelius Or MuseScore

| What | How |
|---|---|
| A groove | File > Export Groove to Sibelius/MuseScore (Command-E), or the **Sibelius** button above the notation |
| A song chart | In the Song Chart Builder: File > Export Chart to Sibelius/MuseScore (Command-E), or the **Sibelius** button in its toolbar |
| A worksheet | The **Export** button (two arrows) next to the worksheet's Print button |

Choose where to save the `.musicxml` file, then open it in Sibelius (File > Open)
or MuseScore. In Sibelius, tick or untick "Use page and staff size from MusicXML
file" in the import window as you prefer; BeatBake writes an A4 page (US Letter if
your Mac is set to the US or Canada).

You get an editable drum set part with:

- Cymbals and hands stems up and drums and feet stems down, the same as BeatBake's
  own notation.
- Stickings, accents, flams and ghost notes.
- Open and closed hi-hat marks (`o` and `+`).
- Triplets, sextuplets, quarter-note triplets and 32nd notes, and every time
  signature BeatBake offers.
- For a chart: section names, bar notes, repeats, first and second time bars,
  segno and coda signs, slash bars and multi-bar rests.
- For a worksheet: each exercise on its own line with its name above it.

### What looks different in Sibelius

- Ghost notes show as ordinary snare notes (MuseScore keeps the brackets).
- Repeat Previous bars are written out in full, because Sibelius does not import
  the one-bar repeat sign.
- Stickings sit below the stave, not above it.

Exporting needs an active trial or licence, like printing.

## Bringing A Drum Part Into BeatBake

1. In Sibelius or MuseScore, choose **File > Export > MusicXML**. Both plain
   (`.musicxml`) and compressed (`.mxl`) files work.
2. In BeatBake, choose:
   - **Song Chart Builder:** File > Import Chart from Sibelius/MuseScore. The whole
     drum part becomes a new chart. Save it to keep it.
   - **Main window:** File > Import Groove from Sibelius/MuseScore, or the
     **Sibelius** button above the notation. A groove holds up to four bars, so
     BeatBake takes the first four bars that have music in them. Undo puts your
     previous groove back.

BeatBake matches each note to its kit by the instrument the file names (including
its General MIDI drum number) or, failing that, by where it sits on the stave and
its notehead. Rehearsal marks and section names such as Verse or Chorus become
sections, other text becomes bar notes, empty and slash bars become count bars,
and bar repeat signs become Repeat Previous bars. Stickings, accents, flams, ghost
notes, hi-hat marks, repeats and endings come across too.

### Limits

- A BeatBake chart has one time signature. Bars in another time signature are
  imported in the chart's time signature, and BeatBake tells you which bars.
- The file needs a drum (percussion) part. A file with only pitched instruments
  can't be imported.
- BeatBake offers 4/4, 3/4, 2/4, 2/2, 5/4, 7/4, 11/4, 5/8, 6/8, 7/8, 9/8, 12/8 and
  13/8. A file in another time signature is declined with a message saying so.

Importing is free, like opening a file.
