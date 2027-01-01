# Installation and user guide

[Version française](GUIDE.fr.md) · [Back to the overview](README.md#english) · [Open the app](https://somvangtalbot.github.io/simulateur-tow/)

- [Install](#install)
- [Getting started in five minutes](#getting-started-in-five-minutes)
- [The six tabs](#the-six-tabs)
- [Mouse, touch and keyboard](#mouse-touch-and-keyboard)
- [Common questions](#common-questions)

## Install

### Nothing to install (recommended)

Open https://somvangtalbot.github.io/simulateur-tow/ in your browser, on a computer, tablet or phone. No account is needed. The page opens in French: press **English** at the top right. To come back quickly, bookmark the page or add it to your home screen from the browser menu.

### On your computer

1. Open [the repository page](https://github.com/somvangtalbot/simulateur-tow), press **Code**, then **Download ZIP**.
2. Unzip the file into a folder. Keep all the files together.
3. Double-click `index.html`.

Opened this way, the app works except for the Ranged effects library (tab 3), which browsers refuse to read from a plain file. To have it too:

1. Install [Python](https://www.python.org/downloads/) if you don't have it.
2. Open a terminal in the unzipped folder.
3. Type `python -m http.server 8000` (on Windows, `py -m http.server 8000` if the first command does not respond).
4. Open http://localhost:8000 in your browser. Leave the terminal open while you use the app.

### Your own online copy

1. Sign in to GitHub and press **Fork** on [the repository page](https://github.com/somvangtalbot/simulateur-tow).
2. In your copy, open **Settings**, then **Pages**.
3. Under **Source**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder. Press **Save**.
4. Wait a few minutes: your site's address appears on that same page.

### Updating

Online, press F5: the version date is written at the top of the page. On your computer, download the ZIP again. Export your saves first (tab 6).

## Getting started in five minutes

1. Choose the language with the flags at the top right.
2. Tab **1. Table**: choose the table size and the deployment zones.
3. Tab **2. Terrain**: press **Roll randomly**, or place your terrain piece by piece.
4. Tab **3. Armies**: press **Load a list**, choose **My army**, then **Choose a file**. Do the same with **Enemy army**.
5. On the map, drag your units into place.
6. Tab **6. Saves**: enter a name, then press **Save here**.

The table holds an example the first time you open it. **Clear the table**, in tab 3, removes it.

## The six tabs

### 1. Table

![Table tab](captures/table-en.jpg)

- **Table size:** regulation sizes by points, Battle March, or a custom size.
- **Deployment zones:** those of the scenarios, with their depth in inches.
- **Deployment: keep each unit in its zone** prevents units from leaving their zone. **Place in zones** brings them back.
- **Displayed zones** hides or shows families of auras and ranges.

### 2. Terrain

![Terrain tab](captures/decors-en.jpg)

- Choose a type and press **Place**, or **Browse photos** to start from real terrain pieces with their dimensions.
- **Random draw** offers a balanced roll or the two 2D6 tables. **Roll randomly** places the terrain.
- A selected piece can be rotated, resized and reshaped.
- **Lock terrain features** stops you from moving it by mistake.

### 3. Armies

![Armies tab](captures/armees-en.jpg)

- **Accepted files:** JSON from Old World Builder, New Recruit and Battle Builder, BattleScribe (`.ros`, `.rosz`), PDF and text. JSON is the most reliable. You can also paste the text of the list, then press **Place on the table**.
- **Several players per side:** **Add a player**. A new list only replaces the chosen player's list.
- **Unit sheet:** tap a unit to set its ranks, formation, command group and equipment. Characteristics show the base value, the current value and the reason for each change.
- **Spells:** tap a Wizard and tick the spells they have. Their ranges appear on the map and they become available in the combat simulator.
- **Ranged effects library:** look up a spell, item or weapon to display its range.

Units and items only come from the lists you load: you cannot add any by hand.

### 4. Deployment and game

![Deployment and game tab](captures/deploiement-en.jpg)

- **Start deployment** guides you through four steps: presenting the troops and making announcements, the roll-off, placing units in turn, then the first turn. Ambushing or reserve units are set aside in the first step.
- **Start the game** tracks the round, the side taking a turn, the phase and the spells attempted by each Wizard.

### 5. Combat simulator

![Combat simulator tab](captures/combat-en.jpg)

1. Choose both units, then the situation: you charge, you are charged, or following round.
2. Set the side hit, the inches charged, the weapon and any challenge.
3. Read your chances of victory, draw and defeat, worked out from 10,000 simulated rounds.

The panels below the result give the details:

- **Spells of both sides' Wizards:** tick the spells that were cast, and the combat is worked out again.
- **Resolution and Break tests:** where each point of the result comes from, and what happens to the loser.
- **Attack details:** each group of attacks, the items and rules counted, and the rules to apply by hand.
- **What is counted:** the limits of the calculation.

Dispelling, losses suffered before the combat and rules that need a player's choice are still up to you.

### 6. Saves

![Saves tab](captures/sauvegardes-en.jpg)

- Tick what you want to keep: your army, the enemy's, the table, the terrain.
- **Save here** keeps the simulation in this browser, on this device.
- **Export a file** lets you keep it elsewhere, open it on another device or give it to a friend, who opens it with **Choose an exported file**.

## Mouse, touch and keyboard

| Action | How |
| --- | --- |
| Move a unit | Drag it. On the keyboard, the arrows move it half an inch |
| Rotate | Drag the round handle in front of the unit, or press R |
| Change the frontage or ranks | Drag a side handle or the rear one |
| Join a character to a unit | Drop them on the unit, in the place you want |
| Swap two characters | Drag one onto the other in the front rank |
| Place a template | Select the enemy, then the **Template** button: the panel counts the hits and rolls for scatter |
| Know your charge odds | Select your unit, then **Charge odds** in its panel |
| Measure a distance | **Ruler** button, then draw on the map |
| Turn a radius | Drag the end of the radius |
| Deselect everything | Click in an empty space |
| Remove the selection | Del key |
| Go back | **Undo**, up to 3 times |

Two units never overlap, and a unit stays more than 1″ from the enemy unless you tick **In combat (after a charge)** on its sheet.

## Common questions

**Where is my data?** In your browser, on your device. If you clear the browser's data, it is gone: export a file to keep it.

**I don't see the latest version.** Press F5 and check the date at the top of the page.

**My list is read wrongly.** Try your list builder's JSON export. Then check the unit sizes in tab 3.

**A number looks wrong.** Profiles and effects are summarised from fan sources. When in doubt, your books and the official FAQ prevail. You can report the error in [Issues](https://github.com/somvangtalbot/simulateur-tow/issues).
