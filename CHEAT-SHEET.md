# Strip Layers

## Layer numbering

|Symbol(s)|Description|See also|
|:---:|---|---|
|**1, 2, 3 ...**|Strip layers are added in order of appearance and stripped in reverse. The layer having the lowest number is never stripped. Numbers may appear multiple times for different strip layers. Strip layers of the same number will be added and stripped at the same time.|[PICKING&nbsp;YOUR&nbsp;OUTFIT](./1.-PICKING-YOUR-OUTFIT)|
|**SYNTAX**|`<layer number><blank><layer name>`||
|**EXAMPLE**|`4 Pants`||

```
#RLV
|__Stripper outfits
    |__Example Outfit.strip
        |__...
        |__1 Nude
        |__...
        |__4 Pants
            |__Evas - Pants (link)
        |__...
```
## Avoid Clipping

|Symbol(s)|Description|See also|
|:---:|---|---|
|-|To avoid clipping - meaning one item of clothing seemingly poking through one above it - items can be attached/detached as part of the sequence.|[CLIPPING](./5.-HOW-TO-DEAL-WITH-CLIPPING)|
|**SYNTAX**|`<on-layer number>-<off-layer number><blank><layer name>`||
|**EXAMPLE**|`3-5 Bra`||

```
TODO! #RLV
|__Stripper outfits
    |__Example Outfit.strip
        |__...
        |__1 Nude
        |__...
        |__3-5 Bra
            |__Moonie - Lace Bra (link)
        |__...
        |__5 Blouse
            |__Evas - Pink Blouse (link)
        |__...
```

## Reference external folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|\\ |Include a folder outside of the current outfit folder. The included folder can be used by multiple outfits. It avoids having to use redundant copies of items and allows to quickly update items across all outfits, if necessary.|[SHORTCUTS](./6.-SHORCUTS-TO-FREQUENTLY-USED-ITEMS)|
|**SYNTAX**|`<layer number><blank>\<folder 01>[\<folder 02>\..]`||
||`<on-layer number>-<off-layer number><blank>\<folder 01>[\<folder 02>\..]`||
|**EXAMPLE**|`3 \Clothes\Evas Pants`||
||`3-5 \Clothes\Moonies Lace Bra`||

```
#RLV
|__Stripper outfits
    |__Example Outfit.strip
        |__...
        |__4 \Clothes\Evas Pants
            |__Evas - Pants (link)
        |__...
```

The above line `4 \Clothes\Evas Pants` would load the contents of the `Evas Pants` folder

```
#RLV
|__...
|__Clothes
    |__...
    |__Evas Pants
        |__Evas - Pants (link)
    |__...
```

## Replace Current Outfit

|Symbol(s)|Description|See also|
|:---:|---|---|
|* |Replace the entire previously worn outfit before attaching items of the new outfit. Very similar to SL's Replace Current Outfit feature in the inventory. Be sure to include all parts of your base avatar in the folder.|[REPLACE&nbsp;OUTFIT](./8.-REPLACE-THE-CURRENT-OUTFIT)|
|**SYNTAX**|`<layer number>-*<blank><layer name>]`||
||`<layer number>-*<blank>\<folder 01>[\<folder 02>\..]`||
|**EXAMPLE**|`1-* Base Avatar`||
||`1-* \Avatars\Curvy`||

```
#RLV
|__Stripper outfits
    |__Example Outfit.strip
        |__...
        |__4 \Clothes\Evas Pants
            |__Evas - Pants (link)
        |__...
```

The above line `4 \Clothes\Evas Pants` would load the contents of the `Evas Pants` folder

```
#RLV
|__...
|__Clothes
    |__...
    |__Evas Pants
        |__Evas - Pants (link)
    |__...
```
