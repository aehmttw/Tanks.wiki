# About
The Yellow tank is a hostile enemy tank that the player often encounters. It's fairly easy to defeat, and gives 2 coins when destroyed. This tank randomly wanders around the level, and shoots at you when it can hit you directly or bounce a bullet off the wall.

The Yellow tank uses the aggressive "bounce" turret behavior. It tries to shoot you, but if you are behind an obstacle it will try to bounce the bullet. It also lays mines randomly. It usually has at least 1 mine down at all times.

# Strategy
The Yellow tank does not try to hunt you down. It is faster than the Gray tank, but the same strategy works. The tanks tends to trap itself into corners while avoiding its own mine, making it easy to hit. Watch out for the random mines while attacking! They may seem quite harmless but being reckless is still a bad idea.

# Technical details
* Internal name: yellow (TankYellow)
* Coin value: 2
* Spawn weight: 0.5
* Maximum bullets this tank can have on screen: 1
* Shot cooldown: 0.4-0.6 sec
* Mine cooldown: 2.0-6.0 sec
* Maximum mines this tank can have on screen: 2
* Turret speed: 0.03
* Turret AI type: bounce
* Motion: enabled
* Speed: 1.5
* Bullet: normal
  * Bullet speed: 3.125
  * Bullet bounces: 1
  * Bullet effect: normal trail
  * Bullet damage: 1
  * Bullet size: 10
