# Strip Layers

## Stage Indicators 1-9

|Symbol(s)|Description|See also|
|:---:|---|---|
|1, 2, 3 ...|Strip layers are added in order of appearance and stripped in reverse. The layer having the lowest number is never stripped. Numbers may appear multiple times for different strip layers. Strip layers of the same number will be added and stripped at the same time.|[PICKING&nbsp;YOUR&nbsp;OUTFIT](./1.-PICKING-YOUR-OUTFIT)|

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

## Reference external folders

|Symbol(s)|Description|See also|
|:---:|---|---|
|\\ |Include a folder outside of the current outfit folder. The included folder can be used by multiple outfits. It avoids having to use redundant copies of items and allows to quickly update items across all outfits, if necessary.|[SHORTCUTS](./6.-SHORCUTS-TO-FREQUENTLY-USED-ITEMS)|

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
