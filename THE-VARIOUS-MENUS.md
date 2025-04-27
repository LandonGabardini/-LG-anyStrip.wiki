You can make the MAIN menu appear by clicking the invisible prim object attached to your body, or by using a typed command in local chat. For the latter, please refer to chapter [PREFIX, CHANNEL & COMMANDS](#prefix-channel--commands) further below.

The menus are separated into four sections: MAIN, ACCESSORIES, OUTFITS and SETTINGS. You, as the wearer of the [LG] anyStrip have access to all menus. Other users may or may not have access depending on your setup, though the SETTINGS menu is off limits to everyone except you.

# MAIN

The MAIN menu can be used to switch from one outfit stage to another (Strip me/Dress me), or to jump to the first or the last stage of your strippable outfit immediately (Remove all/Add all). Depending on the current stage of your selected outfit and the permissions set for different types of users, some of those options may not be visible.

The ACCESSORIES button allows access to the ACCESSORIES menu, where special items can be attached or detached individually.

The REFRESH button is used to refresh the current outfit stage, in case some items didn't attach or detach correctly, likely due to Sim lag. It does NOT respond to changes you make in the outfit's folder, like adding additional layers or accessories.

If changes were made to the outfit folder and/or accessories, or the outfit does not load properly for some reason after refreshing, the RESET button can be used to reload the current outfit entirely.

The LOAD OUTFIT button opens a menu browsing the contents of your #RLV folder to load other strippable outfits within the limits mentioned above.

Last but not least, the SETTINGS button takes you to the SETTINGS menu, where you can adjust who has access, what they can do, as well as other options, such as how far away people can be to use the [LG] anyStrip.

# ACCESSORIES

An outfit designed to work with the [LG] anyStrip removes and adds stages in a fixed order. Sometimes you may want to be able to add or remove particular items regardless of the rest of the sequence. The ACCESSORIES menu allows you to add/remove any of the items you configured as accessories, to browse through sub-folders and even list all currently worn accessories.

As of version 4.5 any accessories folder without nested sub-folders may also show buttons ALL and/or NONE in the menu, to either add or remove all accessories in this folder at once.

> [!NOTE]
> For more information on how to set up accessories, please refer to chapter 4.) ACCESSORIES.

# LOAD OUTFIT

Since version 3.0 the [LG] anyStrip supports loading other strippable outfits. Use this menu to change between your various outfits. Outfits become even more flexible and sophisticated when using the full set of features supported by the [LG] anyStrip - see chapter 4. and beyond.

> [!NOTE]
> When working with a large number of outfit folders, you may hit RLV limitations and a warning message may occur in local chat. You can sort sort your outfit folders into sub-folders, like "Dresses", "Skirts", "Swimwear" etc. to work around such limits.

# SETTINGS

The SETTINGS menu allows you to control who can use your [LG] anyStrip, what they can do and a few other settings. Use the WHITELIST menu to manage users with constant access to your [LG] anyStrip. The GUESTS menu is used to manage avatars with non-permanent access, either those you granted temporary access or when your device's user mode is set to PUBLIC. Avatars in your BLACKLIST menu are prevented from using the [LG] anyStrip.

> [!NOTE]
> Previous versions of the [LG] anyStrip required a notecard for some settings. As of version 4.0 the configuration notecard has been eliminated.

## WHITELIST, GUESTS, BLACKLIST

The buttons WHITELIST, GUESTS and BLACKLIST allow you to manage users of each of the three groups. Users in the same region can be added manually to the WHITE- and BLACKLIST and members can also be removed individually from these lists. All lists can be cleared in their entirety, if desired. Using the PERMISSIONS button for WHITELIST and GUESTS, you can also define which actions are available to the members of the two groups.

### PERMISSIONS

The PERMISSION menus for WHITELIST and GUEST users have been added in version 4.0 and are replacing the old notecard based configuration. For each of the two groups, you can specify whether members

- can strip/dress you stage by stage
- can strip/dress you all at once
- can use the ACCESORIES menu
- can use the LOAD OUTFIT menu
- can refresh/reset the current outfit

## RANGE

By default, the range at which someone can click your [LG] anyStrip is limited to the default chat range (20m). In the RANGE menu you can alter this setting to either a shorter distance (5m) or disable this limit, meaning others can use your [LG] anyStrip from any distance on the same or adjacent sims.

## CHANNEL
        
Use this menu to change the channel on which the [LG] anyStrip listens for chat commands or to reset the channel to the default value (2).

## PREFIX

Use this menu to change the desired prefix for chat commands. The prefix must be two or three character in length. By default it consists of the first two letters of your legacy username (not your display name).

## MODE

The [LG] anyStrip supports four different user modes. In other words, it can respond to avatars trying to use it in four different ways:

    'ONLY ME' - you have total privacy and are the only one who can access the [LG] anyStrip menu
    'DON'T ASK' - only you and people who already have access, e.g. WHITELIST members, can use the device
    'NORMAL' - you are being asked to clear anyone not yet permitted, see ALLOWING ACCESS
    'PUBLIC' - anyone not on your BLACKLIST can access the device

### ALLOWING ACCESS

If your [LG] anyStrip's user mode is set to NORMAL, a user clicking the invisible part of the [LG] anyStrip while attached will cause you to see a confirmation dialog. You'll see who wishes to access your gadget and are being presented with four choices:

    'YES, ALWAYS' - will add the user to your WHITELIST and grant them permission to strip you,
    'OK, FOR NOW' - will give them temporary access for the time being*,
    'NOT NOW' - will ignore the user's request, but allow you to decide again if the user tries another time and finally
    'NO, NEVER' - rejects the user's requests and adds him or her to your BLACKLIST. Once a user is on the BLACKLIST, they will not be able to strip you and you won't see a confirmation dialog if they try to again.

If your gadget is set to PUBLIC, everyone - with the exception of people who've been blacklisted prior - can strip you. So you might want to be careful about this setting.

> [!NOTE]
> Temporary access is granted UNTIL either
> - the item is detached,
> - 'Clear' is clicked in the SETTINGS > GUESTS menu,
> - a relog occurs or
> - you cross or teleport into another region

## ACCESSORIES

In the Accessories settings you can specify whether the actual Accessories dialog should initially display ALL accessories and accessories folders or whether it should show only currently WORN accessories. You can switch between the two views in the accessory menu afterwards.

## PREFIX, CHANNEL & COMMANDS

Similar to other scripted devices, you can perform some actions via chat commands. In order to avoid confusion when other [LG] anyStrip devices are nearby, the command prefix is being used. By default the command prefix consists of the first two letters of your username.

The default channel for the [LG] anyStrip is 2. It can also be changed via the CHANNEL menu in the SETTINGS. Channel, prefix and command name form the COMMAND.

Example: /2xymenu ==> channel 2, prefix 'xy' and command 'menu'

where 'xy' is replaced by the first two letters of your username.

> [!CAUTION]
> The default prefix is generated using your username - NOT your display name.

LIST OF COMMANDS:

    - menu -- opens the MAIN menu
    - stripme -- removes the top most strip layer
    - dressme -- adds the next strip layer
    - removeall -- removes all strip layers
    - addall -- adds all strip layers
    - refresh -- refreshes the current outfit state
    - prefix <PREFIX> -- sets <PREFIX> as new prefix
    - whitelist <UUID> -- adds the user with this id to the whitelist
    - blacklist <UUID> -- adds the user with this id to the blacklist
    - clear -- makes [LG] anyString detachble, if accidentally blocked
