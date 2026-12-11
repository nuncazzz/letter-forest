# Letter Forest 🦊

[Play Letter Forest](https://nuncazzz.github.io/letter-forest/?v=english-play-2)

An English-only alphabet playground for little hands. Cook for Foxy, splash in the bath and hatch a new friend. Works in a phone, tablet or desktop browser without an account or installation.

## Little Chef

Pick **Soup** or **Smoothie**. Listen for a letter, choose an ingredient, then swipe or tap to chop it into pieces. Add three ingredients, stir the soup or run the blender, then feed Foxy three bites or sips. Foxy opens wide, chews and asks for more. Tap Foxy's nose for a little reaction!

The recipe changes the food, utensil, mixing action and finished meal. Every drag also has a tap alternative. Chopping, mixing and feeding do not consume letter-finding time.

## More places to play

- **Bubble Bath:** rub or tap the letter bubbles to wash away mud, splash with the duck and pop the final bubbles.
- **Egg Surprise:** bring letter stars to the egg, knock on the shell and meet a little dinosaur.
- **Foxy's home:** collect presents, try on hats and bows, and play with the toys.
- **Playground:** the original Letter Catch, Word Friends and Hungry Snake games remain available.

Each adventure uses three letter tasks, with at most two choices at once. Each correct letter earns 10 stars; completing the interactive ending earns 30 more. Wrong answers never remove points. Each adventure has three presents, with uncollected presents awarded first.

## Grown-ups

Use **Parents** to choose a custom letter range, mastery groups, uppercase/lowercase, word tasks, sound, motion and break intervals. The number-word gate helps prevent accidental taps; it is not account security.

Letter-finding time defaults to 60 seconds and can be set to 30, 60 or 90 seconds. The game pauses when hidden. Break reminders include chopping, mixing and feeding time, with at least 20 seconds per break.

Progress stays in the current browser. Existing letter selections, groups, badges, scores and toys are preserved. Built-in group names are migrated to English; custom names remain as entered. Scores never automatically change parent-assigned mastery. Progress does not sync between devices. There are no ads or server accounts.

## Voice

All game guidance is English, using the Ana synthetic child voice. There are 65 bundled MP3 clips: 26 letter names, 10 words and 29 short prompts. The original alphabet and word recordings are unchanged. The game plays static audio and never calls a speech-generation service while playing. Speech takes priority over sound effects. Muting or an audio failure reveals the target letter.

[Voice information](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support)

## Run and publish

This repository contains a buildless static release. Run `python3 -m http.server 4173` and open http://localhost:4173.

GitHub Pages serves the root of the `main` branch. Keep **index.html** and **english-audio-v2.js** together. The older quest-audio.js is retained for compatibility with previously cached pages; the English release does not load it.
