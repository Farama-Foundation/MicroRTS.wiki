The Train is a simple command applied over Bases and Barracks that your player controls. He assigns a free structure to produce `<Quantity>` units of `<Type>`. The newly produced units appear on the `<Direction>` of the structure The command follows the textual structure below:

### train(`<Type>`,`<Quantity>`,`<Direction>`)

Probably you are asking yourself: "Do I not need to select which structure will be responsible by train the units?"
To simplify the strategy the command select which structure is available to perform the action considering the type of units that you want to train. If you define **Type** equal to **Worker**, **Train** will select a **Base** to train your units. If you have more than one structure able to perform your strategy, the command will work with it and allocate tasks for different structures. 

The parameter **Direction** can be selected as the four basic directions (Right, Left, Up, and Down) and a special option called EnemyDir, or Enemy Direction, EnemyDir indicate the structure to train units prioritizing the direction in that the enemy is placed. The picture below shows a Base finishing the training of workers in the UP direction.

![Train](https://github.com/rubensolv/Datasets/blob/6e3b7ba92db86c4afb21a4188d110e81276cd6be/images/train_2.png)