# Trace Cam

A mobile-first camera lucida / tracing overlay. It shows a live camera feed fullscreen and lets you place a photo from your device on top of it, so you can line it up with paper and trace by looking through your phone screen.

## Use
1. Open the site over HTTPS (for example, GitHub Pages).
2. Allow camera access when prompted. If the browser blocks the automatic prompt, tap **Enable camera**.
3. Tap **Choose photo** and select an image from Photos / Gallery.
4. Drag the image to position it. Drag the lower-right handle to resize; drag the top handle to rotate.
5. Adjust image opacity so the paper underneath remains visible.
6. Use Fit, Rotate, Flip, or remove as needed. Switch between front and rear cameras with the top-right button.

## Notes
- Designed for a phone propped above paper, acting as a camera lucida. Keep the phone steady and look at the screen while tracing.
- The photo overlay is screen-space only; it does not detect or track the physical paper or surface.
- Camera and selected image are processed locally in the browser. Nothing is uploaded to a server.
- Camera access requires HTTPS (or localhost) and browser permission.
- Best used with the rear camera, a stable phone support, and screen brightness high enough to see the guide.

## Run locally
Serve this folder from localhost, or deploy it as a static site. Opening the HTML as a `file://` URL may prevent camera access.
