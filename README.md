# Speed Speller

A daily spelling game for the family. Hear a word, spell it before the clock runs out, then share your score Wordle-style to see who won the day.

Play: https://abcoathup.github.io/speed-speller/

## How it works

- Everyone gets the same words each day, in the same order (picked from the date): Year 10 level first, then senior, then challenge words. Victorian Year 10 level and above, Australian/British spelling.
- Each word is read aloud (Australian voice, then British), then used in a sentence. The timer starts when it finishes talking: 15 seconds for the first word, one second less each word, down to 8 (`limitFor` in the script).
- 3 lives: a wrong spelling or timeout costs one, and the round ends on the third miss. The score is how many correct.
- Share text shows 🟩 right and 🟥 wrong tiles. A calendar on the home screen shows each day's number. Everything is saved on the device (no login).
- Missed words go into Practice (5 words) until they're spelled right twice.

Everything is in `index.html`. The look is Duolingo-inspired (white, chunky 3D buttons, letter tiles, Nunito font). Word lists are the `YEAR10`, `SENIOR` and `CHALLENGE` blocks near the top of the script: one `word|sentence` per line. Spelling is Australian/British English (colour, centre, organise) and the voice prefers an Australian voice, then British. Changing the lists changes which words come up on future days.
