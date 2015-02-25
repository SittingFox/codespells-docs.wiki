Blockly
=======

CodeSpells makes use of Google's block-based coding language called Blockly. The blocks represent pieces of Javascript.

![Example Blockly spell.](images/Blockly01.png)


Control
-------

*Main page: [[Control Blocks]]*

These blocks manage the flow of control in a spell.

|                   |                                                  |
| ----------------- | ------------------------------------------------ |
| [On Create]       | What happens at the point of the orb's creation. |
| [On Activate]     | What happens when the activate button is hit.    |
| [Call Function]   | Call a function with a delay before the call.    |
| [Repeat Function] | Repeat a function with a delay between calls.    |
| [Destroy Orb]     | Destroys the orb.                                |

[On Create]: Control-Blocks#on-create
[On Activate]: Control-Blocks#on-activate
[Call Function]: Control-Blocks#call-function
[Repeat Function]: Control-Blocks#repeat-function
[Destroy Orb]: Control-Blocks#destroy-orb


Orb Movement
------------

*Main page: [[Orb Movement Blocks]]*

Movement of the orb is controlled here, from the orb's speed to whether or not the orb should orbit around the player.

|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [Set Orb Speed]                 | Choose how fast the orb moves.                  |
| [Orbit Player]                  | Make the orb circle around the player.          |
| [Orbit Creator]                 | Make the orb circle around the spell caster     |
| [Break Orbit]                   | Make the orb stop circling around something.    |
| [Lock Orb to Player Rotation]   | Makes the orb stay in the player's viewpoint.   |
| [Unlock Orb from Player Rotation] | Frees the orb from the player's viewpoint.      |
| [Turn Orb]                      | Turns the orb by the given amount.              |
| [Set Orb Rotation]              | Make the orb face a certain direction.          |
| [Look At]                       | Make the orb face the player or spell create.   |

[Set Orb Speed]: Orb-Movement-Blocks#set-orb-speed
[Orbit Player]: Orb-Movement-Blocks#orbit-player
[Orbit Creator]: Orb-Movement-Blocks#orbit-creator
[Break Orbit]: Orb-Movement-Blocks#break-orbit
[Lock Orb to Player Rotation]: Orb-Movement-Blocks#lock-orb-to-player-rotation
[Unlock Orb from Player Rotation]: Orb-Movement-Blocks#unlock-orb-from-player-rotation
[Turn Orb]: Orb-Movement-Blocks#turn-orb
[Set Orb Rotation]: Orb-Movement-Blocks#set-orb-rotation
[Look At]: Orb-Movement-Blocks#look-at


Orb Properties
--------------

*Main page: [[Orb Properties Blocks]]*

The blocks here mostly fetch data on the orb.

|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [Lifetime]                      | The time since the spell started.               |
| [Orb Distance to Player]        | How far the orb is from the player.             |
| [Remaining Mana]                | How much mana the orb has left.                 |
| [Set Orb Color]                 | Change the color of the orb.                    |

[Lifetime]: Orb-Properties-Blocks#lifetime
[Orb Distance to Player]: Orb-Properties-Blocks#orb-distance-to-player
[Remaining Mana]: Orb-Properties-Blocks#remaining-mana
[Set Orb Color]: Orb-Properties-Blocks#set-orb-color


Orb Powers
----------

*Main page: [[Orb Powers Blocks]]*

Elemental orb power blocks are located here.

### Earth Orb ###
|                                 |                                                       |
| ------------------------------- | ----------------------------------------------------- |
| [Lower Sand]                    | Lower the sand below the orb.                         |
| [Lift Sand]                     | Lift the sand below the orb.                          |
| [Elastic Connection]            | Grab another object with the orb, pulling it with it. |
| [Break Elastic Connection]      | Makes the orb let go of an object attached to it.     |
| [Cast Orb with Spell]           | Cast another spell during the spell.                  |

[Lower Sand]: Orb-Powers-Blocks#lower-sand
[Lift Sand]: Orb-Powers-Blocks#lift-sand
[Elastic Connection]: Orb-Powers-Blocks#elastic-connection
[Break Elastic Connection]: Orb-Powers-Blocks#break-elastic-connection
[Cast Orb with Spell]: Orb-Powers-Blocks#cast-orb-with-spell


OnHit
-----

*Main page: [[OnHit Blocks]]*

These blocks deal with the orb colliding with other objects.

|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [On Hit]                         | What happens when the orb hits something.       |
| [Is Hit Object Moveable]       | Can the object hit by the orb move?             |

[On Hit]: OnHit-Blocks#on-hit
[Is Hit Object Moveable]: OnHit-Blocks#is-hit-object-moveable


Communication
-------------

*Main page: [[Communication Blocks]]*

Certain interactions between orbs can be done with these blocks, allowing communication between spells.

|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [Broadcast Message 20m]         | Send a short-range message to another orb.      |
| [Broadcast Message 75m]         | Send a mid-range message to another orb.        |
| [Broadcast Message 150m]        | Send a long-range message to another orb.       |
| [On Message Received]           | What to do when the orb receives a message.     |
| [Received message]              | The message from the other orb.                 |

[Broadcast Message 20m]: Communication-Blocks#broadcast-message-20m
[Broadcast Message 75m]: Communication-Blocks#broadcast-message-75m
[Broadcast Message 150m]: Communication-Blocks#broadcast-message-150m
[On Message Received]: Communication-Blocks#on-message-received
[Received message]: Communication-Blocks#received-message


Logic
-----

*Main page: [[Logic Blocks]]*

Blocks that are used for if conditions and boolean values are of this type.

### If ###
|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [If]                            | If conditional block.                           |
| [If, Else]                      | Conditional block with if and else.             |
| [If, Else If, Else]             | Conditional block with if, else if, and else.   |

[If]: Logic-Blocks#if
[If, Else]: Logic-Blocks#if-else
[If, Else If, Else]: Logic-Blocks#if-else-if-else

### Boolean ###
|                                 |                                                 |
| ------------------------------- | ----------------------------------------------- |
| [Comparator]                    | Compares two values.                            |
| [And/Or]                        | Checks multiple conditions.                     |
| [Not]                           | Not the value.                                  |
| [True/False]                    | For the values true or false.                   |
| [Null]                          | The value that means 'nothing'.                 |
| [Inline If]                     | Conditional block for a simple if and else.     |

[Comparator]: Logic-Blocks#comparator
[And/Or]: Logic-Blocks#andor
[Not]: Logic-Blocks#not
[True/False]: Logic-Blocks#truefalse
[Null]: Logic-Blocks#null
[Inline If]: Logic-Blocks#inline-if


Loops
-----

*Main page: [[Loops Blocks]]*

These blocks allow for creating loops of repeating code.

|                                 |                                                     |
| ------------------------------- | --------------------------------------------------- |
| [Repeat Number of Times]        | Repeat code as many times given.                    |
| [Repeat While/Until]            | Repeat code if the given variable is true or false. |

[Repeat Number of Times]: Loops-Blocks#repeat-number-of-times
[Repeat While/Until]: Loops-Blocks#repeat-number-of-times


Math
----

*Main page: [[Math Blocks]]*

Various number and math options, from random numbers to pi, are possible with these blocks.


Debug
-----

*Main page: [[Debug Blocks]]*

These blocks allow for writing Javascript code into your spells by hand.

|                                 |                                                     |
| ------------------------------- | --------------------------------------------------- |
| [Eval]                          | Allows you to use code written by hand.             |
| [String]                        | For using letters and words.                        |

[Eval]: Debug-Blocks#eval
[String]: Debug-Blocks#string


Variables
---------

*Main page: [[Variables Blocks]]*

The blocks here are for creating and using variables within a spell.

|                                 |                                                     |
| ------------------------------- | --------------------------------------------------- |
| [Set Variable]                  | Setup a variable.                                   |
| [Variable]                      | Make use of a variable.                             |

[Set Variable]: Variables-Blocks#set-variable
[Variable]: Variables-Blocks#variable


Functions
---------

*Main page: [[Functions Blocks]]*

With these blocks, you can create functions and use them.


|                                 |                                                      |
| ------------------------------- | ---------------------------------------------------- |
| [Function]                      | Setup a function.                                    |
| [Returning Function]            | Setup a function that returns a value.               |
| [Early Return]                  | End the function early and return a value.           |
| [Function Call]                 | Call a function.                                     |
| [Returning Function Call]       | Call a returning function and use what it gives you. |

[Function]: Functions-Blocks#function
[Returning Function]: Functions-Blocks#returning-function
[Early Return]: Functions-Blocks#early-return
[Function Call]: Functions-Blocks#function-call
[Returning Function Call]: Functions-Blocks#returning-function-call