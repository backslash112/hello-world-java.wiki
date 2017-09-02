```
(1) List<?> myList = new ArrayList<?>();
(2) ArrayList<?> myList = new ArrayList<?>();
```
Almost always the first one is preferred over the second one. <br>
The first has the advantage that the implementation of the List can change (to a LinkedList for example), without affecting the rest of the code. <br>
[StackOverflow: Type List vs type ArrayList in Java][Type List vs type ArrayList in Java]

[Type List vs type ArrayList in Java]: https://stackoverflow.com/a/2279059/2195426