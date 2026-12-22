# Draft Neck Mod (Fabric — Minecraft 26.4.1)

A lightweight Minecraft Java Edition Fabric mod: if you go to sleep without closing all doors and windows (or with an opening to the sky/outside), you wake up sick with a stiff neck and **`ААА бляяя, ЩЕЮ ЗАЩЕМИЛО`** flashes across the center of your screen.

## Features
- **Draft detection:** Bounded 3D flood-fill starting above your bed when you wake up in the morning. Closed doors, trapdoors, fence gates, glass/panes, and solid blocks stop the wind; open doors/trapdoors/fence gates or holes to the sky/outside trigger the debuff.
- **Stiff neck debuff:** Applies Slowness II, Mining Fatigue II, Weakness I (10 min), and brief Nausea (6 s).
- **Cure item (`бля похуй го доту`):** Right-click to immediately clear the stiff neck debuff. Craftable with **1 Paper + 1 Red Dye** (shapeless), found in the Tools & Utilities creative tab, or via `/give @s draftneck:go_dota`.
- **Natural recovery:** Sleep through the night in a properly sealed house to clear the debuff automatically.

## Build the `.jar` with GitHub Actions (No Local Setup)
1. Upload the contents of this folder to the root of a GitHub repository (make sure `.github/workflows/build.yml` is included).
2. Go to the **Actions** tab and wait for the **Build Mod** workflow to finish (or click **Run workflow**).
3. Download the **`draftneck-mod-jar`** artifact, unzip it, and drop `draftneck-1.0.0.jar` into your `.minecraft/mods` folder.

## Requirements to Run
- **Minecraft Java Edition 26.4.1**
- **Fabric Loader 0.20.1+**
- **Fabric API (`0.170.0+26.4.1`)** placed alongside this mod in `.minecraft/mods`

## Local Build (Optional)
Requires **Java 25 JDK** and **Gradle 9.4+**:
```bash
gradle build
```
Compiled output: `build/libs/draftneck-1.0.0.jar`
