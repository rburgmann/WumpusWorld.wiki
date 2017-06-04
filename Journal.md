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

  
