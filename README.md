# Orbital Unit C-07

A short cinematic in the browser. A research ship drifts by a black hole in a supernova storm. Inside, a lone astronomer.

**Play it: https://lejrimostfa.github.io/orbital-unit-c07/**

## How to watch

- Open the link in a recent Chrome or Edge on a computer. It uses WebGPU.
- Click Start. Turn the sound on.
- The film lasts about 80 seconds. Loading takes a few seconds while the shaders compile.

## After the film

The ship is free to walk.

- WASD: move
- Mouse: look
- Shift: run
- C: crouch
- Space: jump
- Enter: replay the film

## Options

Add these to the address.

- `?explore` skips the film and starts the walk.
- `?fps` shows the frame rate.
- `?webgl` uses WebGL2 if WebGPU is not available.
- `?lang=ar` shows the ship's texts in Arabic and Chinese.

## Made with

- [three.js](https://threejs.org) with WebGPU and TSL.
- [Infinitex](https://github.com/lejrimostfa/infinitex) for every matter of the ship, in pixel art mode.
- [RocketSplatter](https://github.com/lejrimostfa/RocketSplatter) for the helmet camera and the free walk.
- Blender for the ship, built by code.
- WebAudio for the sound, all synthesized.

This repository holds the built game only.
