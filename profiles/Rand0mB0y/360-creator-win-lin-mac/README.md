<div align="center">

# The "*360 Creator*" profile

</div>
</br>

_A single cross-platform profile to launch and control most software used in the creative industries: Photoshop, Premiere, Pro Tools, OBS, digiKam, etc. It works with the ArtCraft suite, too. Press an LED button to recall a workstation, keep pressing the same LED button for next WS pages. LED Buttons are color coded according to the SW they control. Macros and shell commands launch and control the apps on every OS. A Loupedeck CT uses the same pages; the README maps its extra keys._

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

### Loupedeck CT extra keys

The twelve square keys are empty, because this profile was drawn on a Live. Assign each one once. The command then works in every workstation. In the button editor, pick the command named below and fill in the keys. `CmdOrCtrl` is Ctrl on Windows and Linux, and Command on macOS.

| Key      | Command                             | What it does                                                  |
| -------- | ----------------------------------- | ------------------------------------------------------------- |
| Home     | Go to Home Workspace                | Back to the launcher page                                     |
| Undo     | Key Combination `CmdOrCtrl+z`       | Undo                                                          |
| Save     | Key Combination `CmdOrCtrl+s`       | Save                                                          |
| Enter    | Key Combination `Enter`             | Confirm                                                       |
| A        | Key Combination `CmdOrCtrl+a`       | Select all                                                    |
| B        | Key Combination `CmdOrCtrl+Shift+Z` | Redo                                                          |
| C        | Key Combination `CmdOrCtrl+c`       | Copy                                                          |
| D        | Key Combination `CmdOrCtrl+v`       | Paste                                                         |
| E        | Key Combination `Escape`            | Cancel                                                        |
| Keyboard | Macro `Launch Note Editor`          | Opens the note editor. Leave it empty if you do not want that |

Leave both Fn keys empty. They are spare. Give one a command only when you want that key itself to do something.

The centre wheel is not used. The six side dials are already set, including brightness on the left strip.

---

</br>
<div align="center">

## Hardware support

</div>


### Most devices share the same profile, the *Live S* doesn't

The **Loupedeck CT,**  **Loupedeck Live** and **Razer Stream Controller** share identical hardware layout (apart from the bottom "extra" half of the CT). For this reason, their profile has been combined into a single `.loupixprofile` file. 
The **Loupedeck Live S**, instead, requires a [tailored profile](https://github.com/RadiatorTwo/LoupixDeck.Profiles/tree/master/profiles/Rand0mB0y/360-creator-win-lin-mac-s) due to its different hardware shape.

### Device differences

The Loupedeck CT, Loupedeck Live and Razer Stream Controller share 8 LED buttons. On a CT they are numbered 1 to 8, while Live and Stream Controller start with home (or zero) then 1 to 7. Pressing each button opens the workstation listed in the table below, while any next press to the same LED button shows the next workstation page.

| **Workstation**                | **Loupedeck CT** | **Loupedeck Live/Razer Stream Controller** |
| ------------------------------ | ---------------- | ------------------------------------------ |
| **Home**                       | LED Nr: **1**    | LED Nr: **0** (or **Home**)                |
| **Browsing**                   | LED Nr: **2**    | LED Nr: **1**                              |
| **digiKam**                    | LED Nr: **3**    | LED Nr: **2**                              |
| **Photoshop** / **PhotoCraft** | LED Nr: **4**    | LED Nr: **3**                              |
| **Premiere** / **FilmCraft**   | LED Nr: **5**    | LED Nr: **4**                              |
| **OBS**                        | LED Nr: **6**    | LED Nr: **5**                              |
| **Pro Tools** / **SoundCraft** | LED Nr: **7**    | LED Nr: **6**                              |
| **CalcPad**                    | LED Nr: **8**    | LED Nr: **7**                              |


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
