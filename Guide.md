# How to Extract Your XISO / Redump ISO

To boot the game, you must extract the raw files (`default.xbe` and game folders) from your Xbox `.iso` image into `/storage/emulated/0/ShaolinMonks/`.

You can do this directly on your Android phone (no PC required) or on a computer.

---

## Option 1: Extract Directly on Android (Using Pydroid 3)

### 1. Grant Storage Permissions (Important!)
Before running the script, Android 10+ requires full storage access so Python can read your `Download` folder and write to `ShaolinMonks`:
1. Open your phone's **Settings** -> **Apps** -> **Pydroid 3** -> **Permissions** (or **All files access**).
2. Enable **Allow management of all files** (`MANAGE_EXTERNAL_STORAGE`).
*(Without this permission, the script will fail with a `PermissionError`.)*

### 2. Run the Extractor Script
1. Place your `.iso` file inside your `Download` folder.
2. Open **Pydroid 3** and paste the following Python script.
3. Update `ISO_PATH` with the exact filename of your `.iso`, then tap the **Play (▶)** button:

```python
import os
import struct

ISO_PATH = "/storage/emulated/0/Download/your_game.iso"  # <-- Change this to your exact file name
OUT_DIR = "/storage/emulated/0/ShaolinMonks"

MAGIC = b"MICROSOFT*XBOX*MEDIA"
OFFSETS = [0, 0x18300000, 0x0FD90000]  # Supports both XISO and Redump formats

with open(ISO_PATH, "rb") as f:
    base = None
    for off in OFFSETS:
        f.seek(off + 32 * 2048)
        if f.read(20) == MAGIC:
            base = off
            break
    if base is None:
        raise RuntimeError("Unrecognized Xbox ISO format!")

    f.seek(base + 32 * 2048 + 20)
    root_sector, root_size = struct.unpack("<II", f.read(8))

    def extract_dir(sector, size, path):
        os.makedirs(path, exist_ok=True)
        f.seek(base + sector * 2048)
        data = f.read(size)
        stack = [0]
        visited = set()
        while stack:
            pos = stack.pop()
            if pos in visited or pos * 4 + 14 > len(data):
                continue
            visited.add(pos)
            off = pos * 4
            left, right, f_sec, f_size, attr, name_len = struct.unpack("<HHIIBB", data[off:off+14])
            if left and left != 0xFFFF:
                stack.append(left)
            if right and right != 0xFFFF:
                stack.append(right)
            name = data[off+14:off+14+name_len].decode("latin-1", errors="ignore")
            if not name:
                continue
            full_path = os.path.join(path, name)
            if attr & 0x10:
                extract_dir(f_sec, f_size, full_path)
            else:
                print("Extracting:", name)
                f.seek(base + f_sec * 2048)
                with open(full_path, "wb") as out:
                    rem = f_size
                    while rem > 0:
                        chunk = f.read(min(rem, 4 * 1024 * 1024))
                        if not chunk:
                            break
                        out.write(chunk)
                        rem -= len(chunk)

    extract_dir(root_sector, root_size, OUT_DIR)
    print("SUCCESS! Extracted to:", OUT_DIR)
```

4. Wait until you see `SUCCESS! Extracted to: /storage/emulated/0/ShaolinMonks`. You can now delete the `.iso` file to save space and launch the game!

---

## Option 2: Extract on PC (Using `extract-xiso`)

If you prefer extracting on a computer before transferring to your phone:

1. Download **`extract-xiso`** for Windows, Linux, or macOS.
2. Open a terminal/command prompt in the folder containing your `.iso` and run:
   ```bash
   extract-xiso -x "Mortal Kombat - Shaolin Monks.iso"
   ```
3. Copy the extracted folder's contents (`default.xbe` and all subfolders) to `/storage/emulated/0/ShaolinMonks/` on your Android device.
