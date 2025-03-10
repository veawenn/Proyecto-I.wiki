##  Page Content
* [Narrative Structure](https://github.com/veawenn/Proyecto-I/wiki/Design#narrative-structure)
* [Analysis of each Level](https://github.com/veawenn/Proyecto-I/wiki/Design#analysis-of-each-level)
  - [Stage 1](https://github.com/veawenn/Proyecto-I/wiki/Design#stage-1)
  - [Stage 2](https://github.com/veawenn/Proyecto-I/wiki/Design#stage-2)
  - [Stage 3](https://github.com/veawenn/Proyecto-I/wiki/Design#stage-3)
  - [Stage 4](https://github.com/veawenn/Proyecto-I/wiki/Design#stage-4)
* [Gameplay](https://github.com/veawenn/Proyecto-I/wiki/Design#gameplay)
  - [Bonus Stages](https://github.com/veawenn/Proyecto-I/wiki/Design#bonus-stages)
* [Mechanics](https://github.com/veawenn/Proyecto-I/wiki/Design#mechanics)
  - [Difficulty](https://github.com/veawenn/Proyecto-I/wiki/Design#difficulty)
  - [Character Movement](https://github.com/veawenn/Proyecto-I/wiki/Design#character-movement)
  - [Enemy Movement](https://github.com/veawenn/Proyecto-I/wiki/Design#enemy-movement)
  - [Room Objects](https://github.com/veawenn/Proyecto-I/wiki/Design#room-objects)
  - [Score](https://github.com/veawenn/Proyecto-I/wiki/Design#score)
  - [Power-Ups](https://github.com/veawenn/Proyecto-I/wiki/Design#power-ups)
* [Controls](https://github.com/veawenn/Proyecto-I/wiki/Design#controls)
 

# Narrative Structure
Bomberman (NES) follows a straightforward narrative where the titular hero, Bomberman, is trapped in a maze-like world filled with evil enemies. His goal is to clear each level by strategically placing bombs to defeat enemies while avoiding their attacks. As Bomberman progresses, the mazes become more complex, and the enemies more challenging. Along the way, Bomberman collects power-ups to improve his abilities, such as increasing bomb capacity and blast radius. Each world culminates in a boss fight, and after defeating the boss, Bomberman advances to the next level. 

The game's narrative is simple and action-driven, focusing on maze-solving, enemy defeat, and survival, with the cycle continuing until the final challenge is met.

# Analysis of each Level
## Stage 1
The first stage of Bomberman introduces players to the basic mechanics of the game. The stage is a simple maze-like grid filled with destructible blocks. The only enemy in the level is relatively slow and easy to defeat, making it a good starting point for beginners.

###  Enemies
| Enemy | Name | Description |
| ----------- | ----------- | ----------- |
| ![image](https://github.com/user-attachments/assets/e44fca20-d754-4ea7-a90d-8696c22b5d85) | Ballom | Balloms resemble balloons, hence their name. They are originally limbless with a string connecting to the bottom. They have beady eyes and a smile. It takes 1 hit to defeat. |

## Stage 2
The second stage of Bomberman introduces a slight increase in difficulty with more aggressive enemies. The layout of the stage doesn't change, but the addition of a new enemy type and a larger number of them requires quicker thinking and more strategic bomb placement. Players must continue to destroy blocks to find power-ups while avoiding enemy attacks and ensuring they don’t get caught in their own explosions.

###  Enemies
| Enemy | Name | Description |
| ----------- | ----------- | ----------- |
| ![image](https://github.com/user-attachments/assets/e44fca20-d754-4ea7-a90d-8696c22b5d85) | Ballom | Balloms resemble balloons, hence their name. They are originally limbless with a string connecting to the bottom. They have beady eyes and a smile. It takes 1 hit to defeat. |
| ![image](https://github.com/user-attachments/assets/c3136e21-5c7e-4ab6-9b8e-d845d134027e) | Onil | Onil moves quickly and randomly. It will pursue Bomberman when he is nearby. It is not likely to get stuck in walls and can be incredibly troublesome. It is the second enemy to be encountered. It takes 1 hit to defeat. |

## Stage 3

In the third stage of Bomberman enemies become faster and more unpredictable, making it harder to avoid them. The stage tests the player’s ability to handle both the maze's layout and the increase of enemies and its danger.

| Enemy | Name | Description |
| ----------- | ----------- | ----------- |
| ![image](https://github.com/user-attachments/assets/e44fca20-d754-4ea7-a90d-8696c22b5d85) | Ballom | Balloms resemble balloons, hence their name. They are originally limbless with a string connecting to the bottom. They have beady eyes and a smile. It takes 1 hit to defeat. |
| ![image](https://github.com/user-attachments/assets/c3136e21-5c7e-4ab6-9b8e-d845d134027e) | Onil | Onil moves quickly and randomly. It will pursue Bomberman when he is nearby. It is not likely to get stuck in walls and can be incredibly troublesome. It is the second enemy to be encountered. It takes 1 hit to defeat. |
|![](https://static.wikia.nocookie.net/bomberman/images/1/19/B1_NES_-_Dahl.png/revision/latest?cb=20220714220444)| Dahl |Dahls move at a slightly fast speed, equal to the the speed of Onil, with a bouncy animation. They are not smart and seem at times to be even less intelligent than other enemies as they won't try to chase Bomberman, preferring to move from the left to right, sometimes switching to up and down. They commonly get stuck in walls.It takes 1 hit to defeat.|

## Stage 4

In this stage some enemies start moving in more erratic patterns, making them harder to avoid. With now four types of enemies.

| Enemy | Name | Description |
| ----------- | ----------- | ----------- |
| ![image](https://github.com/user-attachments/assets/e44fca20-d754-4ea7-a90d-8696c22b5d85) | Ballom | Balloms resemble balloons, hence their name. They are originally limbless with a string connecting to the bottom. They have beady eyes and a smile. It takes 1 hit to defeat. |
| ![image](https://github.com/user-attachments/assets/c3136e21-5c7e-4ab6-9b8e-d845d134027e) | Onil | Onil moves quickly and randomly. It will pursue Bomberman when he is nearby. It is not likely to get stuck in walls and can be incredibly troublesome. It is the second enemy to be encountered. It takes 1 hit to defeat. |
|![](https://static.wikia.nocookie.net/bomberman/images/1/19/B1_NES_-_Dahl.png/revision/latest?cb=20220714220444)| Dahl |Dahls move at a slightly fast speed, equal to the the speed of Onil, with a bouncy animation. They are not smart and seem at times to be even less intelligent than other enemies as they won't try to chase Bomberman, preferring to move from the left to right, sometimes switching to up and down. They commonly get stuck in walls.It takes 1 hit to defeat.|
|![](https://static.wikia.nocookie.net/bomberman/images/d/da/B1_NES_-_Minvo.png/revision/latest?cb=20220714220505)|Minvo|They resemble orange smiley faces with buck teeth and frequently open their mouth and raise their eyes. These are encountered after the Dahls, in stage 4. They will commonly pursue Bomberman if he's nearby, though they do also get stuck if he's hiding nearby.|

# Gameplay
The goal of every stage is to defeat all enemies, then find the exit door which is hidden beneath a random soft block. Bomberman begins with only one bomb and a blast radius of one tile; one power-up item is hidden in each stage, allowing Bomberman to gain better equipment as he progresses. New enemies are introduced along the way, each with unique patterns and traits that require individual strategies to defeat.

You are given 200 seconds to complete each stage. If the timer reaches 0, all enemies on the stage will be removed and replaced with 10 Pontans.
Completing a stage will award Bomberman with an extra life. Once all lives are lost, it's Game Over.

After every five stages is a Bonus Level, wherein the goal is to destroy as many enemies as possible within the time limit. Bomberman is invincible and enemies will continuously spawn, encouraging reckless bomb usage.

If you bomb a door or an item, 8 monsters will spawn from it (and the item will be destroyed - doors can shrug off explosives).
## Bonus Stages
Bonus stages appear after five stages, where the player can earn extra points and power-ups. These stages typically involve defeating a set number of enemies within a time limit. The goal is to clear the stage quickly without losing lives, collecting as many items as possible. Bonus stages add variety and reward the player with useful upgrades.

# Mechanics
## Difficulty
The difficulty increases progressively with each level. Early levels feature simple mazes and fewer enemies, allowing players to learn the controls and mechanics. As players advance, the mazes become more complex, with more obstacles and a higher number of enemies that are faster and smarter. The placement of destructible blocks also becomes trickier, and more power-ups are required to handle tougher enemies.
## Character Movement
The player moves Bomberman by using the directional controls to navigate the grid-based maze, allowing movement up, down, left, or right, one square at a time. To avoid enemy attacks, players need to carefully time their movements, staying out of the enemies paths and quickly moving to safe areas after placing bombs. Bomberman attacks by placing bombs on the ground, which explode after a short delay, destroying enemies and obstacles in their blast radius. The key to avoiding attacks and successfully using bombs is strategic movement and careful planning to ensure safe positioning while maximizing the impact of each bomb.
## Enemy Movement
Enemies move randomly roaming within the maze. To avoid their attacks, players must anticipate their movements and carefully navigate the maze to stay out of their way. Enemies can harm Bomberman by touching him, so it’s crucial to time movements to avoid collisions. To defeat enemies, Bomberman uses bombs, strategically placing them in the enemies' paths or near their locations to trigger explosions that destroy them.
## Room Objects
The maze is filled with various room objects that affect gameplay. Destructible blocks can be blown up by bombs, often revealing power-ups. Indestructible blocks serve as obstacles, requiring the player to maneuver around them strategically.

Power-ups are scattered throughout the levels, helping Bomberman survive and progress. A door appears randomly while destroying blocks allowing the player to advance to the next stage. 

## Score 
In Bomberman (NES), each enemy type has a different point value, ranging from 100 points to 8,000 points. Destroying soft blocks does not grant points, but collecting power-ups gives 5,000 points each. Clearing all enemies before entering the exit door rewards 10,000 points, and a time bonus is awarded based on how quickly the level is completed. However, if the exit is uncovered before all enemies are defeated, no points are given for it. 

The game tracks your high score but does not grant extra lives based on points. To maximize the score, players should defeat every enemy, collect power-ups, and finish levels quickly for the best time bonus.
| Enemy | Enemy Name | Score |
| ----------- | ----------- | ----------- |
| ![image](https://github.com/user-attachments/assets/e44fca20-d754-4ea7-a90d-8696c22b5d85) | Ballom | 100 |
| ![image](https://github.com/user-attachments/assets/c3136e21-5c7e-4ab6-9b8e-d845d134027e) | Onil | 200 |
| ![image](https://github.com/user-attachments/assets/65447014-35c6-4a22-8e4c-8f5c10a3aafc) | Dahl | 400 |
| ![image](https://github.com/user-attachments/assets/92b65c9b-58a2-48c1-8f4d-ce57910506f4) | Minvo | 800 |
| ![image](https://github.com/user-attachments/assets/a68443ba-043f-4077-9ad9-1384e1407837) | Doria | 1000 |
| ![image](https://github.com/user-attachments/assets/f179f1a7-e0a6-44d8-ad47-51087de33758) | Ovape | 2000 |
| ![image](https://github.com/user-attachments/assets/df21c2b6-51fe-4fcf-9900-bef502d702df) | Pass | 4000 |
| ![image](https://github.com/user-attachments/assets/b4b49b2e-612a-4e37-88b8-2fc67c5679a1) | Pontan | 8000 |

## Power-Ups
How Power-Ups Work
Power-ups are hidden behind soft blocks and must be uncovered by explosions. Once collected, their effects last for the entire game (unless Bomberman loses a life). If you do lose a life, all power-ups reset and Bomberman starts from scratch.

The Power-ups and their effects

| Icon | Power | Description |
| ----------- | ----------- | ----------- |
|![](https://static.wikia.nocookie.net/bomberman/images/f/f0/FAMICOM_Item1.png/revision/latest?cb=20220515131218)| Bomb Power-up | Increases the number of bombs Bomberman can place at once. |
|![](https://static.wikia.nocookie.net/bomberman/images/3/3f/FAMICOM_Item2.png/revision/latest?cb=20220515140000)| Flame Power-up | Expands the explosion radius, making it easier to destroy blocks and enemies. |
|![](https://static.wikia.nocookie.net/bomberman/images/6/63/FAMICOM_Item3.png/revision/latest?cb=20220515140015)| Speed Power-up | Boosts Bomberman’s movement speed for quicker navigation. |
|![](https://static.wikia.nocookie.net/bomberman/images/b/ba/FAMICOM_Item5.png/revision/latest?cb=20220518105712)| Wall Pass | Allows Bomberman to walk through soft blocks, providing better escape routes. |
|![](https://static.wikia.nocookie.net/bomberman/images/1/19/FAMICOM_Item6.png/revision/latest?cb=20220518105726)| Bomb Pass | Lets Bomberman walk over bombs instead of being blocked by them. |
|![](https://static.wikia.nocookie.net/bomberman/images/3/3d/FAMICOM_Item7.png/revision/latest?cb=20220518105740)| Flame Pass| Grants immunity to bomb explosions, though enemies can still harm him. |
|![](https://static.wikia.nocookie.net/bomberman/images/7/75/FAMICOM_Item8.png/revision/latest?cb=20220518105750)| Invincible | Allows Bomberman to be immune to bomb blasts and enemies for 30 seconds. |
|![](https://static.wikia.nocookie.net/bomberman/images/0/09/FAMICOM_Item4.png/revision/latest?cb=20220518020254)| Remote Control | Bombs can now be manually detonated with the B Button.|

# Controls
The game has 5 control inputs, those are:
- D-Pad: Move Bomberman.
- A Button: Lays down a Bomb.
- B Button: Detonate Remote Bomb.
- Start Button: Pause the game.
- Select Button: Toggle menu options.


