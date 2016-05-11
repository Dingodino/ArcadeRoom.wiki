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

| **Values**                                      | **Description**    |
|-------------------------------------------------|--------------------|
| Name of json style file <br> without extension  | Style to be applied|          

<a name="platforms" />
## 3- Platforms
> FILENAME  
[platform_name].json  
with platform_name, the name of platform to be configured.

The json platform file allows to configure the following:

| **Feature**                                        | **Json tag**       |
|----------------------------------------------------|--------------------|
|<a href="#constructorName">Constructor name</a>     | constructor_name   |
|<a href="#description">Description</a>              | description        |
|<a href="#emulatorArguments">Emulator arguments</a> | emulator_arguments |
|<a href="#emulatorPath">Emulator path</a>           | emulator_path      |
|<a href="#iconHeight">Icon height</a>               | icon_height        |
|<a href="#iconPath">Icon path</a>                   | icon_path          |
|<a href="#iconWidth">Icon width</a>                 | icon_width         |
|<a href="#imagePath">Image path</a>                 | image_path         |
|<a href="#name">Name</a>                            | name               |
|<a href="#generation">Generation</a>                | generation         |
|<a href="#romPath">Games path</a>                   | rom_path           |
|<a href="#romExtensions">Games extension</a>        | rom_extensions     |
|<a href="#screenshotUrls">Screenshot URL</a>        | screenshot_urls    |
|<a href="#videoUrls">Video URL</a>                  | video_urls         |

<a name="constructorName" />
### 3.1- Constructor name
> JSON TAG constructor_name  
DEFAULT VALUE N.A.

The platform constructor name.<br>
Any name must be indicated.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | Constructor name   |  

<a name="description" />
### 3.2- Description
> JSON TAG description  
DEFAULT VALUE N.A.

A platform description.<br>
Any description must be indicated.<br>
It should indicate the platform story, special features and greatest games.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | The description    | 

<a name="emulatorArguments" />
### 3.3- Emulator arguments
> JSON TAG emulator_arguments   
DEFAULT VALUE N.A.

Define the emulator arguments to be used when launching a game.<br>
Any number of arguments must be indicated (must be empty).

| **Values**                                   | **Description**    |
|----------------------------------------------|--------------------|
| Tab of comma separated character strings     | The arguments      | 

<a name="emulatorPath" />
### 3.4- Emulator path
> JSON TAG emulator_path  
DEFAULT VALUE N.A.

Path to the emulator executable.<br>
It must contain the executable name (with extension if exists).<br>
Path can be an absolute or a relative path from ArcadeRoom launching directory.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | The path           | 

<a name="iconHeight" />
### 3.5- Icon height
> JSON TAG icon_height  
DEFAULT VALUE N.A.

Height of icon to be displayed in console tab for the platform **TODO link to console tab page**.

| **Values**                  | **Description**         |
|-----------------------------|-------------------------|
| Integer                     | Icon height in pixels   |

<a name="iconPath" />
### 3.6- Icon path
> JSON TAG icon_path   
DEFAULT VALUE N.A.

Path to the icon to be displayed in console tab for the platform **TODO link to console tab page**.<br>
It must contain the icon name (with extension if exists).<br>
Path can be an absolute or a relative path from ArcadeRoom launching directory.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | The icon path      | 

<a name="iconWidth" />
### 3.7- Icon width
> JSON TAG icon_width  
DEFAULT VALUE N.A.

Width of icon to be displayed in console tab for the platform **TODO link to console tab page**.<br>

| **Values**                  | **Description**         |
|-----------------------------|-------------------------|
| Integer                     | Icon width in pixels    |

<a name="imagePath" />
### 3.8- Image path
> JSON TAG image_path   
DEFAULT VALUE N.A.

Path to the image to be displayed in overview tab for the platform **TODO link to overview tab page**.<br>
It must contain the image name (with extension if exists).<br>
Path can be an absolute or a relative path from ArcadeRoom launching directory.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | The image path     | 

<a name="name" />
### 3.9- Name
> JSON TAG name  
DEFAULT VALUE N.A.

The platform name.<br>
Any name must be indicated.

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | Platform name      | 

<a name="generation" />
### 3.10- Generation
> JSON TAG generation  
DEFAULT VALUE N.A.

The platform generation name.<br>
Any character string must be indicated.<br>
It should be a character string as 2, second, 2nd ...

| **Values**                   | **Description**    |
|------------------------------|--------------------|
| Character string             | The generation     | 

<a name="romPath" />
### 3.11- Games path 
> JSON TAG rom_path  
DEFAULT VALUE N.A.

Path to the directory which contains platform games.<br>
Path can be an absolute or a relative path from ArcadeRoom launching directory.

| **Values**                   | **Description**         |
|------------------------------|-------------------------|
| Character string             | The game directory path | 

<a name="romExtensions" />
### 3.12- Games extensions
> JSON TAG rom_extensions  
DEFAULT VALUE N.A.

Define authorized extensions of platform game files taken into account by ArcadeRoom.<br>
Game files with unauthorized extensions are ignored by ArcadeRoom (not displayed).<br>
Any number of extension must be indicated (but at least one).

| **Values**                                                | **Description**    |
|-----------------------------------------------------------|--------------------|
| Tab of comma separated character strings<br> without dot. | The arguments      | 

<a name="screenshotUrls" />
### 3.13- Screenshot URL
> JSON TAG screenshot_urls  
DEFAULT VALUE N.A.
TODO 

<a name="videoUrls" />
### 3.14- Video URL
> JSON TAG video_urls  
DEFAULT VALUE TODO
**TODO**

<a name="appStyles" />
## Application styles
TODO