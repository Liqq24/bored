# Bored

One tiny game after another, until you're not bored.

Bored is a small web app for iPhone and Android, made for commutes, queues and other dull moments. Open it and a random minigame starts straight away. When you lose, the next one begins. It runs in the browser, can be added to the Home Screen, and works offline after the first use. There is no account and nothing to download from the App Store or Google Play.

## What it does

- **No menus first:** a random game starts as soon as you open the app.
- **40 minigames:** each one fits on one screen and has a one-line rule, such as "Tap to jump".
- **Endless and harder:** every game keeps getting harder until you lose, and your best score is saved.
- **Few repeats:** games come up in random order, and the ones you just played go to the back of the queue.
- **Twists:** once you have played a game twice, it sometimes comes back upside down, mirrored, tiny, faster, swaying or in the dark.
- **Your choice:** on the pause screen you can skip a game, pick one yourself, or switch off the ones you don't like. Sound is off until you turn it on there.

## The games

| How you play | Games |
|---|---|
| Tap | Hurdles, Stack, Dial, Chameleon, Zigzag, Ceiling cat, Rush hour, Planet hopper, Night keys, Pincushion, Bullseye, Keepy-uppy, Fizz, Peekaboo |
| Drag | Cloudburst, Butterfingers, Solo tennis, Up up up, Pea shooter, Sunday driver, Personal space, Leave me alone |
| Hold | Moth, Unicycle, Just right, Statues, Plank |
| Swipe | Fast lane, Long lunch, Contrary, Laundry day |
| Think fast | Odd one out, Parrot, Honest word, Dodgy maths, Bean counter, Head count, Blink, Size matters, New arrival |

## Put it on your iPhone

1. Open the app's address in Safari: https://liqq24.github.io/bored/
2. Tap **Share → Add to Home Screen**.
3. Open it once from the new icon while online. After that, it also works offline.

## Put it on your Android phone

1. Open the app's address in Chrome: https://liqq24.github.io/bored/
2. Tap the **pause button**, then **Install Bored on this phone**. If that button isn't there, open Chrome's menu (**⋮**) and choose **Add to Home screen**, then **Install**.
3. Open it once from the new icon while online. After that, it also works offline.

The back gesture pauses the game. Going back again from the pause screen leaves the app.

On a computer, it can be played with the mouse, or with the arrow keys and the space bar in many of the games.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: pages, styles, code and all the games |
| `sw.js` | Saves the app for offline use |
| `manifest.webmanifest` | Name, colours and icon for the Home Screen |
| `icon.png`, `icon-192.png` | App icon in two sizes |

There is no build step and no server code. The version number is at the bottom of the pause screen.

## Privacy

Scores and settings are stored only in the browser on your device. The app goes online only to load itself.

## Limits

- Scores stay on one device. Removing the app from the Home Screen may delete them.
- It is made for a phone held upright.

The code was written with the help of Claude.

## Use of the code

This is a personal project. You are welcome to use the app and read the code. If you want to copy the code, change it, or publish your own version, please ask first by [opening an issue](https://github.com/Liqq24/bored/issues).

The app is provided as is, with no guarantee that it works.
