## Index
* [Game Pillars](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#game-pillars)
* [Narrative structure](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#narrative-structure)
* [The Gameplay](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#the-gameplay)
* [The map](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#the-map)
* [Units, Buildings & Resources](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#units-buildings--resources)
  * [The factions](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#the-factions)
  * [Resources](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#resources)
     * [Nuka cola bottle caps](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#nuka-cola-bottle-caps)
     * [Nuka Cola bottle caps] (https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#nuka-cola-bottle-caps-)
     * [Water](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#water-)
     * [Food](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#food-)
       * [Braham](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#braham)
       * [Bighorner](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#bighorn)
   * [Boosts](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#boosts)
* [Bloodlust](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#bloodlust)
  * [The Deathclaw](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#the-deathclaw)
* [How to win](https://github.com/Kalima-Entertainment/Fallout_Strategy/wiki/Game-Design-Document#how-to-win)
## Game Pillars

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/pillars.png"></img>

## Narrative structure
Even thought the art of this game is based in the Fallout universe there is no narrative reference from this saga. On <b><i>Fallout Strategy</i></b> you are in a godlike position where you have full control of newborn colony founded in the wasteland, you have to manage different resources and troops to protect your colony from the foreigns colonies or deathly Deathclaws. If you feel with power enough you can also try to conquer the other bases to expand your borders and become the biggest power in the Commonwealth.

## The Gameplay

You start with a gatherer and a melee troop, to start enhancing your army and base you will have to collect resources from different places across the wasteland.
* To collect water you'll have to find pump stations and send your gatherers to retrieve the water from there
* To collect Nuka Cola bottle caps you'll have to localize old factories and send your gatherers to loot them
* To collect food you'll have to send your gatherers to hunt brahams or your troops to hunt a Bighorn (more risk but more resources)

With these resources you can do several things:

* With water you can create gatherers
* With food and water you can create troops
* With bottle caps you can investigate to enhance your buildings to have more resistance, troops to dealt more damage, quicker troop deploying time...


 
## The map

Due to the lack of time for the production of our game we decided that is not attainable to make a random generated map, so to not use the same map every time you play we agreed to simulate this generation by a modular map creation system. We
are going to separate the map in quarters and make different versions of them, so when you start a game it will ramdomly build the map from this quarters.

<img src="https://media.moddb.com/images/articles/1/230/229234/auto/34507-utero_xl_bindi.jpg" width="680" height="472"></img>

<div>
    <i>We took the idea from The Binding of Isaac: Rebirth room design, each lvl of this roguelike game has a certain amount of rooms that are generated randomly from a list of room patterns, creating a "new" experience each run</i>
</div>

### Module concepts
<i>To be able to create the modules we designed a simple diagrams as a guide. This are just concepts that we'll probably modify later to benefit the gameplay. 

Most of the animals will be generated randomly across the map with a bigger percet to be a Braham (70%) than a Bighorn (30%)</i>

#### Upper left concepts

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperLeft-02.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperLeft-03.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperLeft-04.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperLeft_Mesa%20de%20trabajo%201.png" width="261" height="261"></img>
#### Upper Right concepts
<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperRight_01.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperRight_2.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperRight_3.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_UpperRight_4.png" width="261" height="261"></img>

#### Lower left concepts
<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerLeft_1.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerLeft_2.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerLeft_3.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerLeft_4.png" width="261" height="261"></img>
#### Lower Right concepts
<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerRight_1.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerRight_2.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerRight_3.png" width="261" height="261"></img>

<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Concept_Map_LowerRight_4.png" width="261" height="261"></img>

## Units, Buildings & Resources
### The factions
Each faction has three different units, <i> Gatherer, Melee and Ranged </i> and three different buidlings Base, Barracks and Laboratory.
#### The Brotherhood of Steel
<img src="https://vignette.wikia.nocookie.net/fallout/images/a/a0/Fallout_New_Vegas_T-51b.jpg/revision/latest?cb=20100925140823" width="480" height="270"></img>
|Image|Faction|Type|Damage/Storage*|Health|Movement speed|Cost|
| ------------- | ------------- |--------------------- | ------------- |------------- |--------------|-------------|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/boe_ranged_wiki.png"></img> | Brotherhood of Steel | Ranged |200 |200|80|x100 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x100<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/boe_melee_wiki.png"></img> | Brotherhood of Steel | Melee |100|200|80|x100 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x80<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/gatherer_wiki.png"></img> | Brotherhood of Steel | Gatherer|120|200|80|x50 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img>|

<i>*The gatherer has no damage because he cannot hit, instead he has storage to carry resources</i> 

#### Buildings
|Image|Building|Life| Brief Description|
| ------------- | ------------- |--------------------- | ------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/base_brother.png"></img> | Base | 32.000 | It's main function is to create gatherers and to stack resources |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/laboratory_brother.png"></img> | Laboratory | 24.000 | It's main function is to conduct all the investigations to unlock differents boosts |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/BarraconBrotherhood.png"> | Barrack | 28.000 | It's main function is to create melee and ranged units |


#### Super Mutants
<img src="https://i.pinimg.com/originals/af/c9/c3/afc9c38f13d0bdf7222f0dca537ea2ba.png" width="563" height="274"></img>
|Image|Faction|Type|Damage/Storage*|Health|Movement speed|Cost|
| ------------- | -------------------------------------- | ------------- |-------------|------------- |--|-----------------|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/sm_ranged_wiki.png"></img> | Super Mutant | Ranged|200|200|80|x80 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x120<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>||
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/sm_melee_wiki.png"></img>| Super Mutant | Melee|100|200|80|x80 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x100<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>||
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/sm_gatherer_wiki.png"></img>| Super Mutant | Gatherer|100|80|120|x50 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img>|

<i>*The gatherer has no damage because he cannot hit, instead he has storage to carry resources</i> 

#### Buildings
|Image|Building|Life| Brief Description|
| ------------- | ------------- |--------------------- | ------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/super_base.png"></img> | Base | 32.000 | It's main function is to create gatherers and to stack resources|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/super_lab.png"></img> | Laboratory | 24.000 | It's main function is to conduct all the investigations to unlock differents boosts |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/super_barrack.png" width="100" height="100"></img> | Barrack | 28.000 | It's main function is to create melee and ranged units |

#### Ghouls
<img src="https://external-preview.redd.it/PPqHko2n5OV1SOU1TK2P55d_5hf4WQ1oEa0ZIQriDv0.jpg?auto=webp&s=4459eb4ad08c3aa9a740c14e28265c91b5f8ef8c" width="556" height="445"></img>
|Image|Faction|Type|Damage/Storage*|Health|Movement speed|Cost|
| ------------- | -------------------------------------- | ------------- |-------------|------------- |-----------------|------|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghoul_ranged_wiki.png"></img>| Ghouls| Ranged|100|80|120|x80 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x80<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghoul_melee_wiki.png"></img>| Ghouls| Melee|80|80|120|x80 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x60<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghoul_gatherer_wiki.png"></img>| Ghouls| Gatherer|80|70|120|x40 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img>|

<i>*The gatherer has no damage because he cannot hit, instead he has storage to carry resources</i> 

#### Buildings
|Image|Building|Life| Brief Description|
| ------------- | ------------- |--------------------- | ------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghouls_base.png" width="138" height="146"></img> | Base | 32.000 | It's main function is to create gatherers and to stack resources|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghouls_laboratory.png"></img> | Laboratory | 24.000 | It's main function is to conduct all the investigations to unlock differents boosts |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/ghouls_barracks.png" width="100" height="100"></img> | Barrack | 28.000 | It's main function is to create melee and ranged units |

#### Vaul Dwellers
<img src="https://vignette.wikia.nocookie.net/fallout/images/d/da/Vault_34_dwellers.jpg/revision/latest?cb=20120430211127" width="525" height="375"></img>
|Image|Faction|Type|Damage/Storage*|Health|Movement speed|Cost|
| ------------- | -------------------------------------- | -------------|------------- |------------- |-----------------|-----|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_ranged_wiki.png"></img>| Vault Dwellers | Ranged |120|100|100|x80 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x80<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_melee_wiki.png"></img>| Vault Dwellers | Melee|80|100|100|x60 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> x60<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>|
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_gatherer_wiki.png"></img>| Vault Dwellers | Gatherer|100|100|100|x40 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img>|

<i>*The gatherer has no damage because he cannot hit, instead he has storage to carry resources</i> 

#### Buildings
|Image|Building|Life| Brief Description|
| ------------- | ------------- |--------------------- | ------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_base.png"></img> | Base | 32.000 | It's main function is to create gatherers and to stack resources |
|<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_lab.png"></img>| Laboratory | 24.000 | It's main function conduct all the investigations to unlock differents boosts |
|<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/vault_barracks.png"></img>| Barrack | 28.000 | It's main function is to create melee and ranged units |

### Resources
#### Nuka Cola bottle caps <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukacolacap.png" width="25" height="25">
<img src="https://www.turolgames.com/46482-large_default/fallout-wasteland-warfare-nuka-cola-caps-set-english.jpg" width="229" height="229"></img>

|Image|Resources|Life|Unit responsible|Loot|
| ------------- | ------------- |--------------------- | ------------- |------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukecolatank.png" width="100" height="100"></img> | Nuka Cola bottle caps | 800-1.900 | Gatherer | 80-200 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukacolacap.png" width="25" height="25"></img> |


#### Water <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25">
<img src="https://vignette.wikia.nocookie.net/fallout/images/e/ec/Fo4_Lake_Quannapowitt.jpg/revision/latest?cb=20181001180804" width="563" height="316"></img>

|Image|Resources|Life|Unit responsible|Loot|
| ------------- | ------------- |--------------------- | ------------- |------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/watertank.png" width="100" height="100"></img> | Water | 600-1.500 | Gatherer | 50-150<img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Water.png" width="25" height="25"></img> |

#### Food <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img>
##### Braham
<img src="https://vignette.wikia.nocookie.net/fallout/images/5/52/Brahmin_fo4.png/revision/latest?cb=20160106085003" width="563" height="429"></img>

|Image|Resources|Life|Unit responsible|Loot|
| ------------- | ------------- |--------------------- | ------------- |------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Braham.png" width="100" height="100"></img> | Food | 700 | Gatherer | 300 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img> |

##### Bighorn
<img src="https://vignette.wikia.nocookie.net/fallout/images/4/47/BigHorner.png/revision/latest?cb=20101110012054" width="355" height="403"></img>

|Image|Resources|Life|Unit responsible|Loot|
| ------------- | ------------- |--------------------- | ------------- |------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/BigHorner.png"></img> | Food | 1.500 | It only can be killed by an armored troop (melee/ranged) and then recollected by a gatherer | 800 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img> |

### Boosts
Apart from create units, the resources will be useful to upgrade all the buildings of the faction base. Every building will gain a different boost depending of the level of the upgrade.

|Image|Building|Description|*Costs|
| ------------- | ------------- |--------------------- | ------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/more_troops.png" width="100" height="100"></img> |Base| +Resource's Capacity | 250,500,750,1000 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukacolacap.png" width="25" height="25"></img> ||
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/moreresources.png" width="100" height="100"></img> |Laboratory| +Armor Troops -Creation time | 150,400,650,900 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukacolacap.png" width="25" height="25"></img> ||
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/more_damage.png" width="100" height="100"></img> |Barrack| +Damage and Speed | 350,600,850,1100 <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/nukacolacap.png" width="25" height="25"></img> ||

*<i>It depends on the level of the building</i>
## Bloodlust
To prevent ties and boring endgames we decided that when there are 3 minutes remaining a Dethclaw will be respawned for each remanining faction. These players will have to deal with this big monster who will try to kill all your troops and destroy your base. 

The faction which remains most untoched will probably win the game, attacking a weakened rival faction.

### The Deathclaw
<img src="https://vignette.wikia.nocookie.net/fallout/images/b/bb/Deathclaw_fo4.png/revision/latest?cb=20160101191326" width="401" height="524"></img>

|Image|Resources|Life|Unit responsible|Loot|
| ------------- | ------------- |--------------------- | ------------- |------------- |
| <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/deathclaw.png"></img> | Food | 5.000 | All the units | 2000  <img src="https://raw.githubusercontent.com/Kalima-Entertainment/Fallout_Strategy/master/Wiki/Food-03.png" width="25" height="25"></img> which will be directly added to your base (if your base is full or has minus than 2000 units of space will be fill to it's maximum) |


<i>The Deathclaw is genetically-engineered creatures developed by the United States military to replace humans during close-combat search-and-destroy missions. They escaped into the wild in the aftermath of the Great War, and over the next few decades colonized much of the former United States, becoming apex predators in many of the new, post-War ecosystems.</i>

<a href="https://fallout.fandom.com/wiki/Deathclaw"><i>info from the fallout unofficial wiki</i></a>

## How to win
<i><b>Beat all the rival factions to take control of their bases and become the biggest and strongest community of the Commonwealth </i></b>

<img src="https://falloutfacts.com/other/meaning-of-vault-boy-thumbs-up.jpg" width="364" height="249"></img>


