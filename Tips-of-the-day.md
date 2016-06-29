Use Room.energyAvailable and Room.energyCapacityAvailable to determine how much energy all the spawns and extensions in the room contain.

Power banks appear only in neutral rooms that divide living sectors on the map.

Spawn extensions capacity increases on room levels 7 and 8.

Send emails to yourself with the function Game.notify to be aware of everything happening in the game.

A creep can execute some commands simultaneously in one tick, for example move+build+dropEnergy.

Increasing the reusePath option in the Creep.moveTo method helps saving CPU.

Use loop architecture to save CPU on the logic you do not have to run each tick.

Every creep dies after 1500 ticks , however you can prolong its life using
the Spawn.renewCreep method.

You can apply transfer and heal to another player’s creep, and transfer, build and repair to others’ structures.

Unless you use up your CPU limit each tick, it is stored for future use.

Use loop architecture to save CPU on the logic you do not have to run each tick.