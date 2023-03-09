# Features
* F1: Detect when the game is finished
    * When the following conditions are true, the game is finished:
        * Only one player has not been eliminated from the game
* F2: Display the name / identifier of the player whose current turn it is
* F3: Detect when a player should be eliminated from the game
    * When the following conditions are true, the player is eliminated:
        * The player draws an “Exploding Kitten” card
        * The player does not have a “Defuse” card in their hand
* F4: Support the effects of multiple kinds of cards when a player plays them
* F5: Coordinate a game with up to 10 participants
* F6: Allow players to choose one of two actions “play” or “pass” and enforce rules accordingly
* F7: Detect when a player’s turn is over
    * When the following conditions are true, the player’s turn is over
        * The player plays an “Attack” card and the opposing player does not retaliate
        * The player plays a "Skip" card and the opposing player does not retaliate
        * The player draws a card from the stack
* F8: Allow players to perform “retaliatory” actions (actions that are performed in response to cards which attempt to cause adverse effects to the player)
* F9: Display Users in the order they were entered

# Software Requirements
## Game Characters/Cards
The software shall support the usage of the following cards:
* Defuse cards: The player who gets this card can use it when getting the Exploding Kitten card to avoid dying once, then put that Exploding Kitten card back to anywhere on the Draw Pile.
* Attack cards: The player who gets this card can use it in its round to skip (i.e. end without drawing) his/her own turn and force the next player to take double turns that he/she takes.
* See The Future card: The player who gets this card can use it in its round to privately preview the top 3 cards from the draw pile once but doesn’t change anything.
* Nope cards: The player who gets this card can use it in anyone else’s round to stop any action (except for an Exploding Kitten or a Defuse Card). The player who was played a “Nope card” can also use a Nope card to negate that effect.
* Full Shuffle cards: The player who gets this card can use it in its round to shuffle the whole Draw Pile thoroughly.
* Exploding Kitten card: The player who gets this card must show it immediately. Unless the player uses the Defuse Card, he/she is out!
* Skip cards: The player who gets this card can immediately end his/her turn without drawing a card. This effect only cancels out 1 turn if an Attack Card is taking place.
* Alter the Future card: The player who gets this card can use it in its round to privately preview the top 3 cards from the draw pile once, privately rearrange the order of them and put them back.
* Draw from the Bottom card: The player who gets this card can end the turn by drawing the bottom card from the Draw Pile.
* Favor cards: The player who gets this card can use it in his/her turn to force any other player to give him/her 1 card the player chooses to give from their hands.
* Feral Cat cards: The player who gets this card can use it as any cat card.
* Cat cards: Single Cat Card is powerless on its own. But they will have special combos when having 2 or more matching Cat Cards.

## Use Cases
### UC1: Start Game
**Basic Flow:**

1. User selects the “Start Game” button
2. System prompts the user to enter the number of players
3. User inputs the number of participants in the game
4. System prompts the user to enter the names of the player
5. User inputs the names of each player
6. System displays the game UI prompting the player whose turn is first to perform an action

**Alternate Flow:**

Step 3: User inputs an invalid number of participants 
1. System displays an error stating that the number of players entered was invalid
2. User acknowledges the error
3. Return to step 2 of Basic Flow

**Exceptions:**

Any step: User selects to quit the game
1. System ends and its window closes.

**Precondition:**

User has loaded the application and is on the application’s starting screen

**Postcondition:**

The system is displaying the initial state of the game.

### UC2: Perform a Turn
**Basic Flow:**
1. User selects a card from his ‘hand’
2. System perform the functionality of the selected card
3. User draws a card, ending his turn.
4. System obscures information related to the user’s hand
5. System prompts user to pass the device to the next player

**Alternate Flow:**

Step 1: User draws a card, choosing to pass his turn.
1. Resume basic flow at step 3

Step 1: User has no cards in their hand
1. System prompts the user to draw a card from the stack
2. Resume basic flow at step 3

Step 2: Another user (User 2) retaliates against the current user’s action
1. System  Displays a screen notifying that an attack is happening
2. User passes device to User 2
3. User 2 selects the option to continue
4. System displays User 2’s hand
5. User 2 chooses to play a ‘Nope ‘ Card
6. System displays a screen prompting the user to pass the device back to User 1
7. User 1 selects the option to continue. 
8. Return to Step 3 of the Basic Flow

Step 3: User draws an exploding kitten and has a diffuse card
1. System displays that the user has drawn an exploding kitten
2. System prompts the user to use a Diffuse card in their hand
3. User selects to play their Diffuse card
4. System prompts the user to move the Exploding Kitten card to any position in the stack
5. User selects a position to move the Exploding Kitten to
6. Resume basic flow at step 4

**Exceptions:**

Step 3: User draws an exploding kitten and doesnt have a diffuse card
1. System displays that the user has drawn an exploding kitten, losing the game
2. User acknowledges that they have lost the game
3. System prompts the User to pass the device to the next player

**Precondition:**

It is the user’s turn, the user has not performed any actions yet (i.e. another player’s turn has just ended OR the game just begins).

**Postcondition:**

The user remains as a participant of the game, and their turn is now over.