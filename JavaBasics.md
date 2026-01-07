# Hello World
Hello World the very first program you write in nearly all languages, and it's not different in Java.

_In this guide I will not show you how to run nor how to setup a java project_

To print out these famous words to the console we need some steps for the computer to execute _duh_

But in Java it's a bit different than simply writing 
```python
print("Hello World")
```

Java has Classes, Methods and Object.
To start out we will always need a Class, _tough in recent Java versions like 21+ that is not necessary anymore, for the sake of explenation we will need one tough._

```java
public class HelloWorld {

}
```

This is the most basic class you can have, because it's empty, there is nothing inside of it and we cannot execute any java code yet. We are missing the `main` method the actually entrypoint and start off point of our program.

```java
public class HelloWorld {
    public static void main(String[] args) {
    
    }
}
```

Now this might seem overwhelmingly much to simply print out Hello World, but I will explain everything later, for now it's not important.

To finally see the magic words appear in our console wee will need to use `System.out.print`

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.print("Hello World");
    }
}
```

Now you might have some questions like what's the semicolon `;` or the quotations marks `"` for, well semicolons tell the compiler that this is the end of the this instruction. And the quotations are there to tell the compile to treat everything inside of them as text, and not instructions to execute.