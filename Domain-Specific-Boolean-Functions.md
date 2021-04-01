Similar to [Domain-Specific Functions (C's)](https://github.com/santiontanon/microrts/wiki/Domain-Specific-Functions---Basic-Commands), Domain-Specific Boolean Functions (B's) representing Boolean expressions can be defined as domain-specific Boolean functions (B's). B's return a Boolean value for a given state of the game. For example, terminal b1 could be a B that returns true if the agent is waiting to collect resources (because the access is blocked) and false otherwise.

Boolean Functions allow composing If evaluations. In short, you will use these boolean functions to complete the structure:
### IF (``<boolean>``)

There are two types of booleans, one is focused on Allies units and another focused on Enemies units.

* [Allies](Allies)
  * [Have Quantity of Units by Type](Have-Quantity-of-Units-by-Type)
  * [Have Quantity of Units Harvesting](Have-Quantity-of-Units-Harvesting)
  * [Have Units Strongest](Have-Units-Strongest)
  * [Have Units in Enemy Range](Have-Units-in-Enemy-Range)
  * [Have Units To Distant To Enemy](Have-Units-To-Distant-To-Enemy)
  * [Have Quantity of Units Attacking](Have-Quantity-of-Units-Attacking)
  * [Is Player In Position](Is-Player-In-Position)
* [Enemies](Enemies)
  * [Have Quantity of Enemies by Type](Have-Quantity-of-Enemies-by-Type)
  * [Have Enemies Strongest](Have-Enemies-Strongest)
  * [Have Enemies in Units Range](Have-Enemies-in-Units-Range)