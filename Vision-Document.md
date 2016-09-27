### 1. Executive Summary

This document was compiled in response to a request from the project owner seeking a development into a real game. The project team has a meeting with the client to gathering their requirements for the new game. Once all the requirements have been determined, the project team will map out a plan following with the cost and funding for the whole project. Moreover, other project details such as resourcing and communication plan, budget constrains, escalation procedures and governance strategy will also be included. Last but not least, a list of potential risks will also be identified in order to prevent or get it of them out of the game.  

###2. Problem: The business problem that is being addressed and the value to your organization of doing so. 

After the meeting between the project team with the client, the problem has been addressed. The client struggling to keep their child at one place while they can do other stuff. Their kids are too active, which can be hurt by doing something wrong or disturb their parent (the client). The project team figured out how to get rid of this problem. By developing a simple game, the project team believes that it can fully solve the problem of the client. 
 
###3. Initial architecture: High-level technical architecture being followed, and, if appropriate, any alternatives considered and why they weren’t chosen.

A simple game similar to Space Invaders game on PC or laptop. The game will have infinite mode, which player can kill the bosses and continue to higher speed/difficult in the same round. Player will control a spaceship moving left and right at the bottom of the screen by pressing the Left arrow or Right arrow on the keyboard. There are aliens on the top of the screen and player clicks the left mouse, allows the spaceship to shoot the aliens. For each alien killed, 1 point will be added to the total score on the top left corner. The killed aliens have the chance to drop items which can upgrade the power of the spaceship. These items will drop down horizontal and player can get these items by simply control the spaceship to get to them. After 3 mini-rounds of shooting the aliens, player will face off against the boss in the fourth round. If success, player can continue to get higher score. If fail, player can be respawned wherever they are at for up to 3 times. Each time will cost one heart, which will be displayed on the top left corner, below the score. After 3 attempts and still not success, the game is over and player have to play it again. A screen will display “Game Over” announcement following with the scoreboard and the “Try again” button. 

The main interface of the game will have black background; the spaceship will be white and different colors for the aliens to make the game more colorful. The size of the spaceship and the aliens will be similar, but the boss will be bigger. The score will be white color and the lives of the spaceship will be displayed as red heart symbol multiply whatever the lives left, for example: ♥ x 3. 

###4. Scope/initial requirements: A summary of the scope, potentially including a list of the major stakeholder goals to be addressed. A scope overview diagram is often useful, such as a use case diagram or a business process diagram. 

The initial requirements are to create a functioning game that is akin to the wants and needs of the users. This does not mean creating a game that loads fast, as this is a non-functional requirement. It was also not touched on the engine or products used to create this game, so the game's choice of engine will not be be necessary. However, the stakeholder does want the game the be like the classic game of 'Space Invaders', with a twist on the original style of the game. This means there must be an implementation of the required game mode, Unlimited Mode, a constant game in which enemies slowly descend from the top of the screen until the player is overcome. Furthermore, the in-game assets such as the enemies and barricades that your ship can hide behind must resemble some similarity to the original game, but with a modern, updated look. Finally, for competitive play, there needs to be access to high scores, as well as easy to understand rules and non violent gameplay, so that all ages can enjoy this game.  

###5. Cost estimation & Funding strategy:The estimated cost of the project, presented as a range, and an indication of the funding approach for the project. 

The estimated cost of the project is broken down into 2 parts; the hiring of employees and the running cost of software and hardware. Given an approximation of 7 weeks initial development time, and assuming constant employment of all 3 current employees, the hiring cost is between $4900 and $7350 per person, to a total between $14,700 and $22,050. The running costs would be anything between $1000 and $1500 for software purchase, $215 to $325 for electricity and $65 to $80 for water. Office space is not factored into the cost for the first year as we can work remotely. This can be added in a renewed estimation at the end of the initial development time, gauging market interest in the idea before further investment.

Overall, this comes to a total range between **$15,980** and **$23,955**, or **$5326** and **$7,985** per person.

###6. Release plan: The project schedule showing number of iterations, their durations, and expected release dates. May use a high-level Gantt chart. 

- Idea prototype within 1 month
    - User feedback and revamp for initial development submission within 2 months
- Alpha version within 4 months
    - Idea revision within 5 months
- Beta version within 7 months
    - Playtest #1 within 8 months
    - Any bug fixing discovered within 9 months
    - Playtest #2 within 10 months
- Version 1.0 within 11 months
- First batch of bug fixes within 12 months

###7. Risks
**Critical Project Risks**
- Development Strategy
    - pre-production prototyping
    - quality assurance
    - testing
- Schedule and Budget
    - failure to keep the original schedule and budget due to poor productivity
- Inadequate Specification
- Fun Factor
    - There a risk that the user might find the game not as they expected

Feedback: What is development strategy???

###8. Assumptions
- It is assumed that the user can read numbers
- It is assumed that the user is fully aware of the rules of the game
- It is assumed that any combination of the plays can result a clear end state (Win or Lose)

###9. Software development process
- Currently the state of the project indicates the Requirement Analysis specifying the functional capabilities needed in the game. Implementation, Integration and Development will soon be deployed.

###10. Other project details (where applicable): 
  1. team makeup (resourcing plan): 
       Project Owner		Minh
	Team Leader		Benedict
	Team Members		Lachlan, Heejoo
  2. communication plans
	Using Facebook and Slack for team communication
	Using emails and Skype for communication to stakeholders and other important figures.
  3. escalation procedures
	This may include: Keeping calm within stressful situations, deciding the importance of extensions and extra features within a limited time space, and the ordering of importance within the functional requirements, if such an event occurs that limits the functionality of the program. 
