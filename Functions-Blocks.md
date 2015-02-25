Functions Blocks
================

With these blocks, you can create functions and use them.


Function
--------

![Function block](images/Function.png)

```Javascript
function do_something {

}
```


Returning Function
------------------

![Returning Function block](images/ReturningFunction01.png)

![Returning Function block, filled in](images/ReturningFunction02.png)

```Javascript
function do_something {
    return variable;
}
```


Early Return
------------

![Early Return block](images/EarlyReturn01.png)

![Early Return block, warning](images/EarlyReturn02.png)

![Early Return block, filled in](images/EarlyReturn03.png)

```Javascript
function do_something {
    if (isTrue) {
        return 1;
    }

    return 0;
}
```

Function Call
-------------

![Function Call block](images/FunctionCall.png)

```Javascript
do_something()
```


Returning Function Call
-------------

![Returning Function Call block](images/ReturningFunctionCall.png)

```Javascript
do_something()
```