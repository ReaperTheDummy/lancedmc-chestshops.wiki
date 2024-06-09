```
options:
    prefix: &7&o(CS)
    check: &a&l✔
    x: &c&l✘
    color: <##A1D7EF>
    arrow: →
    arrow2: ➜
    d: ◆
    d2: ◇

on block place:
    event-block is sign:

function placeChestShop(player: player, location: location):
    block behind {_location} is chest 
    set {_loc} to location of block behind {_location}
    set {_displayname} to prefix("%{_player}%")
    set {_displayname} to "%{_displayname}%%{_player}%"
    send "{@prefix} %{_displayname}% {@color}placed a chestshop @&f%x-coordinate of {_loc}%, %y-coordinate of {_loc}%, %z-coordinate of {_loc}% {@color}in &f%world of {_location}%{@color}." to all players where [{chestshopspy::%uuid of input%} is true] 
    send "{@check} {@color}You have created a chestshop!" to {_player}
    clear {chestshop::%{_loc}%::items::*}
    clear {chestshop::%{_loc}%::price::*}
    openCSEditor({_player}, {_loc})

function decryptMCitem(text: text) :: item:
    set {_item} to "%{_text}%"
    replace all "minecraft:" with "" in {_item}
    replace all "_" with " " in {_item}
    set {_i} to {_item} parsed as item
    return {_i}
function stringToItem(text: text) :: item:
    set {_itemdata::*} to "%{_text}%" split by "$split$"
    set {_item} to decryptMCitem({_itemdata::1})
    {_itemdata::2} is not "$NOITEMNAME$":
        set name of {_item} to {_itemdata::2}
    {_itemdata::3} is not "$NOITEMLORE$":
        set {_lore::*} to "%{_itemdata::3}%" split by "$subsplit$"
        add {_lore::*} to lore of {_item}
    {_itemdata::4} is not "$NOENCHANTS$":
        set {_enchants::*} to "%{_itemdata::4}%" split by "$subsplit$"
        loop {_enchants::*}:
            enchant {_item} with loop-value
    set {_nbt::*} to {_itemdata::5}
    loop {_nbt::*}:
        nbt compound of {_item} does not contain loop-value
        add loop-value to nbt compound of {_item}
    return {_item}

function itemToString(item: item) :: string:
    name of {_item} is set:
        set {_itemName} to itemName({_item})
    else:
        set {_itemName} to "$NOITEMNAME$"
    set {_generate} to raw name of {_item}
    set {_string} to "%{_generate}%$split$%{_itemName}%$split$"
    lore of {_item} is set:
        loop lore of {_item}:
            set {_string} to "%{_string}%%loop-value%$subsplit$"
    else:
        set {_string} to "%{_string}%$NOITEMLORE$"
    set {_string} to "%{_generate}%$split$%{_itemName}%$split$"
    {_item} is enchanted:
        loop enchantments of {_item}:
            set {_string} to "%{_string}%%loop-value%$subsplit$"
    else:
        set {_string} to "%{_string}%$NOENCHANTMENTS$"
    set {_string} to "%{_string}%$split$%nbt compound of {_item}%"
    return {_string}

# diamond sword with sharpness 1 
# minecraft:diamond_sword$split$$NOITEMNAME$$split$$NOITEMLORE$$split$sharpness 1$split$NBT compound
# Decrypt item:
# Any form of list is seperated by $subsplit$
# minecraft:item_id$split$name of item$split$lore of item$split$enchantments of item$split$NBT compound of item

command /encryptitem <item>:
    executable by: console 
    trigger:
        broadcast itemToString({crates::daily::key})
command /decryptitem <text>:
    executable by: console 
    trigger:
        broadcast stringToItem(itemToString({crates::daily::key}))
```