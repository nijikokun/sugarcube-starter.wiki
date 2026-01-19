# Useful Widgets for Beginners

Widgets allow you to create reusable shorthand for complex code. Below are several "Plug-and-Play" widgets you can use in your story.

## How to use these
1. Create a new Passage in your story (e.g., named `Widgets`).
2. Add the tag `widget` to the Passage.
3. Paste the Widget Code definitions into that passage.
4. Use the "Usage" examples in your normal story passages.

---

<details>
<summary><strong>1. Colored Text Helper via &lt;&lt;c&gt;&gt;</strong></summary>
<p>

Instead of writing HTML like `<span style="color:red">Text</span>` every time, you can create a quick shortcut.

**Widget Code:**
```html
<<widget "c" container>>
    <span @style="'color:' + _args[0] + ';'">
        _contents
    </span>
<</widget>>
```

**Usage:**
```ejs
The door is <<c "red">>locked<</c>>.
You found a <<c "gold">>Gold Key<</c>>!
```

</p>
</details>

---

<details>
<summary><strong>2. Status Bar (Health Bar) via &lt;&lt;statusbar&gt;&gt;</strong></summary>
<p>

A simple visual indicators for stats like Health or Mana.

**Widget Code:**
```html
<<widget "statusbar">>
    <<set _percent to Math.round((_args[0] / _args[1]) * 100)>>
    <div style="border: 2px solid white; background: #333; width: 200px; height: 20px; position: relative;">
        <div @style="'background: ' + (_args[2] || 'red') + '; width:' + _percent + '%; height: 100%; transition: 0.5s;'"></div>
        <div style="position: absolute; top: 0; width: 100%; text-align: center; color: white; font-size: 14px; line-height: 20px; text-shadow: 1px 1px 0 #000;">
            _args[0] / _args[1]
        </div>
    </div>
<</widget>>
```

**Usage:**
```ejs
Health:
<<statusbar $hp $maxHp "red">>

Mana:
<<statusbar $mana $maxMana "blue">>
```

</p>
</details>

---

<details>
<summary><strong>3. Info Box via &lt;&lt;infobox&gt;&gt;</strong></summary>
<p>

A distinct box to highlight important information, quest updates, or inventory items.

**Widget Code:**
```html
<<widget "infobox" container>>
    <div style="border: 2px dashed #aaa; padding: 1em; background: #222; margin: 1em 0;">
        <<if _args[0]>>
            <strong style="display:block; border-bottom: 1px solid #555; margin-bottom: 0.5em; padding-bottom: 0.2em;">_args[0]</strong>
        <</if>>
        _contents
    </div>
<</widget>>
```

**Usage:**
```ejs
<<infobox "New Quest">>
    **Find the Missing Cat**
    Reward: 50 Gold
<</infobox>>
```

</p>
</details>

---

<details>
<summary><strong>4. Delayed Text (Typewriter Lite) via &lt;&lt;fadein&gt;&gt;</strong></summary>
<p>

Simple wrapper to make text appear after a delay, simpler than chaining multiple `<<timed>>` macros manually for basic effects.

**Widget Code:**
```html
<<widget "fadein" container>>
    <span class="fade-in-text" @style="'opacity: 0; animation: fadein 1s forwards ' + (_args[0] || '0.5s') + ';'">
        _contents
    </span>
<</widget>>
```
*Note: This requires adding the following to your Story Stylesheet:*
```css
@keyframes fadein { from { opacity: 0; } to { opacity: 1; } }
```

**Usage:**
```ejs
The room is dark...
<<fadein "1s">>Suddenly, eyes appear!<</fadein>>
<<fadein "2s">>Run!<</fadein>>
```

</p>
</details>

---

<details>
<summary><strong>5. Character Speech via &lt;&lt;say&gt;&gt;</strong></summary>
<p>

Standardizes how dialogue looks, ensuring every character has a consistent avatar and name label layout without copying HTML everywhere.

**Widget Code:**
```html
<<widget "say" container>>
    <div style="display: flex; align-items: flex-start; margin-bottom: 1em; background: #222; padding: 10px; border-radius: 5px;">
        <div style="flex-shrink: 0; margin-right: 15px; text-align: center; width: 80px;">
           <img @src="_args[1]" style="width: 64px; height: 64px; border-radius: 50%; object-fit: cover; border: 2px solid #555;">
           <div style="font-size: 0.8em; margin-top: 5px; color: #ccc;">_args[0]</div>
        </div>
        <div style="flex-grow: 1; line-height: 1.4;">
          _contents
        </div>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<say "Eileen" "media/faces/eileen.png">>
    We need to hurry! The castle gates close at sundown.
<</say>>

<<say "Guard" "media/faces/guard.jpg">>
    Halt! Who goes there?
<</say>>
```

</p>
</details>

---

<details>
<summary><strong>6. Two-Column Layout via &lt;&lt;columns&gt;&gt;</strong></summary>
<p>

Quickly split your content into responsive columns (e.g., text on left, image on right) without messing with CSS flexbox code every time.

**Widget Code:**
```html
<<widget "columns" container>>
   <div style="display: flex; flex-wrap: wrap; gap: 20px; align-items: start;">
      _contents
   </div>
<</widget>>

<<widget "col" container>>
   <div @style="'flex: 1; min-width: ' + (_args[0] || '250px') + ';'">
      _contents
   </div>
<</widget>>
```

**Usage:**
```ejs
<<columns>>
    <<col>>
        ### The Ancient Tree
        You stand before a massive oak tree. Its branches seem to touch the sky. It radiates a strange energy.
    <</col>>
    <<col "300px">>
        [img[media/tree.jpg]]
    <</col>>
<</columns>>
```

</p>
</details>

---

<details>
<summary><strong>7. Simple Tooltip via &lt;&lt;tip&gt;&gt;</strong></summary>
<p>

Adds a "hover" explanation to a word, useful for lore entries or complex mechanics definition.

**Widget Code:**
```html
<<widget "tip" container>>
   <span @title="_args[0]" style="border-bottom: 1px dotted #ccc; cursor: help; position: relative;">_contents</span>
<</widget>>
```

**Usage:**
```ejs
You pick up the <<tip "A firearm from the Old World.">>Pistol<</tip>> and check the magazine.
The room is filled with <<tip "Magical energy residue.">>Aether<</tip>>.
```

</p>
</details>

---

<details>
<summary><strong>8. Content Card via &lt;&lt;card&gt;&gt;</strong></summary>
<p>

A generic container for grouping related information, like an item in a shop or a character bio.

**Widget Code:**
```html
<<widget "card" container>>
   <div style="background: #2a2a2a; border: 1px solid #444; border-radius: 8px; padding: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.3); max-width: 300px; display: inline-block; vertical-align: top; margin: 10px;">
       <<if _args[0]>>
           <div style="font-weight: bold; font-size: 1.1em; border-bottom: 1px solid #555; padding-bottom: 8px; margin-bottom: 10px; color: #fff;">_args[0]</div>
       <</if>>
       <div style="color: #ddd; font-size: 0.95em;">
           _contents
       </div>
   </div>
<</widget>>
```

**Usage:**
```ejs
<<card "Iron Sword">>
   Damage: 5-8
   Value: 20 Gold
   //A rusty but reliable blade.//
<</card>>

<<card "Healing Potion">>
   Restores 50 HP.
   Tastes like cherries.
<</card>>
```

</p>
</details>

---

<details>
<summary><strong>9. Stat Change Indicators via &lt;&lt;gain&gt;&gt; / &lt;&lt;loss&gt;&gt;</strong></summary>
<p>

Standardize how you show players they received or lost something using consistent colors and icons.

**Widget Code:**
```html
<<widget "gain">>
   <span style="color: #4cd137; font-weight: bold;">+ _args[1] _args[0]</span>
<</widget>>

<<widget "loss">>
   <span style="color: #e84118; font-weight: bold;">- _args[1] _args[0]</span>
<</widget>>
```

**Usage:**
```ejs
You open the chest.
<<gain "Gold" 50>>
<<gain "XP" 100>>

You stepped in a trap!
<<loss "Health" 10>>
```

</p>
</details>

---

<details>
<summary><strong>10. Toast Notification via &lt;&lt;notify&gt;&gt;</strong></summary>
<p>

Displays a temporary pop-up message at the top of the screen. Great for "Game Saved" or "Quest Updated" alerts. Supports multiple notification types and stacking.

**Widget Code:**
```html
<<widget "notify">>
    <<run
        /* Create container if it doesn't exist */
        var container = document.getElementById('notify-container');
        if (!container) {
            container = document.createElement('div');
            container.id = 'notify-container';
            document.body.appendChild(container);
        }

        /* Create notification */
        var note = document.createElement('div');
        note.className = 'notify notify-' + (_args[1] || 'success');
        note.textContent = _args[0];
        container.appendChild(note);

        /* Fade in */
        setTimeout(function() { note.classList.add('notify-visible'); }, 10);

        /* Fade out & remove */
        var duration = _args[2] || 2500;
        setTimeout(function() {
            note.classList.remove('notify-visible');
            setTimeout(function() { note.remove(); }, 400);
        }, duration);
    >>
<</widget>>
```

*Add this to your Story Stylesheet:*
```css
#notify-container {
    position: fixed;
    top: 1em;
    right: 1em;
    z-index: 100000;
    display: flex;
    flex-direction: column;
    gap: 0.5em;
    pointer-events: none;
}
.notify {
    padding: 0.75em 1.5em;
    border-radius: 4px;
    font-weight: bold;
    color: white;
    box-shadow: 0 3px 10px rgba(0,0,0,0.3);
    opacity: 0;
    transform: translateX(100%);
    transition: opacity 0.3s, transform 0.3s;
}
.notify-visible {
    opacity: 1;
    transform: translateX(0);
}
.notify-success { background: rgba(50, 205, 50, 0.95); }
.notify-error   { background: rgba(220, 53, 69, 0.95); }
.notify-warning { background: rgba(255, 193, 7, 0.95); color: #333; }
.notify-info    { background: rgba(23, 162, 184, 0.95); }
```

**Usage:**
```ejs
/* Basic (defaults to success, green) */
<<notify "Game Saved!">>

/* With type: success, error, warning, info */
<<notify "Quest Complete!" "success">>
<<notify "You died!" "error">>
<<notify "Low health!" "warning">>
<<notify "New area discovered" "info">>

/* With custom duration (ms) */
<<notify "Quick message" "info" 1000>>
```

</p>
</details>

---

<details>
<summary><strong>11. Conditional Link via &lt;&lt;linkif&gt;&gt;</strong></summary>
<p>

A link that is only clickable if a condition is met; otherwise, it's grayed out.

**Widget Code:**
```html
<<widget "linkif">>
    <<if _args[0]>>
        <<link _args[1] _args[2]>><</link>>
    <<else>>
        <span style="color: grey; cursor: not-allowed;">_args[1]</span>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<linkif $hasKey "Open Door" "Next Passage">>
```

</p>
</details>

---

<details>
<summary><strong>12. Choice List via &lt;&lt;choice&gt;&gt;</strong></summary>
<p>

Standardized formatting for player choices, useful for making them stand out.

**Widget Code:**
```html
<<widget "choice">>
    <div style="margin-top: 5px; padding: 5px; border-left: 3px solid #666; padding-left: 10px; transition: 0.3s; background: rgba(255,255,255,0.05);">
        [[_args[0]|_args[1]]]
    </div>
<</widget>>
```

**Usage:**
```ejs
What will you do?
<<choice "Attack the Goblin" "Combat">>
<<choice "Try to Sneak Past" "Stealth">>
<<choice "Run Away" "Flee">>
```

</p>
</details>

---

<details>
<summary><strong>13. Inventory Item via &lt;&lt;item&gt;&gt;</strong></summary>
<p>

Displays an item with an icon and count.

**Widget Code:**
```html
<<widget "item">>
    <div style="border: 1px solid #444; border-radius: 4px; padding: 5px; display: inline-flex; align-items: center; gap: 5px; background: #222; margin: 2px;">
        <<if _args[2]>><img @src="_args[2]" style="width: 20px; height: 20px;"><</if>>
        <span>_args[0]</span>
        <<if _args[1] > 1>>
            <span style="background: #555; border-radius: 10px; padding: 0 6px; font-size: 0.8em;">x_args[1]</span>
        <</if>>
    </div>
<</widget>>
```

**Usage:**
```ejs
You have:
<<item "Potion" 3 "media/icons/potion.png">>
<<item "Sword" 1 "media/icons/sword.png">>
```

</p>
</details>

---

<details>
<summary><strong>14. Step UI via &lt;&lt;steps&gt;&gt;</strong></summary>
<p>

Great for tutorials or multi-stage quests.

**Widget Code:**
```html
<<widget "steps">>
    <div style="display: flex; gap: 5px; margin-bottom: 20px;">
        <<for _i to 1; _i lte _args[0]; _i++>>
            <div @style="'flex: 1; height: 5px; background: ' + (_i <= _args[1] ? '#4cd137' : '#444') + ';'"></div>
        <</for>>
    </div>
<</widget>>
```

**Usage:**
```ejs
Tutorial Progress:
<<steps 5 2>> <!-- Total steps 5, Current step 2 -->
```

</p>
</details>

---

<details>
<summary><strong>15. Random Line via &lt;&lt;randline&gt;&gt;</strong></summary>
<p>

Picks one random visual line from the block. Good for flavor text.

**Widget Code:**
```html
<<widget "randline" container>>
    <<set _lines to _contents.trim().split('\n')>>
    <<print _lines.random()>>
<</widget>>
```

**Usage:**
```ejs
The guard mutters:
<<randline>>
    "Must have been the wind."
    "I need a drink."
    "Did you hear that?"
<</randline>>
```

</p>
</details>

---

<details>
<summary><strong>16. Dice Roll via &lt;&lt;dice&gt;&gt;</strong></summary>
<p>

Simulates a dice roll and prints the result.

**Widget Code:**
```html
<<widget "dice">>
    <<set _roll to random(1, _args[0] || 6)>>
    <span style="border: 1px solid #666; padding: 2px 6px; border-radius: 3px; font-family: monospace;">
        🎲_roll
    </span>
<</widget>>
```

**Usage:**
```ejs
You roll for initiative: <<dice 20>>
Attack damage: <<dice 8>>
```

</p>
</details>

---

<details>
<summary><strong>17. Cooldown Button via &lt;&lt;cooldown&gt;&gt;</strong></summary>
<p>

A button that disables itself after clicking, persisting through saves. Use story variables (`$cooldowns`) to track cooldown state.

**StoryInit Code:**
```ejs
:: StoryInit
<<set $cooldowns to {}>>
```

**Widget Code:**
```html
<<widget "cooldown">>
    <<if $cooldowns[_args[0]]>>
        <button disabled>_args[1] (Cooling down)</button>
    <<else>>
        <<button _args[1]>>
            <<set $cooldowns[_args[0]] to true>>
            <<replace "#" + _args[0]>><<print _args[1] + " used!">><</replace>>
        <</button>>
    <</if>>
<</widget>>

/* Call this to reset cooldowns (e.g., after resting or next turn) */
<<widget "resetCooldowns">>
    <<set $cooldowns to {}>>
<</widget>>
```

**Usage:**
```ejs
<span id="heal_btn"><<cooldown "heal" "Cast Heal">></span>

/* Reset all cooldowns */
<<resetCooldowns>>
```

*Note: If you only want the cooldown to last until page refresh (not saved), use a temporary variable `_cooldowns` initialized in `PassageReady`.*

</p>
</details>

---

<details>
<summary><strong>18. Modal (Dialog) via &lt;&lt;modal&gt;&gt;</strong></summary>
<p>

Uses SugarCube's built-in Dialog API to show a popup.

**Widget Code:**
```html
<<widget "modal">>
    <<run Dialog.create(_args[0]).wiki(_args[1]).open()>>
<</widget>>
```

**Usage:**
```ejs
<<button "Check Map">>
    <<modal "World Map" "You are here: [img[map.png]]">>
<</button>>
```

</p>
</details>

---

<details>
<summary><strong>19. Scene Header via &lt;&lt;header&gt;&gt;</strong></summary>
<p>

Standard styled header for new locations or chapters.

**Widget Code:**
```html
<<widget "header">>
    <div style="border-bottom: 2px solid #555; padding-bottom: 10px; margin-bottom: 20px;">
        <h2 style="margin: 0; text-transform: uppercase; letter-spacing: 2px;">_args[0]</h2>
        <div style="color: #888; font-style: italic;">_args[1]</div>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<header "The Docks" "Midnight, Raining">>
```

</p>
</details>

---

<details>
<summary><strong>20. Inline Icon via &lt;&lt;icon&gt;&gt;</strong></summary>
<p>

Simple wrapper to unify icon usage (assuming FontAwesome).

**Widget Code:**
```html
<<widget "icon">>
    <i @class="'fa fa-' + _args[0]" aria-hidden="true"></i>
<</widget>>
```

**Usage:**
```ejs
<<icon "heart">> Health
<<icon "sword">> Attack
```

</p>
</details>

---

<details>
<summary><strong>21. Key Prompt via &lt;&lt;kbd&gt;&gt;</strong></summary>
<p>

Styles text to look like a keyboard key.

**Widget Code:**
```html
<<widget "kbd">>
    <kbd style="border: 1px solid #aaa; border-radius: 3px; padding: 2px 5px; background: #333; font-family: monospace; box-shadow: 1px 1px 0 #000;">_args[0]</kbd>
<</widget>>
```

**Usage:**
```ejs
Press <<kbd "E">> to interact.
```

</p>
</details>

---

<details>
<summary><strong>22. Compact Meter via &lt;&lt;meter&gt;&gt;</strong></summary>
<p>

A smaller, inline version of a status bar for lists.

**Widget Code:**
```html
<<widget "meter">>
    <div style="display: inline-block; width: 50px; height: 6px; background: #444; border: 1px solid #555;">
        <div @style="'width:' + (_args[0]/_args[1]*100) + '%; background:' + (_args[2]||'#ccc') + '; height: 100%;'"></div>
    </div>
<</widget>>
```

**Usage:**
```ejs
STR: <<meter $str 20 "red">>
DEX: <<meter $dex 20 "green">>
```

</p>
</details>

---

<details>
<summary><strong>23. Tag Chip via &lt;&lt;tag&gt;&gt;</strong></summary>
<p>

Small labeled chips for item rarities or quest statuses.

**Widget Code:**
```html
<<widget "tag">>
    <span style="font-size: 0.7em; text-transform: uppercase; background: #444; color: #fff; padding: 2px 6px; border-radius: 4px; vertical-align: middle;">_args[0]</span>
<</widget>>
```

**Usage:**
```ejs
Iron Sword <<tag "Equipped">>
Secret Note <<tag "Quest Item">>
```

</p>
</details>

---

<details>
<summary><strong>24. Clock via &lt;&lt;clock&gt;&gt;</strong></summary>
<p>

Updates a variable time and displays it.

**Widget Code:**
```html
<<widget "clock">>
   <<set $time to ($time || 0) + _args[0]>>
   <<set _h to Math.floor($time / 60) % 24>>
   <<set _m to $time % 60>>
   <<print String(_h).padStart(2,'0') + ":" + String(_m).padStart(2,'0')>>
<</widget>>
```

**Usage:**
```ejs
Time: <<clock 0>> <!-- Just display -->
<<button "Wait 1 Hour">><<replace "#clock">><<clock 60>><</replace>><</button>>
<span id="clock"><<clock 0>></span>
```

</p>
</details>

---

<details>
<summary><strong>25. Timer Link via &lt;&lt;timerlink&gt;&gt;</strong></summary>
<p>

A link that appears only after a delay.

**Widget Code:**
```html
<<widget "timerlink">>
    <span @id="'tl-' + Math.random().toString(36).substr(2, 9)">
        <<timed _args[0]>>
             <<replace previous>><<link _args[1] _args[2]>><</link>><</replace>>
        <</timed>>
    </span>
<</widget>>
```

**Usage:**
```ejs
<<timerlink "5s" "Continue..." "Next Passage">>
```

</p>
</details>

---

<details>
<summary><strong>26. Once (First Visit) via &lt;&lt;once&gt;&gt;</strong></summary>
<p>

Content that only shows the first time the passage is visited (persists through saves). Uses SugarCube's built-in `visited()` function.

**Widget Code:**
```html
/* Simple: Shows only on first visit to this passage */
<<widget "once" container>>
    <<if visited() === 1>>
        _contents
    <</if>>
<</widget>>

/* Named: Shows only once per unique key (persists across passages) */
<<widget "onceKey" container>>
    <<set _key to _args[0]>>
    <<if !$shownOnce>>
        <<set $shownOnce to {}>>
    <</if>>
    <<if !$shownOnce[_key]>>
        <<set $shownOnce[_key] to true>>
        _contents
    <</if>>
<</widget>>
```

**StoryInit Code (for `<<onceKey>>`):**
```ejs
:: StoryInit
<<set $shownOnce to {}>>
```

**Usage:**
```ejs
/* Show only on first visit to this passage */
<<once>>The ancient door creaks ominously.<</once>>

/* Show only once globally, regardless of which passage */
<<onceKey "intro_hint">>Tip: Press E to interact.<</onceKey>>
```

*Note: `visited()` returns the number of times the current passage has been visited in the story history. This properly persists through saves.*

</p>
</details>

---

<details>
<summary><strong>27. Safe Print via &lt;&lt;ifset&gt;&gt;</strong></summary>
<p>

Prints a value only if it was provided and is not undefined/null.

**Widget Code:**
```html
<<widget "ifset">>
    <<if _args.length gt 0 and _args[0] isnot undefined and _args[0] isnot null>>
        <<print _args[0]>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<ifset $optionalDescription>>
```

*Note: This prints the value if the variable exists and has a value. If `$optionalDescription` is undefined, nothing is printed.*

</p>
</details>

---

<details>
<summary><strong>28. Value Clamp via &lt;&lt;clamp&gt;&gt;</strong></summary>
<p>

Restrict a number between a min and max. Pass the variable name as a string.

**Widget Code:**
```html
<<widget "clamp">>
    <<set _val to State.getVar(_args[0])>>
    <<set _clamped to Math.min(Math.max(_val, _args[1]), _args[2])>>
    <<run State.setVar(_args[0], _clamped)>>
<</widget>>
```

**Usage:**
```ejs
<<set $health to 150>>
<<clamp "$health" 0 100>>
<!-- $health is now 100 -->
```

</p>
</details>

---

<details>
<summary><strong>29. Delta Indicator via &lt;&lt;delta&gt;&gt;</strong></summary>
<p>

Shows the difference between two values with color.

**Widget Code:**
```html
<<widget "delta">>
    <<set _d to _args[1] - _args[0]>>
    <<if _d > 0>><span style="color: green;">+<<print _d>></span>
    <<elseif _d < 0>><span style="color: red;"><<print _d>></span>
    <<else>><span>0</span>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
Strength: 10 -> 12 (<<delta 10 12>>)
```

</p>
</details>

---

<details>
<summary><strong>30. Value Gate via &lt;&lt;gate&gt;&gt;</strong></summary>
<p>

Checks a requirement and shows content (like a link) only if met, or a tooltip if not.

**Widget Code:**
```html
<<widget "gate" container>>
    <<if _args[0]>>
        _contents
    <<else>>
        <span @title="'Requires: ' + _args[2]" style="opacity: 0.5; cursor: not-allowed;">_args[1] (Locked)</span>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<gate $hasKey "Open Door" "Iron Key">>
    [[Open Door]]
<</gate>>
```

</p>
</details>

---

<details>
<summary><strong>31. Breadcrumb via &lt;&lt;breadcrumb&gt;&gt;</strong></summary>
<p>

Shows current location path.

**Widget Code:**
```html
<<widget "breadcrumb">>
    <div style="font-size: 0.8em; color: #888; margin-bottom: 10px;">
        <<print _args.join(" > ")>>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<breadcrumb "World" "Region" "Town" "Inn">>
```

</p>
</details>

---

<details>
<summary><strong>32. Pager via &lt;&lt;pager&gt;&gt;</strong></summary>
<p>

Simple Previous/Next links.

**Widget Code:**
```html
<<widget "pager">>
    <div style="display: flex; justify-content: space-between; margin-top: 20px; border-top: 1px solid #444; padding-top: 10px;">
        <div><<if _args[0]>>[[<< _args[0]]]<<else>><span style="color:#444"><< Prev</span><</if>></div>
        <div><<if _args[1]>>[[_args[1] >>]]<<else>><span style="color:#444">Next >></span><</if>></div>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<pager "Page 1" "Page 3">>
```

</p>
</details>

---

<details>
<summary><strong>33. Spoiler via &lt;&lt;spoiler&gt;&gt;</strong></summary>
<p>

Click to reveal text.

**Widget Code:**
```html
<<widget "spoiler" container>>
    <span style="background: #333; color: #333; cursor: pointer;" onclick="this.style.color='inherit'; this.style.background='transparent'">
        _contents
    </span>
<</widget>>
```

**Usage:**
```ejs
The killer is <<spoiler>>the butler<</spoiler>>.
```

</p>
</details>

---

<details>
<summary><strong>34. Default Value via &lt;&lt;setdefault&gt;&gt;</strong></summary>
<p>

Initialize variables only if they don't exist yet. Useful for ensuring variables are set before use in a passage without needing StoryInit. Pass the variable name as a string (without the `$` sigil).

**Widget Code:**
```html
<<widget "setdefault">>
    <<set _varName to "$" + _args[0]>>
    <<if State.getVar(_varName) is undefined>>
        <<run State.setVar(_varName, _args[1])>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<setdefault "gold" 0>>
You have $gold gold.
```

</p>
</details>

---

<details>
<summary><strong>35. Audio Wrapper via &lt;&lt;sfx&gt;&gt; & &lt;&lt;ambient&gt;&gt;</strong></summary>
<p>

Simplifies playing one-shot sound effects or looping ambient tracks.

**Widget Code:**
```html
<<widget "sfx">>
    <<audio _args[0] play>>
<</widget>>

<<widget "ambient">>
    <<audio ":all" stop>>
    <<audio _args[0] loop play volume 0.5>>
<</widget>>
```

**Usage:**
```ejs
<<sfx "sword_hit">>
<<ambient "rain_storm">>
```

</p>
</details>

---

<details>
<summary><strong>36. Screen Shake via &lt;&lt;shake&gt;&gt;</strong></summary>
<p>

Visually shakes the screen content for impact.

**Widget Code:**
```html
<<widget "shake">>
    <<run $('#passages').css('animation', 'none'); setTimeout(function(){ $('#passages').css('animation', 'shake 0.5s'); }, 10);>>
<</widget>>
```
*Requires CSS:*
```css
@keyframes shake { 0% { transform: translate(1px, 1px) rotate(0deg); } 10% { transform: translate(-1px, -2px) rotate(-1deg); } 20% { transform: translate(-3px, 0px) rotate(1deg); } 30% { transform: translate(3px, 2px) rotate(0deg); } 40% { transform: translate(1px, -1px) rotate(1deg); } 50% { transform: translate(-1px, 2px) rotate(-1deg); } 60% { transform: translate(-3px, 1px) rotate(0deg); } 70% { transform: translate(3px, 1px) rotate(-1deg); } 80% { transform: translate(-1px, -1px) rotate(1deg); } 90% { transform: translate(1px, 2px) rotate(0deg); } 100% { transform: translate(1px, -2px) rotate(-1deg); } }
```

**Usage:**
```ejs
The giant steps closer. <<shake>>
```

</p>
</details>

---

<details>
<summary><strong>37. Glitch Text via &lt;&lt;glitch&gt;&gt;</strong></summary>
<p>

Applies a horror/glitch effect to text.

**Widget Code:**
```html
<<widget "glitch">>
    <span class="glitch" @data-text="_args[0]">_args[0]</span>
<</widget>>
```
*Requires CSS (Simplified Loop):*
```css
.glitch { position: relative; color: white; }
.glitch::before, .glitch::after { content: attr(data-text); position: absolute; top: 0; left: 0; width: 100%; height: 100%; opacity: 0.8; }
.glitch::before { color: #f0f; z-index: -1; animation: glitch-anim-1 2s infinite linear alternate-reverse; }
.glitch::after { color: #0ff; z-index: -2; animation: glitch-anim-2 2s infinite linear alternate-reverse; }
@keyframes glitch-anim-1 { 0% { clip-path: inset(20% 0 80% 0); } 100% { clip-path: inset(80% 0 10% 0); } }
@keyframes glitch-anim-2 { 0% { clip-path: inset(10% 0 60% 0); } 100% { clip-path: inset(30% 0 10% 0); } }
```

**Usage:**
```ejs
Do not <<glitch "LOOK BEHIND YOU">>
```

</p>
</details>

---

<details>
<summary><strong>38. Savepoint via &lt;&lt;savepoint&gt;&gt;</strong></summary>
<p>

Auto-saves to a specific slot and notifies the user.

*Requires: Widget #10 (`<<notify>>`) to be defined.*

**Widget Code:**
```html
<<widget "savepoint">>
    <<run Save.browser.auto.save()>>
    <<notify "Checkpoint Reached">>
<</widget>>
```

**Usage:**
```ejs
You enter the safe room.
<<savepoint>>
```

</p>
</details>

---

<details>
<summary><strong>39. Confirm Action via &lt;&lt;confirm&gt;&gt;</strong></summary>
<p>

Asks for confirmation before executing a potentially dangerous action or link.

**Widget Code:**
```html
<<widget "confirm">>
    <<link _args[0]>>
        <<run 
            if(confirm("Are you sure? " + _args[2])) {
                Engine.play(_args[1]);
            }
        >>
    <</link>>
<</widget>>
```

**Usage:**
```ejs
<<confirm "Delete Character" "MainMenu" "This cannot be undone.">>
```

</p>
</details>

---

<details>
<summary><strong>40. Log Entry via &lt;&lt;log&gt;&gt;</strong></summary>
<p>

Appends text to a variable-based log (array) and displays the last few entries.

**Widget Code:**
```html
<<widget "log">>
    <<set $gameLog to ($gameLog || [])>>
    <<run $gameLog.push(_args[0]); if($gameLog.length > 5) $gameLog.shift();>>
<</widget>>
```

**Usage:**
```ejs
<<log "You picked up a stone.">>
<<log "You hear a noise.">>

Recent Events:
<<print $gameLog.join('\n')>>
```

</p>
</details>

---

<details>
<summary><strong>41. Codex Entry via &lt;&lt;codex&gt;&gt;</strong></summary>
<p>

Formats a lore entry block.

**Widget Code:**
```html
<<widget "codex" container>>
    <div style="border: 1px solid #666; padding: 10px; background: #222;">
        <h3 style="margin-top: 0; border-bottom: 1px solid #444;">_args[0]</h3>
        <div style="font-size: 0.9em; line-height: 1.5; color: #ccc;">
            _contents
        </div>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<codex "The Void">>
    A plane of existence between worlds.
<</codex>>
```

</p>
</details>

---

<details>
<summary><strong>42. Rarity Color via &lt;&lt;rarity&gt;&gt;</strong></summary>
<p>

Colors text based on standard RPG rarity tiers.

**Widget Code:**
```html
<<widget "rarity" container>>
    <<set _c to "white">>
    <<if _args[0] eq "common">><<set _c to "white">>
    <<elseif _args[0] eq "uncommon">><<set _c to "#1eff00">>
    <<elseif _args[0] eq "rare">><<set _c to "#0070dd">>
    <<elseif _args[0] eq "epic">><<set _c to "#a335ee">>
    <<elseif _args[0] eq "legendary">><<set _c to "#ff8000">>
    <</if>>
    <span @style="'color:' + _c + '; font-weight: bold;'">_contents</span>
<</widget>>
```

**Usage:**
```ejs
You found a <<rarity "rare">>Blue Gem<</rarity>>!
```

</p>
</details>

---

<details>
<summary><strong>43. Portrait via &lt;&lt;portrait&gt;&gt;</strong></summary>
<p>

Standalone character portrait display.

**Widget Code:**
```html
<<widget "portrait">>
    <div style="width: 100px; height: 100px; border: 3px solid #555; overflow: hidden; display: inline-block;">
        <img @src="_args[0]" style="width: 100%; height: 100%; object-fit: cover;">
    </div>
<</widget>>
```

**Usage:**
```ejs
<<portrait "media/faces/hero.jpg">>
```

</p>
</details>

---

<details>
<summary><strong>44. Relationship Heart via &lt;&lt;heart&gt;&gt;</strong></summary>
<p>

Visual representation of affection/reputation.

**Widget Code:**
```html
<<widget "heart">>
    <span style="color: #ff4d4d; font-size: 1.2em;">
        <<if _args[0] >= 1>>♥<<else>>♡<</if>>
        <<if _args[0] >= 2>>♥<<else>>♡<</if>>
        <<if _args[0] >= 3>>♥<<else>>♡<</if>>
        <<if _args[0] >= 4>>♥<<else>>♡<</if>>
        <<if _args[0] >= 5>>♥<<else>>♡<</if>>
    </span>
<</widget>>
```

**Usage:**
```ejs
Affection: <<heart 3>>
```

</p>
</details>

---

<details>
<summary><strong>45. Map Link via &lt;&lt;maplink&gt;&gt;</strong></summary>
<p>

A travel link that includes travel time or cost.

**Widget Code:**
```html
<<widget "maplink">>
    <div>
        [[_args[0]|_args[1]]] <span style="font-size: 0.8em; color: #888;">(_args[2])</span>
    </div>
<</widget>>
```

**Usage:**
```ejs
<<maplink "Go to Forest" "ForestPassage" "2 hours">>
```

</p>
</details>

---

<details>
<summary><strong>46. Cost Display via &lt;&lt;cost&gt;&gt;</strong></summary>
<p>

Standardized "red text" for costs.

**Widget Code:**
```html
<<widget "cost">>
    <span style="color: #ff6b6b; font-size: 0.9em;">(Cost: _args[0])</span>
<</widget>>
```

**Usage:**
```ejs
[[Buy Potion]] <<cost "10 Gold">>
```

</p>
</details>

---

<details>
<summary><strong>47. Trade Button via &lt;&lt;trade&gt;&gt;</strong></summary>
<p>

A button to buy items that checks if you have enough currency.

**Widget Code:**
```html
<<widget "trade">>
    <<if $gold >= _args[1]>>
        <<button "Buy _args[0] ( _args[1] G )">>
            <<set $gold -= _args[1]>>
            <<set $inventory[_args[0]] = ($inventory[_args[0]] || 0) + 1>>
            <<replace "#currency">>Gold: $gold<</replace>>
            <<notify "Bought " + _args[0]>>
        <</button>>
    <<else>>
        <button disabled>_args[0] (_args[1] G) - Not enough gold</button>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<trade "Potion" 50>>
```

</p>
</details>

---

<details>
<summary><strong>48. Skill Check via &lt;&lt;skill&gt;&gt;</strong></summary>
<p>

Rolls a check against a stat and shows Pass/Fail.

**Widget Code:**
```html
<<widget "skill">>
    <<set _roll to random(1, 20) + _args[1]>>
    DIFFICULTY: _args[2] | ROLL: _roll
    <<if _roll >= _args[2]>>
        <span style="color: #4cd137; font-weight: bold;">[SUCCESS]</span>
        <<set $checkResult to true>>
    <<else>>
        <span style="color: #e84118; font-weight: bold;">[FAILURE]</span>
        <<set $checkResult to false>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
Force Lock (STR):
<<skill "Strength" $str 15>>
```

</p>
</details>

---

<details>
<summary><strong>49. Achievement via &lt;&lt;achievement&gt;&gt;</strong></summary>
<p>

Pop-up specifically for achievements.

*Requires: Widget #10 (`<<notify>>`) to be defined.*

**Widget Code:**
```html
<<widget "achievement">>
    <<notify "🏆 ACHIEVEMENT UNLOCKED: " + _args[0]>>
    <<run $achievements = ($achievements || []); $achievements.push(_args[0]);>>
<</widget>>
```

**Usage:**
```ejs
<<achievement "Dragon Slayer">>
```

</p>
</details>

---

<details>
<summary><strong>50. Patch Note via &lt;&lt;patchnote&gt;&gt;</strong></summary>
<p>

Shows new content alerts only once per version.

**Widget Code:**
```html
<<widget "patchnote" container>>
    <<if setup.version != $lastPlayedVersion>>
        <div style="border: 2px solid #a335ee; padding: 15px; margin: 20px 0; background: rgba(163, 53, 238, 0.1);">
            <strong style="color: #a335ee;">NEW IN v<<print setup.version>>:</strong>
            _contents
        </div>
        <<set $lastPlayedVersion to setup.version>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
<<patchnote>>
    - Added new "Forest" region.
    - Updated Combat UI.
<</patchnote>>
```

</p>
</details>

---

<details>
<summary><strong>51. Typewriter Effect via &lt;&lt;type&gt;&gt;</strong></summary>
<p>

Reveals text character by character with an optional typing sound. Creates a classic typewriter/terminal effect.

**Widget Code:**
```html
<<widget "type" container>>
    <<set _id to "type-" + Math.random().toString(36).substr(2, 9)>>
    <<set _speed to _args[0] || 30>>
    <<set _sound to _args[1] || "">>
    <span @id="_id" class="typewriter"></span>
    <<run
        var el = document.getElementById(_id);
        var text = _contents;
        var i = 0;
        var sound = _sound ? SimpleAudio.tracks.get(_sound) : null;

        function typeChar() {
            if (i < text.length) {
                el.textContent += text.charAt(i);
                if (sound && text.charAt(i) !== ' ') {
                    sound.clone().play();
                }
                i++;
                setTimeout(typeChar, _speed);
            }
        }
        typeChar();
    >>
<</widget>>
```

*Optional CSS for cursor effect:*
```css
.typewriter::after {
    content: "▋";
    animation: blink 1s step-end infinite;
}
@keyframes blink { 50% { opacity: 0; } }
```

**Usage:**
```ejs
/* Basic usage (30ms per character) */
<<type>>The terminal flickers to life...<</type>>

/* Faster typing (15ms) */
<<type 15>>ALERT: Intruder detected!<</type>>

/* With typing sound (requires <<cacheaudio "keypress" ...>>) */
<<type 40 "keypress">>Accessing mainframe...<</type>>
```

</p>
</details>

---

<details>
<summary><strong>52. Tabbed Content via &lt;&lt;tabs&gt;&gt; / &lt;&lt;tab&gt;&gt;</strong></summary>
<p>

Creates a tabbed interface for organizing content like inventory, stats, and journal into separate panels.

**Widget Code:**
```html
<<widget "tabs" container>>
    <<set _tabId to "tabs-" + Math.random().toString(36).substr(2, 9)>>
    <div @id="_tabId" class="tabs-container">
        <div class="tabs-header"></div>
        <div class="tabs-content">_contents</div>
    </div>
    <<run
        var container = document.getElementById(_tabId);
        var header = container.querySelector('.tabs-header');
        var panels = container.querySelectorAll('.tab-panel');

        panels.forEach(function(panel, index) {
            var btn = document.createElement('button');
            btn.className = 'tab-btn' + (index === 0 ? ' active' : '');
            btn.textContent = panel.dataset.label;
            btn.onclick = function() {
                container.querySelectorAll('.tab-btn').forEach(function(b) { b.classList.remove('active'); });
                container.querySelectorAll('.tab-panel').forEach(function(p) { p.classList.remove('active'); });
                btn.classList.add('active');
                panel.classList.add('active');
            };
            header.appendChild(btn);
            if (index === 0) panel.classList.add('active');
        });
    >>
<</widget>>

<<widget "tab" container>>
    <div class="tab-panel" @data-label="_args[0]">_contents</div>
<</widget>>
```

*Add this to your Story Stylesheet:*
```css
.tabs-container { background: #1a1a1a; border-radius: 8px; overflow: hidden; }
.tabs-header { display: flex; background: #2a2a2a; border-bottom: 2px solid #444; }
.tab-btn {
    flex: 1; padding: 12px 20px; border: none; background: transparent;
    color: #888; cursor: pointer; font-size: 1em; transition: 0.2s;
}
.tab-btn:hover { color: #ccc; background: #333; }
.tab-btn.active { color: #fff; background: #1a1a1a; border-bottom: 2px solid #6a6; margin-bottom: -2px; }
.tab-panel { display: none; padding: 20px; }
.tab-panel.active { display: block; }
```

**Usage:**
```ejs
<<tabs>>
    <<tab "Inventory">>
        **Weapons:** Sword, Bow
        **Potions:** Health x3
    <</tab>>
    <<tab "Stats">>
        **STR:** 12 | **DEX:** 15 | **INT:** 10
    <</tab>>
    <<tab "Journal">>
        //Day 5: Found the ancient ruins...//
    <</tab>>
<</tabs>>
```

</p>
</details>

---

<details>
<summary><strong>53. Collapsible Section via &lt;&lt;collapse&gt;&gt;</strong></summary>
<p>

Creates an expandable/collapsible section. Great for lore entries, help text, or hiding optional details.

**Widget Code:**
```html
<<widget "collapse" container>>
    <<set _id to "collapse-" + Math.random().toString(36).substr(2, 9)>>
    <<set _open to _args[1] || false>>
    <div class="collapse-section">
        <button @id="_id + '-btn'" class="collapse-btn" @aria-expanded="_open">
            <span class="collapse-icon"><<if _open>>▼<<else>>▶<</if>></span>
            _args[0]
        </button>
        <div @id="_id" class="collapse-content" @style="_open ? '' : 'display:none'">
            _contents
        </div>
    </div>
    <<run
        var btn = document.getElementById(_id + '-btn');
        var content = document.getElementById(_id);
        btn.onclick = function() {
            var isOpen = content.style.display !== 'none';
            content.style.display = isOpen ? 'none' : 'block';
            btn.querySelector('.collapse-icon').textContent = isOpen ? '▶' : '▼';
            btn.setAttribute('aria-expanded', !isOpen);
        };
    >>
<</widget>>
```

*Add this to your Story Stylesheet:*
```css
.collapse-section { margin: 0.5em 0; }
.collapse-btn {
    width: 100%; padding: 10px 15px; text-align: left;
    background: #2a2a2a; border: 1px solid #444; border-radius: 4px;
    color: #ddd; cursor: pointer; font-size: 1em; transition: 0.2s;
}
.collapse-btn:hover { background: #333; border-color: #555; }
.collapse-icon { display: inline-block; width: 1.5em; color: #888; }
.collapse-content { padding: 15px; background: #222; border: 1px solid #444; border-top: none; border-radius: 0 0 4px 4px; }
```

**Usage:**
```ejs
/* Closed by default */
<<collapse "Lore: The Ancient War">>
    Long ago, the kingdoms clashed in a battle that shook the world...
<</collapse>>

/* Open by default */
<<collapse "Help & Controls" true>>
    - Use arrow keys to move
    - Press E to interact
<</collapse>>
```

</p>
</details>

---

<details>
<summary><strong>54. Quest Tracker via &lt;&lt;questlog&gt;&gt; / &lt;&lt;quest&gt;&gt;</strong></summary>
<p>

Displays active quests with progress tracking. Quests can be marked as complete or in-progress.

**Widget Code:**
```html
<<widget "questlog" container>>
    <div class="quest-log">
        <div class="quest-log-header">Active Quests</div>
        _contents
    </div>
<</widget>>

<<widget "quest">>
    <<set _complete to _args[2] || false>>
    <<set _progress to _args[1] || "">>
    <div @class="'quest-item' + (_complete ? ' quest-complete' : '')">
        <span class="quest-check"><<if _complete>>☑<<else>>☐<</if>></span>
        <span class="quest-title">_args[0]</span>
        <<if _progress>>
            <span class="quest-progress">_progress</span>
        <</if>>
    </div>
<</widget>>
```

*Add this to your Story Stylesheet:*
```css
.quest-log { background: #1a1a1a; border: 1px solid #444; border-radius: 6px; overflow: hidden; max-width: 350px; }
.quest-log-header { background: #2a2a2a; padding: 10px 15px; font-weight: bold; color: #c9aa58; border-bottom: 1px solid #444; }
.quest-item { display: flex; align-items: center; padding: 10px 15px; border-bottom: 1px solid #333; gap: 10px; }
.quest-item:last-child { border-bottom: none; }
.quest-check { font-size: 1.2em; color: #888; }
.quest-complete .quest-check { color: #5a5; }
.quest-complete .quest-title { text-decoration: line-through; color: #666; }
.quest-title { flex: 1; }
.quest-progress { font-size: 0.85em; color: #888; background: #333; padding: 2px 8px; border-radius: 10px; }
```

**Usage:**
```ejs
<<questlog>>
    <<quest "Find the Lost Sword" "1/3 clues">>
    <<quest "Speak to the Blacksmith" "" true>>
    <<quest "Defeat the Dragon">>
    <<quest "Collect herbs" "5/10">>
<</questlog>>
```

</p>
</details>

---

<details>
<summary><strong>55. Number Formatter via &lt;&lt;num&gt;&gt;</strong></summary>
<p>

Formats numbers with commas, abbreviations (K, M, B), or other styles. Great for displaying gold, scores, or large values.

**Widget Code:**
```html
<<widget "num">>
    <<set _n to _args[0]>>
    <<set _style to _args[1] || "commas">>
    <<if _style is "commas">>
        <<print _n.toLocaleString()>>
    <<elseif _style is "short">>
        <<if _n >= 1000000000>>
            <<print (_n / 1000000000).toFixed(1) + "B">>
        <<elseif _n >= 1000000>>
            <<print (_n / 1000000).toFixed(1) + "M">>
        <<elseif _n >= 1000>>
            <<print (_n / 1000).toFixed(1) + "K">>
        <<else>>
            <<print _n>>
        <</if>>
    <<elseif _style is "pad">>
        <<print String(_n).padStart(_args[2] || 2, '0')>>
    <<else>>
        <<print _n>>
    <</if>>
<</widget>>
```

**Usage:**
```ejs
/* With commas (default) */
Gold: <<num 1234567>>              /* Output: 1,234,567 */

/* Abbreviated (K, M, B) */
Score: <<num 45200 "short">>       /* Output: 45.2K */
Population: <<num 7800000 "short">> /* Output: 7.8M */

/* Zero-padded (for clocks, IDs) */
Room <<num 5 "pad" 3>>             /* Output: 005 */
Time: <<num $hours "pad">>:<<num $minutes "pad">>  /* Output: 09:05 */
```

</p>
</details>


