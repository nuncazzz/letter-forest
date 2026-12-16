# Letter Forest 🦊

[Play Letter Forest](https://nuncazzz.github.io/letter-forest/?v=story-talk-6)

An English-only alphabet playground for little hands. Cook for Foxy, splash in the bath and hatch a new friend. Works in a phone, tablet or desktop browser without an account or installation.

## Cookie Café

Tap the speech bubble to hear a letter. Choose the matching cookie, or drag it straight to a hungry friend for a quick bite. The bell invites a fox, bunny or bear. Tap an animal or the flowers for a little surprise.

### Story talk

With sound and picture orders on, choose a matching letter cookie to hear its word and a short story. “E is for egg.” Something is tapping inside the shell! Find the egg and stamp it onto the cookie. Tap the animal to hear its question again.

> **Foxy** — Look! A tiny beak is poking through. What's about to hatch?
> **One possible answer** — I think it's a duckling. I can hear it quacking!

Leave space for your child to answer in their own words. Tap the picture bubble marked **?** to hear a possible reply, or just choose a topping. The story questions are for conversation with a grown-up. They do not switch on the microphone or require a spoken answer.

Each letter has two openings. After a successful stamp, the next visit swaps a direct request for a descriptive clue or vice versa. A missed guess brings back the short request and a picture hint. Tapping the letter cookie repeats the word and request. The picture choices stay within your selected letters. The game remembers which opening comes next in this browser, separately from mastery.

Try the longer dialogue at the café, in the kitchen and bath, while hatching an egg or in the toy room. For instance, the chef explains why smaller carrot pieces cook faster. Turn **Story talk** off in **Parents → Settings** for the original short lines. In **Parents → Audio → Story talk**, choose any picture to preview both openings, the question and a sample answer. Expand a scene for the other lines.

The original stories invite children to predict, compare, explain and imagine. Vocabulary and sentence variety take inspiration from Oxford Levels 7 and above and a reading target near 500L. These are writing references. This spoken game has no official reading level or Lexile measure.

### Decorating

Try the suggested topping or invent a different cookie. Tap the cookie or drag it to your guest. Listen for “Here you go!” and “Thank you!” Tap the heart to reply “You're welcome!” Count strawberries, play notes or listen to color comparisons as you paint. Tap a picture at the end of the round to hear the word and letter again.

### Voice play

1. Turn sound on. Find a cookie, stamp the picture if prompted, then add a topping. Tap the blue microphone.
2. A grown-up can choose **Auto turns** or **Tap to talk** and allow microphone access. Listen to the example, then wait for the green **Your turn!** signal.
3. Say **“Here you go!”** Your friend takes the cookie and says **“Thank you!”** Reply **“You're welcome!”** on the next green turn to make hearts appear.

With **Auto turns**, the game listens after a topping and again after a spoken handoff. With **Tap to talk**, tap the mic for each phrase. Tap an active mic to stop. Change modes or turn voice play off under **Parents → Settings**. Reloading resets the game's choice.

Each microphone turn lasts up to six seconds. The game checks just the expected phrase on your device. It does not save audio, send it anywhere or grade pronunciation. The recognizer was developed with synthetic speech. It can miss a phrase or mistake similar sounds for one. Try again, tap or drag at any time. The score is the same. For voice play, use the HTTPS link in a browser with microphone and AudioWorklet support.

### English away from the screen

- Take turns at snack time. Ask “Can I have an apple?” Let your child pass it to you, say “Here you go!” or do both. Say “Thank you!” and swap roles.
- Use a real hat to act out “Put on my hat!” and “Take it off!” Try “Where is my teddy bear?” with a favorite toy.
- Open **Parents → Audio** to hear the words, questions and replies. The selected letters appear first in **Picture orders**. Switch picture orders off under **Parents → Settings** for a shorter game.

### Toppings and rewards

The last topping determines the costume and the bonus game. Strawberries give your guest a berry hat and extra fruit to eat. Stars turn into musical keys and star glasses. A rainbow gives your guest a unicorn headband and three drops of paint to color the sky. Tap or drag to decorate and feed. When you skip decorating, the icing color picks the surprise.

Each order earns 10 points for a match and 10 for feeding. Each of the three bonus items gives 5 points once, even if you play a note many times. Finish three orders to see your score and the friends you fed. The blue book holds nine collectible stickers. Use the four squares at the top left for all six earlier games, the toy room and **Parents**.

## Little Chef

Pick **Soup** or **Smoothie**. Listen for a letter, choose an ingredient, then swipe or tap to chop it into pieces. Add three ingredients, stir the soup or run the blender, then feed Foxy three bites or sips. Foxy opens wide, chews and asks for more. Tap Foxy's nose for a little reaction!

Listen for the name of each ingredient while you cook. The recipe changes the food, utensil, mixing action and finished meal. Every drag also has a tap alternative. Chopping, mixing and feeding do not consume letter-finding time.

## More places to play

- **Bubble Bath:** follow requests to wash Foxy’s face and paws, rub or tap the letter bubbles to wash away mud, splash with the duck and pop the final bubbles.
- **Egg Surprise:** bring letter stars to the egg, knock on the shell and meet a little dinosaur.
- **Foxy's home:** collect presents, try on hats and bows, and play with the toys.
- **Classic games.** The original Letter Catch, Word Friends and Hungry Snake games remain available.

Little Chef, Bubble Bath and Egg Surprise each use three letter tasks, with at most two choices at once. Each correct letter earns 10 stars; completing the interactive ending earns 30 more. Wrong answers never remove points. Each adventure has three presents, with uncollected presents awarded first.

## Grown-ups

Use **Parents** to choose a custom letter range, mastery groups, uppercase/lowercase, word tasks, sound, motion and break intervals. The number-word gate helps prevent accidental taps; it is not account security.

Picture orders, decorating and feeding do not use the countdown. Letter-finding time defaults to 60 seconds and can be set to 30, 60 or 90 seconds. The game pauses when hidden. Break reminders include chopping, mixing and feeding time, with at least 20 seconds per break.

Progress stays in the current browser. Existing letter selections, groups, badges, scores and toys are preserved. Built-in group names are migrated to English; custom names remain as entered. Scores never automatically change parent-assigned mastery. Progress does not sync between devices. There are no ads or server accounts.

## Voice

All game guidance is English, using the Ana synthetic child voice. The game includes 329 MP3 clips. There are 164 original recordings, 104 new lines across the 26 picture stories and 61 new lines for everyday play. The original alphabet and word recordings are unchanged. The game plays static audio and never calls a speech-generation service while playing. Speech takes priority over sound effects. Muting or an audio failure reveals the target letter.

The on-device phrase model was trained on synthetic examples generated locally with the [Piper en_US-libritts_r-medium voice](https://huggingface.co/rhasspy/piper-voices/blob/main/en/en_US/libritts_r/medium/MODEL_CARD), based on [LibriTTS-R by Koizumi et al.](https://www.openslr.org/141/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Only the compact classifier runs in the game.

[Voice information](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support)

## Run and publish

To play locally, run `python3 -m http.server 4173` in this directory and open http://localhost:4173. GitHub Pages serves the root of the main branch. Keep `index.html`, `cafe-audio-v6.js`, `cafe-art-v3.js`, `english-audio-v2.js`, `picture-words-v4.js` `daily-english-v4.js` and all seven `story-*-v6.json` packs together. The old `quest-audio.js` is retained for cached pages only.

Fredoka is used under the SIL Open Font License. The license is included with the embedded font in index.html.
