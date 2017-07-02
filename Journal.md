# Project Journal

Date: 5/6/17

Setup of the project on GitHub and beginning to formulate my approach. I think a classic [game loop](http://gameprogrammingpatterns.com/game-loop.html) will be in order as I can then treat the entire Wumpus World as a simulator. User input could be the operator or the AI Adventurer using a variety of learning algorithms.  

RunIsTrue = True;   
`double lastTime = getCurrentTime();`   
`While (RunIsTrue) {`   
   `   double elapsed = current - lastTime;  `   
   `   GatherOperatorInput();  `   
   `   UpdateWorldState()`   
   `   GatherAgentActions();  `   
   `   UpdateWorldState()  `   
   `   Render()`   
   `   lastTime = current;  `   
   `   ThrottleFrameRates(elapsed);  `   
`}`  

  
Date: 6/6/17  

Fleshed out the work breakdown structure and work packages along with a simple one scenario use case. It is a simple project but I find it enjoyable to put in place appropriate levels of project management. Small projects, small managament. Last night I looked at some game engines to help with the presentation and found a nice simple tutorial that I will use. It is based on native java window and graphics rendering so I will not have to over invest in learning a dedicated game engine framework. Keeping it simple.  
I also tried configuring my ide to work with Github nicely, that took far longer than I expected. I don't program professionally anymore and so am more than rusty in this area. To get the maven structure generated from the archetype so it worked with the existing content was easy once I figured out how to do it, as always. Anyway all done now. 

Date: 8/6/17  
Worked on the main simulator engine. Very basic, just create a simple class to hold the simulator. All it does is open a window.

Date: 9/6/17  
Renumbered the [work packages](https://github.com/rburgmann/WumpusWorld/wiki/Work-Packages) so the numbers reflect the [WBS](https://github.com/rburgmann/WumpusWorld/wiki/Work-Breakdown-Structure) hierarchy. Would like to include diagrams within the wiki but have not yet worked out how to do that. I began researching diagramming for github, there appears to be many tools available that will do it, or something like it. Again with open source and freeware tools the quality varies enormously. I've contacted one vendor that appears to have a product that supports the markdown language and specifically mentions atlassians confluence as a supported platform. We shall see. The key is to be able to easily embed the diagrams into a web page. My ideal would then be able to hyperlink from nodes to further content.
Deleted sprints from the plan as this project is too small to bother tracking sprints. It has only one developer, and I work on it in my spare time. Project governance must be set at a level where it provides values and customised for each project. In a micro project like this tracking sprints provides no value and is therefore dropped. 
 
Date: 10/6/17  
A bit of fun today learning how to code graphics within a window and intercept event listeners in Java. Originally I thought I would have to intercept the mouse events so I would know if the experimenter resized the GUI of the simulator. After an hour or so learning how to write an event listener I moved on to actually drawing the 4 x 4 grid on a graphic panel. It was during this time I learned I didn't actually need the event listener code at all as the paint method behaviour was all I needed. Well part of the fun is learning new things.   
Coding the grid was a little bit of a mind twist as I came to grips with the coordinate system used. Not being familiar with writing user interfaces in Java I made a few mistakes when getting the size of the container, I was using the frame rather than the panel and couldn't understand why the lines were not even, nor why the margins were not working properly. Once i understood I was using the size information from the holding object (the JFrame) and that I should have used the JPanel it worked perfectly and logically as I had been expecting it should have all along.   
I've always found that the GUI takes far more time and energy than the functional code, it was that way on mainframes and COBOL, it was that way on Assembler on PC's, it was the same on web applications with html output and it is the same here.
Built a simple wire frame model using Powerpoint and exported it as pdf and jpeg then tried to embed it within the work package description for the rendering engine. The pdf approach was no good as it would not render on the browser but the jpeg version worked just fine. So I can use Powerpoint or some other tool that is easy or convenient to throw together images that can be incorporated within the wiki by using the graphic link.   

Date 11/6/17  
A big day working on the [world state data model](https://github.com/rburgmann/WumpusWorld/wiki/W2101-Data-Model:-World-State). Being a good object oriented developer (joke) it will also take care of some state transitions and initialization. My work packages are far different from the sterile style you may have seen elsewhere. This is partly because I'm using a more narrative style of documenting the problem and because I think we need to get away from pompous language often found in government documents or official specifications. Too often people think they need to use the most complex language in official documents either they believe that is the correct form to take or they are trying to show off how clever they are. Both reasons are wrong headed. The purpose of writing is communications. For years the NSW treasury has been pushing internally for everyone to use plain and clear English language in all documents and they are absolutely on the right track. This is a natural fit for my style as well.  I'm wondering how many hours I've spent on this and will spend on it before it's finished? I'm not going to keep time sheets, more work for no reward other than idle curiosity. I can get the elapsed time from github commits. I may keep a simple spreadsheet to track the approximate hours spent. I also spent some time trying unsuccessfully to get the javadoc utility to run as part of my build cycle, eventually gave up as I found an intellij command to do it on demand. Publishing the javadoc output to the github repository has been partially successful. It writes it to the repository but does not serve the html pages as if it was a web server. I'm sure there is a way to get it published like the wiki entries and may have a look on the web for how to do that but if not I'll leave it and focus on the code.  

Date 12/06/17  
Added some initialization and set up methods to the world state class. Decided I would keep a bit of a time sheet just to see how much time I put into this. It may prove useful, or may not. Updated the journal of course. Found some instructions on how to get github to host my javadoc files. I'm sure I tried this last night and it didn't work. Oh well, it worked this morning and I've got the [javadoc being served from Github pages](https://rburgmann.github.io/WumpusWorld/). Still not perfect, I've got two copies of the javadoc files, but that will do for today. I pay for the space I use on Github so I don't feel bad about not being perfect. 

Date 13/06/17   
Spent a few hours getting the rest of the entities within the world of the Wumpus displayed properly, the pits, breezes, gold, glitter and walls. Lots of little problems that just took time to work out. Like most software problems, the little problems just need time to tinker and explore. I'd done enough methods and classes for the Adventurer and Wumpus to feel comfortable creating a general method to do the work rather than specific ones per each entity type. I could have spent days on a white board designing this through, but it would not have been as much fun. In the end you just have to do these things twice. The first time is to work out how, the second time to implement what you learnt.   

Date 14/06/17   
A tough day today. Just initializing the visited array and built the Adventurer agent. It implements random movement and update the GUI on a 500 millisecond delay. Enough for today. Bad day.  

Date 15/06/17  
Define the work package for the reporting data model. Initial focus will be on supporting the benchmark experiment. The data model for this will likely be sufficient for all subsequent experiments with few changes.  

Date 18/06/17  
Integrated the property files into the code base. Creating the basic load and save was trivial but replacing my init logic to take into account the possible presence of these files took a bit longer. I introduced a few defects into the code which took a while to sort out. Along the way I cleaned the methods up, getting rid of entity specific initialization and replaced them with general methods that could work with any entity in the game world.  
Next step is to write a log file of the experiments so I can get some base line data using random movement. Once that is done I can start building the code for the Q learner.   
The amount of effort for the simulator is over kill but I may re-use it for other projects. Besides, a nice graphical example of Q learning gold seeking Wumpus avoiding adventurers are rare. This will make a nice contribution to the sum of human knowledge when I'm finished. Hopefully others will find it helpful when first learning about these techniques.   

Date 20/06/17   
After 50 hours all up I've now got the simulator running and logging experimental data with some basic analysis of performance for the baseline case of choosing a random action. I now have a solid foundation to move onto the next stage and build a re-enforcement learner for the Adventurer.  

Date 1/7/17   
Six days and over 31 hours of work just to implement the q learning algorithm correctly. Wrote a lot of code only to realize I was on the wrong path and the only thing to do was to delete dozens of lines of code and start again. In the end the code was very simple and I had over engineered the solution on the first attempt, then added more complexity to 'fix' what was a significant flaw in the design of my implementation. This was a case of throwing 'good money after bad' I finally accepted that the right thing to do was throw away what I had written and start again based on what I had learnt during the first attempt. This is called learning. It makes me think how often in life we go down a path that turns out not to be the right one. Deciding on how much time, energy and resources to 'fix' it before abandoning it and striking out fresh is always tricky.  
Well the algorithm is implemented and I've learnt a great deal from the exercise. I've run some simple experiments exploring the impact of different settings for gamma, ranging from 0.1, 0.5 and 0.9. There are several refinements I would like to put in, for example, it is not taking into account all the available information around breezes and scents. Also how the world state is defined and thus limited to the location of the Adventurer. Also I've just used a single fixed setup for the grid so far. My first attempt at having the world randomly change had it changing too fast for the algorithm to work with. There is definitely a limit to how much change can occur before the environment is just noise and no signal for the algorithm (and I suspect any algorithm) to learn from.  
Looking at it now it is such a simple algorithm and places few limits on what it can be applied too. The use of a neural network for more realistic (and therefor more complex) problems is obvious. The state space can multiply exponentially so we need to summarize the states and limit the amount of memory and lookup time. For the Wumpus world the time to search the stored states is negligible as is the storage requirements but as the phase space grows space and time costs would grow to be the most significant part of the learning and performing effort. With a neural network, you still need to spend a lot of time learning, but once you have, then using the network to perform its job is a fixed cost. The mirroring of real life biology with an 'offline' learning mode aka sleep and how we build networks is probably not a coincidence.  

Addendum: Added breeze and stench detection and a small penalty, this broke the algorithm in the test grid as it could not escape being boxed in. Only when I added a reward for exploring new locations did it finally overcome its 'fear' of breezes and stenches. 

Date 2/7/17   
Added a basic menu with placeholders for File, Edit and Run. Discovered that by default Java swing does not support modern high dots per inch displays, which explains why the help system for intelij is such a rubbish small font. I have to manually set the font size to get it big enough to be readable on a modern laptop.  
According to my time sheet I've put in just over 80 hours into this project. It is important to track time and effort in every project as too often we have to make estimates with too little data to back it up. I feel like I could easily put in another 20 hours just updating the javadoc entries and refactoring the code. Maybe another 15 hours getting the menus to work, including the edit function which will have a complex popup menu. I think another 10 hours getting the reporting a bit more advanced and then maybe 40 hours writing up some basic observations on its behavior. So all up another 80 to 100 hours work required to get it where I originally wanted it to be. That is another month to a month and a half elapsed time to complete. The question now is do I want to do that. 
I feel I've learnt enough from this exercise to start on my next project which was to use this technique for a real application.  So I can complete this and delay the start of the other project by two months or I could start the other project, dividing my time and take four months to complete this project and halve the progress on the new project.  
I think I will start the other project by instead of rushing ahead I'll spend a bit more time upfront with the design. So an 80/20 split with 80% completing this while 20% is spent incubating the new project.   
There are a lot of tutorials on q learning publicly available but I don't think there is anything exactly like this. I would like by the end of it to leave behind some very clear code and demonstrator for others to follow and play with.  
Of course there is still the question of the many projects on my backlog which one do I kick off next... mmmmm



