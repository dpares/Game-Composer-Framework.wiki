# Developer's guide

In order to use the Game Composer Framework, your game must be defined as a series of **phases** and **steps**. 

Each phase represents a different stage of the game. For example, *Battleship* could be seen as a game with two phases: setting up the fleet and trying to take down the other player's. At the beginning of a phase the server can initiate actions (for example, dealing additional community cards in a *Texas Hold'Em* game), and then there will be a round of turns until a certain condition is fulfilled.

On the other hand, a player's turn is divided into a number of steps, and after each one of them every player receives an update on the game's current state. Each phase's turns can have a different number of steps and carry out different actions.

Code-wise, you must only create three objects: A Node.js module that defines server-side behavior, and two Android classes that extend *ComposerGameActivity* (a game's main Activity) and *ComposerPlayer* (a class that represents and modifies a player's state), respectively.

## Game controller (server-side)

This Node.js module should be located in its own folder, inside *orchestratorjs/resources/actions*, alongside with any other additional game-specific objects. Its path must be given to *ComposerApp*, the framework's Orchestrator.js App, so the main action (*ComposerGame*) can find it.

The module is actually formed by two different objects: **config** and **Game**. **config** is a JSON object with the following fields:

* **initData**: A JSON object that contains initialization information needed by the game's ComposerPlayer. At the very least, it must include the fields *activity_class* and *activity_player*, which represent the game's ComposerGameActivity and ComposerPlayer paths, respectively.
* **phases**: The game's number of phases.
* **steps**: An integer array that contains the number of steps which each phase's turns are divided into.  

**Game** is a JavaScript object whose prototype defines a number of methods and objects that will be called from the *ComposerGame* action during runtime. Since JavaScript doesn't allow the use of interfaces or abstract classes, **it's extremely important to create an object with this exact prototype** (plus any auxiliary functions and variables):

* **commonData**: A JSON object which represents the state of the game's common elements.
* **newRound(players)**: Called at the start of a new round. Initializes common data and any additional variables needed.
* **countAvailablePlayers(players)**: Returns the number of players that *can move* in their next turn. For example, in *Texas Hold'Em* a player won't be able to move if he has *folded* or has bet all his chips already.
* **nextPlayer(index,players)**: Returns the index of the next player in *players* after *index* that can move. *index* can be any value between -1 and *players.length* (including both). *players* must be treated as an circular array. This method must be consistent with the definition of *countAvailablePlayers()*.
* **phaseSetUp(currentPhase,players)**: Called at the beginning of phase number *currentPhase*. Allows to modify the game's state from the server, or do any other kind of phase initialization.
* **phaseEnd(currentPhase,players)**: Returns a boolean value that will be *true* only if phase number *currentPhase* has ended.
* **updateCommonData(commonData)**: Called after every step in order to update the controller's *commonData* object.
* **computeResults(players)**: Stores the current round's winners in a local variable. This data will be used later by the *declareWinners()* function. 
* **declareWinners(players)**: Returns an integer array with the indexes of the current round's winners.
* **isActive(player)**: Returns a boolean value that shows whether *players* is still active following a round's end or not.
* **exceptionHandler(players,device,exception_value)**: Modifies the game's current state in order to handle a disconnection (or any other kind of error). At the very least, it has to return an updated *players*, without the *player* whose device stub is equal to *device*.

## ComposerGameActivity (client-side)

An abstract class that must be extended by the game's main Activity. Most of its methods are already implemented, and shouldn't be modified since they deal with disconnection handling, profile management, and other topics (if you *need* to extend those methods, you should call the original ones with *super*).

It has three *protected* variables:

* **player**: A *ComposerPlayer* which represents the user's player. It has to be consistent with *playersList*.
* **playersList**: A list of *ComposerPlayers* which stores every player's current state. It should be updated during every *update()* call.
* **instance**: A reference to the main Activity's instance. It must be initialized during the *onCreate()* call.

The following methods *must* be defined by your Activity class:

* **onCreate(savedInstanceBundle)**: Any Android Activity needs to implement this method. You must make a call to *ComposerGameActivity*'s definition with *super*, which will call *newGame()*.
* **getCommonDataJSON()**: Returns a *JSONObject* that represent the game's common data. It must be consistent with the game controller's definition.
* **update(players,commonData)**: Called from the *ComposerGame* action in order to send clients the game's current state, so they can update the UI. *players* is a *JSONArray* with each player's state, and *commonData* is a *JSONObject* that represents the game's common data. You should also check whether a player has left the game in order to update the interface accordingly.
* **startStep(phase,step)**: Starts the step number *step* of the phase number *phase*. Normally, it simply unlocks part of the interface in order to allow the player to do something in their turn, as well as hide any elements that show other players' actions.
* **showResults(winners,players,commonData)**: Called from the *ComposerGame* action in order to send clients the current round's list of winners (as a *JSONArray* of the winners' names). *players* and *commonData* are as defined in *update()*.
* **newRound()**: Called at the start of every round in order to initialize data. At the very least, it should call *ComposerPlayer.newRound()*.
* **announceWinner(players,winner)*: Called form the *ComposerGameAction* in order to send clients the current game's winner, as an index of the *players JSONArray*.
* **newGame(initData)*: Called at the start of every game in order to initialize data. It should call the default implementation with *super*.

**onBackPressed(), onPause() and onResume()** also have a default implementation, where client disconnection from the current game is handled, so you should call them with *super* if you need to use them.

## ComposerCapability (client-side)

This class **should not be modified**, unless you want to add additional functionality. However, it has some methods that must be called from your *CompserGameActivity*:

* **endOfTurn(sendAllPlayersData,additionalStep)**: Called from the game's Activity in order to let the *ComposerGame* action know that the player has finished a step. *sendAllPlayersData* should only be *false* if the player's actions don't modify any other player's state. On the other hand, *additionalStep* should only be *true* if the player requires an additional step. 
* **endOfTurn()**: Equal to *endofTurn(false,false).
* **leaveGame()**: Sends a *disconnect* event to the server.

## ComposerPlayer (client-side)

An abstract class which should be extended by the class that represents and modifies a player's state. It has four *protected* attributes:

* **name**: A *String* which represents the player's name, as defined in the app's Profile Settings.
* **avatar**: A *String* which represents the player's avatar, as defined in the app's Profile Settings.
* **active**: A *boolean* value which represents whether the player is active or not. 
* **currentState**: An *Enum* that implements the *State* interface (which is empty). It represents the player's current status in the game. For example, in *Texas Hold'Em*, a player's status can be *DEFAULT*, *DEALER*, *FOLDED*, *ALL_IN*, etc. If you use this value in the server's game controller, it is recommended to create an object with the exact same status names and numeric values, in order to reduce confusion.

The following methods *must* be defined by the your player class:

* **ComposerPlayer(initData,name,avatar,spectate)**: Class constructor. *initData* is a *JSONObject* with any data needed by the player, whereas *name*, *avatar* have the same meaning that the class attributes, and *spectate* is the opposite of *active*. A default implementation obtains *name*, *avatar* and *spectate* values from the app's Preferences, so you should call it with *super*.
* **ComposerPlayer(player)**: Class constructor. *player* is a *JSONObject* which represents a player's state.
* **getJSON()**: Returns a *JSONObject* that represents the player's state.
* **newRound()**: Called at the start of every round in order to initialize data.

There's also a default implementation of *equals()*, which considers that two *ComposerPlayers* are the same if their names and avatars are the same. You may want to redefine this method, since this implementation could be troubling when multiple players haven't modified the default values of the Player Profile settings.