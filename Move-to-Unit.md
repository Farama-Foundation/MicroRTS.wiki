Move to Unit is a simple command that sends a specific type of unit to move in direction of another unit (objective). However, the objective is defined as informing if the target is an enemy or an ally and which policy (see [Policies](https://github.com/santiontanon/microrts/wiki/Attack)) will be used in the guidance process. The textual structure can be defined as:

### moveToUnit(`<Type>`,`<Target>`,`<Behaviour (policy)>`)

In short, you select one Type to define which kind of units will be considered by the command and if these units will move in the direction of an ally or an enemy. Defined these 2 parameters, you need to select the behavior. This last parameter will guide the units, dynamically, following the instruction provided by the behavior policy. 