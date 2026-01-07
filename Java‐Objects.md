Everytime when I try to explain object to other people I always say "We are creating our own datatype",
because that is all that it boils down to.

Objects are simply a data-containers to store multiple variables.

Let's say we want to create a new datatype that can store two numbers, X and Y. And we want to call that datatype Position.

We simply need to create a new class with the name of our own datatype capitlized, so with a **BIG** letter at the front.
```java
public class Position {

}
```

Now we have to say what variables we want to store in our Position datatype
```java
public class Position {
    public int x;
    public int y;
}
```
See how we are not using `static`, that is because our Position can have different states for x and y in each copy. 
For a greater explenation look [Here](https://github.com/Nico44YT/Wiki/wiki/Java%E2%80%90StaticVersusNonStatic)

To now use our new Positions it's quite trivial.

```java
public class Main {
    public static void main(String[] args) {
    
        Position pos1 = new Position();
        pos1.x = 2;
        pos1.y = 5;
    
    }
}
```