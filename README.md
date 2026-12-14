# Speed Speller

A daily spelling game for the family. Hear a word, spell it before the clock runs out, then share your score Wordle-style to see who won the day.

Play: https://abcoathup.github.io/speed-speller/

## How it works

- Everyone gets the same 10 words each day (3 Year 10, 4 senior, 3 challenge; Victorian Year 10 level and above), picked from the date.
- Each word is read aloud with the phone's built-in voice, then used in a sentence. A 20 second timer starts when it finishes talking.
- Faster answers score more; 3 in a row gives ×1.5, 5 in a row gives ×2.
- Share text shows 🟩 fast, 🟨 correct, 🟥 missed.
- A calendar on the home screen shows each day's score. Everything is saved on the device (no login).
- Missed words go into Practice until they're spelled right twice.

Everything is in `index.html`. Word lists are the `YEAR10`, `SENIOR` and `CHALLENGE` blocks near the top of the script: one `word|sentence` per line. Spelling is Australian/British English (colour, centre, organise) and the voice prefers an Australian voice, then British. Changing the lists changes which words come up on future days.
