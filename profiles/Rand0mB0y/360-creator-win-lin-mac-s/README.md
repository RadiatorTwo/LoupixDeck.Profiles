<div align="center">

# The "*360 Creator*" profile

</div>
</br>

_A single cross-platform profile to launch and control most software used in the creative industries: Photoshop, Premiere, Pro Tools, OBS, digiKam, etc. It works with the ArtCraft suite, too. Press an LED button to recall a workstation, keep pressing the same LED button for next workstation pages. LED Buttons are color coded according to the SW they control. 100% cross-platform: the 360 Creator profile uses a combination of macros and shell commands to launch and control apps independently from your OS._

</br>

---

</br>


<div align="center">

## A versatile profile

</div>


If you are wondering about the profile name, in Italian being a "*360 degree artist*" means to be an all-round creative person, and I've always liked that expression. So the "*360 Creator*" profile has the ambition to be a sole versatile profile that covers most creative duties thanks to its multiple workstations.

*360 Creator*  is available for **Loupedeck CT**, **Loupedeck Live**,  **Loupedeck Live S** and **Razer Stream Connect**. 100% cross-platform: so the same profile has been created in a way that allows it to work the same way for Windows, macOS and most Linux distros/DEs. Being cross-platform allows *360 Creator* to be even synced across different workstations with different OSs, if you use Syncthing, or similar.

The profile contains several workspaces that are tailored for your usual creative industries' standard software:
- **Adobe Photoshop** (also fully compatible with **ArtCraft PhotoCraft**)
- **Adobe Premiere** (also fully compatible with **ArtCraft FilmCraft**)
- **Avid Pro Tools** (also fully compatible with **ArtCraft SoundCraft**)

But also Free and Open Source Software (FOSS) like:
- **KDE digiKam**
- **OBS Studio**

And some workstations for every day tasks and productivity:
- **Browsing** (contains bookmarks of the most used websites with curated icons)
- **CalcPad** (can be used as a numpad, or to launch and use the calculator app, on any OS)

Every workstation is interconnected within the 360 Creator profile, and each workstation's background is color coded to the software it controls (e.g. blue for Photoshop, violet for Premiere).

---

</br>
<div align="center">

## Using the *360 Creator* profile

</div>


### How to recall a workstation

You have two ways to recall a workstation:
1. **Launch an app from the home workstation**. Then a combination of macros and small scripts will open the correct software according to your OS (if the software is already running, then the script will focus or maximize its window instead of opening a second session). Immediately after, the appropriate workstation will automatically open on your device.
2. **Use the LED buttons**. Each LED button correspond to a workstation and its color coded to the software it controls (e.g. violet for Premiere). Press the LED button once to open a workstation, then keep pressing the same LED button to go to the next workspace touch/dial page.


</br>

### LED Buttons and workstations

For the most part, an LED button correspond to a workstation and it's color coded to the software it controls. Loupedeck CT, Live and Razer Stream Controller always recall one specific workstation per LED button and pressing a second time the same button moves to the next workstation touch or dial pages (if present). The Live S functions identically for the most part, apart from LED Nr. 3, which recalls multiple workstations per each button press (specifically: "digiKam", "OBS" and "Pro Tools", in this order). 
The following table shows which workstation is recalled when pressing an LED button according to each specific device:

| **Workstation**                | **CT**        | **Live/Stream Controller**  | **Live S**                                                                               |
| ------------------------------ | ------------- | --------------------------- | ---------------------------------------------------------------------------------------- |
| **Home**                       | LED Nr: **1** | LED Nr: **0** (or **Home**) | LED Nr: **0** (or **Home**)                                                              |
| **Browsing**                   | LED Nr: **2** | LED Nr: **1**               | LED Nr: **0**, then use the "*Bookmark*" and "Messaging" folders in "*Home*" workstation |
| **digiKam**                    | LED Nr: **3** | LED Nr: **2**               | LED Nr: **3** (at first press)                                                           |
| **Photoshop** / **PhotoCraft** | LED Nr: **4** | LED Nr: **3**               | LED Nr: **1**                                                                            |
| **Premiere** / **FilmCraft**   | LED Nr: **5** | LED Nr: **4**               | LED Nr: **2**                                                                            |
| **OBS**                        | LED Nr: **6** | LED Nr: **5**               | LED Nr: **3** (at second press)                                                          |
| **Pro Tools** / **SoundCraft** | LED Nr: **7** | LED Nr: **6**               | LED Nr: **3** (at third press)                                                           |
| **CalcPad**                    | LED Nr: **8** | LED Nr: **7**               | LED Nr: **0**, then use the "*CalcPad*" touch button in "*Home*" workstation             |




</br>

---

</br>

<div align="center">


## Loupedeck CT extra buttons


</div>



### Loupedeck CT centre wheel

The centre wheel changes dynamically according to the workstation and touch button pages.



#### Functions of centre wheel in most workstations

When in "Home", "Browsing", "digiKam", "Photoshop", "OBS" and "CalcPad" the centre wheel always controls:

| Key          | Command             |
| ------------ | ------------------- |
| Rotate left  | Volume up           |
| Rotate right | Volume down         |
| Push left    | Previous play track |
| Push right   | Next play track     |
| Push Top     | Toggle play/pause   |
| Push bottom  | Toggle mute volume  |

No `Fn` functionalities are added.

</br>

#### Centre wheel in Premiere / FilmCraft

The Premiere / FilmCraft workstation differ from other workstations. In this case the centre wheel does the following:

| Key          | Command                          | with **Fn**                           |
| ------------ | -------------------------------- | ------------------------------------- |
| Rotate left  | Move playhead left               | Zoom out (horizontally)               |
| Rotate right | Move playhead right              | Zoom in (horizontally)                |
| Push left    | Move playhead to previous marker | Move playhead to previous edited clip |
| Push right   | Move playhead to next marker     | Move playhead to next edited clip     |
| Push Top     | Toggle play/pause                | Unchanged                             |
| Push bottom  | Add marker                       | Cut clip at playhead position         |

</br>

### Centre wheel in Pro Tools / SoundCraft

After launching the Pro Tools / SoundCraft workstation the centre wheel does, instead, the following:

| Key                 | Command                          | with **Fn**                           |
| ------------------- | -------------------------------- | ------------------------------------- |
| Rotate left         | Move transport left              | Move transport left (fine)            |
| Rotate right        | Move transport right             | Move transport right (fine)           |
| Push (any position) | Toggle play/pause                | Toggle play/pause                     |


</br>
</br>


### Loupedeck CT extra bottom buttons

The twelve square keys are mapped as you would expect following their labels on the device layout (e.g. home, undo, arrows, escape, etc.). Pressing and holding the `Fn` key unlocks extra buttons which are listed in the table below:

| Key      | Command                             | What it does                                                  |
| -------- | ----------------------------------- | ------------------------------------------------------------- |
| Fn + A   | Key Combination `CmdOrCtrl+a`       | Select all                                                    |
| Fn + B   | Key Combination `CmdOrCtrl+Shift+Z` | Redo                                                          |
| Fn + C   | Key Combination `CmdOrCtrl+c`       | Copy                                                          |
| Fn + D   | Key Combination `CmdOrCtrl+v`       | Paste                                                         |
| Fn + E   | Key Combination `CmdOrCtrl+x`       | Cut (it's `Escape` without golding `Fn`                       |

</br>

These commands do not change even if changing workstations.

</br>

---

</br>
<div align="center">

## Disclaimers

</div>


This profile has been tested on:
- Loupedeck CT
- Loupedeck Live
- Loupedeck Live S
- Windows 10
- Windows 11
- Debian GNOME Wayland
- Debian KDE X11
- KDE Wayland

Unfortunately no macOS testing, yet. So, any feedback from Apple users is much appreciated. If you find any problems with the *360 Creator*  profile, please submit issues at the [LoupixDeck.Profiles repo](https://github.com/RadiatorTwo/LoupixDeck.Profiles), do not use the main LoupixDeck repository for this.
