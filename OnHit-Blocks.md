OnHit Blocks
============

These blocks deal with the orb colliding with other objects.


On Hit
------

![On Hit block](images/OnHit.png)

```Javascript
function onHit( orb, other ) {

}
```


Is Hit Object Moveable
----------------------

![Is Hit Object Moveable block](images/IsHitObjectMoveable.png)

```Javascript
other.rigidbody && !other.rigidbody.isKinematic
```