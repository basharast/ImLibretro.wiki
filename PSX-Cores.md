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