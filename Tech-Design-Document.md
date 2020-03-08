# Main Index
* [Target hardware](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#target-hardware)
* [Performance budget](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#performance-budget)
* [UML](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-%28Tech-Design-Document%29/_edit#uml)
* [Code Style](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#code-style)
* [Branching policy](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#branching-policy)
* [Version list](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#version-list)
* [External libraries and tools used](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#external-libraries-and-tools-used)
* [Build delivery method](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/TDD-(Tech-Design-Document)#build-delivery-method)

## Target hardware
#### Desktop computer
|Component|Requirements|
|:---|:---|
|CPU|Intel Core i7-9700 3.00 GHz|
|GPU|Nvidia GeForce GTX 1050 Ti|
|RAM|16 GB|
|Memory disk|220 MB|
|OS|Windows 10|
***
#### Laptop Computer
|Component|Requirements|
|:---|:---|
|CPU| Intel Core i7-2720QM 2.20 GHz|
|GPU|Integrated|
|RAM|8 GB|
|Memory disk|220 MB|
|OS|Windows 10|

## Performance budget
 * The game must run at 60 FPS in order to get a fluid gameplay.
 * Update method shouldn't exceed a third of the memory processing. 

## UML
To create the game entities we will be following this structure though it is subject to change through development.
![uml](https://github.com/Kalima-Entertainment/Fallout_Strategy/blob/e38f90b7a1bd83ae1630680b80e493e7b862af2d/UML's/Entities/Entity%20System%20UML.jpeg)
## Code Style
This rules will be applied during the development of this game:
### Proper variable names.
* Useful to make code readable as possible. 
* Short and descriptive names. 
* Mustn't use no meaning names. `Ex. int gp`
* Variables will be written always without capital letters. `Ex. int AMMO | int ammo`
* Variable with more than 1 word must be spaced with ‘_’. `Ex. int player_life`

### Proper function names
* Try to think in a verb that will describe the action that it's going to do that function. `Ex. EatFood()`
* Unlike variables, functions doesn't have space between words. `Ex. Read_Book() | ReadBook()`
* Use of capital letters must be done in first letter of each word. `Ex. walkaway() | WalkAway()`

### Use of arithmetic operators
* Try always to simplify arithmetic operations syntax. `Ex. life = life + 100 | life += 100`
* To optimize computer calculation times, try to multiply instead of divide. `Ex. 100/2 | 100 * 0.5`

### Indentation Style
* Identation style when using braces after conditions or loops. First brace will be right on the same line as condition or loop.

***

Ex. _if(condition){_

_stuff_

 _}else{_

_stuff_

_}_


### Spacing
* If conditions using just one line must be written in the same line, without braces {}.

***

`Ex: if(life <= 0) Lose(); ` | **1 Line**

`Ex.2: if(life <= 0)
{
Lose();
}` | **4 Lines: 1 for condition, 2 each brace , 1 for content.**

PROS: Readable code and less lines for same stuff. 1 line vs 4 lines.

### Comments
* Important block codes that aren't part of any function will be titled with: `/**/`
* Try to comment whenever you can. Think about if need to be commented or not
* Always make a brief description about each function in header files, these will be supported by function names.

### File naming
* When naming a file it must be named the same way a function would, with capital letters for the first letter of each word. Ex. `entitymanager.h | EntityManager.h` 

### Variable spacing
When declaring variables or using them in code if a big set of variables is put together they must be grouped and separated with an intro in order to difference them more easily. 
It shouldn't be:

* int life;
* iPoint position;
* bool is_grounded;
* iPoint last_position;
* int damage;

It should be:
* int life;
* int damage;
* 
* iPoint position;
* iPoint last_position;
*
* bool is_grounded;
## Branching policy
During the development of the game we will be using three branches: 
* Master: for fully working versions and releases. 
* Programming: to implement new features.
* UI: for UI implementation. 
![Branches](https://github.com/Kalima-Entertainment/Fallout_Strategy/blob/master/Wiki/Branching%20Policy.png)

Normally all changes made in programming will be merged into master once it has been tested that these new features all work properly and there are no bugs. When a release date is close this will be made from the master branch.
The UI branch should mainly interact with the programming one, but in the case that the differences between the two branches are very few and a release must be done, UI can directly be merged into master. 

## Version list
In the production plan it is explained in which sprint we are going to implement each feature, here we will determine in which version it will be included. 
### Sprint 1
### 0.1
* All art included into the project.
* Basic entity system.
* Basic movement implemented.
* Zoom.
### Sprint 2
### 0.2
* All faction entities working.
* The player can create multiple entities. 
* Group movement. 
### 0.3
* Buildings basic functionality.
* Map fully designed and created.
* Random map functionality implemented. 
* Resource management. 
### 0.4
* Event system.
* Buildings fully implemented.
* Pause menu.
### 0.5
* Fog of War.
* Wild animals. 
* Particles systems implemented.  
### Sprint 3
### 0.6
* Minimap. 
* Loading screen. 
* Buildings can be upgraded. 
### 0.7
* Main menu.
* Intro video. 
* Units can be upgraded. 
### 0.8
* Fully functional UI.
* Alpha installer.
### Sprint 4
### 0.9
* Deathclaws. 
### 1.0
* Polished game. 
* No bugs left.

## External libraries and tools used
* [Visual Studio Community](https://visualstudio.microsoft.com/es/vs/)
* [SDL](https://www.libsdl.org)
* [Adobe Photoshop](https://www.adobe.com/ca/products/photoshop.html)
* [Tiled 0.17](https://www.mapeditor.org/2016/08/17/tiled-0-17-0-released.html)

## Build delivery method 
To automatically make builds when we upload code and content to the master branch we will be combining [cmake](https://cmake.org) with GitHub actions. This won't only let us automatize the building method it will also let us test our code automatically giving us extra time for development or finding errors we wouldn't have found in any other way.