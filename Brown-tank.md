# About
The Brown tank (RGB: 150/80/0) is the first hostile enemy tank that the player encounters. It is the easiest AI-controlled tank to defeat, and gives 1 coin when destroyed. This tank does not move by itself (but it can be pushed by another tank). 

This tank, along with the Gray tank, is the most common tank in the random level generator. 

The Brown tank uses the passive "wander" turret behavior. It shoots occasionally if you lie in its line of sight. 

# Strategy
The Brown tank will not actively hunt you down, so feel free to directly confront the Brown tank. Get the Brown tank in your line of sight and fire 2 bullets at it, to cancel out if it shoots at you. The Brown tank will always predictably fire directly at you, so you can dodge bullets by always moving.

# Technical details
* Internal name: brown (TankBrown)
* Coin value: 1
* Spawn weight: 1
* Maximum bullets this tank can have on screen: 1
* Shot cooldown: 1.2-1.8 sec
* Turret speed: 0.01
* Turret AI type: wander
* Motion: disabled
* Bullet: normal
  * Bullet speed: 6.25
  * Bullet bounces: 1
  * Bullet effect: regular trail
  * Bullet damage: 1
  * Bullet size: 10
* Time between changing turret spin direction: 5-10 sec
