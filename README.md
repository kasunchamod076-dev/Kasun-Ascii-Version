# Kasun ASCII Version

A black-and-white 3D portrait rendered with digits in the browser using Three.js and WebGL shaders. The portrait in this version is built from the digits `20021107` and includes a short code scroll intro, a slow zoom into both eyes, a tap-to-reveal message, and a 34-second looping audio track.

Live demo: https://kasun-chamod.netlify.app

Built by Kasun Chamod.

## What is in this repo

- `index.html` - The complete page, styling, WebGL shaders, camera path, audio controls, and fullscreen logic.
- `face.png` - The black-and-white portrait image sampled by the browser to place and shade the digits.
- `music.mp3` - A 34-second stereo MP3 track (`128 kbps`, fade-in and fade-out) that loops in the background.
- `README.md` - Project details, setup steps, and customization notes.

## How the animation works

1. Code scroll intro (`0s - 2.25s`): An editor-style view with sticky top lines and vertical blur scrolls past before cutting to black.
2. Portrait formation (`0s - 4.4s`): Digits sampled from `20021107` fly in from the left edge and settle into a 3D curved surface based on brightness values read from `face.png`.
3. Multi-scale eye zoom (`5.5s - 17.5s`): The camera moves toward both eyes while finer digit layers fade in to keep the digit size steady on screen. Iris detail and nose shading are painted onto the offscreen canvas before sampling so the close-up keeps clear shapes.
4. Secret message: Tapping or clicking the face dims the portrait and decodes a two-line message character by character. Tapping again or pressing `Escape` closes it.
5. Background audio: The page tries to start `music.mp3` on load. When a browser blocks unmuted autoplay, playback starts on the first click, tap, or key press.

## Controls

Desktop (PC):

- Click or tap the face: show or hide the hidden message.
- `F11` button or `F` / `F11` key: enter or exit fullscreen.
- Speaker button or `M` key: turn background music on or off.
- Replay button or `R` key: restart the intro, camera path, and audio from the beginning.
- `Escape`: close the hidden message overlay.

Mobile:

- The `F11` key label is hidden on mobile and touch screens. Only the fullscreen icon and label are shown.
- On browsers that do not allow full-page element fullscreen (such as iPhone Safari), the button shows a short tip to use Share and Add to Home Screen.

## Run locally

This project reads pixel data from `face.png` with `getImageData` and loads Three.js (`0.170.0`) as an ES module from jsDelivr. Opening `index.html` directly with `file://` will trigger browser CORS restrictions, so serve the folder over HTTP.

Step-by-step instructions:

1. Clone the repository (or click Code > Download ZIP on GitHub and extract it):

```bash
git clone https://github.com/kasunchamod076-dev/Kasun-Ascii-Version.git
```

2. Open a terminal inside the project folder:

```bash
cd Kasun-Ascii-Version
```

3. Start a local HTTP server using Python:

```bash
python -m http.server 8000
```

   - On Windows, if `python` is not recognized, run `py -m http.server 8000`.
   - On macOS or Linux, run `python3 -m http.server 8000`.
   - With Node.js instead of Python, run `npx --yes serve .`.
   - In VS Code, you can also right-click `index.html` and select Open with Live Server.

4. Open `http://localhost:8000` in your browser. Wait a couple of seconds for the code scroll intro and portrait animation to play. Click or tap the face to show or hide the message.

5. To stop the server when you are done, press `Ctrl + C` in the terminal.

Optional URL parameters for previewing specific moments:

- `http://localhost:8000/?nointro` - Skip the code scroll intro.
- `http://localhost:8000/?t=18&freeze=1` - Jump straight to the close-up of the eyes.
- `http://localhost:8000/?t=18&freeze=1&secret=1` - Show the close-up with the message open.

## Fork and build your own version

You are welcome to fork this repository, swap in your own portrait and text, and publish your own version. All rendering logic stays inside `index.html`, so there is no build step or package install required.

To customize it:

1. Replace `face.png` with a front-facing black-and-white portrait on a plain black background.
2. Replace `music.mp3` with your own short looping audio file (or remove the `<audio>` source if you want a silent page). Update the `?v=` query parameter if you overwrite a deployed file so browsers load the new copy.
3. Change the digits used across the portrait by editing `BIRTHDAY` near the top of the module script in `index.html`. You can use any date, number, or short sequence of characters.
4. Change the hidden text by editing `SECRET_LINES` right below `BIRTHDAY`.
5. Update the eye, iris, brow, and nose coordinates (`EYE`, `OTHER_EYE`, `OPEN`, `OPEN2`, `BROWS`, `BROW_Y`, and `NOSE`) to match pixel positions in your own `face.png`. Those coordinates use the original image pixel dimensions through the `U(x, y)` helper.
6. Adjust `DIGIT_PX` if you want larger or denser digits in the opening shot.
7. Update `INTRO_DUR` or remove the `#codeIntro` block if you want the portrait to appear immediately without the scrolling code intro.

Ideas for variations:

- Swap numeric digits for initials, a word, or binary (`0` and `1`) by changing the `BIRTHDAY` array.
- Tint the output color in the fragment shader instead of pure black and white.
- Add a timed blink by placing a timestamp in seconds inside the `BLINKS` array (for example `[18.5]`).
- Host your forked copy for free on GitHub Pages, Netlify, or Cloudflare Pages. Since the site only uses static files, upload `index.html`, `face.png`, and `music.mp3` in the site root directory.

## Tech used

- HTML5 and CSS3 (`100dvh` layout, responsive PC/mobile controls)
- JavaScript (ES modules)
- Three.js `0.170.0` (loaded via CDN import map)
- Custom WebGL vertex and fragment shaders (GLSL)
- HTML5 Audio API

## Notes

- Because Three.js loads from `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js`, an internet connection is needed the first time the page runs unless you download Three.js locally and update the import map.
- Modern browsers may block unmuted audio or automatic fullscreen until the visitor interacts with the page.
- `face.png` and `music.mp3` in this repository are part of this personal version. If you fork the project, replace them with your own image and audio.

## Author

Kasun Chamod
GitHub: https://github.com/kasunchamod076-dev
Live demo: https://kasun-chamod.netlify.app
