# AR Sketch

A mobile-first, browser-based camera drawing overlay. Built with vanilla HTML, CSS and JavaScript.

## Run it

Open the site over HTTPS (or localhost) and tap **Enable camera**. Camera access requires browser permission. GitHub Pages works well for hosting this static app.

## Controls

- **Draw** — sketch on top of the live camera preview.
- **Move** — reposition the complete sketch (unlock the layer first).
- **Eraser** — erase strokes.
- **Brush size / Ink opacity** — tune your line.
- **Undo / Redo / Clear** — manage your sketch.
- **Grid / Flip** — optional composition grid and mirrored preview.
- **Export PNG** — downloads the transparent drawing layer.

## Current scope

This is a 2D screen-space camera overlay, not full world-anchored AR. The drawing does not stay attached to physical surfaces as the camera moves. Camera frames are not included in exported PNGs; only the transparent sketch is exported.

## Privacy

The camera stream is requested only after the user taps Enable camera. Video is displayed locally and is not uploaded by this app.