This command is responsible for build structures as Base and Barracks. The build has the following representation:
### build(`<type>`,`<quantity>`,`<direction>`)
The option **Type** defines if you want to build a Base or a Barrack. The command will try to build how many structures the quantity parameter defines, considering how many resources your player has. The option direction is considered based on the position of the worker that will be selected to perform the action. The picture below shows one worker building a Barrack in the **UP** direction.

![Build Work](https://github.com/rubensolv/Datasets/blob/6e3b7ba92db86c4afb21a4188d110e81276cd6be/images/build_2.png)