<img width="600" height="600" alt="Watchtower" src="https://github.com/user-attachments/assets/617d7a36-48a3-431e-a547-d13777cf4f7d" />

The Watchtower is a hostile mob entity. It appears as a black cloud with a single blinking eye atop a tall, thin black tower that is approximately 38 blocks tall. 

# Spawning
The Watchtower has a 1/18000 chance per tick of spawning at night. It will spawn 60-100 blocks away from a random player in the Overworld. There are no indicators for a Watchtower spawning. 

# Behaviour
The Watchtower does not move, and will idly blink when not actively affecting any players. When it comes into view of a player, it will drag their camera to look at its eye directly, causing them to take 2 damage every 15 ticks until they die. Player deaths are announced with a custom death message:
> [player] had a killer headache

A player can stop taking damage by obstructing their view of the Watchtower (e.g. walking behind a wall), or wearing a carved pumpkin. The Watchtower can be stunned by attacking its eye, causing it to wince for the amount of damage * 10 ticks. The player will not take damage for the duration of the wincing.

When the night ends, the Watchtower becomes inactive and its cloud dissipates, leaving only the pillar model. This inactive state lasts until the player looks away, at which point the Watchtower will despawn altogether.

# Notes
1. Looking at a Watchtower through glass does not cause a player to take damage.
2. The Watchtower's eye and pillar have [two separate hitboxes](https://file.garden/aoOPVSeWox3TTueC/sscary/Watchtower/Screenshot%202026-08-17%20133444.png). The eye's hitbox must be hit in order to stun it.
3. Multiple Watchtowers can spawn at the same time.
4. The Watchtower's damage bypasses armour, but not protection enchantments.

# Trivia
* The Watchtower was created as a counter to players making their own watchtowers to look out for horror entities. 
* The Watchtower's design was inspired by the Eye of Sauron from Lord of the Rings.
* The Watchtower was initially named "Eyestalk" before the current name was [suggested](https://file.garden/aoOPVSeWox3TTueC/sscary/Watchtower/Screenshot%202026-08-17%20030735.png) by Discord user rocketaaaaaa.
* The Watchtower's cloud is procedurally animated.
* Some unused mechanics and animations for the Watchtower are:
  * An idle ["searching"](https://file.garden/aoOPVSeWox3TTueC/sscary/Watchtower/where.gif) animation that would have had a random chance to play in place of the current blinking one.
  * An ["eyeroll"](https://file.garden/aoOPVSeWox3TTueC/sscary/Watchtower/eyeroll.gif) animation which would have played if a player tried attacking the Watchtower.
    * This was before the stun mechanic was created
  * A [flickering animation](https://file.garden/aoOPVSeWox3TTueC/sscary/Watchtower/DeathEye.gif) that would have played after the eyeroll
    * During this, the Watchtower would continuously deal the player damage until they died, even if they went behind cover.
* The carved pumpkin mechanic was inspired by a [comment](https://youtu.be/0uxUZ8iXA5Q?t=544) made by youtuber notpieter.


