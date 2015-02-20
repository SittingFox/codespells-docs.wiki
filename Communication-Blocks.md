Communication Blocks
====================

Certain interactions between orbs can be done with these blocks, allowing communication between spells.


Broadcast Message 20m
---------------------

![Broadcast Message 20m block](images/BroadcastMessage20m.png)

```Javascript
orb.broadcastMessageShort('');
```


Broadcast Message 75m
---------------------

![Broadcast Message 75m block](images/BroadcastMessage75m.png)

```Javascript
orb.broadcastMessageMedium('');
```


Broadcast Message 150m
----------------------

![Broadcast Message 150m block](images/BroadcastMessage150m.png)

```Javascript
orb.broadcastMessageFar('');
```

On Message Received
-------------------

![On Message Received block](images/OnMessageReceived.png)

```Javascript
function onReceivedMessage( orb, message ) {

}
```


Received Message
----------------

![Received Message block](images/ReceivedMessage.png)

```Javascript
message
```