# 🎄 Draw Your Tree ✨

A small web toy: draw a glowing green pixel Christmas tree with just your fingertip. 🎁

<p align="center">
  <img src="images/preview.jpg" alt="Draw Your Tree preview" height="440">
  <img src="images/demo.gif" alt="Growing the tree with a fingertip" height="440">
</p>

**Try it:** https://drawyourtree.jdworkroom.workers.dev

- Tap START, then show your index finger to the front camera. The snowy floor spreads and the tree begins to grow from the bottom.
- The farther your fingertip is from the centre, the wider the tree grows. It builds in about 10 seconds.
- When the star lights up, make a fist to decorate the tree. Make a fist and open it to drop presents.
- Make a fist and open it again to start over.

The camera image is never shown, stored or sent anywhere. Hand tracking runs fully in your browser.

## Built with

- Claude (vibe coding)
- [three.js](https://threejs.org) for the 3D pixel dots
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) for fingertip tracking
- Web Audio for the sounds
- A single `index.html`, hosted on Cloudflare

## Run it

Open `index.html` over HTTPS (the camera needs a secure origin), or serve it locally with `npx serve` and open `localhost`.
