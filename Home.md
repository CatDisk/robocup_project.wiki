
**Project proposal Robocup Wintersemester 2021**


Group: Simon Thomes and Dominic Schialer


**Subject:** Behavior


**Formulation:**


Refinement of the state machine that dictates a robot’s behaviour to allow for weighted transitions to other states, allowing for a ‘preferred’ playstyle.


**State of the art:**


In the current state of the art, robots are assigned roles by the game controller (i.e. the role of the striker). The striker’s behaviour is then determined by a hierarchical state machine as described in the available documentation. The game controller can then change the role of the robot based on the information of the game it receives from them. The effectiveness of the team and cooperation between agents therefore solely relies on the ability of the game controller to make ‘good’ decisions on imperfect information about the state of the game.

**Approach: **

We want to use a state machine to determine the behavior. This state machine will apply weighted transitions to allow the players to serve a multirole purpose, but with clear rules such as attacking or defending. This will split up the decision making between the game controller and the players, thus giving each individual player more freedom and allowing the controller to make more abstract decisions like ‘attack’ or ‘defend’. To test and refine the weights we want to create a team viewer. The team viewer will be a 2D representation of the soccer field and serve as an abstraction to the simulation run in Simspark. This will allow us to quickly iterate over many possible versions of the state machine, even letting one state machine compete against the other to determine the effectiveness of each new iteration. The players and game controllers will know the location of the ball, goals and of every other player, to avoid pitfalls like faulty image recognition or data transmission during the refinement of the player’s behaviour.
Possibilities for simulation

    As long as the game controller receives enough information to make ‘good’ decisions, it will be of no difference if the match is run in our team viewer, Simspark or the real world. When run in Simspark our team viewer will be able to log data about the match and replay it to allow for analysis or even apply machine learning methods.



