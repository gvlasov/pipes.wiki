Here is an example of a problem domain class:

```java
package org.tendiwa.rectangles;

public final class Rectangle {
    public final int x;
    public final int y;
    public final int width;
    public final int height;

    public Rectangle(int x, int y, int width, int height) {
        this.validateDimension("width", width);
        this.validateDimension("height", width);
        if (width < 1) {
            throw new IllegalArgumentException(
                "Wrong width "+width+"; must be >= 1"
            );
        }
        if (height < 1) {
            throw new IllegalArgumentException(
                "Wrong height "+height+"; must be >= 1"
            );
        }
        this.x = x;
        this.y = y;
        this.width = width;
        this.height = height;
    }

    private static void validateDimension(String name, int dimension) {
        if (dimension < 1) {
            throw new IllegalArgumentException(
                "Wrong " + name + " " + dimension + "; must be >= 1"
            );
        }
    }

    @Override
    public boolean equals(Object o) {
        // ...
    }

    @Override
    public int hashCode() {
        // ...
    }
}
```

A problem domain class (PDC) consists of:

- `public final` immutable fields;
- Single constructor with just assignments of parameters to fields;
- `Object#equals()` and `Object#hashCode()` implementations;
- If required, problem domain class can validate its arguments in the constructor.

A PDC shouldn't have any of these things:

- Implemented interfaces;
- Methods, either static or not, other than `Object#equals()`, `Object#hashCode()` and `private static` validation methods for constructor parameters.

A PDC must be:

- Final

These rules guarantee the simplicity of problem domain objects. All the operations on problem domain objects will be defined in terms of the public final fields of the PDO.