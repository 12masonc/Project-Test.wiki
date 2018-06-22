# HEXAGON GAME
#### Computing Project Document

<!--Analysis Requirements:
 • produce a clear statement that describes the problem area and specifc problem that is being solved/investigated
 • outline how they researched the problem
 • state for whom the problem is being solved/investigated
 • provide background in suffcient detail for a third party to understand the problem being solved/investigated
 • produce a numbered list of measurable, "appropriate" specifc objectives, covering all required
functionality of the solution or areas of investigation (Appropriate means that the specifc objectives
are single purpose and at a level of detail that is without ambiguity)
 • report any modelling of the problem that will inform the Design stage, for example a graph/network
model of Facebook connections or an E-R model.

A fully scoped analysis is one that has:
 • researched the problem thoroughly
 • has clearly defned the problem being solved/investigated
 • omitted nothing that is relevant to subsequent stages
 • statements of objectives which clearly and unambiguously identify the scope of the project
 • modelled the problem for the Design stage where this is possible and necessary.-->

## ANALYSIS:
### What is the Hexagon Game?
For my project I will be creating an interactive computer game similar to the popular table-top game '**Escape From the Aliens in Outer Space**' (**EFAOS**) for people interested in tactics based board-games like chess. Most of the game's rule-set will be the same as / a simplified version of **EFAOS**'s rule-set. I have researched and learnt a lot about using hexagonal grids in games from the following website that I will be using throughout my project: https://www.redblobgames.com/grids/hexagons/

The game will be played on a hexagon based grid with two opposing teams of about 1 - 4 players on each team. Each of the members of the <span class="red">attacking team</span> and <span class="blue">fleeing team</span> start on their respective start tiles, but can then move onto any walkable tile from there. None of the players know where any of the other players are on the game board or what teams each player is on but instead have to try and deduce this during the game. During play, moving onto '**noise tiles**' has a chance to alert everyone to your position on the board which the opposing team may use to their advantage.

The <span class="blue">fleeing team</span> will be trying to traverse the game board to reach certain '**escape tiles**' to win, whilst the <span class="red">attacking team</span> will be trying to figure out where the other team members are and attack them before they reach an escape tile. The <span class="red">attacking team</span> wins when all the players of the <span class="blue">fleeing team</span> have been defeated.

### How to play:
As the game will be turn-based, each player will take it in turn to complete an **action** such as moving or attacking. If a player moves onto a 'noise tile', there is a 50% chance that the tile will make a 'noise', alerting all the other players of their current location. Players on different teams have different actions available to them.

<div class="row">
<div class="column">

#### <span class="blue">Fleeing team:</span>
Players on the <span class="blue">fleeing team</span> are able to move one tile from their current position each turn.

Players of this team cannot attack and so they rely on keeping their position unknown by avoiding noise tiles and choke points as much as possible.
</div>
<div class="column">

#### <span class="red">Attacking team:</span>
Unlike the <span class="blue">fleeing team</span>, players on the <span class="red">attacking team</span> are able to chose to move one _or_ two tiles a turn as well as attack the tile they move to.

Attacking a tile alerts all the other players which tile was attacked and kills any players positioned on that tile, regardless of which team they're on. Killing a player takes them out of the game for the rest of the match.

Attacking can be risky as it tells the other players that you are an <span class="red">attacker</span>, reveals your position, and can result in killing one of your own team members by accident.

</div>
</div>

### How will the game be written?
The game will be written in **HTML**, **CSS** and **Javascript**, utilising the Javascript library **P5JS** to handle user input and image drawing in the game and **NodeJS** to deal with networking for multiplayer games.


### How will the game be played?
By writing the game as a web-page, it means that it will be playable in the Google Chrome browser across multiple different platforms without needing to create seperate ports for different operating systems. The game will be played with a mouse and keyboard.

It will be a both single-player and multi-player (LAN) game in which each player has agency over one character whilst the other characters in the game are controlled by AI (artificial intelligence). The AI will decide the actions of the non-player characters (NPCs), such as where they should move to, based on information available to them.

<!-- For example, if an AI controlled NPC is on the <span class="red">attacking team</span> and has an idea of the location of a member of the <span class="blue">fleeing team</span>, its AI may make it attack a suspected tile to try and eliminate the opposition. -->

+++

## OBJECTIVES:
<div class="divider"></div>

Here is a list of my main goals and objectives for the project:

<div class="bullet">

<div class="child">

1. Pathfinding
    1. Explore multiple different pathfinding algorithms such as **A:star:**,  **dijkstra's algorithm** and **Breadth First Search**.
    2. Implement one of the above algorithms for player and non-player controlled characters to use to traverse the game board **effectively**.
</div>
<div class="child">

2. Artificial Intelligence
    1. Implement decision making AI for non-player characters that will be able to play a game against a human player _or_ another AI controlled team.
    2. AI decision making will decide which actions AI controlled characters will perform depending on the circumstance they are in and what team they are on.
    3. AI characters of the <span class="blue">fleeing team</span> would be more focussed on evading danger and risk whilst the <span class="red">attacking team</span> may be more volatile and offensive.
</div>
<div class="child">

3. Map generation
    1. Game boards should be able to be **procedurally generated** to create **coherent maps** which two teams will be able to compete on and complete a game on without tile placement errors.
    2. A simple map editor will allow the user to select the board's width and height and then place different types of tiles using the mouse and keyboard to create a game board which can then be played on.
    3. Generated or user-created maps will be able to be saved to local storage as **.json** files and loaded back into the game to be **editted** or **played** on.
</div>
<div class="child">

4. Multiplayer
    1. LAN games will be able to be played with up to **8 players** on the same network.
</div>
</div>

+++

<!-- Students are expected to articulate their design in a manner appropriate to the task and with suffcient clarity for a third party to understand how the key aspects of the solution/investigation are structured and on what the design will rely, eg use of numerical and scientifc package libraries, data visualisation package library, particular relational database and/or web design framework. The emphasis is on communicating the design; therefore it is acceptable to provide a description of the design in a combination of diagrams and prose as appropriate, as well as a description of algorithms, SQL, data structures, database relations as appropriate, and using relevant technical description languages, such as pseudo-code. Where design of a user interface is relevant, screen shots of actual screens are
acceptable. -->

<!-- The emphasis is on communicating the design -->

## DESIGN:
<div class="divider"></div>

### Hexagonal Tiles:
As the game board will be made up of hexagonal tiles, it is a good idea to create a structure that we can use to store a tile object. As I'm using **Javascript**, I can create a **class** to hold information about a hexagonal tile.

<img src="diagrams/tile_class_diagram.png" style="float: left;"/>

<div style="clear:both;"/>
<br>

#### Co-ordinate Systems:

#### Tile Types:

### The Grid Structure: