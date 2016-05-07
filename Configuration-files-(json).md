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
* <a href="#styles">Application styles</a>

<a name="preferences" />
## 2- General preferences
> FILENAME  
preferences.json

The json preferences allows to configure the following:

| **Feature**            | **Json tag**    |
|------------------------|-----------------|
|<a href="#coverSizeFactor">Cover size factor</a>| coverSizeFactor |
|<a href="#language">Language</a>                | language        |
|<a href="#layoutType">Layout type</a>           | layoutType      |
|Display consoles        | showConsoles    |
|Display No Covers games | showNoCovers    |
|Display Status Bar      | showStatusBar   |
|Display Tools Bar       | showToolsBar    |
|ArcadeRoom Style        | style           |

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
Translation is set dynamically (no need to restart ArcadeRoom).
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

<a name="platforms" />
## Platforms
TODO

<a name="styles" />
## Application styles
TODO