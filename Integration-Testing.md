Making sure each part of the software works together coherently as expected. This includes betting chips, dealing cards, hitting, standing, determining win/loss, updating balance, and resetting the game. Will be using full integration from the start, because system is small enough to not need to do modular integration.

| **Test 1** | **Play the game! i.e., Bet chips, play a round of Blackjack, hit and stand, win or lose, and go back to bet home screen** |
|--------|------|
| **Test Case Description:** | Ensure that all game features work together and communicate properly to produce a smooth and functional Blackjack experience as an integrated whole |
| **Test Steps:** | Open browser, place chip bets in the pot, click start to deal cards, click hit once or more, then stand, observe dealer behavior and round outcome, confirm that win or loss is reflected in the balance. Repeat over many rounds, then intentionally bet and try to lose all your money to see if reset notice pops up. |
| **Pre-Requisites:** | Pulled latest version of repository, navigate to project directory in shell, run "npm run dev", and open localhost |
| **Expected Results:** | Application is fully operational with all systems integrated and running without conflict |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | All game functionality worked smoothly — betting, dealing, hit/stand logic, dealer behavior, balance updates, and reset notification all operated as expected |
| **Remarks:** | Test passed successfully, Blackjack is fully functional |
