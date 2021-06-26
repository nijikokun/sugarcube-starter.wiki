<details>
<summary>Setting and Updating Variables</summary>
<p>

Variables let you keep track of things as the story progresses such as _health_ or _energy_. 

To set variables we use the built-in [`<<set>>`](https://www.motoslave.net/sugarcube/2/docs/#macros-macro-set) macro:

```ejs
<<set $maxHealth to 100>>       <!-- Numbers -->
<<set $name to "John">>         <!-- String -->
<<set $awake to false>>         <!-- Booleans -->
<<set $health to $maxHealth>>   <!-- Assignment -->
<<set $health to $health - 5>>  <!-- Subtraction -->
<<set $health to $health + 5>>  <!-- Addition -->
<<set $health to $health * 2>>  <!-- Multiplication -->
<<set $health to $health % 2>>  <!-- Division (Remainder) -->
<<set $health to $health / 2>>  <!-- Division (Result) -->
```

If you're familiar with JavaScript you can use JavaScript notation:

```ejs
<<set $maxHealth = 100>>        <!-- Numbers -->
<<set $name = "John">>          <!-- String -->
<<set $awake = false>>          <!-- Booleans -->
<<set $health = $maxHealth>>    <!-- Assignment -->
<<set $health -= 5>>            <!-- Subtraction -->
<<set $health += 5>>            <!-- Addition -->
<<set $health *= 2>>            <!-- Multiplication -->
<<set $health %= 2>>            <!-- Division (Remainder) -->
<<set $health /= 2>>            <!-- Division (Result) -->
```

Going forward we will be using JavaScript notation.

</p>
</details>

---

<details>
<summary>Unsetting Variables</summary>
<p>

Sometimes you want to remove or clear out temporary variables that you've used.

To unset variables we use the built-in [`<<unset>>`](https://www.motoslave.net/sugarcube/2/docs/#macros-macro-unset) macro:

```ejs
<<unset $health, $maxHealth>>    <!-- Unset Multiple Variables -->
<<unset _someTempVar>>           <!-- Unset Single Variable -->
```

</p>
</details>

---

<details>
<summary>Printing Variables</summary>
<p>

Now that we know how to set variables, what about displaying their value? 

We call this printing, in SugarCube you can print variables in many different ways.

Using the built-in [`<<print>>`](https://www.motoslave.net/sugarcube/2/docs/#macros-macro-print) macro:

```ejs
<<set $health = 95>>
<<set $maxHealth = 100>>

HP: <<print $health>> / <<print $maxHealth>>      <!-- HP: 95/100 -->
```

Using the built-in `print` shorthand [`<<=>>`](https://www.motoslave.net/sugarcube/2/docs/#macros-macro-equal) macro:

```ejs
<<set $health = 95>>
<<set $maxHealth = 100>>

HP: <<= $health>> / <<= $maxHealth>>      <!-- HP: 95/100 -->
```

**Have special characters you want encoded?**

Use the built-in [`<<->>`](https://www.motoslave.net/sugarcube/2/docs/#macros-macro-hyphen) macro:

```ejs
<<set $code = "<p>Hello World!</p>">>

<pre><<- $code>></pre>     <!-- <p>Hello World!</p> -->
```
</p>
</details>