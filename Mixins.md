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
public class AxeItemMixin {

}
```

The convention is to name your Mixin class the same as the vanilla class just with Mixin at the end, AxeItem + Mixin = AxeItemMixin.
That makes it easy trackdown bugs and for other developers to understand your codebase.

If you look into the code of the AxeItem class there are multiple methods