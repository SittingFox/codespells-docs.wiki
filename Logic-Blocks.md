Logic Blocks
============

Blocks that are used for if conditions and boolean values are of this type.


If Blocks
---------

### If ###

![If block](images/If01.png)

![If block, filled](images/If02.png)

```Javascript
if (isTrue) (

}
```


### If, Else ###

![If, Else block](images/IfElse01.png)

![If, Else block](images/IfElse02.png)

```Javascript
if (isTrue) (

} else {

}
```


### If, Else If, Else ###

![If, Else If, Else block](images/IfElseIfElse01.png)

![If, Else If, Else block](images/IfElseIfElse02.png)


```Javascript
if (number < 2) (

} else if (number > 2) {

} else {

}
```

Boolean
-------

### Comparator ###

![Comparator block, equal to](images/Comparator01.png)

![Comparator block filled in, equal to](images/Comparator01var.png)

```Javascript
number == 0
```


![Comparator block, not equal to](images/Comparator02.png)

![Comparator block filled in, not equal to](images/Comparator02var.png)

```Javascript
number != 0
```


![Comparator block, less than](images/Comparator03.png)

![Comparator block filled in, less than](images/Comparator03var.png)

```Javascript
number < 0
```


![Comparator block, less than or equal to](images/Comparator04.png)

![Comparator block filled in, less than or equal to](images/Comparator04var.png)

```Javascript
number <= 0
```


![Comparator block, greater than](images/Comparator05.png)

![Comparator block filled in, greater than](images/Comparator05var.png)

```Javascript
number > 0
```


![Comparator block, greater than or equal to](images/Comparator06.png)

![Comparator block filled in, greater than or equal to](images/Comparator06var.png)

```Javascript
number >= 0
```


### And/Or ###

![And/Or block, and](images/AndOr01.png)

![And/Or block filled in, and](images/AndOr01var.png)

```Javascript
isTrue && number == 0
```


![And/Or block, or](images/AndOr02.png)

![And/Or block filled in, or](images/AndOr02var.png)

```Javascript
isTrue || number == 0
```


### Not ###

![Not block](images/Not01.png)

![Not block, attached to variable](images/Not02.png)

```Javascript
!isTrue
```


### True/False ###

![True/False block, true](images/TrueFalse01.png)

```Javascript
true
```

![True/False block, false](images/TrueFalse02.png)

```Javascript
false
```


### Null ###

![Null block](images/Null.png)

```Javascript
null
```


### Inline If ###

![Inline If block](images/InlineIf01.png)

![Inline If block, filled](images/InlineIf02.png)

```Javascript
isTrue ? 0 : 1
```