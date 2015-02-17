Control Blocks
==============

These blocks manage the flow of control in a spell.


On Create
---------

![On Create block](images/OnCreate.png)

```Javascript
function onCreate( orb ) {

}
```

When the spell starts, the orb is created. It is from here that the spell you write begins. This function is only called once.


On Activate
-----------

![On Activate block](images/OnActivate.png)

```Javascript
function onActivate( orb ) {

}
```

This is triggered when the activate key (F by default) is pressed, however many times it is pressed. This is useful for telling a spell to start doing something else at your command.


Call Function
-------------

![Call Function block](images/CallFunction01.png)

![Call Function block, filled in](images/CallFunction02.png)

```Javascript
orb.setTimeout("function", variable);
```

This calls a given function with a given delay before doing so. This is good for repetitive calls, where no delay would cause the game to slow down.

It should be noted that other operations will not wait for this to be carried out.


Repeat Function
---------------

![Repeat Function block](images/RepeatCallFunction01.png)

![Repeat Function block, filled in](images/RepeatFunction02.png)

```Javascript
orb.setInterval("function", variable);
```

This calls a given function with a given delay before doing so, over and over until the spell is over.


Destroy Orb
-----------

![Destroy Orb block](images/DestroyOrb.png)

```Javascript
orb.destroySelf();
```

The orb is destroyed, ending the spell.