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

To finally see the magic words appear in our console we will need to use `System.out.print`

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.print("Hello World");
    }
}
```

Now you might have some questions like what's the semicolon `;` or the quotations marks `"` for, well semicolons tell the compiler that this is the end of this instruction. And the quotations are there to tell the compiler to treat everything inside of them as text, and not instructions to execute.

# Variables

**Variables simply let you store data, that is it.**

Let's say we want to modify our Hello World program to use a variable.

Well we need to first tell it what type of variable we want to create,
The most basic variable types are:
- Integers
- Floats
- Booleans
- Strings

Integers and Floats let's you store numbers, Booleans only true/false, so we will need a String.

```java
public class HelloWorld {
    public static void main(String[] args) {
        String text = "Hello World";
        System.out.print(text); // <- Prints Hello World
    }
}
```

To break down what happened we first look at how we created our variable,
```java
String text = "Hello World";
```
- `String` is the type of data we want to store.
- `text` is the name of our variable.
- `=` the equals sign tells the compiler to immediatally assign a value to our variable.
- `"Hello World"` is simply the data we put in our variable.
- `;` end of instruction.

Now what if we want to store numbers, in java we have a few choices of what datatype to use for numbers:
- `byte`
- `short`
- `int`
- `long`
- `float`
- `double`

But what are the differences between these?

Well the main distinction of these is which type of numbers to store and how large that number can be.


`byte`, `short`, `int`, `long` can only store Integer numbers so only whole numbers without any decimals.

`float`, `double` can also store Integer numbers but also decimals with them.

[Skip technical explenation](https://github.com/Nico44YT/Wiki/wiki/JavaBasics#coming-back-to-variables)
## **Really Technically Explenation Inbound**

To answer the question of how large a number we can store is, we have to dive deep into how computers work, precisely we need to dive into the world of binary.

Your computer stores everything as 1's and 0's, from pictures of your cat to your favorite video games at the end it's just numbers being arranged in a special order.

But what does this have to do with the size limitation of our numbers now?

Well there is something called a Byte, one singular Byte stores 8 Bits, so eight 1's and 0's.

A Byte has 256 different states, so in theory you can store numbers from 0 - 255 in one Byte, but what about negative numbers?

Well you need to somehow keep track of if a number is negative or not, the simplest way to tell if a number is negative is to say, that the most significant bit of a byte so the one all the way to the left. Is now a Flag or simply a Toggle.
```
V
0000_0000
```
You can still represent 255 different states but the effective number range has changed, from 0 - 255 to now -128 to 127.

How do we know what number in a byte has what value, for simplicity we will take a Nibble, half of a Byte, so just 4-Bits.

With only one bit we can represent 2 states, 0 and 1.

Now if we have two bits our range increases, we can now represent 4 states.
So numbers from 0, 1, 2 and 3.

** W.I.P **

## Coming back to variables

TLDR:
- `byte`, `short`, `int`, `long` Only store whole numbers.
- `float`, `double` Store whole numbers along with decimals.

Rule of thumb: use `int`s when you need to store a number, `float`s if you want to store a number with decimals. And their bigger variants `long` for ints and `double` for floats if you want to store larger numbers.

