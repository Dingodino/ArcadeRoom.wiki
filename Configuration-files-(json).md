WRITING IN PROGRESS

## Contents
1. <a href="#overview">Overview</a>
1. <a href="#preferences">General preferences</a>
1. <a href="#platforms">Platforms</a>
1. <a href="#styles">Application styles</a>

<a name="overview" />
## 1- Overview
ArcadeRoom is plently configurable through json format files.<br>
Following features can be configured:
* <a href="#preferences">General preferences</a>
* <a href="#platforms">Platform</a>
* <a href="#appStyles">Application styles</a>

<a name="preferences" />
## 2- General preferences
> FILENAME  
preferences.json

The json preferences allows to configure the following:

| **Feature**                                        | **Json tag**    |
|----------------------------------------------------|-----------------|
|<a href="#coverSizeFactor">Cover size factor</a>    | coverSizeFactor |
|<a href="#language">Language</a>                    | language        |
|<a href="#layoutType">Layout type</a>               | layoutType      |
|<a href="#showConsoles">Display consoles</a>        | showConsoles    |
|<a href="#showNoCovers">Display No Covers games</a> | showNoCovers    |
|<a href="#showStatusBar">Display Status Bar</a>     | showStatusBar   |
|<a href="#showToolsBar">Display Tools Bar</a>       | showToolsBar    |
|<a href="#style">ArcadeRoom Style</a>               | style           |

<a name="coverSizeFactor" />
### 2.1- Cover Size Factor
> JSON TAG coverSizeFactor  
DEFAULT VALUE 1

Allowing to size the diplayed game covers by applying a scale factor.<br>
It can be adjusted using **TODO link to tools bar page**.

| **Values**                  | **Description**         |
|-----------------------------|-------------------------|
| Real number from 0.5 to 1.5 | Scaling factor to apply |

<a name="language" />
### 2.2- Language
> JSON TAG  language  
DEFAULT VALUE en_english

Allowing to choose the ArcadeRoom language.<br>
Language can be choosen using **TODO link to preferences windows page**.

| **Values**     | **Description**|
|----------------|----------------|
| en_english     | English        |
| es_espanol     | Spanish        |
| fr_francais    | French         |

<a name="layoutType" />
### 2.3- Layout type
> JSON TAG  layoutType  
DEFAULT VALUE 0

Allowing to choose the layout for game displayed in game tab **TODO link to game tab page**.<br>
Layout type can be choosen using **TODO link to tools bar page**.

| **Values**     | **Description**                  |
|----------------|----------------------------------|
| 0              | Grid 3 columns                   |
| 1              | Grid 4 columns                   |
| 2              | Grid 5 columns                   |
| 3              | Horizontal (single line)         |
| 4              | List                             |

<a name="showConsoles" />
### 2.4- Display consoles
> JSON TAG  showConsoles  
DEFAULT VALUE true

Allowing to display consoles tab **TODO link to consoles tab page**.<br>
It can be choosen using **TODO link to view menu page**.

| **Values**    | **Description**    |
|---------------|--------------------|
| true          | Display            |
| false         | No display         |

<a name="showNoCovers" />
### 2.5- Display no cover games
> JSON TAG  showNoCovers  
DEFAULT VALUE true

Allowing to display no cover game in game tab **TODO link to game tab page**.<br>
It can be choosen using **TODO link to Tools Bar page**.

| **Values**    | **Description**    |
|---------------|--------------------|
| true          | Display            |
| false         | No display         |

<a name="showStatusBar" />
### 2.6- Display Status Bar
> JSON TAG  showStatusBar  
DEFAULT VALUE true

Allowing to display status bar **TODO link to status bar page**.<br>
It can be choosen using **TODO link to view menu page**.

| **Values**    | **Description**    |
|---------------|--------------------|
| true          | Display            |
| false         | No display         |

<a name="showToolsBar" />
### 2.7- Display Tools Bar
> JSON TAG  showToolsBar  
DEFAULT VALUE true

Allowing to display Tools Bar in game tab **TODO link to Tools Bar page**.<br>
It can be choosen using **TODO link to view menu page**.

| **Values**    | **Description**    |
|---------------|--------------------|
| true          | Display            |
| false         | No display         |

<a name="style" />
### 2.8- Style
> JSON TAG style  
DEFAULT VALUE dark

Allowing to choose the <a href="#appStyles">ArcadeRoom style</a> to be applied.<br>
Style can be choosen using **TODO link to preferences windows page**.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Name of json style file <br> without extension  | Style to be applied|          

<a name="platforms" />
## Platforms
TODO

<a name="appStyles" />
## Application styles
TODO