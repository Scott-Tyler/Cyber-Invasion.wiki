## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)

---

### Game Design

#### Objective
Evil Viruses are coming out of the internet, through technology in your house! Destroy them before they can get to you and corrupt your data!

#### Gameplay Mechanics
360 game field using ARKit
CoreML to identify and set spawn points
Tap to "fire" (will generate a bullet object that will travel on it's own)

#### Level Design
Level takes place inside SceneKit.
HUD has player score, player health, and flashing warnings if enemies spawn outside field of view.

[Back to top ^](#)

---

### Technical

#### Scenes
* Title scene
* Game Scene

#### Controls/Input
360 degree camera
Touch buttons to interact with them (will use MSButtonNode)
touch screen to fire during gameplay

#### Classes/Scenes
* Classes
  * MSButtonNode
  * SpawnPoint
  * Enemy
  * Bullet

* Scenes
  * Gamescene
  * Title Screen
  * Level end/pause
//LevelSel

[Back to top ^](#)

---

### MVP Milestones

#### Week 1 // Make doggo?, an app that uses coreML to identify pictures if they are dogs
_Work with CoreML to understand it's functionality, and to learn to use Firebase_. 
* create a simple UI in xCode to house the app. 
* implement CoreML functionality
* Implement firebase to allow users to create a profile. Profile wont do anything but will allow me to learn how Firebase works

#### Week 2 //Core game mechanics
_Develop core gameplay using ARKit_ 
* Create 3 spawn points around user at 3 different heights
* Spawn targets and allow them to move using circular motion, wave motion, linear motion, and random motion
* Implement tap to shoot action to destroy targets for score


#### Week 3 //Finish MVP
* Connect CoreML to set spawn points
* Allow enemies to come closer to player and affect health, enabling lose condition
* Implement Timer for a win condition. Goal is run the timer
* Make simple HUD


#### Week 4 //Extra features + Obstacles. Polish Polish Polish (sounds, animations, music, settings). Definitely Ship
* Incorporate background music and sound effects for shooting, hit, enemy hit and enemy warning
* Implement enemy variety based on movement patterns
* Ship game to app store

[Back to top ^](#)