## Cannot Download Assets?

Those get downloaded first, 

the error must be related to network or something like this

if the issue persist, then:
- Ensure no `Libretro` folder at `LocalState`
- Unload the extension
- Download the attached file
- Move it to `LocalState`
- Extract the file

**Attached File:** [Libretro.zip](https://github.com/user-attachments/files/24336950/Libretro.zip)

Below short video explain how to do that

https://github.com/user-attachments/assets/9b79733b-fbf9-457a-be41-b4911e7ce2f5

---

## FPS Drop

When emulation speed drop for no reason, send the whole app to the background then bring it back (do this multiple times)

## Timing

The emulation set to be precise for core timing/FPS, this options available in the general settings or in-game settings

when you turn that off, the UI will keep render at 60FPS and don't wait or throttle to respect core frames.. 

this may prevent UI slow down and increase FPS.. but always better to keep it on if no issues.

---

## Cursor Touch
If you noticed that while navigating with cursor it invoke press/click and cause things to be dragged

this simply because the touch designed to do that, when you want just to move without actions, use the empty/black area

when you want to interact then use the render/output area