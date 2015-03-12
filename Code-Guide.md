# Class Organization

After checking out the project, you'll have 3 folders: 
 * src: the Java source code
 * maps: some maps that you can use, feel free to crete your own maps
 * lib: the java libraries needed to run the game

The source code is organized in 5 packages:
 * *rts*: contains the classes that implement the game (units, actions, game state, loading and saving games to disk, etc.).
 * *ai*: contains all the built-in AIs that come with microRTS.
 * *util*: some auxiliary classes.
 * *gui*: visualization classes to visualize game states and game replays (traces). It also contains a few classes to let humans play the game.
 * *tests*: example code of how to use microRTS. Includes a class called *Experimenter* that can be used to run systematic experiments, comparing different AIs in a collection of maps.

If you are new to microRTS and want to use it for your research, I recommend checking the tests/GameVisualSimulationTest.java, that loads a map, creates two AIs, and runs a complete game simulation with them. So, it illustrates the whole process of how to run a game, how to control the game speed, etc.

Also, if you want to try to play the game yourself, you can run the tests/PlayGameWithMouseTest.java, that loads a map, and runs a game where a human (controlling the game with mouse) plays player 0, and a random AI plays player 1. See instructions in the "gui/MouseController.java" class for how to play the game with mouse.


# Game State

The game state is stored via 3 main classes:

  * *GameState*: this is the main class that stores the full game state. The game state consists of 4 parts:
    * A time stamp: how many cycles have passed since the beginning of the game.
    * The PhysicalGameState: the map configuration and the units currently in the game.
    * Action assignments: this is a list of the actions currently assigned to each of the units in the game that are controlled by players.
    * Unit type table: since microRTS allows for the definition of custom types of units, a game state contains the unit definition table.
  * *PhysicalGameState*: this class contains the terrain (width and height of the map, and which cells have walls), and a list of units currently in the game. 
  * *PartiallyObservableGameState*: this class extends GameState, and can be used to create a version of the game state that only contains the information that can be seen by a given player in a partially observable game. See the POGameVisualSimulationTest class for an example of how to use it to run a partially observable game. The main idea is to maintain a single GameState instance, but before asking each of the AIs for actions, we create an instance of this class, that contains the game state from the point of view of each player, and that's the game state that is given to the AI.


# AI

As can be seen in the GameDefinition page, the action set of microRTS is very low level (for example, units have to move cell by cell, rather than using path-finding, as in standard RTS games). If you want to create an AI at a higher level of abstraction, the package "ai/abstraction" provides such abstraction by defining the actions: Move, Attack, Harvest and Train, with the standard behavior that these actions have in games like Wargus or Starcraft (you need to provide an algorithm for path-finding, in the package "ai/abstraction/pathfinding" you will find two implementations you can use: A* and greedy search).

Three example AIs are provided that use this level of abstraction (LightRush, RangedRush and WorkerRush). These AIs implement a Light unit rush, a Ranged unit rush and a Worker unit rush respectively. 

Many AI techniques (such as game tree search techniques) require an evaluation function. The package "ai/evaluation" provides some simple evaluation functions that you can use. In particular *SimpleEvaluationFunction* is the most simple and fast one. *EvaluationFunctionWithActions* is a more elaborated one that takes into account more factors, and *EvaluationFunctionForwarding* is even more elaborate and takes into account the effect of the actions currently under execution for performing the game state assessment. All of them return a float number that is positive if the game state is good for the "max" player, and negative if the game state is good for the "min" player.

Other packages inside of the ai package include:
 * rtminimax: a real-time variant of the standard minimax-alphabeta search. It includes multiple versions. *RTMinimax* simply explore the search tree up to a predefined depth, *IDRTMinimax* uses iterative deepening to explore the search tree as deep as possible with the given amount of time, and *IDContinuingRTMinimax* exploits the fact that the game is deterministic in order to better exploit the available time. Finally, *IDContinuingRTMinimaxRandomized* is a modified version of *IDContinuingRTMinimax* that incorporates the randomized alpha-beta idea (see "Heuristic search applied to abstract combat games" by Kovarsky and Buro, 2005) to better handle the fact that microRTS allows for simultaneous actions.
 * montecarlo: a collection of algorithms based on Monte Carlo sampling. Basically, these algorithms run a number of random games starting from each possible move, in order to determine the best next move. More details to follow.
 * mcts: a collection of variants of Monte Carlo Tree Search, such as UCT. More details in the ArtificialIntelligence page..