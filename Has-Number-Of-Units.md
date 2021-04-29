This boolean is responsible by evaluate if a quantity of units exists in-game.

## Stand-alone application

This method returns true if the player controls `<number>` or more units of the `<type>`; returns false otherwise. 
**HasNumberOfUnits** can be interpreted (composed) as:
### HasNumberOfUnits(`<type>`,`<number>`)

## Used in a Loop ([For](https://github.com/santiontanon/microrts/wiki/Loop-Command))

**HasNumberOfUnits** can appear inside of a loop/if structure, however, the command can't receive a unit as a parameter, which means that this boolean will be used always as the stand-alone way.

***
### In code (how to creat one)
`CommandDSL ast_example = new CommandDSL("build(Base,1,Down)");`
### By translate method
`ast_example.translate()` --> print in Java console--> `build(Base,1,Down)`
### By friendly translate method
`ast_example.friendly_translate()` --> print in Java console--> `build(Base,1,Down)`
### By formated Structured DSL Tree Pre-Order Print method
`BuilderDSLTreeSingleton.formatedStructuredDSLTreePreOrderPrint((iNodeDSLTree) ast_example);` --> print in Java console--> `c->build(Base,1,Down)`