# **Project Description**

The project that we created was a game of Blackjack, written in Verilog and programmed on the DE1-SoC FPGA board. To play our game the player can input their bet amount as a binary value using the switches on the board, and make decisions using the buttons. The player and dealer cards are displayed on a monitor through the VGA output. 

Our game uses one deck of cards that is shuffled at the start of each hand. The value of the player and dealers hand is determined by adding the value of each card in their hand:

* Cards 2 through 10 are worth the number on the card. 
* Jacks, Queens, and Kings are each worth 10.
* An Ace can be worth either 1 or 11, whichever is better for the hand. It counts as 11 as long as that does not push the hand total over 21. If counting the Ace as 11 would cause a bust, it counts as 1 instead. Because of this the value of an Ace value can change as more cards are added to the hand.

The player competes against a virtual dealer, trying to get their hand closer to 21 than the dealer without going over, which is called a bust. The player places a bet before each round, then presses the deal button, which gives the player and the dealer two cards each, with one of the dealer's cards hidden. After the initial deal the player can choose to hit, stand, or double:

* Hit: Gives the player another card, If the hand is still under 21 the player can choose to hit or stand again
* Stand: Ends the players turn, and passes the decision to the dealer
* Double: Gives the player exactly one more card and takes a second bet equal to the original bet. This option is only allowed after the initial deal when the player only has 2 cards.

After the player's turn ends, the dealer's hidden card gets revealed. The dealer then automatically hits or stands depending on the value of the dealer's hand. The dealer will hit when their hand value is less than 17, and stand when their hand value is 17 or greater. There are different payout scenarios depending on the player and dealer values:

* Bust: the player goes over 21 and loses their bet.
* Push: the player and dealer have the same hand values, the player receives their bet back.
* Dealer Wins: When the value of the dealer's hand is less than or equal to 21 and greater than the player's hand. The player loses their bet.
* Player Wins: When the value of the player's hand is less than or equal to 21 and greater than the dealer's hand, or the dealer busts. The player receives double their bet (their original bet back plus an equal amount in winnings).
* BlackJack: When the player gets a 21 from the first two cards, the player receives 2.5 times their bet (their original bet back plus 1.5 times their bet in winnings).

The game keeps track of the player's balance across each round and displays the result of each round on the screen. The player starts with a balance of $200, and can choose any amount to bet as long as it's above 0 and less than or equal to their balance. The game will not let the player start if the bet is zero and prompts the player to place a bet first. If the player tries to bet more than they have, the game will prompt them that their bet exceeds their balance. The game continues until the player is done or they run out of money.



# **Design Description**

The design of our game is split into several sections that each handle a different part of the game: 

* blackjack_game.v : The top level module. 
* game_core.v : Holds the game logic. 
* Deck.v : Creates the deck of cards. 
* shuffler.v : Shuffles the cards.
* blackjack_controller.v : 
* blackjack_render.v : 

Below is a detailed explanation of each module.

## blackjack_game.v

This is the top level module that connects the design to the DE1-SoC pins. Such as the clock, keys, switches, seven segment displays, LEDs, and the VGA output. It is also responsible for instantiating all of the sub modules to create the full design. Its jobs are:

* Instantiation: The main function of this module is wiring game_core.v, blackjack_controller.v, and blackjack_render.v together, so that each module can work with each other.
* Button handling: Each button is turned into a single clock pulse by remembering the previous value of the key and detecting the moment it goes from not pressed to pressed. This ensures that holding a button down only counts as a single press.
* Pixel Clock: The board has a 50 MHz clock and the 640 x 480 VGA display needs a clock of about 25 MHz, so a 25MHz clock is created here. This works by toggling pixel_clk on and off on the rising edge of the 50MHz clock, meaning two clock cycles from the 50 MHz clock are needed to create one clock cycle on the 25MHz clock.
* Segment Displays and LEDs: The hand values of the player and dealer, along with the game result code are shown on the seven segment displays. The LEDs show if the deck is built and shuffled, and which state the game_core finite state machine is in. This was useful for debugging, noting the dealer hand value and result code was commeted out in the final version of the game because the player should not know the value of both of the dealers cards before making a decision.

## game_core.v

This is the module that holds all of the game logic. All of the blackjack rules are in here, and it was built as a finite state machine with 16 states. Below explains what each state does and where it goes next:

| State        | What It Does                                                                                                                                                                                    | Next State                                                                                                                                                                                            |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Start        | Waits for the player to start the round. It keeps reading the bet from the switches, so the bet can still be changed.                                                                           | Shuffle -  When the player sets a bet ( not 0 and not more than the bank) and presses KEY[2]. If the bet is 0 or too big, it stays in start and shows a warning message on the screen                 |
| Shuffle      | Locks in the bet, resets everything from the last round, and starts the shuffler                                                                                                                | Shuffle_Wait (automatic)                                                                                                                                                                              |
| Shuffle_Wait | Waits while the shuffler module randomizes the deck. When it finishes the deal pointer goes back to the top of the deck.                                                                        | Deal_C (automatic), once the shuffle is finished.                                                                                                                                                     |
| Deal_C       | Deals the opening 4 cards, one every 0.4 seconds. The first and third cards go to the player, and the second and fourth cards go to the dealer. The bet is taken out of the bank in this state. | Stays here until 4 cards are dealt, then (automatic): goes to PUSH if both players have 21, BLACKJACK if only the player has 21, DEALER_WIN if only the dealer has 21, and DECISION if nobody has 21. |
| Decision     | The players turn, waits here for a button press.                                                                                                                                                |                                                                                                                                                                                                       |
| Hit          |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Double       |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Dealer_Dec   |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Dealer_Hit   |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Win_Chk      |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| BlackJack    |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Bust         |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Player_Win   |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Dealer_Win   |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Push         |                                                                                                                                                                                                 |                                                                                                                                                                                                       |
| Play_Again   |                                                                                                                                                                                                 |                                                                                                                                                                                                       |


## Deck.v

## shuffler.v

## blackjack_controller.v

## blackjack_render.v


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