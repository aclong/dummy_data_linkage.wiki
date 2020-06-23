As each transaction records the machine it was made on, grouping the transactions together by machine tracks the movement of this machine throughout out the day. As the transaction also records the operator code and the route number, these transactions can also be grouped by these details (machines can be used on more than one bus route throughout the day).

Other than time, the other dimension of the data I use to organise the data is the fare stage. This is input by the driver on the ticket machine in order to generate the correct price for tickets. The fare stage moves up as the bus travels in one direction along a route (this will be called "out"), and down as it moves in the other ("in").
	 
This means that the fare stage, or change in fare stage can be used to work out the direction of travel of the machine, and therefore the bus it is on.

See below for a graph that shows the results for one machine. It shows the change in fare stage in the y axis and the transaction datetime in the other.

