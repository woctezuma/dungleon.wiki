Let us consider the 5 dungeon slots: 🇦 🇧 🇨 🇩 🇪.
If a slot is masked, then the 4 other slots can be used to try to predict the masked slot.
This allows us to study the importance of each slot when it comes to predicting the content of another slot.

## Global

To predict the content of slot 🇦, the most important piece of information is contained in the neighboring slot 🇧.

This can be seen in the graph below for which:
- the dataset of solutions had the slot 🇦 masked,
- features 🇧, 🇨, 🇩, and 🇪 are sorted by importance when it comes to predicting the masked slot.

![Image](img/results/predict_A/summary.png)

To predict 🇧, the most important piece of information lies in the slot 🇦, while the other neighboring slot 🇨 is far behind.

![Image](img/results/predict_B/summary.png)

To predict 🇨, info is evenly contained, with more importance to neighboring slots 🇧 and 🇩, especially to 🇧.

![Image](img/results/predict_C/summary.png)

To predict 🇩, info comes uniformly from the other slots, with slightly more importance to neighbors 🇪 and 🇨, respectively.

![Image](img/results/predict_D/summary.png)

To predict 🇪, info is evenly contained, with more importance to **far** slots, respectively 🇨 and 🇦.

![Image](img/results/predict_E/summary.png)

## To predict 🇦 using 🇧

In the graph below:
- the dataset of solutions had the slot 🇦 masked,
- the feature 🇧 was selected because it was deemed the most important when it comes to predicting the masked slot,
- the bottom part with the "Density" shows the distributions of characters found in slot 🇧,
- the top part with the "Score" shows the prediction made for slot 🇦 when the character in slot 🇧 is the one at the bottom.
- the legend for the colors in the "Score" is shown in the rightmost part.

For instance, the leftmost part shows:
- the "Density" for the archer in slot 🇧,
- the "Score" for slot 🇦 given that there is an archer in slot 🇧.

![Image](img/results/predict_A/view.png)

Here is a close-up view of the plots for the archer.

![Image](img/results/predict_A/archer.png)

In this example, the negative scores are for:
- the archer, i.e. there should not be two archers in the same dungeon,
- the warrior, i.e. there should not be a warrior in slot 🇦, behind an archer in slot 🇧,
- the zombie, i.e. there should not be a zombie in the same dungeon as an archer.

These remarks are not surprising if we consider the rules of Dungleon.

In this example, the positive scores are even, except for the villager, for whom the score is almost zero.

This means that the chance to have a villager in slot 🇦, behind an archer in slot 🇧.
This is a surprising discovery as there is no rule which would prevent this situation from happening.

--

A similar analysis can be performed for the mage.

![Image](img/results/predict_A/mage.png)

--

A similar analysis can be performed for the warrior.

Here, the situation where a villager lies in slot 🇦, behind a warrior in slot 🇧 is more likely than the other situations.

![Image](img/results/predict_A/warrior.png)

--

A similar analysis can be performed for the zombie.

Here, the situation where a chest lies in slot 🇦, behind a zombie in slot 🇧 is less likely than the other situations.
However, this situation is not impossible, hence the slight positive value.

![Image](img/results/predict_A/zombie.png)

## To predict 🇧 using 🇦 

This is the general view when it comes to predicting 🇧 using 🇦.

![Image](img/results/predict_B/trim_view.png)

The graph below shows the predictions for archer, warrior, mage or zombie in 🇧 using an NPC (king, thief, villager, chest, coin) in 🇦.

![Image](img/results/predict_B/trim_npc.png)

- if there is an archer in 🇦, then a warrior is unlikely in 🇧.
- if there is an archer in 🇦, then a mage is likely in 🇧, relatively to a second archer, a warrior and a zombie.

![Image](img/results/predict_B/archer.png)

![Image](img/results/predict_B/trim_archer.png)

- if there is a mage in 🇦, then a villager is unlikely in 🇧.
- if there is a mage in 🇦, then a warrior is less likely in 🇧 than an archer.

![Image](img/results/predict_B/mage.png)

![Image](img/results/predict_B/trim_mage.png)

- if there is a warrior in 🇦, then monsters are equally likely in 🇧.

![Image](img/results/predict_B/warrior.png)

## To predict 🇨 using 🇧

This is the general view when it comes to predicting 🇨 using 🇧.

For instance, a bat in 🇧 makes it unlikely to have a chest in 🇨.

![Image](img/results/predict_C/trim_view.png)

As expected, if there is an archer in 🇧, there should be a chest or a coin in 🇨.

![Image](img/results/predict_C/archer.png)

Surprisingly, the presence of a frog in 🇧 makes the presence of a skeleton in 🇨 unlikely.

![Image](img/results/predict_C/frog.png)

Surprisingly, the presence of a villager in 🇧 makes the presence of a bat in 🇨 unlikely.

![Image](img/results/predict_C/villager.png)

## To predict 🇩

## Using 🇪

This is the general view when it comes to predicting 🇩 using 🇪.

![Image](img/results/predict_D/E_view.png)

## Using 🇨

This is the general view when it comes to predicting 🇩 using 🇨.

![Image](img/results/predict_D/C_view.png)

## To predict 🇪

## Using 🇦

![Image](img/results/predict_E/A_view.png)

## Using 🇨

As expected, the presence of a dragon in 🇨 means that there is a relic in 🇪.

![Image](img/results/predict_E/C_dragon.png)

Interestingly, the presence of a troll in 🇨 makes it unlikely to have the evil wizard in 🇪.

![Image](img/results/predict_E/C_troll_focus.png)

As expected, the presence of a coin in 🇨 makes it likely to have another coin in 🇪.

However, the presence of a coin in 🇨 makes it unlikely to have a chest in 🇪.

![Image](img/results/predict_E/C_view_coin_focus.png)

## To predict 🇦/🇧

One can run predictions with a dataset of solutions where either the slot 🇦 or the slot 🇧 have been masked. More simply, the dataset is the concatenation of:
- the dataset used to predict 🇦,
- the dataset used to predict 🇧.

### Using 🇦

Here, we can check the predictions for 🇦/🇧 given that the slot 🇦 was masked (`N/A` for "**N**ot **A**vailable"). Interestingly, the highest values go to the king and the warrior.

NB: it is a bit more difficult to interpret results when a **specific** slot is not masked.

![Image](img/results/predict_AB/A_NA.png)

![Image](img/results/predict_AB/A_archer.png)

If there is a mage in 🇦, it is unlikely that there is a warrior in 🇦/🇧.

![Image](img/results/predict_AB/A_mage.png)

If there is a warrior in 🇦, monsters are equally likely in 🇦/🇧.

![Image](img/results/predict_AB/A_warrior.png)

### Using 🇧

![Image](img/results/predict_AB/B_NA.png)

## To predict 🇦/🇧/🇨/🇩/🇪 

One can run predictions with a dataset of solutions where a slot has been masked, without constraining which. More simply, the dataset is the concatenation of:
- the dataset used to predict 🇦,
- the dataset used to predict 🇧,
- ...
- the dataset used to predict 🇪.

To predict 🇦/🇧/🇨/🇩/🇪, the most important piece of information lies in the slot 🇦, followed by slot 🇪. The less informative slots are 🇨 and 🇩, in this order.

![Image](img/results/predict_ABCDE/summary.png)

### Using 🇦

![Image](img/results/predict_ABCDE/A_view.png)

![Image](img/results/predict_ABCDE/A_trim_view.png)

Here, we can check the predictions for 🇦/🇧/🇨/🇩/🇪 given that the slot 🇦 was masked (`N/A` for "**N**ot **A**vailable"). Interestingly, the highest values go to the king and the warrior, once again.

![Image](img/results/predict_ABCDE/A_NA.png)

In the graph below, the presence of an archer in 🇦 makes it more likely to have a mage than a warrior in 🇦/🇧/🇨/🇩/🇪, i.e. in the dungeon.

![Image](img/results/predict_ABCDE/A_trim_view_archer.png)

As expected, in the graph below, the presence of a warrior in 🇦 means that there is no archer, other warrior, mage or zombie in 🇦/🇧/🇨/🇩/🇪, i.e. in the dungeon.

![Image](img/results/predict_ABCDE/A_trim_view_warrior.png)

In the graph below, the presence of an mage in 🇦 does not result in a preference for an archer over a warrior in 🇦/🇧/🇨/🇩/🇪, i.e. in the dungeon.

![Image](img/results/predict_ABCDE/A_trim_view_mage.png)

As expected, in the graph below, the presence of a zombie in 🇦 means that there is no archer, warrior, or mage in 🇦/🇧/🇨/🇩/🇪, i.e. in the dungeon. However, the presence of a zombie is possible, as can be seen with the zero-value prediction, compared to the high negative values for the other heroes.

![Image](img/results/predict_ABCDE/A_trim_view_zombie.png)

### Using 🇪 

![Image](img/results/predict_ABCDE/E_view.png)

Here, we can check the predictions for 🇦/🇧/🇨/🇩/🇪 given that the slot 🇪 was masked (`N/A` for "**N**ot **A**vailable"). Interestingly, the highest values go to the relic and the dragon, followed by the evil wizard.

![Image](img/results/predict_ABCDE/E_NA.png)

As expected, if there is a relic in 🇪, then a troll is unlikely in the dungeon.
This is consistent with the rules which make the troll incompatible with treasures (relic, chest, coins).

The high value for the dragon makes sense, as a dragon in slots 🇧/🇨/🇩 would mean a relic in slot 🇪. 

However, the high value for the relic is difficult to understand: two relics are impossible in the same dungeon. As mentioned earlier, it is a bit more difficult to interpret results when a **specific** slot is not masked.

![Image](img/results/predict_ABCDE/E_relic.png)

As expected, the presence of an orc (green) in 🇪 leads to a prediction of a goblin (pink) in the dungeon, and vice-versa, as the two monsters arise together (except if there is a mage to transform one of them into a frog).

![Image](img/results/predict_ABCDE/E_goblin_orc.png)

## Manual

Here are a few manual observations based on manual counts (`<Ctr+F>`) of some situations.

When there is a villager, the most common cases are:
- `:ar: :vi` archer villager,
- `:vi: :wa:` villager warrior,
- `:vi: :zo:` villager zombie.

The pair `:vi: :zo:` in 🇦🇧 is more common than both pairs `:vi: :ma:` and `:ma: :vi:` combined.

Additionally:
```
🇦    🇧   Counts
:ki: :ma: x8
:ki: :ar: x12
:ki: :wa: x11
:ki: :zo: x6
:th: :ma: x4 💔
:th: :ar: x9
:th: :wa: x9
:th: :zo: x9
:vi: :ma: x4 💔
:vi: :ar: x5 💔
:vi: :wa: x14 🚀
:vi: :zo: x10 🚀
:ma: :vi: x3 💔
:ar: :vi: x17 🚀
:zo: :vi: x5 💔
:ch: :ma: x10
:ch: :ar: x8
:ch: :wa: x8
:ch: :zo: x3 💔
:ma: :ch: x4
:ar: :ch: x12
:zo: :ch: none 💔
```

So:
- the thief `:th:` and the mage `:ma:` don't bode well together. 💔
- the villager `:vi:` and the mage `:ma:` don't bode well together, irrespective of the order 🇦/🇧. 💔
- a villager in 🇦 is rarely followed by an archer in 🇧. 💔
- a villager in 🇧 is rarely in front of a zombie in 🇦. 💔
- the chest `:ch:` and the zombie `:zo:` don't bode well together, irrespective of the order 🇦/🇧. 💔

Moreover:
```
:fr: :sk: x4 ⁉️💔
:fr: :wi: x5
:fr: :ne: x6
:fr: :go: x10
:fr: :or: x10
:fr: :sp: x13
:fr: :co: x14
:fr: :ba: x16
:fr: :ch: x21
```

Given that `:sk:` does not have much constraint, I would have expected the couple `:fr: :sk:` to appear more often.

Funnily, the same happens with the couple `:or: :fr:`.
```
:sk: :fr: x8
:ne: :fr: x8
:go: :fr: x9
:or: :fr: x5 ⁉️💔
:sp: :fr: x12
:co: :fr: x13
:ba: :fr: x17
:ch: :fr: x16
```

So, the following characters don't bode well together, where the order matters:
- `:fr: 💔 :sk:` to the right of the frog,
- `:or: 💔 :fr:` to the right of the orc.

Overall, for heroes in slot 🇧:
```
:regional_indicator_a: :regional_indicator_b: # 
:ar: :wa: x26
:vi: :wa: x14
:ki: :wa: x11
:ma: :wa: x9
:th: :wa: x9
:ch: :wa: x6
:co: :wa: x5
```
```
:regional_indicator_a: :regional_indicator_b: #
:ki: :ar: x12
:ma: :ar: x9
:th: :ar: x9
:ch: :ar: x8
:co: :ar: x5
:vi: :ar: x5
:regional_indicator_a: :regional_indicator_b: # 
```
```
:regional_indicator_a: :regional_indicator_b: # 
:ar: :ma: x16
:ki: :ma: x8
:ch: :ma: x7
:co: :ma: x5
:fr: :ma: x5
:th: :ma: x4
:vi: :ma: x4
```
```
:regional_indicator_a: :regional_indicator_b: # 
:vi: :zo: x10
:th: :zo: x9
:ki: :zo: x6
:co: :zo: x3
:ch: :zo: x1
```