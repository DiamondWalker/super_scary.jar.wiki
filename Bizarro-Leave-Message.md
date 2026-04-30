The bizarro leave message is one of the [relog events](https://github.com/DiamondWalker/super_scary.jar/wiki/Special-Events#Relog-Events). It has a 1 in 5 chance of occurring, but will be overridden by the [Bizarro Spawn](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro-Spawn) event should both be triggered at once.

20 to 60 ticks after the player joins the game, the server chat will show that [a user with a backwards spelling of the player's name](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro) has left the game.

This event increases the world's bizarroEncounters counter<sup>[1](https://github.com/DiamondWalker/super_scary.jar/wiki/Bizarro-Leave-Message#Notes)</sup>.

# Notes
1. The bizarroEncounters value can only be increased by one event at a time. If two relog events occur simultaneously and both attempt to increase the value, it will still be increased by only 1.