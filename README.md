# Speed Speller

A daily spelling game for the family. Hear a word, spell it before the clock runs out, then share your score Wordle-style to see who won the day.

Play: https://abcoathup.github.io/speed-speller/

## How it works

- Everyone gets the same 5 words each day (2 Year 10, 2 senior, 1 challenge, about a minute; Victorian Year 10 level and above), picked from the date.
- Each word is read aloud with the phone's built-in voice, then used in a sentence. The timer starts when it finishes talking and gets shorter each word: 15, 13, 11, 10, then 9 seconds (`TIMES` in the script).
- Your score is how many you spell right. Running out of time counts as wrong.
- Share text shows 🟩 right and 🟥 wrong.
- A calendar on the home screen shows each day's score. Everything is saved on the device (no login).
- Missed words go into Practice until they're spelled right twice.

Everything is in `index.html`. Word lists are the `YEAR10`, `SENIOR` and `CHALLENGE` blocks near the top of the script: one `word|sentence` per line. Spelling is Australian/British English (colour, centre, organise) and the voice prefers an Australian voice, then British. Changing the lists changes which words come up on future days.
