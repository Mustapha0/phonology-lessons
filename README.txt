All 20 phonology chapters rebuilt, with recorded narration.

WHAT IS IN THIS ZIP

  ch01/index.html ... ch20/index.html
      drop each over phonology-lessons/chNN/index.html
  audio/ch01/001.mp3 ... audio/ch20/NNN.mp3
      the narration, one clip per step, in play order
  README.txt
      this file

Put the chNN folders and the audio folder in the repo root of
phonology-lessons, so the paths resolve as

  phonology-lessons/ch07/index.html
  phonology-lessons/audio/ch07/001.mp3

The pages ask for ../audio/chNN/NNN.mp3, numbered by step across the whole
chapter. If a clip is missing the page falls back to the device voice for that
line, so a partial upload still works and never goes silent.

Narration: one British male voice throughout, recorded for the ear rather than
read off the diagrams. Quiz feedback the page generates after an answer is
spoken by the device voice, because those lines are built at click time.

Nothing in assets/ changed. Every fix lives inside the chapter files, so the
morphology course is unaffected.
