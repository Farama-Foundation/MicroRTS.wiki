Harvest is a simple command that sends a number of units to collect resources. The textual structure of this command is:

###  harvest(`<quantity>`)

Harvest is an action that only is performed by the Workers. To simplify the command, it only asks how many workers you want to use in the process to collect resources. By default, the workers will harvest from the closest collection point.

When one worker gets the resource from a collection point, it reduces the number of resources available in the collection point, as the pictures below illustrate. The total quantity of resources, that a player owns, is updated after the workers deliver the resource in a Base.

![](https://github.com/rubensolv/Datasets/blob/6e3b7ba92db86c4afb21a4188d110e81276cd6be/images/harv_2.png) ![](https://github.com/rubensolv/Datasets/blob/6e3b7ba92db86c4afb21a4188d110e81276cd6be/images/harv_3.png)