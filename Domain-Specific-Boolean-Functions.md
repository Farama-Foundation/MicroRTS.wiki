Similar to [Domain-Specific Functions (C's)](https://github.com/santiontanon/microrts/wiki/Domain-Specific-Functions---Basic-Commands), Domain-Specific Boolean Functions (B's) representing Boolean expressions can be defined as domain-specific Boolean functions (B's). B's return a Boolean value for a given state of the game. For example, terminal b1 could be a B that returns true if the agent is waiting to collect resources (because the access is blocked) and false otherwise.

Boolean Functions allow composing If evaluations. In short, you will use these boolean functions to complete the structure:
### IF (``<boolean>``)

There are two types of booleans, one is focused on Allies units and another focused on Enemies units.

* [Ally Units](Ally-Units)
      * [HasNumberOfUnits](HasNumberOfUnits)
      * [HasNumberOfWorkersHarvesting](HasNumberOfWorkersHarvesting)
      * [HasUnitThatKillsInOneAttack](HasUnitThatKillsInOneAttack)
      * [HasUnitInOpponentRange](HasUnitInOpponentRange)
      * [HasUnitWithinDistanceFromOpponent](HasUnitWithinDistanceFromOpponent)
      * [HasNumberOfUnitsAttacking](HasNumberOfUnitsAttacking)
      * [IsPlayerBaseInPosition](IsPlayerBaseInPosition)
  * [Enemy Units](Enemy-Units)
      * [OpponentHasNumberOfUnits](OpponentHasNumberOfUnits)
      * [OpponentHasUnitThatKillsInOneAttack](OpponentHasUnitThatKillsInOneAttack)
      * [OpponentHasUnitInPlayerRange](OpponentHasUnitInPlayerRange)