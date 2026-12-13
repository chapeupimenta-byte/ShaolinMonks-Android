# Mortal Kombat: Shaolin Monks (ARMv7a / 32-bit Backport)

An `armeabi-v7a` (`armv8l`) backport of the original **Mortal Kombat: Shaolin Monks** Android (`ARM64`) port by [Rangga Casper](https://github.com).

## Requirements
* **OS:** Android 10 or newer (`arm32` / `armeabi-v7a` ABI)
* **Graphics:** Vulkan 1.1 support
* **Memory:** At least 4 GB of RAM

## How to Set Up the Game Files
1. Extract your own **Mortal Kombat: Shaolin Monks** `.xiso` / `.iso` image *(no game files are provided in this repository)*.
2. Move the extracted contents (including `default.xbe` and all game folders) into:
   ```text
   /storage/emulated/0/ShaolinMonks/
   ```
> **Note:** Placing the raw `.iso` file directly into the folder will result in a black screen and the game will not boot. See [`GUIDE.md`](./GUIDE.md) for instructions on how to extract the XISO directly on Android or PC.

## Performance & Tips
* **Tested Device:** Samsung Galaxy A13 (Exynos 850) — runs smoothly around **27–42 FPS**, matching the original `arm64` port's framerate.
* **Frame Skip:** If you experience FPS drops in heavier areas, enabling **Frame Skip** in the settings is recommended.

## Credits & Disclaimer
* **Original Android Port:** [Rangga Casper](https://github.com)
* **32-bit Memory Paging & Backport:** byte 64
* *Mortal Kombat: Shaolin Monks* and all related assets are trademarks of Warner Bros. Entertainment Inc. / Midway Games. This is an unofficial fan project and is **not** affiliated with or endorsed by them.







