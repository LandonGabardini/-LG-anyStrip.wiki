# Disclaimer

> [!CAUTION]
> This article is work in progress.

> [!WARNING]
> This chapter is based on the idea of a friend of mine and is rather advanced. Do not try using this technique until you are fully familiar with how the [LG] anyStrip works. And note that there's a tradeoff when it comes to loading times.

> [!TIP]
> If you only use a single base avatar and/or struggle with inventory management, this is not for you. You're going to be way better off focusing on the other chapters of this Wiki!

# Basic Idea

Some people - certainly not me - have a number of distinct avatars, each differing in aspects such as shape, body and face skins, mesh body make and/or brand, mesh head make and/or brand and more. While it is easy in SL to save outfits including the avatar configuration, it is difficult to change aspects of an avatar and accessories associated with the different elements across multiple outfits later on. This is where this technique comes in handy.

The way to achieve this is to separate the various components and put them together in a controlled fashion. A key element to achieve this are stacked *include* commands like `! \SomeFolder\FolderToIncluce`. The *include* command allows you to pull contents from another folder into your current folder.

Hold on to your hats, because this is going to get wild.

# Components

I've tried to break down the concept a bit to make it easier to understand. For the sake of simplicity, I'm going to focus on 'human' avatars, which share common components, such as body, head, various textures, accessories and so forth. I separate the main components as follows:

- Bodies (everything that is part of the mesh body, but does not affect individual avatars)
- Heads (everything that is part of the mesh head, but does not affect individual avatars)
- Avatars (including both a mesh body and mesh head, plus everything that makes an avatar unique)

## Bodies

Let's set up a folder structure for mesh bodies. I am using some *real* world examples, so I don't have to make up brand names and it will feel more familiar to you. It's based on a whole series of screenshots from her inventory, so please ignore spelling mistakes, etc.

```
#RLV
|__ ...
|__ Bodies
|   |__ Base
|   |   |__ +~ HUDs
|   |   |   |__ @ What is she wearing
|   |   |           What is she wearing ?!?!?! (HUD) (link)
|   |   |__ ~ AddOns
|   |
|   |__ Legacy Perky
|   |   |__ Base
|   |   |   |__ ! \Bodies\Base
|   |   |   |__ 1 Base Layer
|   |   |   |       [BODY] Legacy (f) Perky (link)
|   |   |   |       [FEET] Legacy (f) (Classic Fit) (link)
|   |   |   |       [HANDS] Legacy (f) (link)
|   |   |   |__ HUDs
|   |   |       |__ @ Body
|   |   |       |       [EDIT] Hud
|   |   |       |__ @ INM
|   |   |               INM User HUD v1.0 (optional) (link)
|   |   |
|   |   |__ Regular
|   |   |   |__ ! \Bodies\Legacy Perky\Base
|   |   |   |__ AddOns
|   |   |       |__ @ INM
|   |   |               It's NOT Mine! - Complete - (Perky) (link)
|   |   |
|   |   |__ Petite
|   |       |__ ! \Bodies\Legacy Perky\Base
|   |       |__ 1 Petite Layer
|   |       |       [+] Perky Petite (Add-On) (link)
|   |       |__ AddOns
|   |           |__ @ INM
|   |                   It's NOT Mine! - Complete - (PerkyPetite) (link)
|   |
|   |__ Reborn
|   |   |__ Base
|   |   |   |__ ! \Bodies\Base
|   |   |   |__ 1 Base Layer
|   |   |   |       REBORN by eBODY (link)
|   |   |   |__ HUDs
|   |   |       |__ @ Body
|   |   |       |       REBORN Hud (link)
|   |   |       |__ @ INM
|   |   |               INM User HUD v1.0 (optional) (link)
|   |   |
|   |   |__ Regular
|   |   |   |__ ! \Bodies\Reborn\Base
:   :   :   :
```

As you can see, it does get rather complex very, very quickly. One reoccurring scheme though is that each higher order element includes a more generic one, all the way down to `\Bodies\Base`.

Let's take a look at the Perky Petite body `\Bodies\Legacy Perky\Petite`. It merely contains the Legacy Perky Petite add-on, which - you guessed it - makes the bust appear slightly smaller, and a specific accessory in the `AddOns` folder. On top of that, it contains a folder named `! \Bodies\Legacy Perky\Base`. The leading exclamation mark `!` ensures to include the contents of the folder `\Bodies\Legacy Perky\Base`.

This particular folder contains the primary components of the Legacy Perky body: the body itself as well as the hands and feet, which are separate for this brand of mesh body. On top, there are two additional accessories, which are located in the `HUDs` folder. As before, there's also a folder prefixed with the exclamation mark `!`. This time however, it refers to the folder `\Bodies\Base`.

The folder `\Bodies\Base` contains items for ALL of the bodies, regardless of model and creator. In this example, that is an apparently useful HUD to find out who made the outfit of the girl standing next to you. More interestingly though are the folders labelled `+~ HUDs` and `~ AddOns`. These are two accessories folders which also appeared before, but without those prefixes `+~` and `~`. These are characters defining how an accessories folder behaves and/or who is able to see it in the menu. In this case, it causes the `HUDs` folder to be pinned to the main menu. And both folders will only appear to the wearer of the [LG] anyStrip - in other words, they are both private folders. Any subsequent items added to one of these folders will also be visible only to the wearer.

## Heads

Let's turn around to look at how mesh heads are organized. The basic structure is very similar to how mesh bodies are handled above.

```
#RLV
|__ ...
|__ Bodies
|   |__ ... (see above)
|__ ...
|__ Heads
|   |__ Base
|   |   |__ HUDs
|   |   |__ AddOns
|   |
|   |__ EvoX
|   |   |__ Base
|   |   |   |__ ! \Heads\Base
|   |   |   |__ HUDs
|   |   |       |__ @ Body
|   |   |               /HUD/ lel evox (f) (link)
|   |   |
|   |   |__ EvoX Camila
|   |   |   |__ ! \Heads\EvoX\Base
|   |   |   |__ 1 EvoX Camila
|   |   |   |       /EYES/ lel evox (f) (link)
|   |   |   |       /GUMS/TEETH/ lel evox (f) (link)
|   |   |   |       /HEAD/ lel evox / CAMILA (link)
|   |   |   |__ AddOns
|   |   |   |    |__ # Drool
|   |   |   |            R.O.S.S - Drool (LeLUTKA) (link)
|   |   |   |__ HUDs
|   |   |        |__ @ Drool
|   |   |                R.O.S.S - Bento Drool HUD (link)
|   |   |
|   |   |__ EvoX Ora
|   |       |__ ! \Heads\EvoX\Base
|   |   |   |__ 1 EvoX Ora
:   :       :
```

As before, the actual mesh head, e.g. the `Camila` head, inherits items identical across all EvoX heads from the `\Heads\EvoX\Base` folder, which itself inherits items shared by all heads (if any) from the `\Heads\Base` folder.

## Avatars

The final component is the *avatar*, fusing together the previous two components `Body` and `Head` and adding all the parts making the avatar unique.

```
#RLV
|__ ...
|__ Avatars
|   |__ ...
|   |__ Perky Busty
|   |   |__ ! \Bodies\Legacy Perky\Regular
|   |   |__ ! \Heads\EvoX\EvoX Camila
|   |   |__ 1-* Perky Busty
|   |           [Busty] Shape (link)
|   |           [the Skinnery] Beatriz (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] Ears (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] LeLutkaEVOX browshaper (link)
|   |           Picasso Babe Skin for Legacy (SLIM/PORCELAIN) (link)
|   |           ...
|   |           
|   |__ Perky Petite
|   |   |__ ! \Bodies\Legacy Perky\Petite
|   |   |__ ! \Heads\EvoX\EvoX Camila
|   |   |__ 1-* Perky Petite
|   |           [Petite] Shape (link)
|   |           [the Skinnery] Beatriz (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] Ears (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] LeLutkaEVOX browshaper (link)
|   |           Picasso Babe Skin for Legacy (SLIM/PORCELAIN) (link)
|   |           ...
|   |           
|   |__ Reborn Regular
|   |   |__ ! \Bodies\Reborn\Regular
|   |   |__ ! \Heads\EvoX\EvoX Ora
|   |   |__ 1-* Reborn Regular
|   |           [Regular] Shape (link)
|   |           [the Skinnery] Beatriz (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] Ears (LeLutkaEVOX) almond (link)
|   |           [the Skinnery] LeLutkaEVOX browshaper (link)
|   |           Picasso Babe Skin for Reborn (SLIM/PORCELAIN) (link)
|   |           ...
|   |__ ...
|__ ...
|__ Bodies
|   |__ ... (see above)
|__ ...
|__ Heads
|   |__ ... (see above)
:   :
```

Each individual avatar does include one body and one mesh head and then adds whatever makes this avatar unique in the `1-* ...` strip layer. The `1-*` notation ensures that when loading this outfit, the entire previously worn outfit is replaced.

# Outfits

Now that all three major components are present, an avatar can be included in any strippable outfit via just a single command, as so:

```
#RLV
|__ ...
|__ Outfits
|   |__ ...
|   |__ Sample Outfit.strip
|   |   |__ ...
|   |   |__ ! \Avatars\Perky Petite
|   |   |__ ...
|   |   |__ 2 Heels
|   |   |   |__ ...
|   |   |__ 3 Pants
|   |   |   |__ ...
|   |   |__ 4 Top
|   |   |   |__ ...
|   |   |__ ...
|   |__ ...
|   |__ [LG] anyStrip (worn on spine)
|__ ...
:
```
By just including one line, all the elements of the avatar are being loaded: The mesh body&  head as well as add-ons, all related accessories and HUDs and so forth. Of course these are only the basics, but you can extend this model further and further to include all kinds of things across all your various avatars.

> [!NOTE]
> Outfits employ the normal numbering pattern `1, 2, 3, ..`. However, as the individual avatars includes (e.g. `! \Avatars\Perky Petite`) are essentially handling the smallest layer number (e.g. `1-* Perky Petite`), there is no need for a `1 Base avatar` folder anymore and additional strip layers start with the number `2` now. Any additional non-strippable items, e.g. a fixed hairstyle, would still use layer `1`, e.g.: `1 True Whisper Blonde`. 

# Advantages

The GREAT advantage of this technique is that you can cleanly separate between the different components.

- Do you have a new gadget which is only meant for a particular brand of mesh body?
    - You can put it into its appropriate place in the `\Bodies` folder.
- Want to try out a new mesh head and subsequently a new shape?
    - Create a new item in the `\Avatars` folder and add the required parts.
- A selection of BOM layers that can be used as accessories for all bodies?
    - Just configure it in the `\Bodies\Base` folder.

The folder structure is very complex, but once the concept is understood, it has some remarkable advantages.

# Disadvantages

Well, for one, you must be rather familiar with the [LG] anyStrip and all of its features. This is just like any other software of a certain complexity: The 10% you need on a daily basis are easily understood, but all the small details coming later require a lot of time and effort.

Furthermore, it does increase the time of loading an outfit. Each base folder included, each accessories folder, each layer of an outfit does cost a little bit of time.