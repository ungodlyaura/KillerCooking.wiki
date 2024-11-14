# Gameplay Mechanics

## 1. **Main Menu**
- **Play Button**: Start the game.
- **Settings**: Adjust game settings, including:
  - FPS
  - Window Mode
  - V-Sync
  - Resolution
- **Credits**: View the credits.
- **Exit**: Exit the game.

## 2. **Player Controls**
- **Movement**: Use `WASD` keys to move the player character.
- **Interact**:
  - `E`: Hold to cut ingredients, start up the oven, and submit dishes.
  - `Space`: Pick up or swap items with a block.

## 3. **Game Start**
- **Kill Reason**: At the start of the game, a random "kill reason" is chosen. Customers that match this reason must have their food poisoned.

## 4. **Customers**
- **Impatience Meter**: Customers have an impatience meter that increases over time.
  - **Leaving**: If the impatience meter maxes out, the customer leaves.
- **Talking to Customers**: Go to counter with popup and press E to talk to customers to get their order.
- **Order Docket**: UI shows the recipe for the customer's order and their impatience meter.
- **Traits/Accessories**: Customers can have 2 traits, talking and physical trait. These will be a tell on if they are a kill target

## 5. **Cooking Process**
- **Ingredients**:
  - There are 6 main ingredients that must be cut on a cutting board by holding `E` for 2~ seconds (progress bar shows cutting progress).
  - Ingredients are then placed into a cooker to cook (each cooker has a unique cooking time).
- **Combination**:
  - **Normal Combine**: While an item is cooking, you can combine a second cut ingredient with it.
  - **Skewer**: To make skewers, you can combine a cut ingredient with a stick to make a skewer you can cook.
  - **Poison**: You can combine a vial of poison on any food item to kill the customer
- **Cookers**:
  - **Oven**: Requires starting fire by holding `E` for a few seconds each time you cook something.
  - **Grill**: Requires the food item to already be on a skewer (stick).
  - **Stove**: Requires water placed in each time you cook something.
- **Cooking Progress**: A progress bar shows how much the food is cooked, with a "sweet spot" for when to take out.
- **Serving**: Place the dish on the serving block and press `E` to submit it to the customer.
- **Poisoning**: Add poison before, during or after cooking to poison the dish, but only for customers matching the "kill reason."

## 6. **Timers and Score**
- **5-Minute Timer**: A timer displayed in the UI counts down from 5 minutes.
- **Food Score**: The score is based on how well the food is cooked. Higher scores for more money from customers.
- **Poisoning**: You won't receive money for poisoned dishes, but you must poison the correct customers to win.

## 7. **Inventory and Items**
- **Inventory UI**: Displays the item you are holding as an icon.
- **Crates**: Used to get infinite ingredients or sticks.
- **Mimic Barrel**: Used as a trash bin for any item.

## 8 **Block moving/layout changer**
- **Block Moving**: Click a block that allows you to hover to different spots, R to rotate and click again to place down.

## 9. **Game Objectives**
- **Correct Poisoning**: You must poison customers that fit the "kill reason" to win.
- **Customer Satisfaction**: Serve the correct dishes in a timely manner with best cook score to earn the most money.

## 10. **Ghosts**
- **Ghost Spawning**: When you kill a customer, they will spawn a ghost.
- **Ghost Attacking**: Ghosts will move around randomly selecting a tile to go to, with a chance of spawning an attack on the floor or messing with counters.
- **Ghost Attacks**: Bomb- explodes after some time in an area, Fire- will burn the player if they stand on it, Oil- will slip the player stunning them for a couple seconds, Nuke- will start a count down above it, will explode and damage player if they don't disable it in time.
- **Ghost Other 'Attacks'**: Places charcoal on empty counter, replaces stick with charcoal stick, poison the next item from food givers, hide cooking progress bar on cookers, replaces cut food with its uncut type.
