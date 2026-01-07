Static and non-Static that is an important distinction in java, and I see some people struggle with it at first.

Simply put:
- `static` things belong to the class.
- `non-static` things belong to the instance of that class, so the object created from that class.

In my opinion the difference between these two is explained the best through examples rather than a lot of words.

```java
public class Car {
    public String color;
    public int speed;

    public Car(String color, int speed) {
        this.color = color;
        this.speed = speed;
    }
}
```

Now, all of these variables are non-static, because
- A: they do not have the `static` keyword.
- B: You need a Car object to access `color` or `speed`

```java
public class Main {
    public static void main(String[] args) {
        Car redCar = new Car("Red", 100);
        
        System.out.println(redCar.color); // <- This will print out the color of the redCar object

        System.out.println(Car.color); // <- This is not possible! Because there is no object, 
                                       //    we are trying to access color from the Class.
    }
}
```




```java
public class Car {
    public String color;
    public int speed;
    public static int maxSpeed = 120;

    public Car(String color, int speed) {
        this.color = color;
        this.speed = speed;
    }
}
```
Now we have created a `static` variable with the value 120 already initialized.

This `static` variable can now be accessed with ```Car.maxSpeed``` since we do not need an object.

If you change a `static` variable anywhere it changes its value for everyone, but if you change a `non-static` variable it will only change for that one instance of that class.