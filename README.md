# Used Laptop Checker

A free, single-page web app for testing a second-hand laptop before you buy it. Open it **on the laptop you're checking** and go through each tab. It has 104 checks, and the report gives a verdict (walk away / negotiate / looks good) based on what failed.

## What it tests

**Automatic / interactive tests**
- System info: OS, CPU threads, GPU name, screen resolution, HDR, touch, live battery level/charging
- Fake or renamed parts: reads the GPU's hardware ID and names the real chip from a built-in GPU list, then flags it if Windows' name or the ad claims a different GPU; also compares the CPU thread count with the advertised CPU, plus BIOS, CPU-Z/GPU-Z, Device Manager ID, startup-rename and fake-SSD checks
- Screen test: full-screen colors, backlight bleed, gradients, checkerboard, stuck-pixel flasher, lid-flex flicker, viewing angles
- Refresh rate: measures the real Hz, plus a motion smoothness test
- Keyboard: on-screen layout that lights up each key, key rollover (how many keys register at once) and key chatter (double-firing) detection
- Touchpad: tracking canvas, left/right/middle/double click, scroll, pinch zoom, touchscreen multi-touch count
- Speakers: left/right/both tones and a bass→treble rattle sweep
- Microphone: level meter plus 5-second record and playback
- Webcam: live preview with resolution and fps, plus a list of every camera, mic and speaker the system reports
- CPU stress: uses all threads, with a throttling (score drop) indicator
- GPU stress: WebGL shader load with an FPS counter and fullscreen mode
- CPU + GPU combined stress (worst-case heat and power)
- Expected performance: shows the typical Cinebench R23 and 3DMark Time Spy scores for the detected GPU and advertised CPU (averages from notebookcheck.net reviews), and rates your scores as normal, a bit low or too low
- RAM test: fills memory with patterns and verifies it twice (normal + inverted)
- Drive test: writes, reads back and verifies a temporary file, with rough write/read speeds
- Battery drain test: measures %/hour on battery and estimates full runtime
- Sleep & wake detector: confirms the laptop sleeps when the lid closes and resumes properly

**Manual checklists** (with step-by-step instructions and copyable commands)
- Body & physical: hinges, screws, swollen battery, liquid damage, lid/deck flex, charger
- Opened or repaired?: screw and seam marks, rubber feet, warranty seals, replaced motherboard (blank BIOS serial), added RAM, swapped SSD, aftermarket battery, replaced screen, with ASUS-specific notes
- Specs & health: CPU/RAM/GPU/storage verification, SSD health and wear (CrystalDiskInfo or PowerShell), temps, brand hardware diagnostics, crash/blue-screen history, BIOS lock
- Battery: `powercfg /batteryreport`, macOS battery health, cycle count, unplug test
- Ports & wireless: USB-A/C, HDMI, LAN, SD, Wi-Fi, Bluetooth, DC jack
- Software & locks: Windows/Office activation, edition and install date, TPM 2.0 / Secure Boot, company management (MDM), Apple Activation Lock, BitLocker
- Warranty & papers: serial number commands, warranty lookup links for 12 brands, receipt checks

**Report**: verdict, deal-breakers highlighted, pass/fail summary, problems list, negotiation calculator (suggested deduction per defect, opening offer, max price, ready-to-send message), print/save as PDF, copy as text. You can mark every item, or only mark failures and let everything else count as OK.

Everything runs in the browser, and results are saved in localStorage. There is no backend and no data leaves the device.

## Deploy

It's one static `index.html` with no build step.

### Vercel
1. Push this folder to a GitHub repo.
2. Go to vercel.com → **Add New → Project** → import the repo.
3. Framework preset: **Other**. Leave the build command empty and keep the output directory as the root.
4. Click **Deploy**.

### GitHub Pages
Go to repo **Settings → Pages**. Under Source pick **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.

### Run locally
Just open `index.html`. Camera, mic and the drive test need `https://` or `localhost`, so for those run `npx serve .` or `python -m http.server`.

## Browser support
Chrome or Edge is recommended. Firefox and Safari work, but they don't show the battery readout (so no drain test), may hide the GPU name, and don't list speakers.

## GPU ID data
`gpu-ids.js` holds the NVIDIA, AMD and Intel graphics entries from [The PCI ID Repository](https://pci-ids.ucw.cz/), used under its GPL-2.0-or-later / BSD-3-Clause license. To refresh it, download `https://pci-ids.ucw.cz/v2.2/pci.ids` and run `python tools/build_gpu_ids.py pci.ids gpu-ids.js`.
