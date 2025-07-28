Testing conducted to ensure functional requirements established in requirements gathering step are validated against the software that has been constructed.

| **Test Case 1** | **Testing "Add Chip to Pot" functional requirement** |
|----------------|------------------------------------------------------|
| **Test Case Description:** | Ensure that when a chip is clicked, and the user has enough money, a visual chip appears in the pot area and the wagered amount increases |
| **Test Steps:** | Launch app, click on an enabled chip, observe chip added to pot and wager value incremented, click again to remove and confirm value decrements |
| **Pre-Requisites:** | Open application in browser using "npm run dev" and have enough funds to wager |
| **Expected Results:** | Chip appears in pot and wager amount increases/decreases accordingly |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Chip interactions and wager updates functioned correctly and if all $1000 put into pot then every chip turns grey and is disabled signifying you can add no more to the bet |
| **Remarks:** | Test passed with no issues |

| **Test Case 2** | **Testing "Start Game" functional requirement** |
|----------------|--------------------------------------------------|
| **Test Case Description:** | Ensure that clicking the start button after placing a valid wager begins the game and deals cards |
| **Test Steps:** | Place chips in pot, click the "Start" button, confirm player and dealer are dealt two cards |
| **Pre-Requisites:** | Chips must be in pot and app running via "npm run dev" |
| **Expected Results:** | Cards are dealt and game round begins |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Game started correctly after placing wager and clicking start |
| **Remarks:** | Test passed with no issues |

| **Test Case 3** | **Testing "Player Hits" functional requirement** |
|----------------|--------------------------------------------------|
| **Test Case Description:** | Ensure that clicking "Hit" gives the user a new card and responds to the win or loss or neither |
| **Test Steps:** | Start game, click "Hit", observe new card added to hand, repeat until bust and try to get blackjack |
| **Pre-Requisites:** | Game round has started |
| **Expected Results:** | A new card is added and hand value updates, player busts if over 21 |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | "Hit" worked as expected and bust triggered properly |
| **Remarks:** | Test passed with no issues |

| **Test Case 4** | **Testing "Player Stands" functional requirement** |
|----------------|----------------------------------------------------|
| **Test Case Description:** | Ensure that clicking "Stand" ends user turn, reveals dealer card, and dealer plays out their hand |
| **Test Steps:** | Start game, click "Stand", watch dealer reveal card and play according to rules, verify game result shown |
| **Pre-Requisites:** | Game round has started |
| **Expected Results:** | Dealer completes hand and win or loss is shown |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Dealer logic and result calculation worked properly |
| **Remarks:** | Test passed with no issues |

| **Test Case 5** | **Testing "Player Wins" functional requirement** |
|----------------|----------------------------------------------------|
| **Test Case Description:** | Ensure that when player has a winning hand, the pot value is added to their balance |
| **Test Steps:** | Play game round where player wins, verify that pot amount is added to user's money and win message shown |
| **Pre-Requisites:** | Game round has started and win is achieved |
| **Expected Results:** | Winning results in increased money and appropriate UI feedback |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Winning correctly triggered money update and visual feedback |
| **Remarks:** | Test passed with no issues |

| **Test Case 6** | **Testing "Player Loses" functional requirement** |
|----------------|------------------------------------------------------|
| **Test Case Description:** | Ensure that when player busts or loses to dealer, wagered chips are removed from balance |
| **Test Steps:** | Play round where user loses (bust or lower hand), observe that wager is deducted and loss is shown |
| **Pre-Requisites:** | Game round has started |
| **Expected Results:** | Player loses wager and appropriate message or animation is shown |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Player loss resulted in proper deduction and feedback |
| **Remarks:** | Test passed with no issues |
