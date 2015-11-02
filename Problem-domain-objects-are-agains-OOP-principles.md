It is completely fair to tell that the problem domain classes described earlier go against the OOP principle of putting data and operations on that data in the same program module — in a class. Seriously, why `RectangleProperties.maxX(r)` instead of `r.maxX()`?


PDC approach intentionally separates data and operations on that data in a manner closer to functional programming.

There are two reasons behind this.

First is that there is a possibly infinite number of operations we can define for a PDC, and if we put them all in the PDC, it will approach infinite size, which is against the general good practice of keeping program modules as small as possible. However, if we keep operations separate from the PDC definition, we can create a possibly infinite amount of small modules which define operations on the PDC, which is much better.

The second is that, apart from the creator of the library, there are users of the library who want to extend it. Users of the library can't add operations to existing classes, so in order to define an operation on your `Rectangle` class, for example, they'd have to create their own modules. It creates inconsistency if some of the operations on `Rectangle` are in the `Rectangle` class itself, and others are in user modules. Thus, separating the operations on `Rectangle` from the rectangle class, we blur the distinction between "designer defined operations" and "user defined operations".