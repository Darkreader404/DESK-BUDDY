# DESK-BUDDY

A compact hardware device with a display, reacting to hand signs, touch, and voice.

## Offline expression simulator

Open [simulator/index.html](simulator/index.html) in a browser from a local copy of this repository.
No server, installation, or internet connection is needed. Select one of the four expressions, or Tab to the group and use
the arrow keys to switch expressions. The current expression is also shown as text.

This is a display prototype only. It does not access the camera or microphone, send network requests,
or control hardware.

The simulator's content security policy blocks external scripts, styles, assets and connections.
If you edit the inline script or stylesheet, update its SHA-256 hash in the policy; the browser's
DevTools console shows the expected hash when an edited block is blocked.

If the expression controls are unavailable, the preview remains neutral and shows a recovery message.
Enable JavaScript and reload; if the file was edited, verify the inline script hash as described above.
