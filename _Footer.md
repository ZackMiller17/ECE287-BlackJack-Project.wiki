# **Project Description **

The Project that we created was a game of blackjack, written in verilog and programmed on the DE1-SoC FPGA board. To play our game the player can input their bet amount as a binary value using the switches on the board, and make decisions using the buttons. The player and dealer cards are displayed using the VGA output on a monitor. 

The player competes against a virtual dealer, trying to get their hand closer to 21 than the dealer without going over, which is called a bust. The player places a bet before each round, then presses the deal button, which gives the player and the dealer two cards each, with one of the dealer's cards hidden. After the initial deal the player can choose to hit, stand, or double:

* Hit: Gives the player another card, If the hand is still under 21 the player can choose to hit or stand again
* Stand: Ends the players turn, and passes the decision to the dealer
* Double: Gives the player exactly one more cared and takes a second bet equal to the original bet. This option is only allowed after the initial deal when the player only has 2 cards.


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