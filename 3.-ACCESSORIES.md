You may want to add/remove items to/from your outfit that are not part of the stripping sequence, but can be added or removed at any time.

This has become possible since version 2.2. You can prefix a folder name with either the # or @ symbol. Folders beginning with # will be attached when the [LG] anyStrip a new outfit is loaded (think '#' -> 'hash' -> 'has attached'). Folder names instead beginning with the @ symbol will not be added initially (think '@' -> 'at'-> 'add later').

Because those folders exist outside the stripping sequence, there is no need to give the folder names any additional numbers.

Example:

```
#RLV
|__ ...
|__Stripper outfits
    |__My first outfit.strip
        |__ # Cuffs
            |__ My Cuffs (link)
            ...
        |__2 Panties
        |__3 Bra
            ...
        |__ @ Gag
            |__ My Gag (link)
```

When loading a new outfit via the [LG] anyStrip, it will initially attach the contents of the '# Cuffs' folder, but not the '@ Gag' folder. Both cuffs and gag can then individually be attached/detached using the 'ACCESSORIES' menu.

# Shared Accessories Folders

Building more outfits, you'll likely run into a situation where the same set of accessories are used in many outfits. For this scenario, you can use one or multiple SHARED ACCESSORIES folders. Create a folder containing accessories somewhere in your #RLV folder, then reference it using the same syntax as in chapter 5, but prefixed by an exclamation mark (!, think 'i' for 'include' upside down). Ensure there is a blank space between the exclamation mark and the folder reference:

Example:

```
#RLV
|__ Shared Accessories
    |__# Piercing
        |__ My Piercing (link)
    |__@ Cocktail Glass
        |__ My Cocktail Glass (link)
    |__@ Cellphone ...
    ...
|__ ...
|__Stripper outfits
    |__My first outfit.strip
        |__ ! \Shared Accessories
        |__ # Cuffs
            |__ My Cuffs (link)
            ...
        |__2 Panties
        |__3 Bra
            ...
        |__ @ Gag
            |__ My Gag (link)
```

In this example, three accessories are kept in a folder 'Shared Accessories' inside the #RLV folder. In the 'My first outfit' folder, the shared accessories are included by specifying the path (\Shared Accessories) prefixed by an exclamation mark. (Don't forget the blank space in between).

> [!NOTE]
> It is - in theory - possible to also include strip stages (see chapter 'Picking your outfit') in a 'Shared Accessories Folder'. And - in theory - it would allow to created nested folder structures (included folders containing other included folders, etc.), which can be useful in scenarios where a user has a great number of avatar / avatar components, such as different mesh bodies and mesh heads. However, it is not recommended to do so unless you know what you're doing. It may obfuscate the outfit structure and lead to issues loading outfits. 

# More Accessories Folders

As of version 4.0 you can organize accessories in sub-folders, either inside an outfit or in shared accessories folders.

Example:

```
#RLV
|__ Shared Accessories
    |__Toys
        |__ @ Gag
            |__ My Gag (link)
    |__# Piercing
            |__ My Piercing (link)
    |__@ Cocktail Glass ...
    |__@ Cellphone ...
|__ ...
|__Stripper outfits
    |__My first outfit.strip
        |__ ! \Shared Accessories
        |__ Toys
            |__ # Cuffs
                |__ My Cuffs (link)
            ...
        |__2 Panties
        |__3 Bra
```

> [!NOTE]
> In the example above there exists a folder 'Toys' both inside 'Shared Accessories' and the outfit folder ('My first outfit.strip'). The [LG] anyStrip recognizes that both folders have the same name and would appear on the same level and therefore merges the folder into one when browsing the accessories menu, displaying both the gag and the cuffs.

If accessories of the same name appear in two identically named folders on the same level, the second one replaces the first one. This may be of advantage, when trying to replace a generic item with one of a specific color.

# Private Accessories Folders

Individual accessory sub-folders within an outfit or a shared accessories folder which have a wave-symbol (~) as the first character of their name, are visible to YOU only. This may be helpful if you want to restrict access to certain accessories, which may not be suitable for everyone to choose from.

> [!IMPORTANT]
> If you're using a lot of HUDs, it may be of interest to you to create an accessory sub-folder, which would only be accessible for you. It could even be included in a shared accessories folder, allowing you to append your HUDs easily along with just one include command.

Example:

```
#RLV
|__ Shared Accessories
    |__~HUDs
        |__ @ Body
            |__ [HUD] Meshbody (link)
        |__ @ Head
            |__ [HUD] Mesh Head (link)
    |__Toys
        |__ @ Gag
            |__ My Gag (link)
    |__# Piercing ...
    |__@ Cocktail Glass ...
    |__@ Cellphone ...
|__ ...
|__Stripper outfits
    |__My first outfit.strip
        |__ ! \Shared Accessories
        |__ Toys
            |__ # Cuffs ...
            ...
        |__2 Panties
        |__3 Bra
```

# Single Choice & Exclusive Accessories Folders

As of version 4.5 the [LG] anyStrip supports 'Single Choice' accessories folders. Only one of the accessories placed inside a single-choice accessories folder can be attached at a time. Attaching an item automatically detaches any other currently worn attachment inside the same folder (sub-folders are not affected).

'Single Choice' accessories folder names are prefixed with the '$'-symbole. Accessories inside such a folder follow the usual scheme introduced above. Note that, if a 'Single-Choice' folder contains two or more accessories prefixed with the #-symbol, at the time of loading an outfit all of those will be attached. At the next time an attachment from within this folder is attached via the menu, all other acceessories will be detached.

This feature can be useful in many ways, e.g. to have a choice of picking one of several items that would appear in the same spot, such as mesh hair styles (head), pieces of jewelry (neck, wrists) or drinks (hand).

Example:

```
#RLV
|__ ...
|__Stripper outfits
    |__My first outfit.strip
        |__ ...
        |__ $ Drinks
            |__ @ Beer
            |__ @ Champagne
            |__ @ Cocktail
            ...
        |__ ...
        |__ $ Hairstyles
            |__ # Blonde (long)
            |__ @ Blonde (short)
            |__ @ Brunette (long)
            |__ @ Brunette (short)
            ...
        |__1 Nude
        |__2 Panties
        |__3 Bra
        |__ ...
```

In the above example, you see two 'Single Choice' folders, one for 'Drinks', the other for 'Hairstyles'. At the time of loading the outfit, no item from the 'Drinks' folder is attached. The 'Blonde (long)' hairstyle is attached from the 'Hairstyles' folder on loading the outfit. When using the menu and navigating to ACCESORIES > Drinks or ACCESSORIES > Hairstyles, the user can choose any single one of the other options.

As of Version 4.6 the '&'-symbol can be used instead of the '$'-symbol, to ensure that there is always one accessory item of this folder attached at all times. This is especially helpful for e.g. changing hairstyles, to prevent that a worn piece of hair is removed and the avatar is left bald. 
