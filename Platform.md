## Contents
1. <a href="#overview">Overview</a>
1. <a href="#addRemove">Add or remove a platform</a>
1. <a href="#configure">Configure a platform</a>
1. <a href="#search">Search a platform</a>

<a name="overview" />
## 1- Overview
Platforms are the consoles available in ArcadeRoom.<br>
They are displayed in a tree view sorting by the following criteria:
* Alphabetic
* Generation
* Constructor<br>

These criteria must be modified using the drop-down list located at the top of the tree view.

When a platform is clicked, all available games are displayed in game tab (refer to [[following page|Organize-games]]).

Platforms are displayed in consoles tab.

Console tab content is the following:
<div align=center>
<img src="http://www.arcaderoom.org/wiki/platform_tab.png" title="platformTab" align="center"/>
</div>

1. [[Tree view sorting drop-down list|Platform#1--overview]]
1. [[Platform tree view|Platform#1--overview]]
1. [[Platform search bar|Platform#4--search-a-platform]]

<a name="addRemove" />
## 2- Add or remove a platform
Add or remove a platform just consits to add or remove the matching platform json file.<br>
At launch, ArcadeRoom scans all available platform json files to automatically displayed matching platforms.

Refer to the [[following page|Configuration-files-(json)]] for more information on platform json files.

<a name="configure" />
## 3- Configure a platform
Platform configuration is done with the two following ways:
* Using 'Preferences' sub-menu.
* Modifying platform json file.

<a name="prefSubMenu" />
###3.1- Preferences sub-menu
The [[Preferences|Menu-bar#32--preferences-item]] sub-menu allows to open the [[preferences window|Preferences]].<br>
This permits to configure only the following for a platform:
* Emulator to use for the platform
* Directory which contains the avalaible games for this platform

<a name="platJsonFile" />
###3.2- Platform json file
Modify the platform json file allowing to configure the whole platform.<br>
Refer to the [[following page|Configuration-files-(json)]] for more information about platform json files content.

<a name="search" />
## 4- Search a platform
A search bar is available on bottom of platform tab.<br>
It simply allows to highlight the first platform which contains the entered characters.<br>
First platform is from the top to the bottom according to the platform sorting criteria.<br>
Press enter key is necessary to apply the search.