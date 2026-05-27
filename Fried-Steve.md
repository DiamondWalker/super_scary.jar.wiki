<img width="400" height="400" alt="Fried Steve" src="https://github.com/user-attachments/assets/f4f3c334-8553-453b-a0ef-c0d1698032be" />

Fried Steve is a hostile entity that periodically assaults the player. Fried Steve's name is never shown in-game, as it will always be displayed as a string of 4 to 10 obfuscated characters.

An attack by Fried Steve can only be survived if the player uses [Metaphysical Pepper Spray](https://github.com/DiamondWalker/super_scary.jar/wiki/Metaphysical-Pepper-Spray).
# Spawning
Fried Steve spawns at the end of his dedicated event. He will spawn directly in front of a random player in the game.
# Behavior
Fried Steve has multiple AI states. He initially spawns in his darkness state.

### Darkness
This state will start with the sound of a light switch being flipped and will make the player's screen turn black. The player will be fully immobilized during this state. After 10 ticks, Fried Steve will start playing an audio buildup, and after being in the darkness state for 50 ticks<sup>[1](https://github.com/DiamondWalker/super_scary.jar/wiki/Fried-Steve/Notes)</sup>, Fried Steve will automatically switch to the jumpscare state.

### Jumpscare
During the jumpscare state, the audio that started in the darkness state will continue and the player will still be unable to move. A red shader and throbbing effect will applied on the screen, and the camera will be locked on Fried Steve. During this state, the following messages will repeatedly be displayed on the player's screen:

* Nowhere to run
* Your time is up
* Found you
* No escape
* This is your end
* Say your prayers
* Don't struggle
* Farewell

Once Fried Steve has been in this state for 50 ticks, the affected player will instantly die. Fried Steve will then despawn after 20 more ticks. However, if the player uses the Metaphysical Pepper Spray at any point during the jumpscare state, the jumpscare state will be interrupted and Fried Steve will switch to his sprayed state, preventing the unavoidable death at the end of the jumpscare.

### Sprayed



### Chasing



### Caught



# Notes
1. The 40 ticks between the beginning of the audio and the state change is roughly equal to the duration of the sound effect's buildup.

# Trivia

