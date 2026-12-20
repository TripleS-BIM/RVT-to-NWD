# RVT to NWD – free Revit add-in

**Batch export Revit models to Navisworks NWC – and build the NWD files at the same time.**
No Dynamo, no opening models one by one.

## ⬇️ Download

**[Download RVT_to_NWD.zip](https://github.com/TripleS-BIM/RVT-to-NWD/raw/main/RVT_to_NWD.zip)**

Works with **Revit 2022, 2023, 2024, 2025 and 2026**.
NWD groups need **Navisworks Manage or Simulate** on the same PC.

## What it does

- **Pick your RVT files** from a local folder or straight from **Autodesk Construction Cloud (ACC)** through the Autodesk Docs drive (Desktop Connector). Include subfolders, filter by name.
- **Export from your coordination 3D view** – type one or more view names, the first one found in each model is used.
- **Hide heavy categories** – only in a temporary copy, your original RVT files are never changed.
- **NWC settings** like the Navisworks Options Editor, remembered for next time.
- **Models open in the background** with links unloaded, then close without saving. Pop-ups are answered automatically.
- **Export open model** – export the model you have open with one click.
- **NWD groups** – make your groups before exporting; files already in a group turn grey so you see what is left.
- **NWC + NWD in parallel** – each NWD starts building in Navisworks as soon as its NWC files are ready, while Revit keeps exporting the rest (up to 3 NWDs at the same time).
- **Delete the NWC files after their NWD is created** (optional, to the Recycle Bin).
- **Log file** with the time and result of every model.

## Install

1. Download **RVT_to_NWD.zip** and unzip it into a **new** folder.
2. Close Revit and run **BUILD_AND_INSTALL.bat**. It needs the free **.NET 8 SDK** (the installer opens the download page if it is missing) and installs for every Revit 2022–2026 found.
3. Start Revit and click **Always Load**. The button is on the **Add-Ins** tab: **RVT to NWD**.

To remove it, run **UNINSTALL.bat**.

## Filter tips

| Type | Finds |
|---|---|
| `word` | names that contain the word |
| `word1 word2` | names that contain both |
| `!word` | leaves out names with the word |
| `"word"` | the exact name part only |
| `*` `?` | wildcards |

## Also from Triple S

- [Navisworks Coordination Tools](https://github.com/TripleS-BIM/Navisworks-Coordination-Tools) – Element Search, Select by Revit ID, Section Box Fit for Navisworks 2025–2027.

---
Made by **Triple S** · Questions or ideas: tech.sabrisalah@gmail.com
