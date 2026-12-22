# RVT to NWD — Revit add-in

Batch-export Revit models (RVT) to Navisworks NWC files and combine them into NWD files — without opening each model by hand.
Works with **Revit 2022 – 2027**. By **Triple S**.

## Download
Download **RVT_to_NWD_V.04.zip** (latest version: V.04) from this repository.

## Video guides
- 📺 **How to install** (step by step, incl. the free .NET 10 SDK): https://youtu.be/G6gZSmLL3XI
- ▶️ **How to use it** – Revit to Navisworks NWD in one click: https://youtu.be/NDwIv3QZO98

## Requirement: Microsoft .NET 10 SDK (free) — installed automatically
The add-in is built on your PC so it matches your Revit version exactly. This needs the free **Microsoft .NET 10 SDK**.
**You don't need to download it yourself:** `BUILD_AND_INSTALL.bat` checks for it, and if it's missing it asks:

```
Install it now [Y,N]?
```

Press **Y**. It downloads (about 200 MB) and installs automatically; Windows may ask for permission once.
If the automatic install isn't possible, the .bat opens the download page: install **".NET SDK 10.0 – Windows x64"** and run the .bat again.

- It installs **next to** any .NET you already have and changes nothing else.
- It's needed **only once**; if it's already installed, this step is skipped.
- The .NET 10 SDK builds for every Revit version from 2022 to 2027.

## Install
1. Unzip **RVT_to_NWD_V.04.zip** into a new folder and **close Revit**.
2. Double-click **`BUILD_AND_INSTALL.bat`** (press **Y** if it asks to install the .NET 10 SDK).
   It builds and installs the add-in for every Revit 2022–2027 on the PC and lists the results at the end.
3. Start Revit and choose **"Always Load"** when asked about the add-in.
4. The button is on Revit's **Add-Ins** tab → **RVT to NWD**.

Revit 2022–2024 also download a small Microsoft package the first time (internet needed).
To remove the add-in, close Revit and run `UNINSTALL.bat`.

## What it does
- Export many RVT files to NWC in one go. You don't need to open the models, and you can include subfolders.
- Export settings like the Navisworks Options Editor (including linked files); your settings are remembered.
- Choose the 3D view to export by name: `Navis` finds a view whose name contains it, `"Navis"` (in quotes) only the exact name.
- Hide categories you don't need, to make export faster.
- Group NWC files and create one NWD per group, with its own name and folder. NWD creation runs while the NWC export is still going.
- Add NWC files made by other tools, and optionally delete the NWCs after the NWD is made.

Full instructions are in `README.txt` inside the zip.

## What's new
**V.04**
- 3D view box: type `Navis` to use a 3D view whose name **contains** "Navis" (an exact name is preferred; if several match, the shortest name is used and noted in the log). Type `"Navis"` in quotes to use **only** a view named exactly Navis. Several names can be separated by commas.
- Cleaner install window: build messages go to a log file and are shown only if a build really fails. (Before, newer Revit 2025 showed 2 red errors from the first .NET 8 try even though the install then succeeded.)

**V.03**
- Works with Revit 2022 – 2027 (Revit 2027 added).
- Fixes the build failure on newer Revit 2025 updates (API 25.5), which are built on .NET 10.
- `BUILD_AND_INSTALL.bat` checks for the free Microsoft .NET 10 SDK and installs it if you press **Y** (~200 MB, only once, next to any .NET you already have).
- Revit 2025/2026: builds with .NET 8 first; if that Revit is built on .NET 10, it automatically builds with .NET 10 instead.
