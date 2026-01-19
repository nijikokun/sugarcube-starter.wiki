# Useful Examples & Game Mechanics

This document provides "Plug-and-Play" examples for implementing common game mechanics in SugarCube. Each example includes initialization code (for `StoryInit`), the core logic, and usage examples.

## How to use these

1. **StoryInit Code**: Place this in a passage named `StoryInit` to initialize variables when the story starts.
2. **Widget Code**: Create a passage tagged `widget` (e.g., named `Widgets`) and paste widget definitions there.
3. **JavaScript Code**: Place in your Story JavaScript (Twine 2) or a `script`-tagged passage (Twine 1/Twee).
4. **Usage**: Copy the usage examples into your normal story passages.

---

<details>
<summary><strong>1. Basic Inventory System</strong></summary>
<p>

A simple array-based inventory system for managing items, with add, remove, and check functions.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $inventory to []>>
<<set $maxInventory to 20>>
```

**Widget Code:**
```html
<<widget "addItem">>
    <<if $inventory.length < $maxInventory>>
        <<run $inventory.push(_args[0])>>
        <<if _args[1]>>
            <span style="color: #4cd137;">+ _args[0]</span>
        <</if>>
    <<else>>
        <span style="color: #e84118;">Inventory full!</span>
    <</if>>
<</widget>>

<<widget "removeItem">>
    <<set _idx to $inventory.indexOf(_args[0])>>
    <<if _idx > -1>>
        <<run $inventory.splice(_idx, 1)>>
        <<if _args[1]>>
            <span style="color: #e84118;">- _args[0]</span>
        <</if>>
    <</if>>
<</widget>>

<<widget "hasItem">>
    <<set _result to $inventory.includes(_args[0])>>
<</widget>>

<<widget "countItem">>
    <<set _count to $inventory.filter(function(i) { return i === _args[0]; }).length>>
    <<print _count>>
<</widget>>

<<widget "showInventory">>
    <<if $inventory.length === 0>>
        //Your inventory is empty.//
    <<else>>
        <<set _grouped to {}>>
        <<for _item range $inventory>>
            <<set _grouped[_item] to (_grouped[_item] || 0) + 1>>
        <</for>>
        <<for _name, _qty range _grouped>>
            <div>_name <<if _qty > 1>>(x_qty)<</if>></div>
        <</for>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Adding items (second arg shows feedback) */
<<addItem "Health Potion" true>>
<<addItem "Iron Sword" true>>
<<addItem "Gold Coin">>

/* Removing items */
<<removeItem "Health Potion" true>>

/* Check if player has item */
<<hasItem "Iron Sword">>
<<if _result>>
    You grip your sword tightly.
<</if>>

/* Count specific items */
You have <<countItem "Gold Coin">> gold coins.

/* Display full inventory */
<<showInventory>>
```

</p>
</details>

---

<details>
<summary><strong>2. Stacked Inventory with Quantities</strong></summary>
<p>

An object-based inventory where items stack with quantities. Better for games with many stackable items.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $inv to {}>>
```

**Widget Code:**
```html
<<widget "give">>
    <<set _item to _args[0]>>
    <<set _qty to _args[1] || 1>>
    <<set $inv[_item] to ($inv[_item] || 0) + _qty>>
    <<if _args[2]>>
        <span style="color: #4cd137;">+ _qty _item</span>
    <</if>>
<</widget>>

<<widget "take">>
    <<set _item to _args[0]>>
    <<set _qty to _args[1] || 1>>
    <<if $inv[_item] >= _qty>>
        <<set $inv[_item] -= _qty>>
        <<if $inv[_item] <= 0>>
            <<run delete $inv[_item]>>
        <</if>>
        <<if _args[2]>>
            <span style="color: #e84118;">- _qty _item</span>
        <</if>>
        <<set _success to true>>
    <<else>>
        <<set _success to false>>
    <</if>>
<</widget>>

<<widget "has">>
    <<set _item to _args[0]>>
    <<set _qty to _args[1] || 1>>
    <<set _result to ($inv[_item] || 0) >= _qty>>
<</widget>>

<<widget "invList">>
    <<set _items to Object.keys($inv)>>
    <<if _items.length === 0>>
        //Empty//
    <<else>>
        <<for _item range _items>>
            <div>_item: <<print $inv[_item]>></div>
        <</for>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Give items */
<<give "Gold" 50 true>>
<<give "Potion" 3 true>>

/* Take items (returns _success) */
<<take "Gold" 25 true>>
<<if _success>>Transaction complete.<</if>>

/* Check quantities */
<<has "Gold" 100>>
<<if _result>>You're rich!<<else>>You need more gold.<</if>>

/* List inventory */
<<invList>>
```

</p>
</details>

---

<details>
<summary><strong>3. Turn-Based Combat System</strong></summary>
<p>

A basic turn-based combat system with attack, defend, and flee options.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $player to {
    name: "Hero",
    hp: 100,
    maxHp: 100,
    atk: 15,
    def: 5
}>>
```

**Widget Code:**
```html
<<widget "initCombat">>
    <<set $enemy to {
        name: _args[0],
        hp: _args[1],
        maxHp: _args[1],
        atk: _args[2],
        def: _args[3]
    }>>
    <<set $inCombat to true>>
    <<set $defending to false>>
<</widget>>

<<widget "combatStatus">>
    <div style="display: flex; justify-content: space-between; margin-bottom: 1em;">
        <div>
            <strong>$player.name</strong><br>
            HP: $player.hp / $player.maxHp
        </div>
        <div style="text-align: right;">
            <strong>$enemy.name</strong><br>
            HP: $enemy.hp / $enemy.maxHp
        </div>
    </div>
<</widget>>

<<widget "playerAttack">>
    <<set _dmg to Math.max(1, $player.atk - $enemy.def + random(-3, 3))>>
    <<set $enemy.hp to Math.max(0, $enemy.hp - _dmg)>>
    You deal <strong>_dmg</strong> damage to $enemy.name!
    <<if $enemy.hp <= 0>>
        <br><span style="color: #4cd137;">**Victory!** You defeated $enemy.name!</span>
        <<set $inCombat to false>>
    <<else>>
        <<enemyTurn>>
    <</if>>
<</widget>>

<<widget "playerDefend">>
    <<set $defending to true>>
    You raise your guard!
    <<enemyTurn>>
<</widget>>

<<widget "enemyTurn">>
    <<set _enemyDmg to Math.max(1, $enemy.atk - $player.def + random(-3, 3))>>
    <<if $defending>>
        <<set _enemyDmg to Math.floor(_enemyDmg / 2)>>
        <<set $defending to false>>
    <</if>>
    <<set $player.hp to Math.max(0, $player.hp - _enemyDmg)>>
    <br>$enemy.name attacks for <strong>_enemyDmg</strong> damage!
    <<if $player.hp <= 0>>
        <br><span style="color: #e84118;">**Defeat!** You have fallen...</span>
        <<set $inCombat to false>>
    <</if>>
<</widget>>

<<widget "attemptFlee">>
    <<if random(1, 100) <= 40>>
        <span style="color: #f39c12;">You escaped!</span>
        <<set $inCombat to false>>
    <<else>>
        You failed to escape!
        <<enemyTurn>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Start combat */
<<initCombat "Goblin" 30 10 3>>

/* Combat loop passage */
:: Combat
<<if $inCombat>>
    <<combatStatus>>

    <<link "Attack">><<playerAttack>><<replace "#result">><<include "Combat">><</replace>><</link>>
    <<link "Defend">><<playerDefend>><<replace "#result">><<include "Combat">><</replace>><</link>>
    <<link "Flee">><<attemptFlee>><<replace "#result">><<include "Combat">><</replace>><</link>>

    <div id="result"></div>
<<else>>
    [[Continue|After Combat]]
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>4. Day/Night Time System</strong></summary>
<p>

Track in-game time with a day/night cycle that affects gameplay.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $time to {
    hour: 8,
    day: 1,
    dayName: "Monday"
}>>
<<set $dayNames to ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"]>>
```

**Widget Code:**
```html
<<widget "advanceTime">>
    <<set _hours to _args[0] || 1>>
    <<set $time.hour += _hours>>
    <<for ; $time.hour >= 24 ; >>
        <<set $time.hour -= 24>>
        <<set $time.day++>>
        <<set $time.dayName to $dayNames[$time.day % 7]>>
    <</for>>
<</widget>>

<<widget "showTime">>
    <<set _period to "">>
    <<if $time.hour >= 5 && $time.hour < 12>>
        <<set _period to "Morning">>
    <<elseif $time.hour >= 12 && $time.hour < 17>>
        <<set _period to "Afternoon">>
    <<elseif $time.hour >= 17 && $time.hour < 21>>
        <<set _period to "Evening">>
    <<else>>
        <<set _period to "Night">>
    <</if>>
    <span>Day $time.day ($time.dayName) - <<print String($time.hour).padStart(2, '0')>>:00 (_period)</span>
<</widget>>

<<widget "isNight">>
    <<set _result to ($time.hour >= 21 || $time.hour < 5)>>
<</widget>>

<<widget "isDaytime">>
    <<set _result to ($time.hour >= 5 && $time.hour < 21)>>
<</widget>>

<<widget "waitUntil">>
    <<set _target to _args[0]>>
    <<if $time.hour < _target>>
        <<set _wait to _target - $time.hour>>
    <<else>>
        <<set _wait to (24 - $time.hour) + _target>>
    <</if>>
    <<advanceTime _wait>>
    You wait until <<print String(_target).padStart(2, '0')>>:00...
<</widget>>
```

**Usage:**
```ejs
/* Display current time */
<<showTime>>

/* Advance time */
<<advanceTime 2>>  /* 2 hours pass */

/* Check time of day */
<<isNight>>
<<if _result>>
    The streets are dark and dangerous.
<<else>>
    The sun shines brightly.
<</if>>

/* Wait until specific hour */
<<waitUntil 8>>  /* Wait until 8:00 AM */

/* Conditional content based on time */
<<isDaytime>>
<<if _result>>
    The shop is open. [[Enter Shop|Shop]]
<<else>>
    The shop is closed. Come back during the day.
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>5. Shop System</strong></summary>
<p>

A complete shop system with buying, selling, and stock management.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $gold to 100>>
<<set $shopStock to {
    "Health Potion": { price: 25, qty: 10 },
    "Iron Sword": { price: 100, qty: 3 },
    "Leather Armor": { price: 75, qty: 5 },
    "Torch": { price: 5, qty: 20 }
}>>
<<set $sellMultiplier to 0.5>>  /* Sell for 50% of buy price */
```

**Widget Code:**
```html
<<widget "shopDisplay">>
    <div style="border: 1px solid #555; padding: 1em; background: #222;">
        <div style="display: flex; justify-content: space-between; border-bottom: 1px solid #444; padding-bottom: 0.5em; margin-bottom: 1em;">
            <strong>Item</strong>
            <strong>Price / Stock</strong>
        </div>
        <<for _item, _data range $shopStock>>
            <<if _data.qty > 0>>
                <<capture _item, _data>>
                <div style="display: flex; justify-content: space-between; margin: 0.5em 0;">
                    <span>_item</span>
                    <span>
                        _data.price G (<<print _data.qty>> left)
                        <<if $gold >= _data.price>>
                            <<link "[Buy]">>
                                <<set $gold -= _data.price>>
                                <<set $shopStock[_item].qty-->>
                                <<give _item 1>>
                                <<replace "#shop">><<shopDisplay>><</replace>>
                                <<replace "#gold">>$gold<</replace>>
                            <</link>>
                        <<else>>
                            <span style="color: #888;">[Buy]</span>
                        <</if>>
                    </span>
                </div>
                <</capture>>
            <</if>>
        <</for>>
    </div>
<</widget>>

<<widget "sellDisplay">>
    <div style="border: 1px solid #555; padding: 1em; background: #222;">
        <<set _items to Object.keys($inv)>>
        <<if _items.length === 0>>
            //Nothing to sell.//
        <<else>>
            <<for _item range _items>>
                <<capture _item>>
                <<set _sellPrice to Math.floor(($shopStock[_item]?.price || 10) * $sellMultiplier)>>
                <div style="display: flex; justify-content: space-between; margin: 0.5em 0;">
                    <span>_item (x<<print $inv[_item]>>)</span>
                    <span>
                        <<link "[Sell for " + _sellPrice + "G]">>
                            <<set $gold += _sellPrice>>
                            <<take _item 1>>
                            <<replace "#sell">><<sellDisplay>><</replace>>
                            <<replace "#gold">>$gold<</replace>>
                        <</link>>
                    </span>
                </div>
                <</capture>>
            <</for>>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
:: Shop
<h2>General Store</h2>
<p>Your Gold: <span id="gold">$gold</span> G</p>

<h3>Buy</h3>
<div id="shop"><<shopDisplay>></div>

<h3>Sell</h3>
<div id="sell"><<sellDisplay>></div>

[[Leave Shop|Town]]
```

</p>
</details>

---

<details>
<summary><strong>6. Experience & Leveling System</strong></summary>
<p>

Track experience points and handle level ups with stat increases.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $player to {
    name: "Hero",
    level: 1,
    xp: 0,
    xpToNext: 100,
    hp: 50,
    maxHp: 50,
    str: 10,
    def: 5,
    statPoints: 0
}>>
```

**Widget Code:**
```html
<<widget "giveXP">>
    <<set _amount to _args[0]>>
    <<set $player.xp += _amount>>
    <span style="color: #f1c40f;">+_amount XP</span>
    <<for ; $player.xp >= $player.xpToNext ; >>
        <<levelUp>>
    <</for>>
<</widget>>

<<widget "levelUp">>
    <<set $player.xp -= $player.xpToNext>>
    <<set $player.level++>>
    <<set $player.xpToNext to Math.floor($player.xpToNext * 1.5)>>
    <<set $player.maxHp += 10>>
    <<set $player.hp to $player.maxHp>>
    <<set $player.statPoints += 3>>
    <div style="color: #e74c3c; font-weight: bold; margin: 0.5em 0; padding: 0.5em; border: 2px solid #e74c3c; background: rgba(231,76,60,0.1);">
        **LEVEL UP!** You are now level $player.level!<br>
        +10 Max HP | +3 Stat Points
    </div>
<</widget>>

<<widget "showStats">>
    <div style="background: #222; padding: 1em; border: 1px solid #444;">
        <strong>$player.name</strong> - Level $player.level<br>
        XP: $player.xp / $player.xpToNext<br>
        HP: $player.hp / $player.maxHp<br>
        STR: $player.str | DEF: $player.def<br>
        <<if $player.statPoints > 0>>
            <div style="margin-top: 0.5em; color: #f1c40f;">
                Stat Points: $player.statPoints
            </div>
        <</if>>
    </div>
<</widget>>

<<widget "allocateStat">>
    <<if $player.statPoints > 0>>
        <<set $player.statPoints-->>
        <<if _args[0] === "str">>
            <<set $player.str++>>
        <<elseif _args[0] === "def">>
            <<set $player.def++>>
        <<elseif _args[0] === "hp">>
            <<set $player.maxHp += 5>>
            <<set $player.hp += 5>>
        <</if>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Award XP after defeating enemy */
You defeated the goblin!
<<giveXP 35>>

/* Show character stats */
<<showStats>>

/* Stat allocation screen */
<<if $player.statPoints > 0>>
    <p>Allocate your stat points:</p>
    <<link "+1 Strength">><<allocateStat "str">><<replace "#stats">><<showStats>><</replace>><</link>>
    <<link "+1 Defense">><<allocateStat "def">><<replace "#stats">><<showStats>><</replace>><</link>>
    <<link "+5 Max HP">><<allocateStat "hp">><<replace "#stats">><<showStats>><</replace>><</link>>
    <div id="stats"><<showStats>></div>
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>7. Random Encounters</strong></summary>
<p>

Trigger random events while traveling between locations.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $encounterChance to 30>>  /* 30% chance */
<<set $encounters to [
    { name: "Bandit Attack", passage: "BanditFight", weight: 3 },
    { name: "Lost Traveler", passage: "Traveler", weight: 2 },
    { name: "Hidden Treasure", passage: "Treasure", weight: 1 },
    { name: "Wild Animal", passage: "AnimalEncounter", weight: 4 }
]>>
```

**Widget Code:**
```html
<<widget "checkEncounter">>
    <<set _roll to random(1, 100)>>
    <<if _roll <= $encounterChance>>
        /* Weighted random selection */
        <<set _totalWeight to 0>>
        <<for _enc range $encounters>>
            <<set _totalWeight += _enc.weight>>
        <</for>>
        <<set _pick to random(1, _totalWeight)>>
        <<set _cumulative to 0>>
        <<for _enc range $encounters>>
            <<set _cumulative += _enc.weight>>
            <<if _pick <= _cumulative>>
                <<set $currentEncounter to _enc>>
                <<break>>
            <</if>>
        <</for>>
        <<set _hasEncounter to true>>
    <<else>>
        <<set _hasEncounter to false>>
    <</if>>
<</widget>>

<<widget "travel">>
    <<set _destination to _args[0]>>
    <<checkEncounter>>
    <<if _hasEncounter>>
        <div style="border: 2px solid #e74c3c; padding: 1em; margin: 1em 0; background: rgba(231,76,60,0.1);">
            <strong>Random Encounter!</strong><br>
            $currentEncounter.name
            <<set $afterEncounter to _destination>>
            [[Proceed|$currentEncounter.passage]]
        </div>
    <<else>>
        You travel safely.
        [[Continue|_destination]]
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Travel with encounter check */
<<travel "ForestClearing">>

/* Or inline usage */
You decide to head towards the mountains.
<<checkEncounter>>
<<if _hasEncounter>>
    But something blocks your path!
    [[Face it|$currentEncounter.passage]]
<<else>>
    The journey is uneventful.
    [[Arrive at Mountains|Mountains]]
<</if>>

/* After encounter, return to destination */
:: BanditFight
You defeated the bandits!
[[Continue Journey|$afterEncounter]]
```

</p>
</details>

---

<details>
<summary><strong>8. Crafting System</strong></summary>
<p>

Combine items to create new ones based on recipes.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $recipes to [
    {
        result: "Health Potion",
        ingredients: { "Herb": 2, "Water Flask": 1 },
        qty: 1
    },
    {
        result: "Iron Sword",
        ingredients: { "Iron Ore": 3, "Wood": 1 },
        qty: 1
    },
    {
        result: "Torch",
        ingredients: { "Wood": 1, "Cloth": 1 },
        qty: 3
    }
]>>
```

**Widget Code:**
```html
<<widget "canCraft">>
    <<set _recipe to _args[0]>>
    <<set _canMake to true>>
    <<for _item, _needed range _recipe.ingredients>>
        <<if ($inv[_item] || 0) < _needed>>
            <<set _canMake to false>>
            <<break>>
        <</if>>
    <</for>>
<</widget>>

<<widget "craft">>
    <<set _recipe to _args[0]>>
    <<canCraft _recipe>>
    <<if _canMake>>
        <<for _item, _needed range _recipe.ingredients>>
            <<take _item _needed>>
        <</for>>
        <<give _recipe.result _recipe.qty>>
        <span style="color: #4cd137;">Crafted _recipe.qty x _recipe.result!</span>
    <<else>>
        <span style="color: #e84118;">Missing ingredients!</span>
    <</if>>
<</widget>>

<<widget "showRecipes">>
    <div style="background: #222; padding: 1em; border: 1px solid #444;">
        <<for _i, _recipe range $recipes>>
            <<capture _recipe>>
            <div style="margin-bottom: 1em; padding-bottom: 0.5em; border-bottom: 1px solid #333;">
                <strong>_recipe.result</strong> (x_recipe.qty)<br>
                <span style="font-size: 0.9em; color: #888;">
                    Requires:
                    <<for _item, _qty range _recipe.ingredients>>
                        _qty x _item,
                    <</for>>
                </span><br>
                <<canCraft _recipe>>
                <<if _canMake>>
                    <<link "[Craft]">>
                        <<craft _recipe>>
                        <<replace "#recipes">><<showRecipes>><</replace>>
                    <</link>>
                <<else>>
                    <span style="color: #666;">[Craft]</span>
                <</if>>
            </div>
            <</capture>>
        <</for>>
    </div>
<</widget>>
```

**Usage:**
```ejs
:: Crafting Table
<h2>Crafting</h2>

<h3>Your Materials:</h3>
<<invList>>

<h3>Recipes:</h3>
<div id="recipes"><<showRecipes>></div>

[[Leave|Workshop]]
```

</p>
</details>

---

<details>
<summary><strong>9. Hunger & Survival System</strong></summary>
<p>

Track hunger, thirst, and energy for survival gameplay.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $survival to {
    hunger: 100,
    thirst: 100,
    energy: 100
}>>
<<set $survivalRates to {
    hungerPerHour: 4,
    thirstPerHour: 6,
    energyPerHour: 3
}>>
```

**Widget Code:**
```html
<<widget "updateSurvival">>
    <<set _hours to _args[0] || 1>>
    <<set $survival.hunger to Math.max(0, $survival.hunger - ($survivalRates.hungerPerHour * _hours))>>
    <<set $survival.thirst to Math.max(0, $survival.thirst - ($survivalRates.thirstPerHour * _hours))>>
    <<set $survival.energy to Math.max(0, $survival.energy - ($survivalRates.energyPerHour * _hours))>>
    <<checkSurvivalStatus>>
<</widget>>

<<widget "checkSurvivalStatus">>
    <<if $survival.hunger <= 0 || $survival.thirst <= 0>>
        <<set $survival.dead to true>>
    <<else>>
        <<set $survival.dead to false>>
    <</if>>
<</widget>>

<<widget "survivalBar">>
    <<set _val to _args[0]>>
    <<set _max to _args[1] || 100>>
    <<set _color to _args[2] || "#4cd137">>
    <<if _val < 25>><<set _color to "#e84118">><</if>>
    <<if _val < 50 && _val >= 25>><<set _color to "#f39c12">><</if>>
    <div style="display: inline-block; width: 100px; height: 10px; background: #333; border: 1px solid #555;">
        <div @style="'width:' + (_val/_max*100) + '%; height:100%; background:' + _color + ';'"></div>
    </div>
<</widget>>

<<widget "survivalStatus">>
    <div style="background: #1a1a1a; padding: 0.5em; border: 1px solid #333; font-size: 0.9em;">
        Hunger: <<survivalBar $survival.hunger>> <<print $survival.hunger>>%<br>
        Thirst: <<survivalBar $survival.thirst>> <<print $survival.thirst>>%<br>
        Energy: <<survivalBar $survival.energy>> <<print $survival.energy>>%
    </div>
<</widget>>

<<widget "eat">>
    <<set _food to _args[0]>>
    <<set _restore to _args[1] || 20>>
    <<if $inv[_food] > 0>>
        <<take _food 1>>
        <<set $survival.hunger to Math.min(100, $survival.hunger + _restore)>>
        <span style="color: #4cd137;">You eat the _food. (+_restore hunger)</span>
    <<else>>
        <span style="color: #e84118;">You don't have any _food!</span>
    <</if>>
<</widget>>

<<widget "drink">>
    <<set _item to _args[0]>>
    <<set _restore to _args[1] || 25>>
    <<if $inv[_item] > 0>>
        <<take _item 1>>
        <<set $survival.thirst to Math.min(100, $survival.thirst + _restore)>>
        <span style="color: #4cd137;">You drink the _item. (+_restore thirst)</span>
    <<else>>
        <span style="color: #e84118;">You don't have any _item!</span>
    <</if>>
<</widget>>

<<widget "rest">>
    <<set _hours to _args[0] || 8>>
    <<set $survival.energy to Math.min(100, $survival.energy + (_hours * 12))>>
    <<updateSurvival _hours>>
    You rest for _hours hours.
<</widget>>
```

**Usage:**
```ejs
/* Display survival status (good for PassageHeader or sidebar) */
<<survivalStatus>>

/* Time passes (call when traveling, etc.) */
<<updateSurvival 2>>  /* 2 hours pass */

/* Check for death */
<<if $survival.dead>>
    <<goto "GameOver">>
<</if>>

/* Consume food/water */
<<link "Eat Rations">><<eat "Rations" 30>><<replace "#status">><<survivalStatus>><</replace>><</link>>
<<link "Drink Water">><<drink "Water Flask" 35>><<replace "#status">><<survivalStatus>><</replace>><</link>>

/* Rest */
<<link "Make Camp (Rest 8 hours)">><<rest 8>><<replace "#status">><<survivalStatus>><</replace>><</link>>
```

</p>
</details>

---

<details>
<summary><strong>10. NPC Relationship/Affection System</strong></summary>
<p>

Track relationships with NPCs that affect dialogue and story outcomes.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $relationships to {
    "Elena": { affection: 0, title: "Stranger" },
    "Marcus": { affection: 0, title: "Stranger" },
    "Lyra": { affection: 0, title: "Stranger" }
}>>
<<set $relationshipTiers to [
    { min: -100, max: -50, title: "Enemy" },
    { min: -50, max: -10, title: "Disliked" },
    { min: -10, max: 10, title: "Stranger" },
    { min: 10, max: 30, title: "Acquaintance" },
    { min: 30, max: 60, title: "Friend" },
    { min: 60, max: 85, title: "Close Friend" },
    { min: 85, max: 101, title: "Beloved" }
]>>
```

**Widget Code:**
```html
<<widget "changeAffection">>
    <<set _npc to _args[0]>>
    <<set _amount to _args[1]>>
    <<set $relationships[_npc].affection to Math.max(-100, Math.min(100, $relationships[_npc].affection + _amount))>>
    /* Update title */
    <<for _tier range $relationshipTiers>>
        <<if $relationships[_npc].affection >= _tier.min && $relationships[_npc].affection < _tier.max>>
            <<set $relationships[_npc].title to _tier.title>>
            <<break>>
        <</if>>
    <</for>>
    <<if _args[2]>>
        <<if _amount > 0>>
            <span style="color: #e91e63;">_npc +_amount</span>
        <<else>>
            <span style="color: #9e9e9e;">_npc _amount</span>
        <</if>>
    <</if>>
<</widget>>

<<widget "showRelationship">>
    <<set _npc to _args[0]>>
    <<set _rel to $relationships[_npc]>>
    <<set _pct to (_rel.affection + 100) / 2>>
    <div style="margin: 0.5em 0;">
        <strong>_npc</strong> - _rel.title<br>
        <div style="width: 150px; height: 8px; background: #333; border: 1px solid #555; display: inline-block;">
            <div @style="'width:' + _pct + '%; height:100%; background: linear-gradient(to right, #e84118, #f39c12, #4cd137);'"></div>
        </div>
        <span style="font-size: 0.8em;"><<print _rel.affection>></span>
    </div>
<</widget>>

<<widget "relationshipCheck">>
    <<set _npc to _args[0]>>
    <<set _min to _args[1]>>
    <<set _result to $relationships[_npc].affection >= _min>>
<</widget>>

<<widget "showAllRelationships">>
    <<for _npc, _rel range $relationships>>
        <<showRelationship _npc>>
    <</for>>
<</widget>>
```

**Usage:**
```ejs
/* Dialogue choice that affects relationship */
<<link "\"You look lovely today.\"">>
    <<changeAffection "Elena" 5 true>>
    Elena blushes. "Thank you..."
<</link>>

<<link "\"I don't have time for this.\"">>
    <<changeAffection "Elena" -3 true>>
    Elena looks hurt.
<</link>>

/* Check relationship for special options */
<<relationshipCheck "Elena" 30>>
<<if _result>>
    Elena smiles warmly at you.
    [[Talk privately|ElenaPrivate]]
<</if>>

/* Show relationship status */
<<showRelationship "Elena">>

/* Show all relationships (for a menu/journal) */
<h3>Relationships</h3>
<<showAllRelationships>>
```

</p>
</details>

---

<details>
<summary><strong>11. Map & Location Navigation</strong></summary>
<p>

Track player location and manage accessible areas.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $location to "Village">>
<<set $locations to {
    "Village": {
        name: "Peaceful Village",
        connections: ["Forest", "Farm", "Shop"],
        discovered: true
    },
    "Forest": {
        name: "Dark Forest",
        connections: ["Village", "Cave", "River"],
        discovered: false
    },
    "Cave": {
        name: "Mysterious Cave",
        connections: ["Forest"],
        discovered: false,
        requires: "Torch"
    },
    "Farm": {
        name: "Old Farm",
        connections: ["Village"],
        discovered: true
    },
    "Shop": {
        name: "General Store",
        connections: ["Village"],
        discovered: true
    },
    "River": {
        name: "Rushing River",
        connections: ["Forest", "Waterfall"],
        discovered: false
    },
    "Waterfall": {
        name: "Hidden Waterfall",
        connections: ["River"],
        discovered: false
    }
}>>
```

**Widget Code:**
```html
<<widget "discover">>
    <<set _loc to _args[0]>>
    <<if !$locations[_loc].discovered>>
        <<set $locations[_loc].discovered to true>>
        <div style="color: #3498db; font-weight: bold;">New location discovered: $locations[_loc].name!</div>
    <</if>>
<</widget>>

<<widget "moveTo">>
    <<set _dest to _args[0]>>
    <<set _loc to $locations[_dest]>>
    /* Check if accessible */
    <<if _loc.requires && !$inv[_loc.requires]>>
        <span style="color: #e84118;">You need a _loc.requires to enter here.</span>
    <<else>>
        <<set $location to _dest>>
        <<discover _dest>>
        /* Discover connected areas */
        <<for _conn range _loc.connections>>
            <<discover _conn>>
        <</for>>
    <</if>>
<</widget>>

<<widget "showMap">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <div style="margin-bottom: 1em;">
            <strong>Current Location:</strong> $locations[$location].name
        </div>
        <div><strong>Travel to:</strong></div>
        <<set _current to $locations[$location]>>
        <<for _conn range _current.connections>>
            <<capture _conn>>
            <<set _dest to $locations[_conn]>>
            <<if _dest.discovered>>
                <<if _dest.requires && !$inv[_dest.requires]>>
                    <div style="color: #666;">_dest.name (Requires: _dest.requires)</div>
                <<else>>
                    <div><<link _dest.name>><<moveTo _conn>><<goto _conn>><</link>></div>
                <</if>>
            <<else>>
                <div style="color: #444;">???</div>
            <</if>>
            <</capture>>
        <</for>>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Display map/navigation */
<<showMap>>

/* Check current location */
<<if $location === "Forest">>
    The trees tower above you, blocking out the sun.
<</if>>

/* Manually move (e.g., for story events) */
<<moveTo "Cave">>

/* Each location can be a passage */
:: Village
<<showMap>>

The village square bustles with activity.

:: Forest
<<showMap>>

Dark shadows dance between the ancient trees.
```

</p>
</details>

---

<details>
<summary><strong>12. Simple Lockpicking Mini-game</strong></summary>
<p>

A skill-based lockpicking mechanic with difficulty levels.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $lockpickSkill to 25>>
<<set $lockpicks to 5>>
```

**Widget Code:**
```html
<<widget "attemptLockpick">>
    <<set _difficulty to _args[0]>>
    <<set _onSuccess to _args[1]>>
    <<set _onFail to _args[2]>>

    <<if $lockpicks <= 0>>
        <span style="color: #e84118;">You have no lockpicks!</span>
    <<else>>
        <<set _baseChance to Math.max(5, Math.min(95, $lockpickSkill - _difficulty + 50))>>
        <<set _roll to random(1, 100)>>
        <<set $lockpicks-->>

        <div style="background: #222; padding: 1em; border: 1px solid #444; margin: 1em 0;">
            <div>Difficulty: _difficulty | Your Skill: $lockpickSkill</div>
            <div>Success Chance: _baseChance%</div>
            <div>Roll: _roll</div>
            <hr>
            <<if _roll <= _baseChance>>
                <span style="color: #4cd137; font-weight: bold;">SUCCESS!</span>
                <<if _onSuccess>><<goto _onSuccess>><</if>>
            <<else>>
                <span style="color: #e84118; font-weight: bold;">FAILED!</span>
                <<set _broke to random(1, 100) <= 30>>
                <<if _broke>>
                    <div>Your lockpick broke!</div>
                <</if>>
                <<if _onFail>><<goto _onFail>><</if>>
            <</if>>
            <div style="margin-top: 0.5em;">Lockpicks remaining: $lockpicks</div>
        </div>
    <</if>>
<</widget>>

<<widget "lockpickUI">>
    <<set _difficulty to _args[0]>>
    <<set _passage to _args[1]>>
    <div style="border: 2px solid #f39c12; padding: 1em; background: #2a2520;">
        <strong>Locked!</strong> (Difficulty: _difficulty)<br>
        Your lockpicking skill: $lockpickSkill<br>
        Lockpicks: $lockpicks<br>
        <<if $lockpicks > 0>>
            <<link "Attempt to pick the lock">>
                <<attemptLockpick _difficulty _passage>>
                <<replace "#lockpick">><<lockpickUI _difficulty _passage>><</replace>>
            <</link>>
        <<else>>
            <span style="color: #666;">No lockpicks remaining.</span>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Static lockpick attempt */
The chest is locked with a rusty padlock.
<<attemptLockpick 30 "ChestOpened" "ChestFailed">>

/* Interactive lockpicking UI */
The door is secured with an intricate lock.
<div id="lockpick"><<lockpickUI 45 "SecretRoom">></div>

[[Give up and leave|Hallway]]
```

</p>
</details>

---

<details>
<summary><strong>13. Multiple Endings Tracker</strong></summary>
<p>

Track player choices to determine which ending they receive.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $storyFlags to {
    savedVillage: false,
    defeatedDragon: false,
    betrayedAlly: false,
    foundArtifact: false,
    romancedCompanion: false,
    karma: 0
}>>
```

**Widget Code:**
```html
<<widget "setFlag">>
    <<set $storyFlags[_args[0]] to true>>
<</widget>>

<<widget "clearFlag">>
    <<set $storyFlags[_args[0]] to false>>
<</widget>>

<<widget "adjustKarma">>
    <<set $storyFlags.karma += _args[0]>>
    <<if _args[1]>>
        <<if _args[0] > 0>>
            <span style="color: #4cd137;">(+_args[0] Karma)</span>
        <<else>>
            <span style="color: #e84118;">(_args[0] Karma)</span>
        <</if>>
    <</if>>
<</widget>>

<<widget "calculateEnding">>
    <<set _endings to []>>

    /* Check conditions for each ending */
    <<if $storyFlags.defeatedDragon && $storyFlags.savedVillage && $storyFlags.karma >= 20>>
        <<run _endings.push("Hero's Triumph")>>
    <</if>>

    <<if $storyFlags.defeatedDragon && $storyFlags.betrayedAlly>>
        <<run _endings.push("Pyrrhic Victory")>>
    <</if>>

    <<if $storyFlags.romancedCompanion && !$storyFlags.betrayedAlly>>
        <<run _endings.push("Love's Reward")>>
    <</if>>

    <<if $storyFlags.foundArtifact && $storyFlags.karma < 0>>
        <<run _endings.push("Dark Power")>>
    <</if>>

    <<if !$storyFlags.defeatedDragon>>
        <<run _endings.push("The Dragon's Shadow")>>
    <</if>>

    <<if _endings.length === 0>>
        <<run _endings.push("The Wanderer")>>
    <</if>>

    <<set $achievedEndings to _endings>>
<</widget>>

<<widget "showEndingScreen">>
    <<calculateEnding>>
    <div style="text-align: center; padding: 2em;">
        <h1>THE END</h1>
        <<for _ending range $achievedEndings>>
            <div style="font-size: 1.5em; color: #f1c40f; margin: 1em 0;">_ending</div>
        <</for>>
        <hr>
        <h3>Your Journey</h3>
        <div style="text-align: left; max-width: 400px; margin: 0 auto;">
            <<if $storyFlags.savedVillage>>Saved the Village<br><</if>>
            <<if $storyFlags.defeatedDragon>>Defeated the Dragon<br><</if>>
            <<if $storyFlags.foundArtifact>>Found the Ancient Artifact<br><</if>>
            <<if $storyFlags.romancedCompanion>>Found Love<br><</if>>
            <<if $storyFlags.betrayedAlly>>Betrayed an Ally<br><</if>>
            Final Karma: $storyFlags.karma
        </div>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Set story flags during gameplay */
You save the villagers from the fire!
<<setFlag "savedVillage">>
<<adjustKarma 15 true>>

/* Player makes a dark choice */
You take the gold and leave your friend behind.
<<setFlag "betrayedAlly">>
<<adjustKarma -20 true>>

/* Check flags for conditional content */
<<if $storyFlags.savedVillage>>
    The villagers remember your kindness and offer you shelter.
<</if>>

/* Show ending (in final passage) */
:: Ending
<<showEndingScreen>>

[[Play Again|Start]]
```

</p>
</details>

---

<details>
<summary><strong>14. Journal & Quest Log</strong></summary>
<p>

Track active and completed quests with objectives.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $journal to {
    activeQuests: [],
    completedQuests: [],
    notes: []
}>>
```

**Widget Code:**
```html
<<widget "addQuest">>
    <<set _quest to {
        id: _args[0],
        name: _args[1],
        description: _args[2],
        objectives: _args[3] || [],
        completedObjectives: []
    }>>
    /* Check if quest already exists */
    <<set _exists to $journal.activeQuests.some(function(q) { return q.id === _args[0]; })>>
    <<if !_exists>>
        <<run $journal.activeQuests.push(_quest)>>
        <div style="color: #3498db; font-weight: bold;">New Quest: _args[1]</div>
    <</if>>
<</widget>>

<<widget "completeObjective">>
    <<set _questId to _args[0]>>
    <<set _objective to _args[1]>>
    <<for _i, _quest range $journal.activeQuests>>
        <<if _quest.id === _questId>>
            <<if !_quest.completedObjectives.includes(_objective)>>
                <<run _quest.completedObjectives.push(_objective)>>
                <div style="color: #2ecc71;">Objective Complete: _objective</div>
            <</if>>
            <<break>>
        <</if>>
    <</for>>
<</widget>>

<<widget "completeQuest">>
    <<set _questId to _args[0]>>
    <<for _i, _quest range $journal.activeQuests>>
        <<if _quest.id === _questId>>
            <<run $journal.completedQuests.push(_quest)>>
            <<run $journal.activeQuests.splice(_i, 1)>>
            <div style="color: #f1c40f; font-weight: bold;">Quest Complete: _quest.name</div>
            <<break>>
        <</if>>
    <</for>>
<</widget>>

<<widget "addNote">>
    <<set _note to {
        title: _args[0],
        content: _args[1],
        date: "Day " + $time.day
    }>>
    <<run $journal.notes.push(_note)>>
    <div style="color: #9b59b6;">Note added: _args[0]</div>
<</widget>>

<<widget "showJournal">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h3 style="border-bottom: 1px solid #444;">Active Quests</h3>
        <<if $journal.activeQuests.length === 0>>
            //No active quests.//
        <<else>>
            <<for _quest range $journal.activeQuests>>
                <div style="margin: 1em 0; padding: 0.5em; background: #222;">
                    <strong>_quest.name</strong><br>
                    <span style="font-size: 0.9em; color: #888;">_quest.description</span>
                    <<if _quest.objectives.length > 0>>
                        <ul style="margin: 0.5em 0 0 0; padding-left: 1.5em;">
                        <<for _obj range _quest.objectives>>
                            <<if _quest.completedObjectives.includes(_obj)>>
                                <li style="color: #4cd137; text-decoration: line-through;">_obj</li>
                            <<else>>
                                <li>_obj</li>
                            <</if>>
                        <</for>>
                        </ul>
                    <</if>>
                </div>
            <</for>>
        <</if>>

        <h3 style="border-bottom: 1px solid #444; margin-top: 1em;">Completed Quests</h3>
        <<if $journal.completedQuests.length === 0>>
            //No completed quests.//
        <<else>>
            <<for _quest range $journal.completedQuests>>
                <div style="color: #666;">_quest.name</div>
            <</for>>
        <</if>>

        <<if $journal.notes.length > 0>>
            <h3 style="border-bottom: 1px solid #444; margin-top: 1em;">Notes</h3>
            <<for _note range $journal.notes>>
                <div style="margin: 0.5em 0; padding: 0.5em; background: #222;">
                    <strong>_note.title</strong> <span style="font-size: 0.8em; color: #666;">(_note.date)</span><br>
                    <span style="font-size: 0.9em;">_note.content</span>
                </div>
            <</for>>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Add a new quest */
The elder asks you to investigate the strange noises from the cave.
<<addQuest "cave_mystery" "Mystery of the Cave" "Investigate the strange noises coming from the old cave." ["Speak to the elder", "Enter the cave", "Find the source of the noise", "Report back"]>>

/* Complete objectives as player progresses */
<<completeObjective "cave_mystery" "Speak to the elder">>

/* Complete the entire quest */
<<completeQuest "cave_mystery">>

/* Add a note */
<<addNote "Strange Symbol" "Found a mysterious symbol carved into the cave wall. It looks ancient.">>

/* Display the journal (e.g., from sidebar or dedicated passage) */
<<showJournal>>
```

</p>
</details>

---

<details>
<summary><strong>15. Equipment & Gear System</strong></summary>
<p>

Equip items to slots that modify player stats.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $equipment to {
    weapon: null,
    armor: null,
    accessory: null
}>>
<<set $baseStats to {
    atk: 10,
    def: 5,
    hp: 50
}>>
<<set $items to {
    "Iron Sword": { slot: "weapon", atk: 5, def: 0, hp: 0 },
    "Steel Sword": { slot: "weapon", atk: 10, def: 0, hp: 0 },
    "Leather Armor": { slot: "armor", atk: 0, def: 3, hp: 10 },
    "Plate Armor": { slot: "armor", atk: 0, def: 8, hp: 20 },
    "Lucky Ring": { slot: "accessory", atk: 2, def: 2, hp: 5 },
    "Power Amulet": { slot: "accessory", atk: 5, def: 0, hp: 0 }
}>>
```

**Widget Code:**
```html
<<widget "equip">>
    <<set _itemName to _args[0]>>
    <<set _item to $items[_itemName]>>
    <<if _item>>
        /* Check if player has item */
        <<if $inv[_itemName] > 0>>
            /* Unequip current item in slot */
            <<if $equipment[_item.slot]>>
                <<give $equipment[_item.slot] 1>>
            <</if>>
            /* Equip new item */
            <<take _itemName 1>>
            <<set $equipment[_item.slot] to _itemName>>
            <span style="color: #4cd137;">Equipped _itemName!</span>
        <<else>>
            <span style="color: #e84118;">You don't have that item!</span>
        <</if>>
    <<else>>
        <span style="color: #e84118;">Unknown item!</span>
    <</if>>
<</widget>>

<<widget "unequip">>
    <<set _slot to _args[0]>>
    <<if $equipment[_slot]>>
        <<give $equipment[_slot] 1>>
        <<set $equipment[_slot] to null>>
        <span style="color: #f39c12;">Unequipped!</span>
    <</if>>
<</widget>>

<<widget "getStats">>
    <<set _stats to clone($baseStats)>>
    <<for _slot, _itemName range $equipment>>
        <<if _itemName>>
            <<set _item to $items[_itemName]>>
            <<set _stats.atk += _item.atk>>
            <<set _stats.def += _item.def>>
            <<set _stats.hp += _item.hp>>
        <</if>>
    <</for>>
    <<set $currentStats to _stats>>
<</widget>>

<<widget "showEquipment">>
    <<getStats>>
    <div style="background: #222; padding: 1em; border: 1px solid #444;">
        <h4 style="margin-top: 0;">Equipment</h4>
        <div style="margin: 0.5em 0;">
            <strong>Weapon:</strong>
            <<if $equipment.weapon>>
                $equipment.weapon
                <<link "[Unequip]">><<unequip "weapon">><<replace "#equip">><<showEquipment>><</replace>><</link>>
            <<else>>
                //Empty//
            <</if>>
        </div>
        <div style="margin: 0.5em 0;">
            <strong>Armor:</strong>
            <<if $equipment.armor>>
                $equipment.armor
                <<link "[Unequip]">><<unequip "armor">><<replace "#equip">><<showEquipment>><</replace>><</link>>
            <<else>>
                //Empty//
            <</if>>
        </div>
        <div style="margin: 0.5em 0;">
            <strong>Accessory:</strong>
            <<if $equipment.accessory>>
                $equipment.accessory
                <<link "[Unequip]">><<unequip "accessory">><<replace "#equip">><<showEquipment>><</replace>><</link>>
            <<else>>
                //Empty//
            <</if>>
        </div>
        <hr>
        <div>
            <strong>Stats:</strong><br>
            ATK: $currentStats.atk | DEF: $currentStats.def | HP: $currentStats.hp
        </div>
    </div>
<</widget>>

<<widget "equipmentList">>
    <<set _equippables to Object.keys($inv).filter(function(i) { return $items[i]; })>>
    <<if _equippables.length === 0>>
        //No equippable items.//
    <<else>>
        <<for _itemName range _equippables>>
            <<capture _itemName>>
            <<set _item to $items[_itemName]>>
            <div style="margin: 0.5em 0;">
                _itemName (x<<print $inv[_itemName]>>) - _item.slot
                <<link "[Equip]">><<equip _itemName>><<replace "#equip">><<showEquipment>><</replace>><<replace "#list">><<equipmentList>><</replace>><</link>>
            </div>
            <</capture>>
        <</for>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
:: Equipment Screen
<h2>Equipment</h2>
<div id="equip"><<showEquipment>></div>

<h3>Available Items</h3>
<div id="list"><<equipmentList>></div>

[[Back|Menu]]

/* Using stats in combat */
<<getStats>>
<<set _damage to $currentStats.atk - $enemy.def>>
```

</p>
</details>

---

<details>
<summary><strong>16. Dialogue Tree System</strong></summary>
<p>

A reusable system for branching dialogue with NPCs.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $dialogues to {}>>
<<set $currentDialogue to null>>
```

**Widget Code:**
```html
<<widget "defineDialogue">>
    /* Define a dialogue tree in StoryInit or when needed */
    /* Usage: <<defineDialogue "npcName" dialogueObject>> */
    <<set $dialogues[_args[0]] to _args[1]>>
<</widget>>

<<widget "startDialogue">>
    <<set _npc to _args[0]>>
    <<set _nodeId to _args[1] || "start">>
    <<set $currentDialogue to { npc: _npc, node: _nodeId }>>
    <<showDialogue>>
<</widget>>

<<widget "showDialogue">>
    <<set _tree to $dialogues[$currentDialogue.npc]>>
    <<set _node to _tree[$currentDialogue.node]>>

    <div style="background: #222; padding: 1em; border: 1px solid #555; margin: 1em 0;">
        <<if _node.speaker>>
            <strong style="color: #3498db;">_node.speaker:</strong>
        <</if>>
        <div style="margin: 0.5em 0 1em 0;">_node.text</div>

        <<if _node.choices && _node.choices.length > 0>>
            <<for _choice range _node.choices>>
                <<capture _choice>>
                /* Check conditions if any */
                <<set _show to true>>
                <<if _choice.condition>>
                    <<set _show to eval(_choice.condition)>>
                <</if>>
                <<if _show>>
                    <div style="margin: 0.3em 0; padding-left: 1em; border-left: 2px solid #555;">
                        <<link _choice.text>>
                            <<if _choice.effect>>
                                <<run eval(_choice.effect)>>
                            <</if>>
                            <<if _choice.next>>
                                <<set $currentDialogue.node to _choice.next>>
                                <<replace "#dialogue">><<showDialogue>><</replace>>
                            <<elseif _choice.goto>>
                                <<goto _choice.goto>>
                            <<else>>
                                <<set $currentDialogue to null>>
                                <<replace "#dialogue">>//End of conversation.//<</replace>>
                            <</if>>
                        <</link>>
                    </div>
                <</if>>
                <</capture>>
            <</for>>
        <<else>>
            /* No choices = end of dialogue or continue link */
            <<if _node.next>>
                <<link "[Continue]">>
                    <<set $currentDialogue.node to _node.next>>
                    <<replace "#dialogue">><<showDialogue>><</replace>>
                <</link>>
            <<elseif _node.goto>>
                [[Continue|_node.goto]]
            <<else>>
                <<set $currentDialogue to null>>
                //End of conversation.//
            <</if>>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Define dialogue in StoryInit or a setup passage */
:: StoryInit
<<defineDialogue "Merchant" {
    "start": {
        speaker: "Merchant",
        text: "Welcome to my shop! What can I help you with today?",
        choices: [
            { text: "I'd like to buy something.", next: "buy" },
            { text: "Tell me about yourself.", next: "about" },
            { text: "Goodbye.", next: "bye" }
        ]
    },
    "buy": {
        speaker: "Merchant",
        text: "Take a look at my wares!",
        goto: "Shop"
    },
    "about": {
        speaker: "Merchant",
        text: "I've been running this shop for 20 years. My father ran it before me.",
        choices: [
            { text: "That's interesting.", next: "start" },
            { text: "I should go.", next: "bye" }
        ]
    },
    "bye": {
        speaker: "Merchant",
        text: "Safe travels, friend!",
        goto: "Town"
    }
}>>

/* Start dialogue in a passage */
:: MeetMerchant
<div id="dialogue">
<<startDialogue "Merchant">>
</div>
```

</p>
</details>

---

<details>
<summary><strong>17. Timed Decisions</strong></summary>
<p>

Force player decisions within a time limit.

**Widget Code:**
```html
<<widget "timedChoice">>
    <<set _duration to _args[0]>>
    <<set _defaultPassage to _args[1]>>
    <<set _defaultText to _args[2] || "Time's up!">>

    <div style="color: #e74c3c; font-weight: bold; margin-bottom: 1em;">
        Time remaining: <span id="timer">_duration</span> seconds
    </div>

    <<run
        var timeLeft = _args[0];
        var countdown = setInterval(function() {
            timeLeft--;
            if (document.getElementById('timer')) {
                document.getElementById('timer').textContent = timeLeft;
            }
            if (timeLeft <= 0) {
                clearInterval(countdown);
                Engine.play(_args[1]);
            }
        }, 1000);

        /* Store interval ID to clear if player makes choice */
        setup.timerInterval = countdown;
    >>
<</widget>>

<<widget "timedLink">>
    <<set _text to _args[0]>>
    <<set _passage to _args[1]>>
    <<link _text>>
        <<run clearInterval(setup.timerInterval)>>
        <<goto _passage>>
    <</link>>
<</widget>>

<<widget "clearTimer">>
    <<run if(setup.timerInterval) clearInterval(setup.timerInterval)>>
<</widget>>
```

**Usage:**
```ejs
:: TrainApproaching
A train is approaching! You have seconds to decide!

<<timedChoice 10 "HitByTrain" "You hesitated too long...">>

<<timedLink "Jump left!" "SafeLeft">>
<<timedLink "Jump right!" "SafeRight">>
<<timedLink "Stand still" "HitByTrain">>

:: SafeLeft
<<clearTimer>>
You leap to the left just in time!

:: HitByTrain
Game over...
```

</p>
</details>

---

<details>
<summary><strong>18. New Game Plus</strong></summary>
<p>

Allow players to start over while keeping certain progress.

**Widget Code:**
```html
<<widget "saveNGPlusData">>
    /* Save data that persists across playthroughs */
    <<run memorize('ngplus', {
        completed: true,
        unlockedEndings: clone($achievedEndings || []),
        totalPlaytime: ($playTime || 0),
        achievements: clone($achievements || [])
    })>>
<</widget>>

<<widget "loadNGPlusData">>
    <<set $ngplus to recall('ngplus', null)>>
    <<if $ngplus && $ngplus.completed>>
        <<set $isNewGamePlus to true>>
        /* Grant NG+ bonuses */
        <<set $gold += 500>>
        <<set $player.xp to 100>>
        <div style="color: #9b59b6; font-weight: bold;">
            New Game+ Active!<br>
            Bonus: +500 Gold, +100 Starting XP
        </div>
    <<else>>
        <<set $isNewGamePlus to false>>
    <</if>>
<</widget>>

<<widget "ngplusMenu">>
    <<set _ngdata to recall('ngplus', null)>>
    <<if _ngdata && _ngdata.completed>>
        <div style="background: #2a1a2a; border: 1px solid #9b59b6; padding: 1em; margin: 1em 0;">
            <h3 style="color: #9b59b6; margin-top: 0;">New Game+ Available!</h3>
            <div>Previous endings unlocked: <<print _ngdata.unlockedEndings.length>></div>
            <div>Achievements: <<print _ngdata.achievements.length>></div>
            <br>
            <<link "Start New Game+">>
                <<set $startAsNGPlus to true>>
                <<goto "Start">>
            <</link>>
        </div>
    <</if>>

    <<link "New Game">>
        <<set $startAsNGPlus to false>>
        <<goto "Start">>
    <</link>>
<</widget>>
```

**Usage:**
```ejs
/* At the end of the game */
:: Ending
<<showEndingScreen>>
<<saveNGPlusData>>

[[Return to Title|Title]]

/* At game start */
:: Title
<h1>My Game</h1>
<<ngplusMenu>>

/* In StoryInit, check for NG+ */
:: StoryInit
<<if $startAsNGPlus>>
    <<loadNGPlusData>>
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>19. Achievement System</strong></summary>
<p>

Track and display achievements that persist across sessions.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $achievementDefs to {
    "first_blood": { name: "First Blood", desc: "Win your first battle", icon: "sword" },
    "rich": { name: "Wealthy", desc: "Accumulate 1000 gold", icon: "coin" },
    "explorer": { name: "Explorer", desc: "Visit 10 different locations", icon: "map" },
    "lover": { name: "True Love", desc: "Max out a relationship", icon: "heart" },
    "completionist": { name: "Completionist", desc: "Complete all quests", icon: "star" }
}>>
<<set $achievements to recall('achievements', [])>>
```

**Widget Code:**
```html
<<widget "unlockAchievement">>
    <<set _id to _args[0]>>
    <<if !$achievements.includes(_id)>>
        <<run $achievements.push(_id)>>
        <<run memorize('achievements', $achievements)>>
        <<set _ach to $achievementDefs[_id]>>
        <div style="position: fixed; top: 20px; right: 20px; background: linear-gradient(135deg, #2c3e50, #34495e); border: 2px solid #f1c40f; padding: 1em; border-radius: 8px; z-index: 99999; animation: slideIn 0.5s ease-out;">
            <div style="color: #f1c40f; font-weight: bold;">Achievement Unlocked!</div>
            <div style="font-size: 1.2em; margin: 0.5em 0;">_ach.name</div>
            <div style="font-size: 0.9em; color: #bdc3c7;">_ach.desc</div>
        </div>
        <<timed 3s>><<replace "#achievement-popup">><</replace>><</timed>>
    <</if>>
<</widget>>

<<widget "checkAchievements">>
    /* Auto-check common achievements */
    <<if $gold >= 1000 && !$achievements.includes("rich")>>
        <<unlockAchievement "rich">>
    <</if>>
    /* Add more automatic checks as needed */
<</widget>>

<<widget "showAchievements">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h3>Achievements (<<print $achievements.length>>/<<print Object.keys($achievementDefs).length>>)</h3>
        <<for _id, _ach range $achievementDefs>>
            <<set _unlocked to $achievements.includes(_id)>>
            <div style="display: flex; align-items: center; padding: 0.5em; margin: 0.5em 0; background: #222; border-radius: 4px; opacity: <<if _unlocked>>1<<else>>0.5<</if>>;">
                <div style="width: 40px; height: 40px; background: <<if _unlocked>>#f1c40f<<else>>#333<</if>>; border-radius: 50%; margin-right: 1em; display: flex; align-items: center; justify-content: center;">
                    <<if _unlocked>>&#x2713;<<else>>?<</if>>
                </div>
                <div>
                    <div style="font-weight: bold;">_ach.name</div>
                    <div style="font-size: 0.9em; color: #888;">_ach.desc</div>
                </div>
            </div>
        <</for>>
    </div>
<</widget>>
```

*Add this CSS for the slide-in animation:*
```css
@keyframes slideIn {
    from { transform: translateX(100%); opacity: 0; }
    to { transform: translateX(0); opacity: 1; }
}
```

**Usage:**
```ejs
/* Unlock achievement manually */
You defeated the goblin!
<<unlockAchievement "first_blood">>

/* Check achievements periodically (e.g., in PassageDone) */
<<checkAchievements>>

/* Show achievements screen */
:: Achievements
<<showAchievements>>
[[Back|Menu]]
```

</p>
</details>

---

<details>
<summary><strong>20. Party/Companion System</strong></summary>
<p>

Manage a party of characters that can join and leave.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $partyMax to 4>>
<<set $party to []>>
<<set $companions to {
    "Aria": {
        name: "Aria",
        class: "Healer",
        hp: 40, maxHp: 40,
        atk: 5, def: 3,
        skill: "Heal",
        recruited: false
    },
    "Brock": {
        name: "Brock",
        class: "Warrior",
        hp: 60, maxHp: 60,
        atk: 12, def: 8,
        skill: "Shield Bash",
        recruited: false
    },
    "Celeste": {
        name: "Celeste",
        class: "Mage",
        hp: 30, maxHp: 30,
        atk: 15, def: 2,
        skill: "Fireball",
        recruited: false
    }
}>>
```

**Widget Code:**
```html
<<widget "recruitCompanion">>
    <<set _name to _args[0]>>
    <<if $companions[_name] && !$companions[_name].recruited>>
        <<if $party.length < $partyMax>>
            <<set $companions[_name].recruited to true>>
            <<run $party.push(_name)>>
            <div style="color: #3498db; font-weight: bold;">
                _name has joined your party!
            </div>
        <<else>>
            <span style="color: #e74c3c;">Your party is full!</span>
        <</if>>
    <</if>>
<</widget>>

<<widget "dismissCompanion">>
    <<set _name to _args[0]>>
    <<set _idx to $party.indexOf(_name)>>
    <<if _idx > -1>>
        <<run $party.splice(_idx, 1)>>
        <<set $companions[_name].recruited to false>>
        <div style="color: #e67e22;">_name has left the party.</div>
    <</if>>
<</widget>>

<<widget "showParty">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h3>Party (<<print $party.length>>/$partyMax)</h3>
        <<if $party.length === 0>>
            //You are traveling alone.//
        <<else>>
            <<for _name range $party>>
                <<set _c to $companions[_name]>>
                <div style="display: flex; justify-content: space-between; padding: 0.5em; margin: 0.5em 0; background: #222; border-radius: 4px;">
                    <div>
                        <strong>_c.name</strong> (_c.class)<br>
                        <span style="font-size: 0.9em;">HP: _c.hp/_c.maxHp | ATK: _c.atk | DEF: _c.def</span>
                    </div>
                    <div>
                        <<capture _name>>
                        <<link "[Dismiss]">>
                            <<dismissCompanion _name>>
                            <<replace "#party">><<showParty>><</replace>>
                        <</link>>
                        <</capture>>
                    </div>
                </div>
            <</for>>
        <</if>>
    </div>
<</widget>>

<<widget "partyHeal">>
    <<for _name range $party>>
        <<set $companions[_name].hp to $companions[_name].maxHp>>
    <</for>>
    The party has been fully healed!
<</widget>>

<<widget "isInParty">>
    <<set _result to $party.includes(_args[0])>>
<</widget>>
```

**Usage:**
```ejs
/* Recruit a companion */
Aria looks at you hopefully. "May I join you?"
<<link "\"Welcome aboard!\"">>
    <<recruitCompanion "Aria">>
<</link>>
<<link "\"I prefer to travel alone.\"">>
    Aria nods sadly and walks away.
<</link>>

/* Show party status */
<div id="party"><<showParty>></div>

/* Check if companion is in party */
<<isInParty "Aria">>
<<if _result>>
    Aria speaks up: "I sense danger ahead..."
<</if>>

/* Rest to heal party */
You make camp for the night.
<<partyHeal>>
```

</p>
</details>

---

<details>
<summary><strong>21. Character Creation System</strong></summary>
<p>

A multi-step character creation wizard with name input, trait selection, and starting bonuses.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $creationComplete to false>>
<<set $traits to {
    "Athletic": { stat: "strength", value: 3, desc: "You've always been physically active." },
    "Studious": { stat: "intelligence", value: 3, desc: "Books have always been your friends." },
    "Charismatic": { stat: "charisma", value: 3, desc: "People are naturally drawn to you." },
    "Lucky": { stat: "luck", value: 3, desc: "Fortune seems to favor you." },
    "Wealthy": { stat: "gold", value: 500, desc: "Your family left you an inheritance." }
}>>
<<set $player to {
    name: "",
    trait: "",
    strength: 5,
    intelligence: 5,
    charisma: 5,
    luck: 5
}>>
<<set $gold to 100>>
```

**Widget Code:**
```html
<<widget "createCharacter">>
    <div class="character-creation" style="background: #1a1a1a; padding: 1.5em; border: 1px solid #444; max-width: 500px;">
        <h2 style="margin-top: 0;">Character Creation</h2>
        
        /* Step 1: Name */
        <div style="margin-bottom: 1.5em;">
            <label><strong>Your Name:</strong></label><br>
            <<textbox "$player.name" "" autofocus>>
        </div>
        
        /* Step 2: Trait Selection */
        <div style="margin-bottom: 1.5em;">
            <label><strong>Choose Your Background:</strong></label>
            <<for _trait, _data range $traits>>
                <<capture _trait, _data>>
                <div style="margin: 0.5em 0; padding: 0.5em; background: #222; border: 1px solid #333; cursor: pointer;"
                     @class="$player.trait === _trait ? 'selected-trait' : ''">
                    <<link _trait>>
                        <<set $player.trait to _trait>>
                        <<if _data.stat === "gold">>
                            <<set $gold += _data.value>>
                        <<else>>
                            <<set $player[_data.stat] += _data.value>>
                        <</if>>
                        <<replace "#trait-desc">>_data.desc (+_data.value _data.stat)<</replace>>
                        <<replace "#creation-form">><<createCharacter>><</replace>>
                    <</link>>
                </div>
                <</capture>>
            <</for>>
            <div id="trait-desc" style="color: #888; font-style: italic; margin-top: 0.5em;">
                <<if $player.trait>>$traits[$player.trait].desc<</if>>
            </div>
        </div>
        
        /* Confirm Button */
        <<if $player.name.trim() !== "" && $player.trait !== "">>
            <<link "Begin Your Journey" "Start">>
                <<set $creationComplete to true>>
            <</link>>
        <<else>>
            <span style="color: #666;">Complete all steps to continue...</span>
        <</if>>
    </div>
<</widget>>

<<widget "showCreationSummary">>
    <div style="background: #222; padding: 1em; border: 1px solid #444;">
        <strong>$player.name</strong> - $player.trait<br>
        STR: $player.strength | INT: $player.intelligence | CHA: $player.charisma | LCK: $player.luck<br>
        Starting Gold: $gold
    </div>
<</widget>>
```

**Usage:**
```ejs
:: CharacterCreation
<div id="creation-form">
<<createCharacter>>
</div>

:: Start
<<if !$creationComplete>><<goto "CharacterCreation">><</if>>

Welcome, $player.name!
<<showCreationSummary>>

Your adventure begins...
```

</p>
</details>

---

<details>
<summary><strong>22. NPC Schedule System</strong></summary>
<p>

NPCs with time-based availability at different locations throughout the day.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $npcSchedules to {
    "Elena": {
        schedule: [
            { start: 6, end: 9, location: "Home", activity: "morning routine" },
            { start: 9, end: 17, location: "Shop", activity: "working" },
            { start: 17, end: 21, location: "Tavern", activity: "relaxing" },
            { start: 21, end: 6, location: "Home", activity: "sleeping" }
        ]
    },
    "Marcus": {
        schedule: [
            { start: 5, end: 12, location: "Training Grounds", activity: "training" },
            { start: 12, end: 14, location: "Tavern", activity: "eating" },
            { start: 14, end: 20, location: "Barracks", activity: "on duty" },
            { start: 20, end: 5, location: "Barracks", activity: "sleeping" }
        ]
    }
}>>
```

**Widget Code:**
```html
<<widget "getNpcLocation">>
    <<set _npc to _args[0]>>
    <<set _schedule to $npcSchedules[_npc]>>
    <<set _location to "Unknown">>
    <<set _activity to "">>
    <<if _schedule>>
        <<for _slot range _schedule.schedule>>
            <<if _slot.start < _slot.end>>
                <<if $time.hour >= _slot.start && $time.hour < _slot.end>>
                    <<set _location to _slot.location>>
                    <<set _activity to _slot.activity>>
                <</if>>
            <<else>>
                /* Handle overnight schedules */
                <<if $time.hour >= _slot.start || $time.hour < _slot.end>>
                    <<set _location to _slot.location>>
                    <<set _activity to _slot.activity>>
                <</if>>
            <</if>>
        <</for>>
    <</if>>
<</widget>>

<<widget "isNpcAt">>
    <<set _npc to _args[0]>>
    <<set _checkLoc to _args[1]>>
    <<getNpcLocation _npc>>
    <<set _result to (_location === _checkLoc)>>
<</widget>>

<<widget "getNpcsAtLocation">>
    <<set _checkLoc to _args[0]>>
    <<set _npcsHere to []>>
    <<for _npcName, _data range $npcSchedules>>
        <<getNpcLocation _npcName>>
        <<if _location === _checkLoc>>
            <<run _npcsHere.push({ name: _npcName, activity: _activity })>>
        <</if>>
    <</for>>
<</widget>>

<<widget "showNpcStatus">>
    <<set _npc to _args[0]>>
    <<getNpcLocation _npc>>
    <div>
        <strong>_npc</strong>: Currently at _location (_activity)
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Check where an NPC is */
<<showNpcStatus "Elena">>

/* Check if NPC is at current location */
<<isNpcAt "Elena" "Shop">>
<<if _result>>
    Elena waves at you from behind the counter.
<<else>>
    The shop is empty. Elena must be somewhere else.
<</if>>

/* List all NPCs at a location */
<<getNpcsAtLocation "Tavern">>
<<if _npcsHere.length > 0>>
    You see:
    <<for _person range _npcsHere>>
        <div>• _person.name (_person.activity)</div>
    <</for>>
<<else>>
    The tavern is empty.
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>23. Tiered Progression System</strong></summary>
<p>

Stats that unlock content at tier thresholds (e.g., reputation tiers, corruption levels).

**StoryInit Code:**
```ejs
:: StoryInit
<<set $reputation to {
    value: 0,
    tier: 0,
    tierThresholds: [0, 20, 40, 60, 80, 100],
    tierNames: ["Unknown", "Recognized", "Respected", "Renowned", "Legendary", "Mythical"]
}>>
<<set $corruption to {
    value: 0,
    tier: 0,
    tierThresholds: [0, 20, 40, 60, 80, 100],
    tierNames: ["Pure", "Curious", "Tempted", "Corrupted", "Fallen", "Lost"]
}>>
```

**Widget Code:**
```html
<<widget "updateTier">>
    <<set _stat to _args[0]>>
    <<set _data to State.variables[_stat]>>
    <<set _oldTier to _data.tier>>
    <<set _newTier to 0>>
    <<for _i, _threshold range _data.tierThresholds>>
        <<if _data.value >= _threshold>>
            <<set _newTier to _i>>
        <</if>>
    <</for>>
    <<set _data.tier to _newTier>>
    <<if _newTier > _oldTier>>
        <<set _tierUp to true>>
        <<set _tierName to _data.tierNames[_newTier]>>
    <<else>>
        <<set _tierUp to false>>
    <</if>>
<</widget>>

<<widget "addProgression">>
    <<set _stat to _args[0]>>
    <<set _amount to _args[1]>>
    <<set _showFeedback to _args[2] || false>>
    <<set State.variables[_stat].value to Math.max(0, Math.min(100, State.variables[_stat].value + _amount))>>
    <<updateTier _stat>>
    <<if _showFeedback>>
        <<if _amount > 0>>
            <span style="color: #9b59b6;">+_amount _stat</span>
        <<else>>
            <span style="color: #666;">_amount _stat</span>
        <</if>>
        <<if _tierUp>>
            <div style="color: #f1c40f; font-weight: bold; margin: 0.5em 0;">
                _stat Tier Up! Now: _tierName
            </div>
        <</if>>
    <</if>>
<</widget>>

<<widget "getTier">>
    <<set _stat to _args[0]>>
    <<set _tier to State.variables[_stat].tier>>
    <<set _tierName to State.variables[_stat].tierNames[_tier]>>
<</widget>>

<<widget "showProgressBar">>
    <<set _stat to _args[0]>>
    <<set _data to State.variables[_stat]>>
    <<set _pct to _data.value>>
    <div style="margin: 0.5em 0;">
        <strong>_stat</strong>: _data.tierNames[_data.tier] (Tier _data.tier)
        <div style="width: 150px; height: 10px; background: #333; border: 1px solid #555; display: inline-block; vertical-align: middle;">
            <div @style="'width:' + _pct + '%; height:100%; background: linear-gradient(to right, #3498db, #9b59b6);'"></div>
        </div>
        <span style="font-size: 0.8em;"><<print _data.value>>/100</span>
    </div>
<</widget>>

<<widget "requiresTier">>
    <<set _stat to _args[0]>>
    <<set _minTier to _args[1]>>
    <<set _result to (State.variables[_stat].tier >= _minTier)>>
<</widget>>
```

**Usage:**
```ejs
/* Add progression */
You helped the villagers rebuild.
<<addProgression "reputation" 15 true>>

/* Check tier for content unlocking */
<<requiresTier "reputation" 2>>
<<if _result>>
    The guard recognizes you and lets you into the VIP area.
<<else>>
    "Sorry, this area is for respected citizens only."
<</if>>

/* Display progress */
<<showProgressBar "reputation">>
<<showProgressBar "corruption">>
```

</p>
</details>

---

<details>
<summary><strong>24. Scene Unlock Rules</strong></summary>
<p>

A declarative system that auto-unlocks scenes when stat conditions are met.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $unlockedScenes to []>>
<<set $sceneUnlockRules to [
    { id: "secret_garden", requires: { reputation: 20 }, name: "The Secret Garden" },
    { id: "dark_ritual", requires: { corruption: 40 }, name: "Dark Ritual" },
    { id: "royal_audience", requires: { reputation: 60, gold: 500 }, name: "Royal Audience" },
    { id: "forbidden_library", requires: { intelligence: 15, reputation: 30 }, name: "The Forbidden Library" }
]>>
```

**Widget Code:**
```html
<<widget "checkSceneUnlocks">>
    <<for _rule range $sceneUnlockRules>>
        <<if !$unlockedScenes.includes(_rule.id)>>
            <<set _canUnlock to true>>
            <<for _stat, _required range _rule.requires>>
                <<if _stat === "gold">>
                    <<if $gold < _required>>
                        <<set _canUnlock to false>>
                    <</if>>
                <<elseif $player && $player[_stat] !== undefined>>
                    <<if $player[_stat] < _required>>
                        <<set _canUnlock to false>>
                    <</if>>
                <<elseif State.variables[_stat] && State.variables[_stat].value !== undefined>>
                    <<if State.variables[_stat].value < _required>>
                        <<set _canUnlock to false>>
                    <</if>>
                <</if>>
            <</for>>
            <<if _canUnlock>>
                <<run $unlockedScenes.push(_rule.id)>>
                <<set _newUnlock to _rule>>
            <</if>>
        <</if>>
    <</for>>
<</widget>>

<<widget "showUnlockNotification">>
    <<checkSceneUnlocks>>
    <<if _newUnlock>>
        <div style="position: fixed; top: 20px; right: 20px; background: linear-gradient(135deg, #2c3e50, #34495e); border: 2px solid #9b59b6; padding: 1em; border-radius: 8px; z-index: 9999;">
            <div style="color: #9b59b6; font-weight: bold;">New Scene Unlocked!</div>
            <div style="font-size: 1.1em; margin-top: 0.5em;">_newUnlock.name</div>
        </div>
        <<timed 3s>><<replace "#unlock-notify">><</replace>><</timed>>
    <</if>>
<</widget>>

<<widget "isSceneUnlocked">>
    <<set _sceneId to _args[0]>>
    <<set _result to $unlockedScenes.includes(_sceneId)>>
<</widget>>

<<widget "showUnlockedScenes">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h3>Unlocked Scenes</h3>
        <<if $unlockedScenes.length === 0>>
            //No scenes unlocked yet.//
        <<else>>
            <<for _rule range $sceneUnlockRules>>
                <<if $unlockedScenes.includes(_rule.id)>>
                    <div style="margin: 0.5em 0;">
                        ✓ _rule.name
                        [[Play|_rule.id]]
                    </div>
                <<else>>
                    <div style="margin: 0.5em 0; color: #666;">
                        🔒 ???
                    </div>
                <</if>>
            <</for>>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
/* Call in PassageDone to auto-check unlocks */
:: PassageDone
<div id="unlock-notify"><<showUnlockNotification>></div>

/* Check if specific scene is available */
<<isSceneUnlocked "secret_garden">>
<<if _result>>
    [[Enter the Secret Garden|secret_garden]]
<</if>>

/* Scene gallery/menu */
:: SceneGallery
<h2>Scene Gallery</h2>
<<showUnlockedScenes>>
```

</p>
</details>

---

<details>
<summary><strong>25. Status-Driven Dialogue</strong></summary>
<p>

NPC dialogue that changes dynamically based on their relationship status with the player.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $npcStatus to {
    "Elena": {
        status: "Stranger",
        statusThresholds: { Stranger: 0, Acquaintance: 10, Friend: 30, Close: 60, Intimate: 85 }
    }
}>>
<<set $statusDialogues to {
    "Elena": {
        "greeting": {
            "Stranger": "Can I help you with something?",
            "Acquaintance": "Oh, hello again.",
            "Friend": "Hey! Good to see you!",
            "Close": "There you are! I was hoping you'd come by.",
            "Intimate": "I missed you so much..."
        },
        "farewell": {
            "Stranger": "Goodbye.",
            "Acquaintance": "See you around.",
            "Friend": "Take care!",
            "Close": "Come back soon, okay?",
            "Intimate": "I'll be counting the minutes..."
        }
    }
}>>
```

**Widget Code:**
```html
<<widget "updateNpcStatus">>
    <<set _npc to _args[0]>>
    <<set _affection to $relationships[_npc].affection>>
    <<set _thresholds to $npcStatus[_npc].statusThresholds>>
    <<set _newStatus to "Stranger">>
    <<for _status, _min range _thresholds>>
        <<if _affection >= _min>>
            <<set _newStatus to _status>>
        <</if>>
    <</for>>
    <<set $npcStatus[_npc].status to _newStatus>>
<</widget>>

<<widget "getStatusDialogue">>
    <<set _npc to _args[0]>>
    <<set _dialogueType to _args[1]>>
    <<updateNpcStatus _npc>>
    <<set _status to $npcStatus[_npc].status>>
    <<set _dialogues to $statusDialogues[_npc]>>
    <<if _dialogues && _dialogues[_dialogueType]>>
        <<set _dialogue to _dialogues[_dialogueType][_status] || _dialogues[_dialogueType]["Stranger"]>>
    <<else>>
        <<set _dialogue to "...">>
    <</if>>
<</widget>>

<<widget "npcSays">>
    <<set _npc to _args[0]>>
    <<set _dialogueType to _args[1]>>
    <<getStatusDialogue _npc _dialogueType>>
    <div style="background: #222; padding: 0.8em; margin: 0.5em 0; border-left: 3px solid #3498db;">
        <strong style="color: #3498db;">_npc:</strong> "_dialogue"
    </div>
<</widget>>

<<widget "showNpcMood">>
    <<set _npc to _args[0]>>
    <<updateNpcStatus _npc>>
    <<set _status to $npcStatus[_npc].status>>
    <<set _moodColors to {
        "Stranger": "#666",
        "Acquaintance": "#888",
        "Friend": "#3498db",
        "Close": "#e91e63",
        "Intimate": "#ff4757"
    }>>
    <span @style="'color:' + _moodColors[_status] + ';'">_status</span>
<</widget>>
```

**Usage:**
```ejs
/* NPC greets based on relationship */
<<npcSays "Elena" "greeting">>

/* Show their current status */
Elena's regard for you: <<showNpcMood "Elena">>

/* Conditional content based on status */
<<updateNpcStatus "Elena">>
<<if $npcStatus["Elena"].status === "Intimate">>
    Elena pulls you close for a kiss.
<<elseif $npcStatus["Elena"].status === "Close">>
    Elena gives you a warm hug.
<<else>>
    Elena nods politely.
<</if>>

/* Farewell */
<<npcSays "Elena" "farewell">>
```

</p>
</details>

---

<details>
<summary><strong>26. Visual Grid Navigation</strong></summary>
<p>

Image-based location/room selection with visual tiles.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $currentArea to "town">>
<<set $areaGrids to {
    "town": [
        { id: "market", label: "Market", image: "images/locations/market.jpg", passage: "Market" },
        { id: "tavern", label: "Tavern", image: "images/locations/tavern.jpg", passage: "Tavern" },
        { id: "blacksmith", label: "Blacksmith", image: "images/locations/blacksmith.jpg", passage: "Blacksmith" },
        { id: "temple", label: "Temple", image: "images/locations/temple.jpg", passage: "Temple" },
        { id: "gate", label: "Town Gate", image: "images/locations/gate.jpg", passage: "TownGate" }
    ],
    "home": [
        { id: "bedroom", label: "Bedroom", image: "images/home/bedroom.jpg", passage: "Bedroom" },
        { id: "kitchen", label: "Kitchen", image: "images/home/kitchen.jpg", passage: "Kitchen" },
        { id: "study", label: "Study", image: "images/home/study.jpg", passage: "Study" },
        { id: "exit", label: "Leave Home", image: "images/home/door.jpg", passage: "Town" }
    ]
}>>
```

**Widget Code:**
```html
<<widget "showLocationGrid">>
    <<set _area to _args[0] || $currentArea>>
    <<set _grid to $areaGrids[_area]>>
    <<if _grid>>
        <div class="location-grid" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 1em; padding: 1em;">
            <<for _loc range _grid>>
                <<capture _loc>>
                <div class="grid-tile" style="cursor: pointer; border: 2px solid #444; border-radius: 8px; overflow: hidden; transition: transform 0.2s, border-color 0.2s;"
                     onmouseover="this.style.transform='scale(1.05)'; this.style.borderColor='#3498db';"
                     onmouseout="this.style.transform='scale(1)'; this.style.borderColor='#444';">
                    <<link>>
                        <<goto _loc.passage>>
                    <<linkappend>>
                        <div style="position: relative;">
                            <img @src="_loc.image" @alt="_loc.label" style="width: 100%; height: 100px; object-fit: cover; display: block;">
                            <div style="position: absolute; bottom: 0; left: 0; right: 0; background: rgba(0,0,0,0.7); padding: 0.5em; text-align: center; font-weight: bold;">
                                _loc.label
                            </div>
                        </div>
                    <</linkappend>>
                    <</link>>
                </div>
                <</capture>>
            <</for>>
        </div>
    <</if>>
<</widget>>

<<widget "showMiniGrid">>
    <<set _area to _args[0] || $currentArea>>
    <<set _grid to $areaGrids[_area]>>
    <div style="display: flex; flex-wrap: wrap; gap: 0.5em;">
        <<for _loc range _grid>>
            <<capture _loc>>
            <<link _loc.label _loc.passage>><</link>>
            <</capture>>
        <</for>>
    </div>
<</widget>>
```

**CSS (add to Story Stylesheet):**
```css
.location-grid .grid-tile:hover {
    box-shadow: 0 4px 12px rgba(52, 152, 219, 0.3);
}
```

**Usage:**
```ejs
:: Town
<h2>Town Square</h2>
<p>The town bustles with activity. Where would you like to go?</p>

<<showLocationGrid "town">>

:: Home
<h2>Your Home</h2>
<<showLocationGrid "home">>

/* Or use the mini text-based version */
Quick Travel: <<showMiniGrid "town">>
```

</p>
</details>

---

<details>
<summary><strong>27. Stat Change Feedback</strong></summary>
<p>

Visual notifications showing stat changes after player actions.

**Widget Code:**
```html
<<widget "statChange">>
    <<set _stat to _args[0]>>
    <<set _amount to _args[1]>>
    <<set _showPopup to _args[2] !== false>>
    
    /* Apply the change */
    <<if _stat === "gold">>
        <<set $gold += _amount>>
    <<elseif $player && $player[_stat] !== undefined>>
        <<set $player[_stat] += _amount>>
    <<elseif State.variables[_stat] !== undefined>>
        <<set State.variables[_stat] += _amount>>
    <</if>>
    
    /* Show feedback */
    <<if _showPopup>>
        <<if _amount > 0>>
            <span class="stat-popup stat-gain" style="color: #4cd137; font-weight: bold;">+_amount _stat</span>
        <<elseif _amount < 0>>
            <span class="stat-popup stat-loss" style="color: #e84118; font-weight: bold;">_amount _stat</span>
        <</if>>
    <</if>>
<</widget>>

<<widget "statChangeBatch">>
    /* Takes an object of stat changes */
    <<set _changes to _args[0]>>
    <<set _showFeedback to _args[1] !== false>>
    <<set _messages to []>>
    
    <<for _stat, _amount range _changes>>
        <<if _amount !== 0>>
            <<if _stat === "gold">>
                <<set $gold += _amount>>
            <<elseif $player && $player[_stat] !== undefined>>
                <<set $player[_stat] += _amount>>
            <</if>>
            <<if _amount > 0>>
                <<run _messages.push("+" + _amount + " " + _stat)>>
            <<else>>
                <<run _messages.push(_amount + " " + _stat)>>
            <</if>>
        <</if>>
    <</for>>
    
    <<if _showFeedback && _messages.length > 0>>
        <div class="stat-feedback" style="background: rgba(0,0,0,0.8); padding: 0.8em; margin: 0.5em 0; border-radius: 4px; border-left: 3px solid #f1c40f;">
            <<for _msg range _messages>>
                <span style="margin-right: 1em; <<if _msg.startsWith('+')>>color: #4cd137;<<else>>color: #e84118;<</if>>">_msg</span>
            <</for>>
        </div>
    <</if>>
<</widget>>

<<widget "floatingStatPopup">>
    <<set _stat to _args[0]>>
    <<set _amount to _args[1]>>
    <<set _color to _amount > 0 ? "#4cd137" : "#e84118">>
    <<set _prefix to _amount > 0 ? "+" : "">>
    <div class="floating-stat" @style="'position: fixed; top: 20%; right: 20px; color:' + _color + '; font-size: 1.5em; font-weight: bold; animation: floatUp 2s ease-out forwards; z-index: 9999;'">
        _prefix<<print _amount>> _stat
    </div>
    <<timed 2s>><<replace ".floating-stat">><</replace>><</timed>>
<</widget>>
```

**CSS (add to Story Stylesheet):**
```css
@keyframes floatUp {
    0% { opacity: 1; transform: translateY(0); }
    100% { opacity: 0; transform: translateY(-50px); }
}

.stat-popup {
    display: inline-block;
    margin-left: 0.5em;
    animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
    from { opacity: 0; transform: scale(0.8); }
    to { opacity: 1; transform: scale(1); }
}
```

**Usage:**
```ejs
/* Single stat change with inline feedback */
You complete the workout.
<<statChange "strength" 1>>

/* Silent stat change */
<<statChange "gold" -50 false>>

/* Multiple stat changes at once */
You ace the exam!
<<statChangeBatch { intelligence: 2, confidence: 1, gold: -20 }>>

/* Floating popup for dramatic moments */
You found a treasure chest!
<<floatingStatPopup "gold" 500>>
<<set $gold += 500>>
```

</p>
</details>

---

<details>
<summary><strong>28. Daily Limits & Cooldowns</strong></summary>
<p>

Track actions limited per in-game day that reset each night.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $dailyLimits to {
    training: { used: 0, max: 3, label: "Training Sessions" },
    meals: { used: 0, max: 3, label: "Meals" },
    socializing: { used: 0, max: 5, label: "Social Interactions" },
    work: { used: 0, max: 2, label: "Work Shifts" }
}>>
<<set $currentDay to 1>>
```

**Widget Code:**
```html
<<widget "canDoAction">>
    <<set _action to _args[0]>>
    <<set _limit to $dailyLimits[_action]>>
    <<if _limit>>
        <<set _result to (_limit.used < _limit.max)>>
        <<set _remaining to _limit.max - _limit.used>>
    <<else>>
        <<set _result to true>>
        <<set _remaining to 999>>
    <</if>>
<</widget>>

<<widget "useAction">>
    <<set _action to _args[0]>>
    <<set _showFeedback to _args[1] !== false>>
    <<if $dailyLimits[_action]>>
        <<set $dailyLimits[_action].used++>>
        <<if _showFeedback>>
            <<set _remaining to $dailyLimits[_action].max - $dailyLimits[_action].used>>
            <span style="color: #888; font-size: 0.9em;">
                ($dailyLimits[_action].label: _remaining remaining today)
            </span>
        <</if>>
    <</if>>
<</widget>>

<<widget "resetDailyLimits">>
    <<for _action, _data range $dailyLimits>>
        <<set _data.used to 0>>
    <</for>>
    <<set $currentDay++>>
<</widget>>

<<widget "showDailyStatus">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h4 style="margin-top: 0;">Daily Activities (Day $currentDay)</h4>
        <<for _action, _data range $dailyLimits>>
            <<set _remaining to _data.max - _data.used>>
            <<set _pct to (_data.used / _data.max) * 100>>
            <div style="margin: 0.5em 0;">
                _data.label: _remaining / _data.max
                <div style="width: 100px; height: 8px; background: #333; display: inline-block; vertical-align: middle;">
                    <div @style="'width:' + (100 - _pct) + '%; height: 100%; background: #3498db;'"></div>
                </div>
            </div>
        <</for>>
    </div>
<</widget>>

<<widget "actionLink">>
    <<set _text to _args[0]>>
    <<set _action to _args[1]>>
    <<set _passage to _args[2]>>
    <<canDoAction _action>>
    <<if _result>>
        <<link _text _passage>><<useAction _action false>><</link>>
        <span style="color: #888; font-size: 0.8em;">(_remaining left)</span>
    <<else>>
        <span style="color: #666;">_text (exhausted for today)</span>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Check before allowing action */
<<canDoAction "training">>
<<if _result>>
    <<link "Train at the gym">>
        <<useAction "training">>
        <<statChange "strength" 1>>
        You complete a training session!
    <</link>>
<<else>>
    //You're too tired to train more today.//
<</if>>

/* Or use the convenient actionLink widget */
<<actionLink "Go to work" "work" "Workplace">>

/* Show status */
<<showDailyStatus>>

/* Reset at end of day (call in sleep/rest passage) */
:: Sleep
You rest for the night...
<<resetDailyLimits>>
<<goto "NextMorning">>
```

</p>
</details>

---

<details>
<summary><strong>29. Sandbox Mode Unlock</strong></summary>
<p>

A "Free Mode" that unlocks after completing the main story, allowing free exploration.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $storyComplete to false>>
<<set $sandboxUnlocked to recall("sandboxUnlocked", false)>>
<<set $sandboxFeatures to {
    unlimitedMoney: false,
    skipTime: true,
    fastTravel: true,
    allLocations: false
}>>
```

**Widget Code:**
```html
<<widget "unlockSandbox">>
    <<set $sandboxUnlocked to true>>
    <<run memorize("sandboxUnlocked", true)>>
    <div style="text-align: center; padding: 2em; background: linear-gradient(135deg, #667eea, #764ba2); border-radius: 8px; margin: 1em 0;">
        <h2 style="color: #fff; margin: 0;">🎉 Sandbox Mode Unlocked! 🎉</h2>
        <p style="color: rgba(255,255,255,0.9);">You can now explore freely with special features!</p>
    </div>
<</widget>>

<<widget "sandboxMenu">>
    <<if $sandboxUnlocked>>
        <div style="background: #1a1a1a; padding: 1em; border: 2px solid #764ba2; border-radius: 8px;">
            <h3 style="color: #764ba2; margin-top: 0;">🎮 Sandbox Mode</h3>
            
            <div style="margin: 0.5em 0;">
                <<checkbox "$sandboxFeatures.unlimitedMoney" false true>>
                Unlimited Money
            </div>
            <div style="margin: 0.5em 0;">
                <<checkbox "$sandboxFeatures.skipTime" false true checked>>
                Skip Time Controls
            </div>
            <div style="margin: 0.5em 0;">
                <<checkbox "$sandboxFeatures.fastTravel" false true checked>>
                Fast Travel
            </div>
            <div style="margin: 0.5em 0;">
                <<checkbox "$sandboxFeatures.allLocations" false true>>
                All Locations Unlocked
            </div>
            
            <<if $sandboxFeatures.skipTime>>
                <div style="margin-top: 1em; padding-top: 1em; border-top: 1px solid #444;">
                    <<link "Skip to Morning">><<set $time.hour to 8>><<replace "#time">><<showTime>><</replace>><</link>> |
                    <<link "Skip to Noon">><<set $time.hour to 12>><<replace "#time">><<showTime>><</replace>><</link>> |
                    <<link "Skip to Evening">><<set $time.hour to 18>><<replace "#time">><<showTime>><</replace>><</link>> |
                    <<link "Skip to Night">><<set $time.hour to 22>><<replace "#time">><<showTime>><</replace>><</link>>
                </div>
            <</if>>
            
            <<if $sandboxFeatures.unlimitedMoney>>
                <<set $gold to 99999>>
            <</if>>
        </div>
    <</if>>
<</widget>>

<<widget "sandboxCheck">>
    /* Call this to modify behavior based on sandbox features */
    <<set _inSandbox to $sandboxUnlocked>>
    <<set _unlimitedMoney to $sandboxUnlocked && $sandboxFeatures.unlimitedMoney>>
    <<set _canFastTravel to $sandboxUnlocked && $sandboxFeatures.fastTravel>>
    <<set _allLocations to $sandboxUnlocked && $sandboxFeatures.allLocations>>
<</widget>>
```

**Usage:**
```ejs
/* Unlock at story end */
:: Ending
Congratulations! You've completed the story!
<<unlockSandbox>>

[[Start New Game|Start]]
<<if $sandboxUnlocked>>[[Enter Sandbox Mode|SandboxStart]]<</if>>

/* Title screen with sandbox option */
:: Title
<h1>My Game</h1>
[[New Game|Start]]
<<if $sandboxUnlocked>>
    [[Sandbox Mode|SandboxStart]]
<</if>>

/* Sandbox start */
:: SandboxStart
<h2>Sandbox Mode</h2>
<<sandboxMenu>>

[[Begin Exploring|Town]]

/* Check sandbox features in-game */
<<sandboxCheck>>
<<if _canFastTravel>>
    [[Fast Travel|FastTravelMenu]]
<</if>>
```

</p>
</details>

---

<details>
<summary><strong>30. Gift Giving System</strong></summary>
<p>

Purchase and give gifts to NPCs to improve relationships.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $giftShop to [
    { id: "flowers", name: "Flowers", price: 25, bonus: 3, desc: "A lovely bouquet" },
    { id: "chocolate", name: "Chocolate Box", price: 40, bonus: 5, desc: "Fine chocolates" },
    { id: "jewelry", name: "Silver Necklace", price: 150, bonus: 10, desc: "An elegant piece" },
    { id: "book", name: "Rare Book", price: 80, bonus: 7, desc: "A collector's edition" }
]>>
<<set $playerGifts to []>>
<<set $giftPreferences to {
    "Elena": { loves: ["flowers", "jewelry"], likes: ["chocolate"], dislikes: ["book"] },
    "Marcus": { loves: ["book"], likes: ["chocolate"], dislikes: ["flowers", "jewelry"] }
}>>
```

**Widget Code:**
```html
<<widget "showGiftShop">>
    <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444;">
        <h3>Gift Shop</h3>
        <p>Your Gold: <span id="shop-gold">$gold</span></p>
        <<for _gift range $giftShop>>
            <<capture _gift>>
            <div style="display: flex; justify-content: space-between; align-items: center; padding: 0.5em; margin: 0.5em 0; background: #222; border-radius: 4px;">
                <div>
                    <strong>_gift.name</strong> - _gift.price G<br>
                    <span style="font-size: 0.9em; color: #888;">_gift.desc (+_gift.bonus affection)</span>
                </div>
                <<if $gold >= _gift.price>>
                    <<link "[Buy]">>
                        <<set $gold -= _gift.price>>
                        <<run $playerGifts.push(_gift.id)>>
                        <<replace "#shop-gold">>$gold<</replace>>
                        <<replace "#gift-inv">><<showGiftInventory>><</replace>>
                    <</link>>
                <<else>>
                    <span style="color: #666;">[Not enough gold]</span>
                <</if>>
            </div>
            <</capture>>
        <</for>>
    </div>
<</widget>>

<<widget "showGiftInventory">>
    <<if $playerGifts.length === 0>>
        //No gifts in inventory.//
    <<else>>
        <<set _grouped to {}>>
        <<for _giftId range $playerGifts>>
            <<set _grouped[_giftId] to (_grouped[_giftId] || 0) + 1>>
        <</for>>
        <<for _giftId, _qty range _grouped>>
            <<set _giftData to $giftShop.find(g => g.id === _giftId)>>
            <div>_giftData.name (x_qty)</div>
        <</for>>
    <</if>>
<</widget>>

<<widget "giveGift">>
    <<set _npc to _args[0]>>
    <<set _giftId to _args[1]>>
    <<set _idx to $playerGifts.indexOf(_giftId)>>
    <<if _idx > -1>>
        <<run $playerGifts.splice(_idx, 1)>>
        <<set _gift to $giftShop.find(g => g.id === _giftId)>>
        <<set _prefs to $giftPreferences[_npc]>>
        <<set _multiplier to 1>>
        <<set _reaction to "accepts">>
        
        <<if _prefs>>
            <<if _prefs.loves && _prefs.loves.includes(_giftId)>>
                <<set _multiplier to 2>>
                <<set _reaction to "loves">>
            <<elseif _prefs.dislikes && _prefs.dislikes.includes(_giftId)>>
                <<set _multiplier to 0.5>>
                <<set _reaction to "doesn't like">>
            <</if>>
        <</if>>
        
        <<set _bonus to Math.floor(_gift.bonus * _multiplier)>>
        <<changeAffection _npc _bonus>>
        
        <<if _reaction === "loves">>
            <div style="color: #e91e63;">_npc absolutely loves your gift! (+_bonus affection)</div>
        <<elseif _reaction === "doesn't like">>
            <div style="color: #888;">_npc politely accepts but doesn't seem thrilled. (+_bonus affection)</div>
        <<else>>
            <div style="color: #4cd137;">_npc smiles and thanks you! (+_bonus affection)</div>
        <</if>>
    <<else>>
        <span style="color: #e84118;">You don't have that gift!</span>
    <</if>>
<</widget>>

<<widget "giftMenu">>
    <<set _npc to _args[0]>>
    <<if $playerGifts.length === 0>>
        //You have no gifts to give.//
    <<else>>
        <div style="background: #222; padding: 1em; border: 1px solid #444;">
            <strong>Give a gift to _npc:</strong>
            <<set _uniqueGifts to [...new Set($playerGifts)]>>
            <<for _giftId range _uniqueGifts>>
                <<capture _giftId, _npc>>
                <<set _giftData to $giftShop.find(g => g.id === _giftId)>>
                <div style="margin: 0.5em 0;">
                    <<link _giftData.name>>
                        <<giveGift _npc _giftId>>
                        <<replace "#gift-result">><</replace>>
                    <</link>>
                </div>
                <</capture>>
            <</for>>
        </div>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* Shop passage */
:: GiftShop
<h2>Gift Shop</h2>
<<showGiftShop>>

<h3>Your Gifts:</h3>
<div id="gift-inv"><<showGiftInventory>></div>

[[Leave|Town]]

/* When talking to NPC */
:: TalkToElena
Elena smiles at you.

<<giftMenu "Elena">>
<div id="gift-result"></div>

[[Back|Town]]
```

</p>
</details>

---

<details>
<summary><strong>31. Video & Animation Content</strong></summary>
<p>

Embed and control video/animation content in story scenes.

**Widget Code:**
```html
<<widget "showVideo">>
    <<set _src to _args[0]>>
    <<set _autoplay to _args[1] !== false>>
    <<set _loop to _args[2] || false>>
    <<set _controls to _args[3] !== false>>
    <div class="video-container" style="margin: 1em 0; text-align: center;">
        <video 
            @src="_src" 
            style="max-width: 100%; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.3);"
            @autoplay="_autoplay"
            @loop="_loop"
            @controls="_controls"
            muted
            playsinline>
            Your browser does not support video.
        </video>
    </div>
<</widget>>

<<widget "showAnimatedScene">>
    <<set _images to _args[0]>>
    <<set _interval to _args[1] || 500>>
    <<set _id to "anim-" + Date.now()>>
    <div @id="_id" style="text-align: center;">
        <img @src="_images[0]" style="max-width: 100%; border-radius: 8px;">
    </div>
    <<run
        (function() {
            var images = _args[0];
            var interval = _args[1] || 500;
            var id = "_id";
            var idx = 0;
            setInterval(function() {
                idx = (idx + 1) % images.length;
                var container = document.getElementById(id);
                if (container) {
                    container.querySelector('img').src = images[idx];
                }
            }, interval);
        })();
    >>
<</widget>>

<<widget "showCutscene">>
    <<set _videoSrc to _args[0]>>
    <<set _nextPassage to _args[1]>>
    <<set _skipEnabled to _args[2] !== false>>
    <div style="position: relative;">
        <video id="cutscene-video" @src="_videoSrc" autoplay muted playsinline style="width: 100%; border-radius: 8px;">
        </video>
        <<if _skipEnabled>>
            <div style="position: absolute; bottom: 20px; right: 20px;">
                <<link "Skip >>">><<goto _nextPassage>><</link>>
            </div>
        <</if>>
    </div>
    <<run
        document.getElementById('cutscene-video').addEventListener('ended', function() {
            Engine.play('_nextPassage');
        });
    >>
<</widget>>

<<widget "showGif">>
    <<set _src to _args[0]>>
    <<set _caption to _args[1] || "">>
    <figure style="margin: 1em 0; text-align: center;">
        <img @src="_src" style="max-width: 100%; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.3);">
        <<if _caption>>
            <figcaption style="margin-top: 0.5em; color: #888; font-style: italic;">_caption</figcaption>
        <</if>>
    </figure>
<</widget>>
```

**Usage:**
```ejs
/* Simple video with controls */
<<showVideo "videos/intro.mp4">>

/* Looping background video (no controls) */
<<showVideo "videos/campfire.mp4" true true false>>

/* Animated scene from image sequence */
<<showAnimatedScene ["img/frame1.jpg", "img/frame2.jpg", "img/frame3.jpg"] 300>>

/* Cutscene that auto-advances */
:: IntroCutscene
<<showCutscene "videos/opening.mp4" "Chapter1">>

/* Simple GIF with caption */
<<showGif "images/celebrate.gif" "Victory!">>
```

</p>
</details>

---

<details>
<summary><strong>32. Contextual Tips System</strong></summary>
<p>

Smart hints that adapt to the player's current progress and situation.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $showTips to true>>
<<set $viewedTips to []>>
<<set $gameTips to [
    { id: "training", condition: "player.strength < 5", tip: "Try training at the gym to increase your strength.", priority: 1 },
    { id: "money", condition: "gold < 50", tip: "You're running low on gold. Consider working or selling items.", priority: 2 },
    { id: "relationship", condition: "relationships.Elena.affection > 20", tip: "Elena seems to like you! Visit her more often.", priority: 1 },
    { id: "night", condition: "time.hour >= 22", tip: "It's getting late. Some locations may be closed.", priority: 3 },
    { id: "starving", condition: "survival && survival.hunger < 20", tip: "You're very hungry! Eat something soon.", priority: 5 },
    { id: "newLocation", condition: "!locations.Forest.discovered", tip: "Explore the outskirts to discover new areas.", priority: 1 }
]>>
```

**Widget Code:**
```html
<<widget "evaluateTipCondition">>
    <<set _condition to _args[0]>>
    <<set _result to false>>
    <<run
        try {
            /* Create evaluation context with common game state */
            var ctx = {
                player: State.variables.player || {},
                gold: State.variables.gold || 0,
                relationships: State.variables.relationships || {},
                time: State.variables.time || {},
                locations: State.variables.locations || {},
                survival: State.variables.survival || null,
                sandboxUnlocked: State.variables.sandboxUnlocked || false
            };
            
            /* Evaluate the condition string */
            with (ctx) {
                _result = eval(_condition);
            }
        } catch (e) {
            _result = false;
        }
    >>
<</widget>>

<<widget "getRelevantTips">>
    <<set _maxTips to _args[0] || 3>>
    <<set _relevantTips to []>>
    <<for _tip range $gameTips>>
        <<if !$viewedTips.includes(_tip.id)>>
            <<evaluateTipCondition _tip.condition>>
            <<if _result>>
                <<run _relevantTips.push(_tip)>>
            <</if>>
        <</if>>
    <</for>>
    /* Sort by priority (higher = more urgent) */
    <<run _relevantTips.sort((a, b) => b.priority - a.priority)>>
    <<set _tips to _relevantTips.slice(0, _maxTips)>>
<</widget>>

<<widget "showTip">>
    <<if $showTips>>
        <<getRelevantTips 1>>
        <<if _tips.length > 0>>
            <<set _tip to _tips[0]>>
            <div class="game-tip" style="background: linear-gradient(135deg, #2d3436, #636e72); padding: 0.8em; margin: 0.5em 0; border-radius: 4px; border-left: 3px solid #74b9ff;">
                <span style="color: #74b9ff;">💡 Tip:</span> _tip.tip
                <<link "[Dismiss]">>
                    <<run $viewedTips.push(_tip.id)>>
                    <<replace ".game-tip">><</replace>>
                <</link>>
            </div>
        <</if>>
    <</if>>
<</widget>>

<<widget "showAllTips">>
    <<if $showTips>>
        <<getRelevantTips 5>>
        <<if _tips.length > 0>>
            <div style="background: #1a1a1a; padding: 1em; border: 1px solid #444; border-radius: 4px;">
                <h4 style="margin-top: 0; color: #74b9ff;">💡 Helpful Tips</h4>
                <<for _tip range _tips>>
                    <<capture _tip>>
                    <div style="margin: 0.5em 0; padding: 0.5em; background: #222; border-radius: 4px;">
                        _tip.tip
                        <<link "[Got it]">>
                            <<run $viewedTips.push(_tip.id)>>
                            <<replace "#tips-panel">><<showAllTips>><</replace>>
                        <</link>>
                    </div>
                    <</capture>>
                <</for>>
            </div>
        <<else>>
            <div style="color: #888; font-style: italic;">No tips available right now.</div>
        <</if>>
    <</if>>
<</widget>>

<<widget "toggleTips">>
    <<set $showTips to !$showTips>>
    Tips are now <<if $showTips>>enabled<<else>>disabled<</if>>.
<</widget>>

<<widget "resetTips">>
    <<set $viewedTips to []>>
    All tips have been reset.
<</widget>>

<<widget "addCustomTip">>
    <<set _id to _args[0]>>
    <<set _condition to _args[1]>>
    <<set _tipText to _args[2]>>
    <<set _priority to _args[3] || 1>>
    <<run $gameTips.push({ id: _id, condition: _condition, tip: _tipText, priority: _priority })>>
<</widget>>
```

**Usage:**
```ejs
/* Show a single contextual tip (good for sidebar or PassageFooter) */
:: PassageFooter
<<showTip>>

/* Tips panel in a menu */
:: HelpMenu
<h2>Help & Tips</h2>

<<link "Toggle Tips">><<toggleTips>><</link>>

<div id="tips-panel">
<<showAllTips>>
</div>

[[Back|Menu]]

/* Add custom tips dynamically */
<<if $questStarted && !$questComplete>>
    <<addCustomTip "quest_reminder" "questStarted && !questComplete" "Don't forget to complete your current quest!" 4>>
<</if>>

/* Settings integration */
:: Settings
<h2>Settings</h2>

<<checkbox "$showTips" false true autocheck>> Show gameplay tips

[[Back|Menu]]
```

</p>
</details>

---

This document covers the most common game mechanics. Each example is designed to be modular—you can use them independently or combine them to create more complex systems. Remember to initialize variables in `StoryInit` and place widgets in a `widget`-tagged passage.

For more advanced implementations or custom mechanics, refer to the [SugarCube Documentation](https://www.motoslave.net/sugarcube/2/docs/).

> **Note on Built-in Features**: SugarCube includes robust built-in APIs for common functionality:
> - **Save/Load**: Use `Save.slots.save()`, `Save.slots.load()`, and the built-in saves dialog
> - **Settings**: Use `Setting.addToggle()`, `Setting.addList()`, `Setting.addRange()` for persistent player preferences
> - **History Navigation**: Use `Engine.backward()` and `Engine.forward()` for undo/redo
> - **Dialog Modals**: Use `Dialog.create()`, `Dialog.wiki()`, `Dialog.open()` for popups
