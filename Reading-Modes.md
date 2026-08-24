# Reading Modes

| Mode | Shows |
| --- | --- |
| **Reading** | Arabic only, set as one continuous page — each ayah carries on from where the last ended and the text wraps like a mushaf, rather than breaking to a new line per ayah |
| **Normal** | Arabic followed by its English translation, one ayah per block |

Reading mode is therefore a single paragraph for the whole surah, which is why
it is not a lazy list — where a line breaks depends on every ayah before it.
Laying out Al-Baqarah's 286 ayahs costs about 120 ms in a debug build, once,
when the surah opens.

The mode is a persisted setting, and also toggles from the reader's app bar.

## Resuming

The last ayah in view is recorded as the reader scrolls, and the surah list
shows a "Continue reading" strip plus a bookmark against that surah; tapping
either reopens it at that ayah. Only one position is kept — this is "carry on
where I left off", not a bookmark list.

Finding the ayah in view differs by mode, because the layouts do:

- **Normal** uses `ScrollablePositionedList`, which reports the top item's
  index and can jump to one. A plain lazy `ListView` can do neither, because
  items away from the viewport have no known height.
- **Reading** has no items at all, so it asks the laid-out paragraph which
  character sits at the top of the viewport and maps that back to an ayah.

## Getting to an ayah

A long surah is thousands of lines and a phone has no scrollbar to drag, so
the reader's app bar carries a **Go to ayah** action: enter a number within
the surah and both modes scroll straight to it. `AyahJump` carries a sequence
number alongside the ayah so that asking again for the ayah you are already
on still scrolls, rather than being ignored as an unchanged value.

The same mechanism seeds the opening position when resuming.
