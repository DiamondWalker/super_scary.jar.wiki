The bizarro spawn event is one of the [relog events](https://github.com/DiamondWalker/super_scary.jar/wiki/Special-Events#Relog-Events). It has a 1 in 8 chance of occurring, but only if the world's bizarroEncounters value is equal to or greater than 3. It overrides all other relog events, preventing them from happening at the same time.

The event will cause [Bizarro](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro) to spawn directly in front of the player.

This event increases the world's bizarroEncounters counter<sup>[1](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro-Spawn#Notes)</sup> <sup>[2](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro-Spawn#Notes)</sup>.

# Notes
1. This has no visible effects. The only thing the bizarroEncounters value influences is whether or not this event can occur; if you have already encountered the Bizarro Spawn event, it means you have reached the required threshold and increasing the value further will not have any effect.
2. The bizarroEncounters value can only be increased by one event at a time. If two relog events occur simultaneously and both attempt to increase the value, it will still be increased by only 1.