# [LG] anyStrip 4.13 (coming soon)

IMPROVEMENTS
- General: Maintenance update focusing on reducing memory footprint across all scripts
- User Interface: Optimizing dialogs (blue windows) to accommodate for new Firestorm font
- [Accessories](./4.-ACCESSORIES): Fixes and issue when non-wearer removes all worn accessories at once

# [LG] anyStrip 4.12 (April 2026)

NEW FEATURES
- General: Introducing advanced caching to allow for more accessories (50+, tested up to 100) and improved performance
- [Settings > Memory](./3.-THE-VARIOUS-MENUS#memory): Displays available cache memory

IMPROVEMENTS
- [AFK Mode](./3.-THE-VARIOUS-MENUS#afk-mode): Fixes an issue where AFK reset was executed after default and not extended interval

# [LG] anyStrip 4.11 (January 2026)

NEW FEATURES
- Accessories: Announces when entire accessories folders are added or removed
- [Settings > Memory](./3.-THE-VARIOUS-MENUS#memory): Displays available memory per module

IMPROVEMENTS
- Outfits: Slightly reduces memory consumption allowing for more complex outfits
- README Notecard in Japanese - thanks to kåwðrï (kawori.writer)

# [LG] anyStrip 4.10 (November 2025)

NEW FEATURES
- [AFK Mode](./3.-THE-VARIOUS-MENUS#afk-mode): Automatically reset outfit when recent users are out of range
- General: Supports new chat command [accessories](./3.-THE-VARIOUS-MENUS#list-of-commands) (with channel & prefix)

IMPROVEMENTS
- Accessories: Fixes an issue removing all worn accessories simultaneously via the menu
- Settings: Moved 'Help' (Link to Wiki) to first button in settings

# [LG] anyStrip 4.9 (August 2025)

NEW FEATURES
- Accessories: Single choice and exclusive accessories folders now include sub-folders
- Accessories: Items shared between two -simple- outfits remain attached during outfit change, too

IMPROVEMENTS
- Accessories: Fixes an issue with merged accessories folder permissions
- Accessories: Fixes an issue with 'Worn' button not returning to the first menu page
- General: Replaced pipe symbol (|) in menu buttons by dot symbol (.) for readability
- General: Replaced '■ Accessories' by 'Accessories' in main menu to make caption fit
- Outfits: New message when a folder contains no outfits or sub-folders

# [LG] anyStrip 4.8 (June 2025)

NEW FEATURES
- Introducing [LG] anyStrip LITE: Advertisement message & no Accessories support

IMPROVEMENTS
- Only displays up to 24 agents on the sim list to prevent stack heap errors
- Warning when no outfits are present

# [LG] anyStrip 4.7 (May 2025)

NEW FEATURES
- Settings: Help button in Settings links to Wiki page (work in progress)
- Wiki: Replaces README / PDF manual
- Accessories: [Pin up to 3 accessories folders](./4.-ACCESSORIES#pinned-accessories-folders) to the main menu using the '+'-symbol
- Accessories: Accessories folder prefixes (+, ~) can now be combined with $ or &

IMPROVEMENTS
- Wiki: New [Cheat Sheet](./CHEAT-SHEET) to clarify use of prefixes, etc.
- General: Fixes an issue when someone touches the object without an active outfit
- Accessories: Fixes an issue with announcing added/removed accessories in an 'Exclusive' folder
- Accessories: Fixes an issue where single-choice / exclusive accessory settings were not inherited properly
- Accessories: Buttons 'Add all' and 'None' only displayed where applicable 

# [LG] anyStrip 4.6 (Apr. 2025)

NEW FEATURES
- General: Supports new chat command [reset](./3.-THE-VARIOUS-MENUS#list-of-commands) (with channel & prefix)
- Accessories: [Exclusive accessories folders](./4.-ACCESSORIES#single-choice--exclusive-accessories-folders) with one, permanently attached accessory

IMPROVEMENTS
- Outfits: Fixes an issue where duplicate folders in outfit would cause outfit not to load
- Outfits: Attempts to improve an issue with body BOM layers not loading. Does NOT address viewer RLV BOM layer rendering bug though.
- General: Improved communication between scripts to reduce memory and increase speed
- General: Eliminated duplicate channel info on first attach / script reset
- General: Reduced number of RLV commands when replacing outfits

# [LG] anyStrip v4.5 (Mar. 2025)

NEW FEATURES
- Add all / Remove all [buttons](./3.-THE-VARIOUS-MENUS#accessories) in accessory menus without further sub-folders
- Configure [accessories folders](./4.-ACCESSORIES#single-choice--exclusive-accessories-folders) so attaching an accessory removes all others from this folder

IMPROVEMENTS
- Rewritten the entire Outfit and Accessory scripts
- Accessories shared between two replaceable outfits now remain attached

NOTES
- [Included accessories folders](./CHEAT-SHEET#include-shared-folders) must be prefixed '!', followed by a blank space!

# [LG] anyStrip v4.4 (Jan. 2025)

_HOTFIX - Thx to G. Bailey_

IMPROVEMENTS
- Outfits: Fixes an issue where clothes would not be removed when loading a new outfit
- Outfits: Clicking the 'Up' button in the 'Load Outfit' menu would at times open the wrong folder

# [LG] anyStrip v4.3 (Dec. 2024)

NEW FEATURES
- No-RLV: A dialog is displayed when RLV is not active (oops)
- Settings: Specify whether [Accessories](./3.-THE-VARIOUS-MENUS#accessories-1) should display WORN items first
- Outfits: Wearer is notified when someone else is loading an outfit

IMPROVEMENTS
- General: Object root path updated on attach and login now
- Settings: Menu 'Other' renamed to 'Guests' to clarify meaning

# [LG] anyStrip v4.2 (Oct. 2024)

NEW FEATURES
- Accessories: Folder and accessory names listed in dialog messages

IMPROVEMENTS
- RLV: Less RLV statements for increased performance
- MENUS: Optimized menu performance, especially in busy areas
- Updated README notecard and PDF

# [LG] anyStrip v4.1 (Aug. 2024)

NEW FEATURES
- Settings: Chat command to add [white- & blacklist users](./3.-THE-VARIOUS-MENUS#list-of-commands) via UUID (see README)
- Accessories: Accessories with the same names within identical folder structures are replaced

IMPROVEMENTS
- Fixes an issue where selected path was forgotten when re-attaching the object
- Fixes an issue where temporary users weren't reset after e.g. region change
- Fixes an issue where module caches weren't cleared when changing the authentication mode
- Aligned Settings menu with other menus, introducing Main & Up buttons

# [LG] anyStrip v4.0 (Mar. 2024)

NEW FEATURES
- General: Completely rewritten from the ground up
- General: Fully compatible with v3.x outfits
- General: Supports [chat commands](./3.-THE-VARIOUS-MENUS#list-of-commands), such as menu, stripme, dressme, removeall, addall, refresh (with channel & prefix)
- Accessories: now supporting folders and sub-folders
- Accessories: [Worn](./3.-THE-VARIOUS-MENUS#accessories) button displays all currently worn accessories
- Accessories: [private accessories folders](./CHEAT-SHEET#private-folders) for you only - e.g. for HUDs
- Outfit: private outfit folders and outfits for you only - e.g. special outfits
- Settings: No more anystrip.cfg notecard, all settings can be done via menu
- Settings: Specify [range](./3.-THE-VARIOUS-MENUS#range) at which others can touch the [LG] anyStrip
- Settings: Set a [channel](./3.-THE-VARIOUS-MENUS#channel) for chat commands
- Settings: New user modes [only me](./3.-THE-VARIOUS-MENUS#mode) (only you have access), 'don't ask' (only you and people with existing permissions have access)
- Settings: Set specific [permissions](./3.-THE-VARIOUS-MENUS#permissions) for whitelisted and other users

# [LG] anyStrip v3.0

NEW FEATURES
- General: [LG] anyStrip now supports loading outfits
- General: a person needs to be within range to touch
- Configuration: allow others to load outfits, too
- Configuration: touch range can be adjusted (20: default, 0: unlimited)
IMPROVEMENTS
- Improved menu speeds
- More consistent menu button placement
- Memory Optimization in main script 
- Only one copy of [LG] anyStrip required

# [LG] anyStrip v2.4

NEW FEATURES
- General: Open menu via /1xyanystrip in chat (xy = first two letters of username)
- Setup: Choose custom channel and prefix via anystrip.cfg notecard
BUG FIXES
- Accessories: Clicking Accessories shows an error when outfit contains no accessories

# [LG] anyStrip v2.3

NEW FEATURES
- Accessories: Notifies user when another person adds/removes an accessory
- Accessories: Supports shared accessories folders

IMPROVEMENTS
- Main Menu: Now displays access level in main menu
- Memory: More memory for sophisticated outfits by using 2 scripts
- Accessories: Now supports more than 9 accessories
- Accessories: Improved menu button placement

# [LG] anyStrip v2.2

NEW FEATURES
- Accessories: Folders beginning with # will be added initially, but can be removed and added again individually afterwards in any desired order. In the same fashion, folders beginning with @ will not be added initially, but can be added and removed again later individually at any desired outfit state.

IMPROVEMENTS
- Menu re-appears after reset
- Clarified section II and IV in the README document
- Better memory management

# [LG] anyStrip v2.1

NEW FEATURES
- Add Avatar Key (UUID) to Whitelist/Blacklist via menu
- New Single Access mode, allows only a single action (strip/dress)
- Check if Root folder contains Comma(s) and warn Owner

IMPROVEMENTS
- Changed Temporary User Management. Users now remain authorized until Owner detaches the anyStrip, changes regions or clears temp list
- Temporary and Single Access mode users can no longer remove/add all items at once
- Notifies Owner after giving Temporary or Single Access permissions
- Improved Memory handling
- Sped up Initialisation
- Fixed a bug with list of Temporary users
- Fixed a bug where Public Access wasn't reset if setting was removed from the Notecard 

# [LG] anyStrip v2.0

- ATTENTION! Incompatible with versions 1.x!
- Reading outfit configuration from inventory
- New notecard name 'anystrip.cfg'
- Improved memory handling
- Updated README

# [LG] anyStrip v1.6

- Skipping outfit refresh on login
- Warning user when folder names correspond to HUD attachment points (e.g. top, bottom..)

# [LG] anyStrip v1.5

- New 'temporary' access mode
- Memory improvements
- Fixed smaller issues
- Updated README

# [LG] anyStrip v1.4

- Introduced Demo version
- Minor memory improvement
- Introduced delay on login to restore outfit

# [LG] anyStrip v1.3

- Improved replace outfit feature

# [LG] anyStrip v1.2

- First public release