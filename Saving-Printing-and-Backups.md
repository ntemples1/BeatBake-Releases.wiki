# Saving, Printing, and Backups

## Saving Grooves

Use Save to update the current groove file.

Use Save As to save a new `.drumgroove` file.

Use Load to open a saved groove file.

Saved grooves include:

- Pattern notes.
- Time signature.
- Bar count.
- Tempo.
- Swing.
- Humanise.
- Mixer levels.
- Presets.
- Hidden notation instruments.
- Count-in settings.
- Playback range.

## Song Charts

Song charts save as `.beatbakechart` files (see
[Song Chart Builder](Song-Chart-Builder)). Their beats are stored inside the
chart, so changing a library groove later won't change a saved chart.

## If Your Library Can't Be Read

If BeatBake can't read your saved library in full when it starts, it first copies
the original file aside (named `groove-state.unreadable-` and the date, never
replacing an earlier copy), then opens everything it can read and skips only what
it can't. A message explains this and offers Show in Finder. Your original file is
never overwritten. If a safety copy can't be made, saving stays off for that
session.

## Presets

Presets let you save reusable grooves inside BeatBake.

To save a preset:

1. Build or load a groove.
2. Click Save Preset.
3. Name the preset.

To load a preset, click it in the preset list.

Presets are useful for basic rock beats, jazz ride patterns, linear grooves,
odd-time examples, warm-ups, and teaching templates.

## Back Up All Data

File > Back Up All Data writes everything into one dated `.drumgroove` file:

- The current groove.
- Every preset.
- Every worksheet.
- Every rudiment.
- Settings.

Restore the backup later with Load.

Back Up All Data is always available, even after the trial ends, so you can
never be locked away from your own work.

## Printing and PDF

Use Print to print the score or save it as a PDF from the macOS print dialog.

The printed score uses the groove name as the title.

Worksheets and song charts print from their own Print buttons. Worksheets use as
many pages as they need with no blank page at the end, and song charts continue
onto further A4 pages automatically.

To keep editing in another notation program, use the Export options instead (see
[Sibelius and MuseScore](Sibelius-and-MuseScore)).

For best results:

- Use clear groove names before printing.
- Use fewer bars if the groove is very dense.
- For 32nd-note-heavy patterns, expect the app to spread the music out more.

## Hiding Instruments From Notation

Each instrument row has an eye icon. Use it to hide or show that instrument in
the notation.

This is useful when you want to simplify a groove for a pupil, remove a guide
part from the printed notation, or focus on one voice at a time.

Hidden instruments do not appear in the notation, but the grid can still keep
the underlying pattern.
