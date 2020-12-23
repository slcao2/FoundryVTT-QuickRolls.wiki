# List of Features
* [In-Card Item Roll](https://github.com/slcao2/FoundryVTT-QuickRolls/wiki/Features#in-card-item-roll)
* [Automatic Crit Calculation](https://github.com/slcao2/FoundryVTT-QuickRolls/wiki/Features#in-card-item-roll)
* [Automatic Damage Rolls](https://github.com/slcao2/FoundryVTT-QuickRolls/wiki/Features#in-card-item-roll)
* [Dice So Nice Integration](https://github.com/slcao2/FoundryVTT-QuickRolls/wiki/Features#dice-so-nice-integration)
* [Damage Application Buttons](https://github.com/slcao2/FoundryVTT-QuickRolls/wiki/Features#damage-application-buttons)

## In-Card Item Roll
* Rolling an item from a character sheet will automatically do an attack roll if it has it.
![Item Card Attack Roll](https://user-images.githubusercontent.com/6742426/102282239-e849ea80-3ef5-11eb-953e-397aa21e1f01.gif)
* Buttons on the card will also be replaced when with the actual roll result as they are rolled for attack/damage/versatile/formula rolls.
![Item Card Button Roll](https://user-images.githubusercontent.com/6742426/102282313-057eb900-3ef6-11eb-8686-96187f982ae5.gif)
* Alt clicking the item roll will automatically roll the item with advantage. Similarly, ctrl clicking will automatically roll with disadvantage.
![Item Card Vantage](https://user-images.githubusercontent.com/6742426/102282422-365eee00-3ef6-11eb-9942-2fd2f4969657.gif)
* The (dis)advantage button will automatically roll with advantage if clicked. Ctrl clicking will roll with disadvantage.
![Item Card Vantage Button](https://user-images.githubusercontent.com/6742426/102282481-48d92780-3ef6-11eb-98e5-a673979422d7.gif)
* Alt clicking will roll damage with critical damage.
![Item Card Critical Override](https://user-images.githubusercontent.com/6742426/102282587-702ff480-3ef6-11eb-9c71-69b97cb41808.gif)
* Advantage/Disadvantage is highlighted properly on the card.  
![Attack Highlighting](https://user-images.githubusercontent.com/6742426/102282649-863db500-3ef6-11eb-8ed4-96a95d9ef025.jpg)
* Reroll a roll on the item card by clicking the redo button.
![Reroll](https://user-images.githubusercontent.com/6742426/102282780-c00ebb80-3ef6-11eb-9a21-3fd616a2908e.gif)
* Damage type display on roll expansion.  
![Damage Types](https://user-images.githubusercontent.com/6742426/102282833-d7e63f80-3ef6-11eb-8d74-17b242f9bf0f.png)
## Automatic Crit Calculation
* A setting can be enabled to roll either the default dnd5e critical calculation or roll with the crit die as the max amount.
* If the attack roll is a critical, the damage will automatically be rolled as a critical. Ctrl clicking the damage button will do a normal attack instead of critical.
![Crit Auto](https://user-images.githubusercontent.com/6742426/102283631-64ddc880-3ef8-11eb-8b01-d53a2ea1a64b.gif)
## Automatic Damage Rolls
* You can set the damage roll to automatically roll for no one, GM-only owned actors, or all actors.
![Auto Damage](https://user-images.githubusercontent.com/6742426/102283575-52638f00-3ef8-11eb-8e49-917247573817.gif)
## Dice So Nice Integration
* Rolls show the Dice So Nice animation as they are rolled.
* The result will wait to be displayed on the card if the immediatelyDisplayChatMessages setting is false.
## Damage Application Buttons
* Apply normal/double/half/healing damage on selected tokens for the total roll result.
![Damage Apply Total](https://user-images.githubusercontent.com/6742426/102971884-cafdb900-44bf-11eb-8779-ecacab9c7e03.gif)
* Apply normal/double/half/healing damage on selected tokens for each individual partial roll result.
![Damage Apply Partial](https://user-images.githubusercontent.com/6742426/102971897-d650e480-44bf-11eb-8820-bc2c2424a307.gif)