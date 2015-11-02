This page presents a definition of "problem domain objects" that is used *only in the context of this library*.

Problem domain objects are objects that represent things in the problem domain. For example, in the domain of geometry computations, class `Rectangle` would represent a rectangle, `Circle` would represent a circle and so on.

Not all Java objects are problem domain objects. 

- `org.tendiwa.pipes.Fluid`, `java.util.Stream` or `java.util.function.Function` don't represent anything, they are a way to organize your code using predefined idioms.
- Java Collections are not problem domain objects either, they are collections of either 1) other collections or 2) problem domain objects.