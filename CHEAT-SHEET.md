# Strip Layers

## Layer Numbering

|Symbol(s)|Description|See also|
|:---:|---|---|
|**1, 2, 3 ...**|Strip layers are added in order of appearance and stripped in reverse. The layer having the lowest number is never stripped. Numbers may appear multiple times for different strip layers. Strip layers of the same number will be added and stripped at the same time.|[PICKING&nbsp;YOUR&nbsp;OUTFIT](./1.-PICKING-YOUR-OUTFIT)|
|**SYNTAX**|`<layer number><blank><layer name>`||
|**EXAMPLE**|`4 Pants`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ Example Outfit.strip
|   |   |__ ...
|   |   |__ 1 Base avatar
|   |   |__ ...
|   |   |__ 4 Pants
|   |   |       Evas - Pants (link)
|   |   |__ ...
:   :
```

## Avoid Clipping

|Symbol(s)|Description|See also|
|:---:|---|---|
|**-**|To avoid clipping - meaning one item of clothing seemingly poking through one above it - items can be attached/detached as part of the sequence.|[CLIPPING](./5.-HOW-TO-DEAL-WITH-CLIPPING)|
|**SYNTAX**|`<on-layer number>-<off-layer number><blank><layer name>`||
|**EXAMPLE**|`3-5 Bra`||

```

#RLV
|   ...
|__ Stripper outfits
|   |__ Example Outfit.strip
|   |   |__ ...
|   |   |__ 1 Base avatar
|   |   |__ ...
|   |   |__ 3-5 Bra
|   |   |       Moonie - Lace Bra (link)
|   |   |__...
|   |   |__ 5 Blouse
|   |   |       Evas - Pink Blouse (link)
|   |   |__...
:   :
```

In this example the `Bra` is added when the `Blouse` is removed (on step `5`). When stripping further down, the `Bra` is finally removed on step `3`. The whole process works also in reverse: When dressing up, the `Bra` is attached on step `3` and detached on step `5`, so it won't clip through the `Blouse`.

## Reuse external Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**\\**|Include a folder outside of the current outfit folder. The included folder can be used by multiple outfits. It avoids having to use redundant copies of items and allows to quickly update items across all outfits, if necessary.|[SHORTCUTS](./6.-SHORCUTS-TO-FREQUENTLY-USED-ITEMS)|
|**SYNTAX**|`<layer number><blank>\<folder 01>[\<folder 02>\..]`||
||`<on-layer number>-<off-layer number><blank>\<folder 01>[\<folder 02>\..]`||
|**EXAMPLE**|`3 \Clothes\Evas Pants`||
||`3-5 \Clothes\Moonies Lace Bra`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ Example Outfit.strip
|   |   |__ ...
|   |   |__ 4 \Clothes\Evas Pants
|   |   |       Evas - Pants (link)
|   |   |__ ...
:   :
```

The above line `4 \Clothes\Evas Pants` would load the contents of the `Evas Pants` folder

```
#RLV
|__...
|__Clothes
|   |__...
|   |__Evas Pants
|   |      Evas - Pants (link)
|   |__...
:
```

## Replace current Outfit

|Symbol(s)|Description|See also|
|:---:|---|---|
|__*__|Replace the entire previously worn outfit before attaching items of the new outfit. Very similar to SL's Replace Current Outfit feature in the inventory. Be sure to include all parts of your base avatar in the folder.|[REPLACE&nbsp;OUTFIT](./8.-REPLACE-THE-CURRENT-OUTFIT)|
|**SYNTAX**|`<layer number>-*<blank><layer name>]`||
||`<layer number>-*<blank>\<folder 01>[\<folder 02>\..]`||
|**EXAMPLE**|`1-* Base Avatar`||
||`1-* \Avatars\Curvy`||

```

#RLV
|   ...
|__ Stripper outfits
|   |__ Example Outfit.strip
|   |   |__ ...
|   |   |__ 1-* Base avatar
|   |   |       My Mesh Body (link)
|   |   |       My Mesh Head (link)
|   |   |       Skin (link)
|   |   |       Eyes (link)
|   |   |__ ...
:   :
```

The above example `1-* Base avatar` causes the [LG] anyStrip to replace the current outfit entirely with the contents of the `Example Outfit`.

> [!TIP]
> Items that are shared between the current outfit and the outfit to be loaded will not be detached. This is why it is recommended to use linked items.

```

#RLV
|   ...
|__ Bodies
|   |__ Curvy
|           My Mesh Body (link)
|           My Mesh Head (link)
|           Skin (link)
|           Eyes (link)
|           ...
:
|__Stripper outfits
|   |__Example Outfit.strip
|   |   |__1-* \Bodies\Curvy
:   :   :
```

> [!TIP]
> You can reference a base avatar folder located outside of the current outfit folder. This way you can use the same base avatar configuration for multiple outfits!

# Include shared Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**!**|Include a folder outside of the current outfit folder. It can be used by multiple outfits.|[SHARED&nbsp;FOLDERS](./4.-ACCESSORIES#shared-accessories-folders)|
|**SYNTAX**|`!<blank>\<folder 01>[\<folder 02>\..]`||
|**EXAMPLE**|`! \Shared Accessories`||

```
#RLV
|   ...
|__ Shared Accessories
|   |__ # Piercing
|   |       My Piercing (link)
|   |__ @ Cocktail Glass
|   |       My Cocktail Glass (link)
|   |__ @ Cellphone ...
|   ...
:
|__ Stripper outfits
|   |__ My first outfit.strip
|   |   |__ ! \Shared Accessories
|   |   |__ # Cuffs
|   |   |       My Cuffs (link)
|   |   ...
|   |   |__ 2 Panties
|   |   |__ 3 Bra
|   |   ...
|   |   |__ @ Gag
|   |           My Gag (link)
:   :
```
> [!NOTE]
> It is - in theory - possible to also include strip stages (see chapter [PICKING YOUR OUTFIT](./1.-PICKING-YOUR-OUTFIT)) in a shared accessories folder. And - in theory - it would allow to created nested folder structures (included folders containing other included folders, etc.), which can be useful in scenarios where a user has a great number of avatars or avatar components, such as various different mesh bodies and mesh heads. However, it is not recommended to do so unless you know what you're doing. It may obfuscate the outfit structure and lead to issues loading outfits. 

# Accessories Folders

## Private Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**~**|A private accessories folder. It will only be visible to the wearer of the [LG] anyStrip. Can be useful to e.g. make HUDs easily accessible.|[PRIVATE&nbsp;FOLDERS](./4.-ACCESSORIES#private-accessories-folders)|
|**SYNTAX**|`~<blank><folder name>`||
|**EXAMPLE**|`~ Private`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ My first outfit.strip
|   |   |__ ~ HUDs
|   |   |   |__ # Body
|   |   |           Bodymesh Classic HUD (link)
|   |   |   |__ # Head
|   |   |           UvoX Head HUD (link)
|   |   |__ ...
|   |   ...
|   |   |__ 4 Pants
|   |   |__ 5 Blouse
:   :
```

> [!NOTE]
> Accessories contained in private folders will also not be displayed in the `Worn` section in the accessories menu, if someone else is using the [LG] anyStrip.

## Single-Choice Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**$**|None or at most one accessory that is part of a single choice folder can be worn / attached at the same time. A worn accessory can be removed by clicking it or the button `None` in the menu. One accessory can be swapped for another by clicking the desired accessory in the menu.|[SINGLE&nbsp;CHOICE](./4.-ACCESSORIES#single-choice--exclusive-accessories-folders)|
|**SYNTAX**|`$<blank><folder name>`||
|**EXAMPLE**|`$ Handbags`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ My first outfit.strip
|   |   |__ $ Handbags
|   |   |   |__ # Ducci
|   |   |           Ducci bag (link)
|   |   |   |__ # Bearsace
|   |   |           Bearsace bag (link)
|   |   |   |__ ...
|   |   ...
|   |   |__ 4 Pants
|   |   |__ 5 Blouse
:   :   
```

> [!TIP]
> Single choice folders can be extremely useful for a multiple accessories which should not be worn/attached at the same time, but are themselves optional, such as handbags, hats, necklaces.

## Exclusive Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**&**|Exactly one accessory that is part of a single choice folder can be worn / attached at the same time. A worn accessory CANNOT be removed by clicking it in the menu. One accessory can be swapped for another by clicking the desired accessory in the menu.|[EXCLUSIVE](./4.-ACCESSORIES#single-choice--exclusive-accessories-folders)|
|**SYNTAX**|`&<blank><folder name>`||
|**EXAMPLE**|`& Hairstyles`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ My first outfit.strip
|   |   |__ & Hairstyles
|   |   |   |__ # True Magic (blonde)
|   |   |   |       True - Magic (size L) (link)
|   |   |   |__ @ FOGO - Whisper (brunette)
|   |   |   |       FOGO - Whisper (size L) (link)
|   |   |   |__ ...
|   |   ...
|   |   |__ 4 Pants
|   |   |__ 5 Blouse
:   :
```

> [!TIP]
> Exclusive folders are supreme in situations where an accessory MUST be worn / attached at all times, but can be replaced by one similar. Consider hairstyles, for example.

## Pinned Folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|**+**|Up to 3 accessories folders can be pinned to the main menu. Allows direct access to frequently used accessories folders. Suitable for public and private accessories folders.|[PINNED](./4.-ACCESSORIES#single-choice--exclusive-accessories-folders)|
|**SYNTAX**|`+<blank><folder name>`||
|**EXAMPLE**|`+ Jewellery`||

```
#RLV
|   ...
|__ Stripper outfits
|   |__ My first outfit.strip
|   |   |__ + Jewellery
|   |   |   |__ ...
|   |   |__ +& Hairstyles
|   |   |   |__ ...
|   |   |__ +~ HUDs
|   |       |__ ...
:   :
|   |   |__ 4 Pants
|   |   |__ 5 Blouse
:   :
```

The above example will create three new buttons on the main menu - `Handbags`, `Hairstyles` and `HUDs`. Note that the symbols `$`, `&` and `~` can be combined to create a unique user experience. In this example, the button `HUDs` will only be visible to you as the [LG] anyStrip's owner, due to the prefix `~` which renders this folder *private*.

> [!TIP]
> Prefixes for accessories folders can be combined. You can e.g. pin a private single-choice folder to the main menu by prefixing it `+~$`.

# Accessories

## Attach on Load

|Symbol(s)|Description|See also|
|:---:|---|---|
|**#**|An accessory to be worn / attached at the time of loading an outfit. Accessories can be attached / detached via the menu at any time.|[ACCESSORIES](./4.-ACCESSORIES#create-accessories)|
|**SYNTAX**|`#<blank><folder name>`||
|**EXAMPLE**|`# Necklace`||

## Attach later

|Symbol(s)|Description|See also|
|:---:|---|---|
|**@**|An accessory to be worn / attached at a later point via the accessory menu. Accessories can be attached / detached via the menu at any time.|[ACCESSORIES](./4.-ACCESSORIES#create-accessories)|
|**SYNTAX**|`@<blank><folder name>`||
|**EXAMPLE**|`@ Glasses`||
