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

## Buy Upgrades
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** | Purchase click enhancers and items that earn cookies when the user is not clicking passively |
| **Preconditions:** | User has enough cookies in order to purchase the item |
| **Trigger:** | User clicks on item icon in the shop |
| **Scenario:** | User clicks on icon > has enough cookies > upgrade enhances stats |
| **Exceptions:** | When the user doesn't have enough cookies |
| **Priority:** | 5 - Medium |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/PurchaseUpgrade.png) |

## Scale Cost of Upgrades With Quantity Owned
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | Behind Scenes |
| **Secondary Actor:** | |
| **Goal in Context:** | As items are purchased, the shop needs to reflect an increase in item cost to the user's browser |
| **Preconditions:** |  |
| **Trigger:** | Item is purchased from the store |
| **Scenario:** | Item is purchased such as click enhancer, then increase cost to buy next one |
| **Exceptions:** | Errors could arrive but will be caught |
| **Priority:** | 5 - Medium |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/IncreasePrice.png) |

## Persistent Save of Game Data
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** | Save the user's cookies, and upgrades for when they close the tab |
| **Preconditions:** | User has information to store and save (ie not just starting the game) |
| **Trigger:** | Every few seconds to avoid data loss from termination |
| **Scenario:** | User data is saved every second, and when the user closes their tab a file is stored locally with that information |
| **Exceptions:** | Errors could arrive but will be caught |
| **Priority:** | 3 - Low |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/SaveGame.png) |

## Load Previous Game Data on Startup
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** | When the user is loading into a game the system checks for a file that contains previous gameplay information. If found load in the cookies they had and what upgrades |
| **Preconditions:** | Saved file on the computer exists |
| **Trigger:** | User loads into a new game |
| **Scenario:** | User opens the tab and all their information from a previous session is already there |
| **Exceptions:** |  |
| **Priority:** | 3 - Low |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/LoadGame.png) |

## Offline Progress Calculation
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | Behind Scenes |
| **Secondary Actor:** | |
| **Goal in Context:** | While the user doesn't have the browser open the game should appear to be making cookies passively |
| **Preconditions:** | User has saved file that exists |
| **Trigger:** | User opens application for first time after time offline |
| **Scenario:** | User comes back to game > data loaded in > cookies earned idle are shown and added to balance |
| **Exceptions:** |  |
| **Priority:** | 2 - Low |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/CalcTimeAway.png) |

## Developer Controls
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | Dev |
| **Secondary Actor:** | |
| **Goal in Context:** | Add an infinite amount of cookies to the dev's inventory so that they can test out purchasing of items freely and fix bugs |
| **Preconditions:** | Nothing |
| **Trigger:** | User presses dev button |
| **Scenario:** | Dev working on game presses dev button > given many cookies > can experiment with gameplay |
| **Exceptions:** | Data from dev session doesn't save or else that'd be unfair |
| **Priority:** | 8 - High |
| **Activity Diagram:** | ![](https://github.com/abearz8/cookie-clicker/blob/main/Wiki-Images/DevControls.png) |

# Use Case Diagram
![](https://github.com/abearz8/blackjack/blob/main/Wiki-Images/UseCaseDiagram.png)