Mixins are a way to _somewhat_ easily modify vanilla behaviour (or even from other mods), without changing the actually code of the game.

## Setup
**The following steps may be skipped if you used a mod template or mod generator, tough it's still important to understand**

To use mixins a new file has to be created in your `src/main/resources` directory _(the same directory where your fabric.mod.json lives)_, the format being `mod_id.mixins.json` _(replace `mod_id` with your mod_id)_

The file structure looks like this:
```jsonc
{
  "required": true,
  "minVersion": "0.8",
  "package": "tutorial.my_mod.mixins",
  "compatibilityLevel": "JAVA_17",
  "mixins": [

  ],
  "client": [

  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

Now that we have created a `mod_id.mixins.json` we need to declare it in our `fabric.mod.json`:

```json {highlight: [2,4]}
{
  "schemaVersion": 1,
  "id": "mod_id",
  "version": "${version}",
  "name": "Tutorial mod",
  "description": "",
  "authors": [
  ],
  "contact": {
  },
  "license": "GPL-3.0",
  "icon": "",
  "environment": "*",
  "entrypoints": {
    "client": [
      "tutorial.my_mod.client.ClientMain"
    ],
    "main": [
      "tutorial.my_mod.Main"
    ]
  },

  "mixins": [
    "mod_id.mixins.json"
  ],

  "depends": {
    "fabricloader": ">=${loader_version}",
    "fabric": "*",
    "minecraft": "~${minecraft_version}"
  }
}
```

## Writing Mixins

To actually write mixins and change code behaviour we need to create a new package in our mod, `tutorial.my_mod.mixins` _(Only `@Mixin` classes are allowed in this package)_

Let's assume we want to add Bark into our mod that you can get from stripping a log, without mixins it's near to impossible.

```java
@Mixin(AxeItem.class) // <- This is the vanilla class we want our code to mix in (See the joke?)
public abstract class AxeItemMixin {

}
```

The convention is to name your Mixin class the same as the vanilla class just with Mixin at the end, AxeItem + Mixin = AxeItemMixin.
That makes it easy trackdown bugs and for other developers to understand your codebase.

* [@Inject](https://github.com/Nico44YT/Wiki/wiki/Mixins#inject)
* [@WrapOperation](https://github.com/Nico44YT/Wiki/wiki/Mixins#wrapoperation)
* [@WrapMethod](https://github.com/Nico44YT/Wiki/wiki/Mixins#wrapmethod)
* [@Pseudo](https://github.com/Nico44YT/Wiki/wiki/Mixins#pseudo)

***

# @Inject

The easiest way to alter vanilla behaviour of a class is with `@Inject` it simply injects your own code into a vanilla method. @Inject has a few parameters, `id`, `method`, `target`, `slice`, `at`, `cancellable`, `locals`, `remap`, `require`, `expect`, `allow`, `constraints`, `order`. For now we will only discuss `method` and `at` those two are necessary, the others are optional.

The `method` parameter indicates the method you want to inject your code into, in our example it's the `useOnBlock` method inside of `AxeItem`
The `at` parameter indicates where inside of the method our code should get injected with the help of `@At`. The simplest are `HEAD`, `TAIL`, `RETURN` and `INVOKE`.


`HEAD` injects the code at the head of a method, before any vanilla code is executed.
```java
@Inject(method = "example", at = @At("HEAD"))
private int example() {
   // <--- Injected Code is placed here
   // Other vanilla code
   return 0;
}
```

`TAIL` injects the code at the end of a method, after all of the vanilla code got executed, but before the return statement is called.
```java
@Inject(method = "example", at = @At("TAIL"))
private int example() {
   // Other vanilla code
   if(value == 0) {
       // Other vanilla code
       return 1;
   }
   // More vanilla code
   // <--- Injected Code is placed here
   return 0;
}
```

`RETURN` injects the code at before every return statement of a method.
```java
@Inject(method = "example", at = @At("RETURN"))
private int example() {
   // Other vanilla code
   if(value == 0) {
       // Other vanilla code
       // <--- Injected Code is placed here
       return 1;
   }
   // More vanilla code
   // <--- Injected Code is placed here
   return 0;
}
```

`INVOKE` is special from the others we've already looked it `INVOKE` requires another argument inside of `@At`, that being `target`.
`INVOKE` lets you add code before a method is called in the vanilla method.

```java
@Inject(method = "example", at = @At("INVOKE", "Lnet/minecraft/path/to/class/SomeVanillaClass;executeSomeCode()V"))
private int example() {
   // Other vanilla code
   if(value == 0) {
       // <--- Injected Code is placed here
       SomeVanillaClass.executeSomeCode();
   }
   // More vanilla code
   // <--- Injected Code is placed here
   SomeVanillaClass.executeSomeCode();
   return 0;
}
```


Real world examples:

This would print out the block position of the block that would be right clicked with an item of the `AxeItem` class.
Note the method name, it's composed of two parts separated by a `$` sign, again this is convention. Normally `mod_id$injected_method_name` to easily figure out what mod is breaking what.
```java
@Inject(method = "useOnBlock", at = @At("HEAD"))
private void mod_id$useOnBlock(ItemUsageContext context, CallbackInfoReturnable<ActionResult> cir) {
    System.out.println(context.getBlockPos);
}
```

# @WrapOperation

If we want to change or redirect vanilla code execution without *severely* breaking other peoples mods `@WrapOperation` is the thing that's used.

<img width="240" height="139" alt="image" src="https://github.com/user-attachments/assets/176e5c2b-2c1d-4a33-abed-4342f8d79dba" />

*this is not actual minecraft game code*
```java
public class PigEntity extends AnimalEntity {
    public PigEntity() {
        super();
    }

    public void onInteraction(PlayerEntity player, Item handItem) {
        if(isHungry) {
            if(canEat(handItem)) isHungry = false;
        }
    }

    public boolean canEat(Item item) {
        return item == Items.WHEAT;
    }
}
```
So let's say we want to change the result of `canEat()` inside of `onInteraction()` so the pig can also eat apples.

`original.call()` executes the original method so we need to supply it with every parameter necessary.
We also could not execute it to alter the behaviour completely.

```java
@Mixin(PigEntity.class)
public abstract class PigEntityMixin {
    @WrapOperation(method = "tick()V", at = @At(value = "INVOKE", target = "Lnet/minecraft/entity/PigEntity;canEat(Lnet/minecraft/item/Item;)B"))
    private boolean mod_id$canEat(Item item, Operation<Boolean> original) {
        return item == Items.APPLE || original.call(item);
    }
}
```

What essential is happening when `onInteraction()` is called inside of `PigEntity`:
```java
public void onInteraction(PlayerEntity player, Item handItem) {
    if(isHungry) {
        if(mod_id$canEat(item)) isHungry = false;
    }
}

public boolean mod_id$canEat(Item item) {
    return item == Items.APPLE || original$canEat(item);
}

public boolean original$canEat(Item item) {
    return item == Items.WHEAT;
}

```

# @WrapMethod
In our previous example in `@WrapOperation` we altered the result of a method call inside another method, the down fall of this is we would need to change it in every method possible, that is simply not sensible or reasonable. That is why we can change the method result entirely with `@WrapMethod`.

*we well reuse our `PigEntity` from before*
```java
public class PigEntity extends AnimalEntity {
    public PigEntity() {
        super();
    }

    public void onInteraction(PlayerEntity player, Item handItem) {
        if(isHungry) {
            if(canEat(handItem)) isHungry = false;
        }
    }

    public boolean canEat(Item item) {
        return item == Items.WHEAT;
    }
}
```

```java
@Mixin(PigEntity.class)
public abstract class PigEntityMixin {
    @WrapMethod(method = "canEat")
    private boolean mod_id$canEat(Item item, Operation<Boolean> original) {
        return item == Items.APPLE || original.call(item);
    }
}
```

# @Pseudo