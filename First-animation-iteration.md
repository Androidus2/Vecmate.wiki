# Description

The second version of our program is done. It contains the first animation tools, that being a timeline with multiple frames which the user can play to see motion.

# New features

- Pixel export resolution
    - The user can now select a resolution to export as when exporting the current frame as a pixel-based format (PNG or JPEG)
- Selection tool
    - The selection tool allows the user to select an arbitrary number of elements from the frame
    - Once a selection is made, the user can move it, rotate it, scale it or delete it
    - With a selection made, the user can copy, cut or paste to / from the clipboard
- Undo / Redo
    - Undo (Ctrl + Z) allows the user to go back to previous moments in time in order to solve mistakes
    - Redo (Ctrl + Y) allows the user to travel back to before using Undo
    - Implemented using Qt's interfaces, which allows for scalability
    - Also has buttons and a menu bar
    - Contains a debug screen with the stack information
- Scene view manipulation
    - The user can zoom in or out with the mouse wheel
    - The user can pan around the scene using the middle mouse button (but only inside the scene's bounds)
- Global timeline
    - The program offers a global timeline allowing the user to make frame by frame animations
    - Implemented as a list of frames
    - The user can set a framerate and play their animation to simulate motion
    - The user can very easily add or delete frames
- Onion skin
    - Onion skin shows the most recent frames and the next frame, allowing the user to know what should be drawn on the current frame

# Other changes:

- Refactors
    - There have been major refactors compared to the previous version, allowing for much better scalability
- Bug fixes
    - Many bugs (both old and new) have been fixed, giving the user a better experience
