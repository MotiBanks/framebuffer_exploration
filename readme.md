# My Frame Buffer Exploration

Hi, this repo is a documentation of my hands-on journey to understanding frame buffers through experimentation and observation.

---

## What is a Frame Buffer ?

A frame buffer is like a **hidden canvas** where your device draws everything **before** displaying it on screen. Things are not drawn directly on your screen - they go to this buffer first, then get displayed as complete frames.


---

## Android Frame Buffer Experiments (ADB)

Using **Android Debug Bridge** to tamper with display properties and understand what happens.

### My Test Device Specs

|Property|Value|
|---|---|
|Screen Resolution|720 × 1612 pixels|
|Pixel Density|320 DPI|

---

## Experiment 1: Tampering with Density

### What I Changed

|Density|Observation|
|---|---|
|200|Everything became small|
|150|Everything became tiny, even navigation buttons|
|500|Everything became huge|
|Reset|Back to normal|

### Key Findings

- At **150 density**, Telegram opened a side panel like desktop mode
- Phone app also looked like desktop version
- **Home page icons were NOT affected** at any density
- Only content **inside apps** changed size

### Real World Connection

This is what phone companies do behind the scenes. After software upgrades, sometimes the dropdown menu for brightness and volume looks slightly different in size. They tweak the density.

---

## Experiment 2: Tampering with Screen Resolution

### What I Changed

|Resolution|Observation|
|---|---|
|600 x 800|Black bars appeared above and below, tiny usable screen|
|1080 x 2400|Everything appeared tiny including text|

### Key Finding

**Resolution affects EVERYTHING** including home page icons and app names.

| Setting    | Affects Home Page | Affects Inside Apps |
| ---------- | ----------------- | ------------------- |
| Density    | ❌ No              | ✅ Yes               |
| Resolution | ✅ Yes             | ✅ Yes               |

---

## Experiment 3: Tampering with Rotation

Used ADB to switch between:

- **0** - Normal portrait
- **1** - Landscape left
- **2** - Upside down
- **3** - Landscape right

### Key Finding

ADB **bypasses** the system auto-rotate toggle. I could rotate my screen while auto-rotate was turned OFF in settings.

---

## Experiment 4: Tampering with Brightness

### Observations

- I could see the brightness bar moving in real-time as I adjusted via ADB
- Drastic visible changes only when going **completely dim**, **completely bright**, or **mid-way**
- Small incremental changes barely visible
- Brightness appeared **capped** - going beyond a certain value did nothing

---

## Experiment 5: Light Mode / Dark Mode

### Observations

- When switching, all apps go **blank for a few seconds** then return
- Not all apps switched themes - some apps like Telegram have their **own built-in theme control** that overrides the system setting

---

## Experiment 6: Animation Speed

|Speed|Observation|
|---|---|
|5.0|App loading animations move super slowly|
|1.0 (default)|Normal speed|
|0|So fast that a **black screen flashes** before app fully loads|

### Key Finding

The black screen was always there. Animations just **hide the loading time** with pretty effects. At 0, you see the raw reality.

---

## Experiment 7: Screen Timeout

- Set to **5000ms** - screen turned off after 5 seconds
- When adjusting from phone settings, the terminal value **stayed in sync**
- ADB and system settings talk to the same place

---

## Experiment 8: Overdraw (GPU Waste Visualization)



```
adb shell setprop debug.hwui.overdraw show
```

### What I Saw

|Color|Meaning|Where I Saw It|
|---|---|---|
|Blue|2x overdraw|Videos|
|Green|3x overdraw|Gallery thumbnails|
|Pink|4x overdraw|Various UI elements|
|Red|5x+ overdraw|Full photos when opened|

### Observations

- Saw a **line split in center** when opening Pinterest
- Saw a **line across top** when opening Gmail (where status bar meets app)
- Screenshots of red areas looked **brown** (debug overlay mixed with content)
- **Keyboard was NOT affected** - Gboard runs separately and is well optimized
- Videos looked **blurry with blue tint**
- Gallery photos appeared **faint green** while scrolling
- When clicking a photo, part appeared normal then **quickly turned red**
- After reset, it **took a while** for everything to return to normal

### Key Finding

My phone looks simple on the surface but underneath the **GPU draws many invisible layers** stacked on top of each other. The colors showed the hidden reality.

---

## Experiment 9: Screen Tearing (No VSync)


```
adb shell setprop debug.sf.novsync 1
```

### Observations

- Device showed **"too hot" notification** when trying to open games
- Telegram messages **took time to load**
- Playing video showed **flash of cracking**
- YouTube video on 1080p kept **pausing and buffering**
- Left a video playing, came back and it had **frozen** (audio continued but display hung)

### What VSync Does

VSync ensures frames display **completely** before showing the next one. Without it, you see half of one frame and half of another - this is **screen tearing**.

---

## Experiment 10: Kill Hardware Acceleration


```
adb shell setprop debug.sf.hw 0
```

### App Loading Times (Without GPU)

|App|Time to Load|
|---|---|
|Discord|12 seconds|
|Google Files|4 seconds|
|Claude|6 seconds|
|Telegram|15 seconds|
|Phone Book|4 seconds|

### Key Finding

Without GPU acceleration, everything relies on **CPU for drawing** - much slower but still functional.

---

## Experiment 11: Inverted Frame Buffer



```
adb shell settings put secure accessibility_display_inversion_enabled 1
```

### Observations

- Bypasses the dark mode toggle - all **black becomes white** and vice versa
- Gallery completely inverted - bright sky became dark like storm clouds
- White areas had a **strange glow** to them
- **Screenshot trick:** When I took screenshots while inverted, they appeared normal after disabling inversion
- Had to use **another phone** to photograph the inverted screen to preserve the effect

### Key Finding

The system stores the **original data** - inversion is just a display filter, not actual data modification.

---

## Experiment 12: Broken Color Channels



```
adb shell settings put secure accessibility_display_daltonizer_enabled 1
```

> **Daltonizer** is named after John Dalton, the scientist who first studied color blindness.

### Color Mode Values

|Value|Mode|Description|
|---|---|---|
|0|Monochromacy|Greyscale (Black and White)|
|11|Protanomaly|Red-Green deficiency (Red weak)|
|12|Deuteranomaly|Red-Green deficiency (Green weak)|
|13|Tritanomaly|Blue-Yellow deficiency|

### Greyscale (0) Observations

- Looks like **Bedtime mode**
- Everything loses color - plain black and white
- Using my phone camera as a mirror, another device captured the **grayscale selfie**
- Realized this is where **Snapchat grayscale filters** come from

### Red Channel Broken (11) Observations

- All red colors just **faded**
- Red became like a powder - between pink and red

### Green Channel Broken (12) Observations

- Red appears **muddy** (almost orange/brown)
- Green itself appears **harsh and faint**
- Deep green appears more **lime pale green**
- Yellow was **barely affected** - stayed yellow

### Blue Channel Broken (13) Observations

- Blue just **fades away**
- Green app logos **pop more** - appear deeper and darker
- Yellow fades to **faint orange**
- Some yellow (like Snapchat logo) becomes **lime green**
- Some yellow appears **slightly brownish**

---

## Experiment 13: Dirty Regions Visible


```
adb shell setprop debug.hwui.show_dirty_regions true
```

### Observations

- **Red flashing** when opening WhatsApp
- Red highlighting areas as content updates
- Sometimes **top half red**, bottom half normal
- Constant flashing as screen redraws
- **Telegram was NOT affected** - no red flashing at all

### Key Finding

This shows exactly **which parts of the screen** are being redrawn each frame. Efficient apps redraw less.

---

## Key Takeaways

|What I Learned|Why It Matters|
|---|---|
|Frame buffer is a hidden canvas|Everything is drawn there first before display|
|Attackers can read frame buffer memory|Security risk for sensitive data|
|Density only affects inside apps|Resolution affects everything|
|Animations hide loading time|Black screen is always there|
|GPU does heavy lifting|Without it, phone becomes slow|
|Screen draws many invisible layers|Overdraw shows the hidden reality|
|Some apps are well optimized|Gboard and Telegram handled debug modes well|

---

## Going Deeper: Security & Technical Details


## Security Implications

It is possible to reverse engineer a live frame buffer to get information 
about someone's computer, read text, and see private data.

### How Attackers Can Exploit This

| Attack Type | Description |
|-------------|-------------|
| Screen Capture Malware | Reads frame buffer memory directly |
| Frame Buffer Injection | Writes malicious content into buffer |
| Memory Scraping | Extracts raw pixel data |

### What Makes This Possible

- **Stride** - How many bytes per row
- **Bytes Per Pixel** - Memory used per pixel
- **Memory Address Formula** - Exact location of any pixel

### The Address Formula

offset = (y * stride) + (x * bytes_per_pixel)

This is exactly where frame buffer attacks happen.


---

## What Appreciating My Frame Buffer Taught Me

Breaking things helped me understand what I have. A working frame buffer means:

- ✅ No screen tearing
- ✅ Fast GPU rendering
- ✅ Proper colors
- ✅ Smooth animations
- ✅ Correct resolution display

_Without it, everything falls apart_
