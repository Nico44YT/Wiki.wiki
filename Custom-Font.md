Create a new folder in your mods asset folder called `font`

```
resources
└ assets
  └ mod
    └ font
```
Put the font file (.ttf format) into the font folder and create a new .json file.

```json
{
  "providers": [
    {
      "type": "ttf",
      "file": "mod:my_custom_font.ttf",
      "size": 13,
      "oversample": 3
    }
  ]
}
```

`size` is responsable for the size of the font

`oversample` is responsable for how pixelated/smooth the font will be

Now create an `Identifier` with your mod id and the name of the .json file.
```java
public static final Identifier MY_FONT_ID = Identifier.of("mod", "my_custom_font");
```


Finally we can apply the custom font onto an item (or other places where the Text class is used).
```java
package tutorial.my_mod.items;

import net.minecraft.item.Item;
import net.minecraft.item.ItemStack;
import net.minecraft.text.Text;

public class MyItem extends Item {
    public MyItem(Item.Settings settings) {
        super(settings);
    }

    @Override
    public Text getName(ItemStack stack) {
        Text name = super.getName(stack);
        return Text.literal("").append(name).setStyle(name.getStyle().withFont((MY_FONT_ID)));
    }
}
```


>_Note:_
>_The provided example was written for version 1.20.1 specifically._
>_Knowledge may vary depenging on the version._