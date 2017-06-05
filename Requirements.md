# User Stories

The operator launches the simulator via command line or clicking on an executable jar file. A window opens up which displays the 4 x 4 grid of Wumpus World. A menu is available to select options for the simulation run. Within the 4 x 4 grid will be representations of the things within the world such as the Adventurer, the Wumpus, Pits, Breezes, Stenches, Gold and Arrows. It would be desirable to have the option to both obscure those areas that the Adventurer has not yet seen in some simulations and to reveal them in others, think "Fog of War". 

## Reporting
The system should log statistics during it's operation in the form of a csv file that can be read and analysed using microsoft excel. Updates should write to a "New.log" file that is then closed and renamed "Cur.log" which the excel program will read every few seconds and update itself. This will hopefully reduce file contention.
- Write some new records to "New.Log".
- Delete "Prev.log".
- Rename "Cur.Log" to "Prev.Log".
- Rename "New.Log" to "Cur.Log".
