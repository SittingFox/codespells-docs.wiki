Orb Movement Blocks
===================

Movement of the orb is controlled here, from the orb's speed to whether or not the orb should orbit around the player.


Set Orb Speed
-------------

![Set Orb Speed block, stop](images/SetOrbSpeed01.png)

```Javascript
orb.setVelocity( 0 );
```

![Set Orb Speed block, slow](images/SetOrbSpeed02.png)

```Javascript
orb.setVelocity( 5 );
```

![Set Orb Speed block, medium](images/SetOrbSpeed03.png)

```Javascript
orb.setVelocity( 15 );
```

![Set Orb Speed block, fast](images/SetOrbSpeed04.png)

```Javascript
orb.setVelocity( 50 );
```


Orbit Player
------------

![Orbit Player block](images/OrbitPlayer01.png)

![Orbit Player block, filled in](images/OrbitPlayer02.png)

```Javascript
orb.orbitPlayer( distance, time );
```


Orbit Creator
-------------

![Orbit Creator block](images/OrbitCreator01.png)

![Orbit Creator block, filled in](images/OrbitCreator02.png)

```Javascript
orb.orbitCreator( distance, time );
```


Break Orbit
-----------

![Break Orbit block](images/BreakOrbit.png)

```Javascript
orb.disableOrbit();
```


Lock Orb to Player Rotation
---------------------------

![Lock Orb to Player Rotation block](images/LockOrbToPlayerRotation01.png)

![Lock Orb to Player Rotation block](images/LockOrbToPlayerRotation02.png)

```Javascript
orb.lockToPlayerRotation( distance );
```


Unlock Orb from Player Rotation
-----------------------------

![Unlock Orb from Player Rotation block](images/UnlockOrbFromPlayerRotation.png)

```Javascript
orb.unlockToPlayerRotation();
```


Turn Orb
--------

![Turn Orb block, left](images/TurnOrb01.png)

```Javascript
orb.turnLeft( 90 );
```

![Turn Orb block, up](images/TurnOrb02.png)

```Javascript
orb.turnUp( 90 );
```

![Turn Orb block, right](images/TurnOrb03.png)

```Javascript
orb.turnRight( 90 );
```

![Turn Orb block, down](images/TurnOrb04.png)

```Javascript
orb.turnDown( 90 );
```


Set Orb Rotation
----------------

![Set Orb block, random](images/SetOrbRotation01.png)

```Javascript
orb.transform.rotation = Random.rotation;
```

![Set Orb block, up](images/SetOrbRotation02.png)

```Javascript
orb.transform.rotation = Quaternion.LookRotation(Vector3.up, orb.transform.up);
```

![Set Orb block, down](images/SetOrbRotation03.png)

```Javascript
orb.transform.rotation = Quaternion.LookRotation(-Vector3.up, orb.transform.up);
```


Look At
-------

![Look At block, player](images/LookAt01.png)

```Javascript
orb.pointAtPlayer();
```

![Look At block, creator](images/LookAt02.png)

```Javascript
orb.pointAtOwner();
```