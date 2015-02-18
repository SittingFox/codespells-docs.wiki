EarthOrb
========

One of the elemental orb types in CodeSpells. It is currently the only one available. Its powers are associated with controlling the rocks and ground. The power to "grab" rocks can work on other objects, giving Earth Spells even more uses.

EarthOrb Members
----------------

| Variables                       |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [[power_lowerSandActivated]]    | Whether or not to lower sand beneath the orb.   |
| [[power_lowerSandRadius]]       | The size of the area to lower sand.             |
| [[power_liftSandActivated]]     | Whether or not to raise sand beneath the orb.   |
| [[power_liftSandRadius]]        | The size of the area to raise sand.             |


| Functions                       |                                                         |
| ------------------------------- | ------------------------------------------------------- |
| [[breakPhysicalConnections]]    | Break any attachments the orb has with an object.       |
| [[createPhysicalConnection]]    | Create an attachment with the orb and another object.   |
| [[lowerSand]]                   | Controls lowering sand beneath the orb.                 |
| [[liftSand]]                    | Controls raising sand beneath the orb.                  |


Inherited Members
-----------------

### OrbSpawner ###

| Variable      |         |                                                 |
| ------------- | ------- | ----------------------------------------------- |
| [[airMana]]   | Single  | Amount of Air Mana remaining.                   |
| [[dead]]      | Boolean | Is it dead or not dead?                         |
| [[earthMana]] | Single  | Amount of Earth Mana remaining.                 |
| [[fireMana]]  | Single  | Amount of Fire Mana remaining.                  |
| [[waterMana]] | Single  | Amount of Water Mana remaining.                 |

| Functions            |                                                         |
| -------------------- | ------------------------------------------------------- |
| [[AddAirMana]]       | Increase amount of Air Mana.                            |
| [[AddEarthMana]]     | Increase amount of Earth Mana.                          |
| [[AddFireMana]]      | Increase amount of Fire Mana.                           |
| [[AddWaterMana]]     | Increase amount of Water Mana.                          |
| [[DepleteAirMana]]   | Decrease amount of Air Mana.                            |
| [[DepleteEarthMana]] | Decrease amount of Earth Mana.                          |
| [[DepleteFireMana]]  | Decrease amount of Fire Mana.                           |
| [[DepleteWaterMana]] | Decrease amount of Water Mana.                          |
| [[Kill]]             | Kills object.                                           |