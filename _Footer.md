# **Project Description**

The project that we created was a game of Blackjack, written in Verilog and programmed on the DE1-SoC FPGA board. To play our game the player can input their bet amount as a binary value using the switches on the board, and make decisions using the buttons. The player and dealer cards are displayed on a monitor through the VGA output. 

Our game uses one deck of cards that is shuffled at the start of each hand. The value of the player and dealers hand is determined by adding the value of each card in their hand:

* Cards 2 through 10 are worth the number on the card. 
* Jacks, Queens, and Kings are each worth 10.
* An Ace can be worth either 1 or 11, whichever is better for the hand. It counts as 11 as long as that does not push the hand total over 21. If counting the Ace as 11 would cause a bust, it counts as 1 instead. Because of this the value of an Ace value can change as more cards are added to the hand.

The player competes against a virtual dealer, trying to get their hand closer to 21 than the dealer without going over. The player places a bet before each round, then presses the deal button, which gives the player and the dealer two cards each, with one of the dealer's cards hidden. After the initial deal the player can choose to hit, stand, or double:

* Hit: Gives the player another card, If the hand is still under 21 the player can choose to hit or stand again
* Stand: Ends the players turn, and passes the decision to the dealer
* Double: Gives the player exactly one more card and takes a second bet equal to the original bet. This option is only allowed after the initial deal when the player only has 2 cards.

After the player's turn ends, the dealer's hidden card gets revealed. The dealer then automatically hits or stands depending on the value of the dealer's hand. The dealer will hit when their hand value is less than 17, and stand when their hand value is 17 or greater. There are different payout scenarios depending on the player and dealer values:

* Bust: When the player goes over 21 and loses their bet.
* Push: When the player and dealer have the same hand values, the player receives their bet back.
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

# blackjack_game.v

This is the top level module that connects the design to the DE1-SoC pins. Such as the clock, keys, switches, seven segment displays, LEDs, and the VGA output. It is also responsible for instantiating all of the sub modules to create the full design. Its jobs are:

* Instantiation: The main function of this module is wiring game_core.v, blackjack_controller.v, and blackjack_render.v together, so that each module can work with each other.
* Button handling: Each button is turned into a single clock pulse by remembering the previous value of the key and detecting the moment it goes from not pressed to pressed. This ensures that holding a button down only counts as a single press.
* Pixel Clock: The board has a 50 MHz clock and the 640 x 480 VGA display needs a clock of about 25 MHz, so a 25MHz clock is created here. This works by toggling pixel_clk on and off on the rising edge of the 50MHz clock, meaning two clock cycles from the 50 MHz clock are needed to create one clock cycle on the 25MHz clock.
* Segment Displays and LEDs: The hand values of the player and dealer, along with the game result code are shown on the seven segment displays. The LEDs show if the deck is built and shuffled, and which state the game_core finite state machine is in. This was useful for debugging, noting the dealer hand value and result code was commented out in the final version of the game because the player should not know the value of both of the dealers cards before making a decision.


# game_core.v

This is the module that holds all of the game logic. All of the blackjack rules are in here, and it was built as a finite state machine with 16 states. The deck and shuffler are instantiated inside of this module, game_core.v is the only module that uses them.

### Controls Used:
| Input | What it Does / Represents |
|---|---|
| SW[9:0]  | The bet amount, entered as a binary number |
| KEY[0] | Reset. Sends the game back to start and sets the bank back to $200 |
| KEY[1] | Double |
| KEY[2] | Deal (to start a new round) and Stand (during the players turn) |
| KEY[3] | Hit |


### State Table:
The table below explains what each state does and where it goes next, in the next state column it explains what the user needs to input in order to move to the next state, or if no input is required it is indicated with (automatic):

| State | What It Does | Next State |
|---|---|---|
| Start | Waits for the player to start the round. It keeps reading the bet from the switches, so the bet can still be changed. | SHUFFLE -  When the player sets a bet (not 0 and not more than the bank) and presses KEY[2] (deal). If the bet is 0 or too big, it stays in start and shows a warning message on the screen |
| Shuffle | Locks in the bet, resets everything from the last round, and starts the shuffler | SHUFFLE_WAIT (automatic) |
| Shuffle_Wait | Waits while the shuffler module randomizes the deck. When it finishes the deal pointer goes back to the top of the deck. | DEAL_C (automatic), once the shuffle is finished. |
| Deal_C | Deals the opening 4 cards, one every 0.4 seconds. The first and third cards go to the player, and the second and fourth cards go to the dealer. The bet is taken out of the bank in this state. | Stays here until 4 cards are dealt, then (automatic): goes to PUSH if both players have 21, BLACKJACK if only the player has 21, DEALER_WIN if only the dealer has 21, and DECISION if nobody has 21. |
| Decision | The players turn, waits here for a button press. | HIT if the player presses KEY[3] (hit). DEALER_DEC if the player presses KEY[2] (stand). DOUBLE if the player presses KEY[1] (double) but only if the player has exactly 2 cards and enough money in the bank, otherwise nothing happens. |
| Hit | Gives the player one more card and updates their hand total. | (automatic) BUST if the total is over 21. DEALER_DEC if their new total is exactly 21 (stands automatically since their total cannot be improved). DECISION if their hand total is still under 21. |
| Double | Takes a second bet equal to the original bet from the bank and gives the player exactly one more card. | (automatic) Bust if the total is over 21. DEALER_DEC otherwise (player cannot hit more after a double) |
| Dealer_Dec | The hidden card is now revealed on the screen, then dealer decides what to do (hit if their total is under 17 and stand if their total is 17 or greater). | (automatic) DEALER_HIT if the dealers total is under 17. WIN_CHK if the dealers total is 17 or greater |
| Dealer_Hit | Waits for the 0.4 second delay, then gives the dealer one more card and updates their hand total | (automatic) DEALER_DEC so the dealer checks their new total and can hit again if allowed. |
| Win_Chk | Compares the players and dealers hands. Does not change anything, it just picks the next state. | (automatic) PLAYER_WIN if the dealer busts or the players total is higher than the dealers. DEALER_WIN if the dealers total is higher. PUSH if the totals are equal |
| BlackJack | Sets the result code to 1 and pays the player 2.5 times their bet | PLAY_AGAIN (automatic) |
| Bust | Sets the result code to 5. Does not change anything since the bet was already taken out of the bank at the start of the round. | PLAY_AGAIN (automatic) |
| Player_Win | Sets the result code to 2 and pays the player 2 times their bet( 4 times their bet if the player doubled). | PLAY_AGAIN (automatic) |
| Dealer_Win | Sets the result code to 3. Does not change anything since the bet was already taken out of the bank at the start of the round. | PLAY_AGAIN (automatic) |
| Push | Sets the result code to 4. Gives the player their bet back (2 times the bet if the player doubled).  | PLAY_AGAIN (automatic) |
| Play_Again | The result of the game is shown on the screen, unlocks the bet so the player can pick a new one. | SHUFFLE , when the player sets a bet (not 0 and not more than the bank) and presses KEY[2] (deal). if the bank is at 0 no bet is allowed, so the player needs to press KEY[0] to reset the game. |

### How a Cards Value is Found:
Each card is a 6 bit number, {suit, rank} (see Deck.v). game_core.v only looks at the rank of each card which is the lower 4 bits.
* Ranks 2 through 9 are worth thier rank number
* Ranks 10 through 13 (10, Jack, Queen, King) are all worth 10
* An Ace has rank 1 so it is worth one point initially, but is flagged as an ace and added to a counter that counts the number of aces in each hand so that the game can later decide if it should be worth 1 or 11 points.
* The suits are ignored because they do not change the value of the card, they are only used by blackjack_render.v to draw the card.

### How The Value of a hand gets determined:
Each time a card is dealt the value of the card gets added to a register called p_sum or d_sum, which is the sum of each card rank with an ace always counting as 1. The real value of the hand is assigned as player_val or dealer_val which can change depending if an ace should count as a 1 or 11.

An Ace is the only card that can be worth two different amounts so it is handled differently from the rest of the cards. When an Ace is dealt it is added to the hand's sum as 1 and the hand's Ace count goes up by 1. The game then finds the real value of the hand with the rule: if the hand has at least one Ace and the sum is less than 12, 10 is added to the hand value, which makes one Ace count as 11. Otherwise the hand value is equal to the sum, which makes an ace count as 1.

This rule is checked again every time a card is added, so an Ace that was counting as 11 automaticaly goes back to 1 if a card that was drawn later would make the hand bust.

### How The Cards Get Dealt:
Cards are always dealt from the top of the shuffled deck one at a time. The deal_ptr (Deal Pointer) register keeps track of the position of the next card.  It is always set back to zero when a shuffle finishes and goes up one at a time each time a card is dealt so no cards are ever dealt twice in the same round.

The opening deal happens in the DEAL_C state, with a 0.4 second delay between each card appearing on the screen. A counter called c_in_play keeps track of how many cards have been dealt which decides who gets the next card. On the initial deal the player always gets the first and third card, and the dealer gets the second and fourth card. The deal delay is only for aesthetics so that all of the cards dont appear on the screen at the same time and it looks like the cards are getting dealt.

Each time a card is dealt its value is added to that hands sum and the whole card (suit and rank) are added to the hands array for the blackjack_render.v to draw.

### How The Deck Gets Shuffled:
The shuffler is started by the signal shuf_start which is only high when the game is in the SHUFFLE state, and is assigned as shuf_start = (S == SHUFFLE);. This acts as the start pulse for the shuffler. At this time a register called shuffling is set to 1 to indicate that the shuffler is working so the game sits in SHUFFLE_WAIT until the shuffler sends back a done pulse. When that happens shuffling is set back to zero and the deal pointer is set back to the top of the deck.

### Money System: 
The player starts with $200 in the bank. The bet is read from the switches while the game is waiting in the START and PLAY_AGAIN states, and is locked in once the game reaches the SHUFFLE STATE, so moving the switches during a round does nothing. The locked bet is taken out of the bank when the cards are initialy dealt, after the round ends the winnings are added back to the bank depending on the result of the game.

### Other Details:
* Deal Delay: A counter called deal_counter waits 0.4 seconds (20,000,000 cycles of the 50 MHz clock) between each dealt card. It counts clock cycles and is set back to 0 whenever the game is not dealing. When it reaches 19,999,999 it sends a deal_delay_done signal and starts counting again. Only the DEAL_C state and the DEALER_HIT state wait for this signal to create the dealing animation for the initial deal, and the drawing animation for the dealer.
* Hidden Card: game_core.v has a reveal output that stays low during the initial deal and the player's turn. blackjack_render.v uses this to draw the dealers second card face down, and the signal goes high when the players turn is over so the card can then be drawn face up.




# Deck.v

This module is the deck of cards. The deck is a memory with 52 spots (mem), one for each card. Each card is represented by a 6 bit number in the form {suit, rank}. The lower four bits represent the rank:
* 1 = Ace
* 2 to 10 = number cards
* 11 = Jack, 12 = Queen, 13 = King

The upper two bits represent the suit:
* 0 = Hearts
* 1 = Diamonds
* 2 = Spades
* 3 = Clubs

### Building The Deck:
After a reset the deck module fills the memory with all 52 cards in new deck order. When building the deck the suit value starts with a value of 0, the rank starts with a value 1 and is incremented up by 1 until it reaches 13. When the rank reaches a value of 13 it gets reset back to 1, and the suit value goes up by 1 and it repeats this process for all of the suits. When the deck reaches the 52nd card the deck.v module sets a output called ready to high, indicating that the deck is finished building.

### Swapping Card Positions:
The shuffler.v module tells the deck.v module to swap cards at two positions using swap_i, swap_j, and swap_en. This is how the deck gets shuffled, the deck does not decide how to shuffle, it only does the swap when it is told to.

### Reading The Cards:
To pick a card out of the deck there is an input called rd_idx that can be a number 0-51 that represents the position of each card in the deck. Then the deck.v module outputs the card at that position as rd_card.


# shuffler.v

This module is responsible for putting the deck in random order using the Fisher-Yates shuffle. It starts at the last position (51) and works down to position 1, and at each position it picks a random number from 0 to the current position and swaps the card at the current position with the card at the random position. The random numbers come from a 16 bit linear feedback shift register, where we use the lower 6 bits. Since 6 bits can make any number from 0 to 63 and we want a number from 0 to current position, a number that is too big is thrown away and the next value is tried, which keeps every position equally likely to be picked. To make a swap happen the shuffler sends a swap_i (the current position), swap_j (the random position), and swap_en to deck.v, where the actual swap happens.

# blackjack_controller.v

# blackjack_render.v


# Project **Pictures**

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