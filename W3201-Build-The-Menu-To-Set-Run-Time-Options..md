The menu bar for the Wumpus World Simulator is simple.  
* We need to be able to have it load an experimental setup.  
    So this would be via a custom properties file, so an open, save and edit options. As the information will be used directly by the properties loader I don't want to give them a simple editor to change the values and have to remember which values have what impacts. Therefor the edit function should open up a popup window where the choices are limited to only legal values and the key value pairs are managed by the software. When the program starts it will load the default properties file so I need it to reconfigure itself when a specific properties file representing an experiment is loaded. It might also be nice to store the file name  of last experimental property file loaded in the default properties file so it can be loaded automatically. Again this needs to be a configurable item because maybe I don't want the last experimental file to be loaded automatically.  
    ** File   
    *** Open  
    *** Save  
    *** Save As  
    *** Close (Without saving).  
    ** Edit (The current properties settings). Opens a popup.  
    ** Run. Runs the simulator.   



[Useful links:](https://github.com/rburgmann/WumpusWorld/wiki/Useful-Links)   
<https://docs.oracle.com/javase/tutorial/uiswing/components/menu.html>  
