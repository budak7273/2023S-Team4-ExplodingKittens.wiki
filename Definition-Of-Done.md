# System
## Card Class
### equals(Object o): boolean
This method overrides equals(). Equality is defined by CardType, so all cards of identical types are equal.
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Object of differing class | False | |
| Card of differing CardType | False | |
| Card of same CardType | True | |
| this (same Card instance) | True | |

### hashCode(): int
This method overrides hashCode(). Cards of the same CardType have the same hash code.
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Attack Card | Cardinal of Attack CardType in enum class | |
| Card of differing CardType from Attack | Cardinal differing from that of the Attack Card | |

## User Class
### checkForSpecialEffectPotential(): Boolean
This method verifies if the hand contains multiple cards are all cat cards and can be used together for special effect(s).
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty Hand | False | |
|Null hand| Exception |Actually never happens based on our implementation| 
|Hand with One Card | False ||
|Hand with Two Different Cards | False ||
|Hand with Two Matching Cat Cards  | True ||
|Hand with Two Cat Cards Not Matching | False ||
|Hand with Three Matching Cat Cards  | True ||
|Hand with Max Cards, no Pairs| False ||
|Hand with Max Cards, one Pair| True || 
| Hand with Max Cards, two Pairs| True ||
| Hand with Max Cards, Max Pairs| True ||

### verifySpecialEffectForCardsSelected(List< Card > selected): Boolean
This method verifies if the selected cards in hand can be used together for special effect(s).
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty Hand with non-empty list | Exception | |
|Null list| Exception || 
|Hand with non-cat Cards, and list has index for it | False ||
|Hand with One Card, select two indexes | Exception ||
|Hand with Two Different Cards, select two of them | False ||
|Hand with Two Matching Cat Cards, select matching cards  | True ||
|Hand with Two Matching Cat Cards, select non-matching cards  | True ||
|Hand with Max Cards, one Pair, select matching cards| True || 
|Hand with Max Cards, one Pair, select non-matching cards| False || 
| Hand with Max Cards, one Triplet, select matching cards| True ||
| Hand with Max Cards, two Triplets, select non-matching cards| False ||
| Hand with Max Cards, Max Group of size 5, select matching cards| True || Optional until design changes
| Hand with Max Cards, Max Group of size 5, select non-matching cards| False || Optional until design changes

### checkCatPairMatch(Card card1, Card card2): Boolean
This method verifies if the a card in hand can be used for a steal effect.
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Two non-cat cards not match | False ||
|Two non-cat cards that match | False ||
|One cat card, one non-cat card | False ||
|One cat card, one non-cat card | False ||
|Two cat cards not the same type, and none is feral | False ||
|One feral, one non-feral cat card | True ||
|Two non-feral cat cards | True ||
|Two feral cards | True ||

## Setup Class
### createUsers(List<String>): Queue<User>
This method takes in a list of usernames and returns a queue of Users. Each user will have a name, a flag denoting their status (participating or eliminated), and a List of Cards representing their hand. The hand will be empty at creation, and another method will distribute cards to the players when needed. 

Definition of Done: 
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty List | Empty Queue| | 
|Null List | Exception | |
|List with one String | Exception| Not enough players| 
|List with two Strings | Queue with two Users| | 
|List with 10 Strings | Queue with 10 Users | 10 is the Max Possible players for this game |
|List with 11 Strings | Exception | Too many players!| 
|List with two duplicate Strings | Exception | Duplicate Names!| 

### createDrawDeck(File cardInfoFile): Deck
This method reads from the given file to generate a DrawDeck with an amount of Cards determined by the number of players in the game. Defuse Cards are added to the deck based on the number of players. Exploding Kittens are not included. Counts are based on the Exploding Kittens Party Pack. FULL_SIZE = 101.

Definition of Done: 
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Empty file | Exception | No card data given |
| File with one line | Exception | Not enough card data given |
| File with FULL_SIZE lines, numOfPlayers = 2 | Stack of 41 Non-Defuse Cards with 1 Defuse Card | |
| File with FULL_SIZE lines, numOfPlayers = 3 | Stack of 41 Non-Defuse Cards with 0 Defuse Cards | |
| File with FULL_SIZE lines, numOfPlayers = 4 | Stack of 60 Non-Defuse Cards with 3 Defuse Cards | |
| File with FULL_SIZE lines, numOfPlayers = 7 | Stack of 60 Non-Defuse Cards with 0 Defuse Cards | |
| File with FULL_SIZE lines, numOfPlayers = 8 | Stack of 101 Non-Defuse Cards with 2 Defuse Cards | |
| File with FULL_SIZE lines, numOfPlayers = 10 | Stack of 101 Non-Defuse Cards with 0 Defuse Cards | |
| File with one line, with said line containing invalid data | Exception | Cannot create Card from data |
| File with FULL_SIZE lines, with one line of invalid data | Exception | Cannot create Card from data |

### shuffleExplodingKittensInDeck(DrawDeck deck): void
This method adds Exploding Kittens into the given deck at random positions.

Definition of Done: 
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Non-empty Deck, numOfPlayers = i | Deck with (i - 1) Exploding Kitten Cards|  |

## DrawDeck class
### shuffle(): boolean
Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty Deck | Empty List, true | |
|Deck with one Card | Same Deck unchanged, true | |
|Deck with more than one Card | Deck with same elements in any order, true | |

### drawCard(User drawingUser): void
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Empty deck | Exception | |
| Deck with one Card | Empty deck | User's hand is altered |

### drawFromBottomForUser(User drawingUser): void
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Empty deck | Exception | |
| Deck with two Cards | Deck containing the top Card but not the bottom Card | User's hand is altered |

## GameState class
### transitionToNextTurn(): void
This method alters the order of its stored list of Users, resulting in the User whose current turn it is being at the most prioritized position in the list. However, if the GameState has a non-zero amount of extra turns left (a number incremented by the effects of Attack and Targeted Attack cards) then the order is unaltered and the amount of extra turns is decreased by one.

Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| One User in queue | Exception | Malformed queue (illegal number of players) |
| Two Users in queue (U1, U2), extraTurns = 0 | Same queue, but popped element goes to back of list (U2, U1) | |
| Two Users in queue (U1, U2), extraTurns = 1 | Same queue with exact order, extraTurns = 0 | |
| 10 Users in queue (U1, U2, ..., U10), extraTurns = 0 | Same queue, but popped element goes to back of list (U2, U3, ..., U10, U1) | |
| 10 Users in queue (U1, U2), extraTurns = 1 | Same queue with exact order, extraTurns = 0 | |
| 11 Users in queue | Exception | Malformed queue (illegal number of players) |

### tryToEndGame(): boolean
This method checks if the game has reached a winning state for any player (i.e. only one player is left). If a win state is reached, it will send a signal to the UI to handle ending the game. Otherwise, nothing happens.
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| 0 Users in queue | Exception | Malformed queue (win state is impossible) |
| 1 User in queue | True| Signal for UI to display end-of-game visuals should be sent |
| 10 User in queue | False | Aforementioned signal should not be sent |

### transitionToNextAlive(): void
This method alters the order of its stored list of Users, resulting in the User who is alive and whose current turn is being at the most prioritized position in the list.
Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| One User in queue | Exception | The only alive user wins. The game ends. |
| Three Users in the queue (U1, U2, U3), all alive | the same queue, but popped element goes to the back of list (U2, U3, U1) | |
| Three Users in the queue (U1, U2, U3), U1 is dead | The popped element doesn't add to the back of list (U2, U3) | |
| Three Users in the queue (U1, U2, U3), both U1 and U2 are dead | (U3) | |
| 10 Users in the queue (U1, U2, U3 ..., U10), U1, U2, and U4 are dead| (U3, U4 ..., U10) | This method doesn't eliminate all dead players in the queue immediately, but only till next alive. |

# Presentation
## GameBoard Class
### assignImages(List<Card> cards): List<Card>
This method takes in a list of cards and returns a list of cards with images attached. 
Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty List | Empty List |

### createGame(int numOfPlayers): void
This method creates the data instances that comprise the initial state of the game based on the number of players. This includes a list of users that contain a populated initial Deck, the draw Deck, and the (initially empty) discard Deck.

Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| 1 | Exception | Not enough players to create a game
| 2 | List of 2 players, non-empty instance of Deck representing draw pile, empty instance of Deck representing discard pile |
| 10 | List of 10 players, non-empty instance of Deck representing draw pile, empty instance of Deck representing discard pile |
| 11 | Exception | Cannot create a game with more than 10 players

### readUserInfo(): List<String> 
This method asks for the User to type in the list of their usernames.
Definition of Done:
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
|Empty Input | Exception| No Player's added!| 
|Null Input | Exception | NullPointerException|
|Input with one String | List with one username| | 
|Input with two Strings | List with 2 usernames| | 
|Input with 10 Strings | List with 10 usernames | 10 is the Max Possible players for this game |
|Input with 11 Strings | Exception | Too many players!| 

# Data Source
## CardCSVParser class
### generateListOfCards(boolean includePaw, boolean includeNoPaw): List<Card>
This method returns a list of Cards for other classes to use. If includePaw is true, the list includes Cards marked with a paw. If includeNoPaw is true, the list includes Cards not marked with a paw. Both parameters can be true, in which case the method returns a full list of Cards.
| Input | Output | Additional Notes|
|:------|:-------|:----------------|
| Empty input | Exception | Not enough cards | 
| Input with 119 cards | Exception | Not enough cards | 
| Input with 121 cards | Exception | Too many cards | 
| Input with 120 cards, data missing | Exception | Malformed CSV | 
| Input with 120 cards, invalid data | Exception | Malformed CSV | 
| includePaw = false, includeNoPaw = false | Empty list |  | 
| includePaw = true, includeNoPaw = false | List of Cards marked with a paw |  | 
| includePaw = false, includeNoPaw = true| List of Cards not marked with a paw |  | 
| includePaw = true, includeNoPaw = true| List of all Cards |  | 