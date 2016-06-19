## Contents
1. <a href="#overview">Overview</a>
1. <a href="#generalTab">General tab</a>
1. <a href="#platformsTab">Platforms tab</a>
1. <a href="#buttonsBar">Buttons bar</a>

<a name="overview" />
## 1- Overview
Preferences window allows to set various features for ArcadeRoom.
It contains the following:
 - <a href="#generalTab">General tab</a>
 - <a href="#platformsTab">Platforms tab</a>
 - <a href="#buttonsBar">Buttons bar</a>

This windows is opened through the [[edit menu|Menu-Bar#32--preferences-item]] of ArcadeRoom menu bar.

Preferences window is the following:<br>
**General tab**
<div align=center>
<img src="http://www.arcaderoom.org/wiki/preferences_window_general.png" title="preferencesWindowGeneral" align="center"/>
</div>

1. <a href="#generalTab">General tab</a>
1. <a href="#platformsTab">Platforms tab</a>
1. <a href="#styleList">Style drop-down list</a>
1. <a href="#languageList">Language drop-down list</a>
1. <a href="#buttonsBar">Buttons bar</a>

**Platfroms tab**
<div align=center>
<img src="http://www.arcaderoom.org/wiki/preferences_window_platforms.png" title="preferencesWindowPlatforms" align="center"/>
</div>

1. <a href="#platformList">Platforms drop-down list</a>
1. <a href="#emulatorField">Current emulator path field</a>
1. <a href="#emulatorField">Choose emulator path field</a>
1. <a href="#gameField">Current roms path field</a>
1. <a href="#gameField">Choose roms path field</a>


<a name="generalTab" />
## 2- General tab
This tab allows to set general preferences.
It contains the following:
 - <a href="#styleList">Style drop-down list</a>
 - <a href="#languageList">Language drop-down list</a>

<a name="styleList" />
### 2.1- Style drop-down list
Allowing to choose the ArcadeRoom style to be applied.<br>
There is an element on this list for each available application style json file.<br>
Refer to the following [[wiki page|Configuration-files-(json)#4--application-styles]] for more information about these json files.

<a name="languageList" />
### 2.2- Language drop-down list
Allowing to choose the ArcadeRoom language to be applied.<br>
There is an element on this list for each available language file.<br>
Refer to the following TODO for more information about these language files.

<a name="platformsTab" />
## 3- Platforms tab
This tab allows to set platforms preferences.
It contains the following:
 - <a href="#platformList">Platforms drop-down list</a>
 - <a href="#emulatorField">Emulator path field</a>
 - <a href="#gameField">Roms path field</a>

<a name="platformList" />
### 3.1 -Platforms drop-down list
Allowing to choose the platform to be configured.<br>
There is an element on this list for each available platform json file.<br>
Refer to the following [[wiki page|Configuration-files-(json)#3--platforms]] for more information about these json files.

<a name="emulatorField" />
### 3.2- Emulator path field
Allowing to set the path to the emulator executable.<br>
Refer to the following [[wiki page|Configuration-files-(json)#3--platforms]] for more information about this feature.

<a name="gameField" />
### 3.3- Roms path field
Allowing to set the games localisation for the platform to be configured.<br>
Refer to the following [[wiki page|Configuration-files-(json)#3--platforms]] for more information about this feature.

<a name="buttonsBar" />
## 4- Buttons bar
Following buttons allow to interact with preferences window:
 - <a href="#applyButton">Apply button</a>
 - <a href="#closeButton">Close button</a>

<a name="applyButton" />
### 4.1- Apply button
This button allows to apply all modifications done in all tabs of preference window since its opening, or since the last press on apply button if previously happened.<br>
Note that preferences window is not closed following press on this button.

<a name="closeButton" />
### 4.2- Close button
This button allows to close the preferences window.<br>
Note that all non applyed modifications done in preferences window are lost following press on this button.