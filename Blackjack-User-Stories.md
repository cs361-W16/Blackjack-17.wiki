# Blackjack User Stories

## User Story #1 (Hit)
### Card: 
"As a user, I want to hit for another card, so that I can increase my current value of my hand"
### Conversation:
As long at the user has a hand under the value under 21, the user will be able to select the hit button on their turn as many times wanted.
### Confirmation:
To verify that the hit button functionality has successfully dealt another card for the user, we can check that the player has an additional card of their current hand.

## User Story #2 (Stay)
### Card: 
"As a user, I want to stay during my turn, so that I can hold the current value of hand without busting"
### Conversation:
As long as the user did not bust, they will be able to select the stay button to hold their current value of their hand of their turn.
### Confirmation:
To verify that the stay button functionality has successfully allowed the user to hold with their current hand, we can check that the player's turn has successfully ended with the same value held, and that the game has switched to the dealer's turn of the play.

## User Story #3 (Fold)
[The Assignment 4 description described that this fold functionally will cause the user to lose their entire money bet, whereas when asking a TA, the player will lose only half of their bet, then receive back the other half of their bet, according to a Google search, and the player's turn will end, which is what we will be implementing for this assignment]
### Card: 
"As a user, I want to fold on my turn, so that I can give up and stop gambling with my current hand and receive half of bet back rather than risking the chance of losing my entire bet"
### Conversation:
Anything during the user's turn without busting after the hand has been dealt, the user will be able to select the fold button to forfeit their hand including half of their money bet, and then receiving back the other half of that bet.
### Confirmation:
To verify that the fold button functionality has successfully allowed to the user to end their turn and receive back half of their bet, we can check that the play has been switched to the dealer's turn, that the player's turn has ended, and that the player received half of their money bet back in their account.

## User Story #4 (Double Down)
### Card: 
"As a user, I want to double down during my turn, so that I can increase my current bet twice as much"
### Conversation:
As long the user has not decided to hit, stay, or fold on their turn after initially receiving their cards after initially betting, the user will be able to decide if they would want to double down on their turn, increasing their bet twice as much as they continue to play with their current hand.
### Confirmation:
To verify that the double down button functionality has successfully allowed the user to increase their bet by twice the amount for their play, we can check that the players hand has the double amount of their bet of their hand after selecting the double down button.

## User Story #5 (Split)
### Card: 
"As a user, I want to split my hand, so that I can play with two hands during a single turn"
### Conversation:
When the user has two of the same value cards when their hand has been initially dealt, the user will be able to select the split button if wanted, that will then split their current hand, creating another equal value hand/bet on their turn.
### Confirmation:
To verify that the split button functionality has successfully allowed the user to play with two different hands during their turn, we can check that the player has two separate bets during their current turn with a single card each containing the same value.