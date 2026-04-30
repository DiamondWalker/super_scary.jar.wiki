The relog sign is one of the [relog events](https://github.com/DiamondWalker/super_scary.jar/wiki/Special-Events#Relog-Events). It has a 1 in 3 chance of occurring, but will be overridden by the [Bizarro spawn](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro-Spawn) event should both be triggered at once.

A sign will be placed directly in front of the player. This sign will contain one of the following messages:
* {Reversed player name}<sup>[1](https://github.com/DiamondWalker/super_scary.jar/wiki/Relog-Sign#Notes)</sup> was here
* Welcome back
* We missed you
* Please don't leave us again
* Where have you been?

This event increases the world's bizarroEncounters counter only if the first message was selected<sup>[2](https://github.com/DiamondWalker/super_scary.jar/wiki/Relog-Sign#Notes)</sup>.

# Notes
1. This is the same name used by [Bizarro](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro) when mimicking this player.
2. The bizarroEncounters value can only be increased by one event at a time. If two relog events occur simultaneously and both attempt to increase the value, it will still be increased by only 1.