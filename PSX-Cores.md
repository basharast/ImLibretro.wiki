Understanding PCSX-ReARMed Cores
=========

1️⃣ PCSX-ReARMed (Fast)
- 🟢 JIT enabled
- 🟢 Software GPU 
- 🟠 Fast ⚡️
- 🟠 No Upscaler

2️⃣ PCSX-ReARMed [NEON] (Faster)
- 🟢 JIT enabled
- 🟢 NEON GPU
- 🟡 Faster ⚡️⚡️
- 🟢 NEON Upscaler

3️⃣ PCSX-ReARMed [UNAI] (Fastest)
- 🟢 JIT enabled
- 🟢 Optimized GPU 
- 🟢 Fastest ⚡️⚡️⚡️
- 🟠 No Upscaler

🛠 Compatibility
=================
Some games may act in odd way (rare cases),

### W10M
ON W10M turn on Mixed Instructions at the end of core options, DON'T use it on WP8.1.

### WP8.1
ON WP8.1 it's a bit tricky.. before you start the game disable (Recompiler) at options

once game started and passed the part that has issue, re-enable (Recompiler) in-game,

to avoid this issue each time on WP8.1 ensure to save state after the part the has issue.

✨ Upscaler
===============
By default (Dithering & Upscale) are off for better performance, but some devices can easily handle both of them enabled.

Dithering
Options -> Video -> Dithering Pattern

Upscale [NEON]
Options -> GPU Plugin -> Enhanced Resolution

🎮 Content
===============
Avoid full-dump .BIN / CUE (usually much larger).

Use .CHD or .PBP to save storage.

Size examples:

```
+----------------------+----------+----------+
| Game                 | CHD      | BIN      |
+----------------------+----------+----------+
| Need for Speed       | ~400 MB  | ~630 MB  |
| Worms Armageddon     | ~270 MB  | ~530 MB  |
| Silent Hill          | ~290 MB  | ~590 MB  |
| Metal Gear Solid     | ~390 MB  | ~680 MB  |
+----------------------+----------+----------+
```

CHD/PBP can sometimes have minor artifacts, but if they work for you, they're usually the better option.

📚 UNAI Variant
===============

### Downscale
it has nice option called downscale, this helpful for low-end devices, as some games may require higher quality, 
but this option reduce it to the minimum which suppose to help to get more frames and faster gameplay.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/a4c692e4-36ea-4356-8659-eaf7fa64bf62" />

### Skip Frames
If you have serious slow down, the skip frame is very effective but will reduce fps smooth, 
so only use it if you don't have another option.