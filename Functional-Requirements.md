# Actor Diagrams

| Actor: | User |
|--------|------|
| **Description:** | person who plays the game in their browser, with the goal of obtaining as much money as possible by winning games of blackjack and betting their money |
| **Aliases:** | player |
| **Inherits:** | none |
| **Actor Type:** | person, end user |
| **Active/Passive:** | active |

| Actor: | Bot dealer |
|--------|------|
| **Description:** | this actor codes the game and has to make sure that the game and its features work correctly, and thereby they have access to a preset amount of cookies  |
| **Aliases:** | Bot |
| **Inherits:** | none |
| **Actor Type:** | automated set of rules of when the dealer takes a card and when they dont, and decides when the user wins based on rigid blackjack rules |
| **Active/Passive:** | passive |

# Use Cases
## Add Chip to Pot
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | |
| **Goal in Context:** | When a chip at the bottom of the screen is pressed, and the user has enough money to put it in the pot, a new chip should appear in the centre of the screen (which can be removed by clicking it) and the wagered amount should go up. Just like throwing in and taking out chips from the pot in real life |
| **Preconditions:** | User has enough money to put a chip into the middle (ie button is not grey and inactive because the user has too little money) |
| **Trigger:** | Clicking a chip icon that is not grey and disabled |
| **Scenario:** | User is on the main screen with enough money to put a chip in the middle as a bet for the incoming game |
| **Exceptions:** | Errors could arrive but will be caught. Certain chips are disabled when user doesn't have enough money to wager it |
| **Priority:** | 8 - High |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/AddChip.png) |

## Start Game
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | |
| **Goal in Context:** | Once the user has enough chips in the pot that they want to wager, this will get the game going |
| **Preconditions:** | User has placed chips into the middle pot to bet (wagered amount > 0) |
| **Trigger:** | user clicks the start button |
| **Scenario:** | user has bet their money and now wants the game to start |
| **Exceptions:** | Errors could arrive but will be caught |
| **Priority:** | 10 - Highest |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/StartGame.png) |

## Player Hits 
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | |
| **Goal in Context:** | User chooses to take an additional card in an attempt to get closer to 21 without busting |
| **Preconditions:** | Game has been started and player's hand total is less than 21 |
| **Trigger:** | User clicks the "Hit" button |
| **Scenario:** | User clicks "Hit" > receives a new card > new hand value is calculated and shown |
| **Exceptions:** | If the hand value exceeds 21, the player automatically loses (busts) |
| **Priority:** | 5 - Medium |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/PlayerHits.png) |

## Player Stands
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | Behind Scenes |
| **Secondary Actor:** | |
| **Goal in Context:** | When the user chooses to stand, control passes to the dealer who then plays out their hand according to fixed rules |
| **Preconditions:** | The game has been started and player no longer wants to hit |
| **Trigger:** | User clicks the "Stand" button |
| **Scenario:** | User stands > dealer reveals hidden card > dealer plays out hand > result is calculated and shown |
| **Exceptions:** | Will be handled and logic will be tested so it is sound |
| **Priority:** | 5 - Medium |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/PlayerStands.png) |

## Player Wins 
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | |
| **Goal in Context:** | When the player's hand is closer to 21 than the dealer's without busting, they win their wagered amount and have it added to their total money |
| **Preconditions:** | The dealer has completed their turn and user has a valid winning hand |
| **Trigger:** | Win conditions are met after both user and dealer have played (player's hand is higher than dealer's) |
| **Scenario:** | User beats the dealer > winnings are added to user’s balance > win animation or message shown |
| **Exceptions:** | Edge cases like ties or dealer busts may change behavior but are handled |
| **Priority:** | 3 - Low |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/PlayerWins.png) |

## Player Loses
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | |
| **Goal in Context:** | When the player busts or the dealer has a higher hand value without busting, the player's wagered chips are lost |
| **Preconditions:** | Game has progressed to the end and the user did not win |
| **Trigger:** | Loss conditions are met after both parties finish playing (player's hand exceeds 21 or is less than dealer's) |
| **Scenario:** | User loses > wagered chips are deducted from balance > loss message shown |
| **Exceptions:** | Edge cases like dealer hitting blackjack may cause instant loss but are handled |
| **Priority:** | 3 - Low |
| **Activity Diagram:** | ![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/PlayerLoses.png) |

# Use Case Diagram
![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/UseCaseDiagram.png)