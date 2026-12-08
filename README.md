# Moment Finder for Premiere Pro

**AI that finds the key moments in your wedding footage and builds the bins for you.**

Moment Finder is a free Premiere Pro plugin by Akhilesh Jonnala. Scan your timeline, the clips you select, or the whole project, and it finds:

Bride & groom smiles · Happy moments around them · Haldi · Mehendi · Varamala · Jeelakarra Bellam · Mangalsutra (Taali) · Talambralu · Ring exchange · Cake cutting

After a scan you get:

- a **Key Moments** bin with a colour-coded sub-bin for each moment, filled with subclips trimmed to the moment
- colour-coded **markers** on your timeline
- an optional **Selects** sequence with every moment in story order (your original timeline is never changed)

Your footage never leaves your Mac. The AI runs locally in the free **Moment Finder Scanner** app.

![Moment Finder in Premiere Pro](screenshot-premiere.jpg)

**[⬇ Download Moment Finder Scanner for Mac](../../releases/latest)**

---

## What you need

- A Mac with **Apple silicon** (M1, M2, M3, M4 or newer). Intel Macs and Windows are not supported yet.
- **macOS 12** Monterey or newer
- **Premiere Pro 25.6** or newer
- About **4 GB** of free disk space
- An internet connection for the first setup

---

## Install (about 10 minutes, once)

### Step 1: Install the plugin

1. Open the **Creative Cloud** desktop app.
2. Go to **Stock & Marketplace → Plugins** and search for **Moment Finder**.
3. Click **Get** (it's free). Creative Cloud installs it into Premiere Pro.

### Step 2: Install the Scanner app

1. Download **Moment-Finder-Scanner-1.0.0.zip** from the [latest release](../../releases/latest).
2. Double-click the zip to unzip it.
3. Drag **Moment Finder Scanner** into your **Applications** folder.

### Step 3: Open the Scanner app for the first time

The app isn't notarized by Apple yet, so macOS asks you to confirm it once:

1. Double-click **Moment Finder Scanner** in Applications. macOS says it can't check the app. Click **Done** (or **Cancel**).
2. Open **System Settings → Privacy & Security**, scroll down, and next to *"Moment Finder Scanner" was blocked* click **Open Anyway**. Enter your Mac password, then click **Open Anyway** again.

   On macOS 14 or older you can instead **right-click** the app, choose **Open**, then click **Open**.

### Step 4: Let it set itself up (first time only)

A small window shows the progress. The first launch downloads what the AI needs (about 1.5 GB) and takes **5 to 15 minutes**. When it says **Ready**, you can close the window. The app keeps running in the **menu bar** (look for the Moment Finder icon at the top right of your screen).

### Step 5: Scan in Premiere Pro

1. In Premiere Pro, choose **Window → UXP Plugins → Moment Finder**.
2. The panel shows a green dot and **Scanner ready**.
3. Open your timeline, tick the moments you want, choose how picky (Strict / Normal / Find more), and click **Scan timeline**.
4. When it's done, open the **Key Moments** bin and the new **Selects** sequence.

![The Moment Finder panel after a scan](screenshot-panel.jpg)

---

## Every time you edit

Open **Moment Finder Scanner** before you scan. To have it start by itself, click the Moment Finder icon in the menu bar and choose **Open at Login**.

## Troubleshooting

| What you see | What to do |
|---|---|
| Panel says **Scanner not running** | Open Moment Finder Scanner from Applications and wait for **Ready**. |
| Setup stopped with an error | Click the Moment Finder icon in the menu bar → **Show Log**. Check your internet, then quit and reopen the app. It continues where it left off. |
| "This Mac isn't Apple silicon" | Moment Finder needs an M1 or newer Mac. |
| Moment Finder is missing from Window → UXP Plugins | Make sure Premiere Pro is 25.6 or newer, check the plugin is installed in the Creative Cloud app under **Stock & Marketplace → Plugins → Manage plugins**, then restart Premiere Pro. |
| A scan finds too few moments | Set **How picky** to **Find more** and scan again. Re-scans are fast because results are cached. |

## Uninstall

1. Click the Moment Finder icon in the menu bar → **Quit Moment Finder Scanner**.
2. Delete **Moment Finder Scanner** from Applications.
3. To free the disk space, delete these folders:
   - `~/Library/Application Support/Moment Finder Scanner`
   - `~/.moment-finder`
4. Remove the plugin in the Creative Cloud app under **Stock & Marketplace → Plugins → Manage plugins**.

## Privacy

Moment Finder Scanner only listens on your own Mac (127.0.0.1). It reads your footage locally and never uploads it. It uses the internet only during first setup, to download Python, the AI libraries and the open-source CLIP model.

---

Made by **Akhilesh Jonnala**, a wedding film editor with 10 years in the wedding industry.
Questions or problems: akhileshjonnala661@gmail.com
