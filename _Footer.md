# **Project Description**

The Project that we created was a game of blackjack, written in verilog and programmed on the DE1-SoC FPGA board. To play our game the player can input their bet amount as a binary value using the switches on the board, and make decisions using the buttons. The player and dealer cards are displayed using the VGA output on a monitor. 

Our game uses one deck of cards that is shuffled at the start of each hand. The value of the player and dealers hand is determined by adding the value of each card in their hand. Cards 2 through 10 have a value equal to the number on the card. Jacks, Queens, and Kings all have a value of 10. And an ace can have a value of either a 1 or 11. To determine if the ace is a 1 or 11

The player competes against a virtual dealer, trying to get their hand closer to 21 than the dealer without going over, which is called a bust. The player places a bet before each round, then presses the deal button, which gives the player and the dealer two cards each, with one of the dealer's cards hidden. After the initial deal the player can choose to hit, stand, or double:

* Hit: Gives the player another card, If the hand is still under 21 the player can choose to hit or stand again
* Stand: Ends the players turn, and passes the decision to the dealer
* Double: Gives the player exactly one more cared and takes a second bet equal to the original bet. This option is only allowed after the initial deal when the player only has 2 cards.

After the players turn ends, the dealers hidden card gets revealed. The dealer then automaticaly hits or stands depending on the value of the dealers hand. The dealer will hit when their hand value is less than 17, and stand when their hand value is 17 or greater.

The game keeps track of the player's balance across each round and displays the result of each round on the screen. The player starts with a balance of $200, and can choose any amount to bet as long as its above 0 and less than their balance. The game will not let the player start if the bet is zero and prompts the player to place a bet first. If the player tries to bet more than they have the game will prompt them that their bet exceeds their balance. The game continues until the player is done or they run out of money.


# **Design Description**

the design description

## Deck.v

## shuffler.v

## game_core.v

## blackjack_controller.v

## blackjack_render.v

## blackjack_game.v

# Project **Picutres**

## Start Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Start_Screen.png)

## Player Decision Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Player_Decision.png)

## Dealer Win Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Dealer_win.png)

## Push Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Push.png)

## Player Win Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Player_win.png)

## Player Bust Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/player_bust.png)

## BlackJack Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/Blackjack.png)

## Bet Exceeds Your Balance Screen

![Start Screen](https://github.com/ZackMiller17/ECE287-BlackJack-Project/blob/main/images/overbet.png)