# Project Vision

###1. Executive summary
The purpose of the Moon Lander Game is to build an application which combines two polar opposites, videogames and studying. Younger age groups often refuse to study especially in a class such as science where information and theories can be hard to grasp. By using games as a way to teach and inform students they can be more engaged, driven and even show signs of enthusiasm. This new product should persuade more interest in the subject and solve SciBooks' problems with dropping sales.

The game revolves around the player attempting to land their spaceship on various planets, arrow keys are used to try and negate the effects of gravity. When landing successfully you have to answer a question regarding one of the Apollo missions. If you are incorrect in your answer then your score is saved but you cannot continue, if you are correct you can continue on playing and adding to your score until you answer a question wrong. Your highest score is saved and displayed on the menu.  

By including this as an added bonus to every beginner textbook SciBook sells we can expect further rises in the beginner science book market share as there is nothing like this on the market, we predict that schools using competitor branded science textbooks will swap to SciBooks' even if it's for the sole purpose of the included game as an aid in learning and motivation for the subject.

###2. Problem: The business problem that is being addressed and the value to your organization of doing so. 
Less and less science books are being bought by the year, our profits are down and our shareholders are not happy. Our stocks are starting to become a liability in the market we need to come up with a solution to get back to how things once were.  Our research estimates that if nothing is done in an attempt to recover textbook sales the company will be at risk to bankruptcy .  

We have established our textbooks are still the best on the market and are priced lower than competition, our market share is at 83% and has not dropped but actually increased. We have determined that there must be due to a lack of interest in the subject,  from investigation of our sales we can see that the only textbook with unaffected sales are first year textbooks. We can tell students that continue in science are still buying our textbook as there are no changes in market share. We need a way to get students more interested in science while also offering something the competition doesn’t have to boost profits and keep our investors happy. 

We want a game that can encourage learning for kids in 6th grade, games have been shown to provide a different perspective for kids and so we would like to use that to our advantage. If you can create a solution that proves to be effective we would be happy to talk about large quantities of company stock and possibly futures job openings in a new IT division as a thank you.  


  

From Scibooks

###3. Initial architecture
Our game, Moon Lander, will be developed as a standalone desktop application for Windows using C#. The IDE is yet to be determined as there are advantages and disadvantages for using Visual Studio when compared with Xamarin.

The game itself will be a simplistic take on the classic lunar lander arcade game and the many spinoffs from this. Players will be required to pilot a lunar lander using thrusters and with limited fuel, avoiding obstacles, ultimately to touch down on a landing platform on the moon surface. The scientific questions will be asked only is the lander lands. If they hit obstacles or land with too high velocity the lunar lander blows up and the game ends with the current score. Obviously this game has a heavy underpinning in physics with programming for mass, velocities, and gravity constraints crucial. Ultimately our focus will first be on implementing the core functionality first, with graphics and pleasing visual aesthetics being something that can be updated if required at a later date.

Zac, the product owner will be reponsible for the overall design and direction of the game, and making sure he's happy with the product. Jason will be developing the back end and game logic necessary for the lunar lander game to work. Sean will be working on the front-end, as well as helping with back end when necessary, and vice versa.

![Diagram showing initial architecture](http://i.imgur.com/OQAxaf2.png)

###4. Scope/initial requirements: A summary of the scope, potentially including a list of the major stakeholder goals to be addressed. A scope overview diagram is often useful, such as a use case diagram or a business process diagram. 
Our target audience is children approximately 12 years’ of age. Simplicity is essential for this age group so graphical consistency is key and should reflect the theme of space and science in a simplistic way.
*	Must run smooth and be bug free
*	It should be addicting for the user
*	The game should have a competitive aspect or replay value

###5. Cost estimation & Funding strategy
This project will have zero funding as our involvement and work for SciBooks is through a Swinburne industry based learning program where we are paid for how well we do. We aim to be able to develop this game at no cost. Obviously as students we have a wide range of access to professional development IDE’s that do not require us to pay. This also means that any assets we use in the game must be royalty free for public and common use, designed by our own team or supplied by SciBooks. SciBooks doesn't want the game to generate revenue, most likely it will be purely for the research and learning purposes as indicated above. 
###6. Release plan
The release plan will consist of 4 iterations/phases of development following the Disciplined Agile Delivery (DAD) software development approach. Throughout the whole process it is important we have input from both test users and the project owner.

#### Week 5-6 Planning
* Work on vision for project and game.
* Organise project details and roles.
* Ascertain requirements.
* Construct broad implementation overview.

#### Week 7-8 Development
* Start development.
* Test constantly against requirements.
* Record issues.

#### Week 9-10 Development
* Continue development.
* Test constantly.
* Record issues.

#### Week 11-12 Testing
* Fix any existing issues.
* Implement any extended functionality if time permitting.
* Test against requirements.

![Diagram of release plan](http://i.imgur.com/aN6WHAr.png width="500")

###7. Risks
The critical project risks fall under the following categories:
* Schedule
* Budget
* Operational
* Technical
* Programmatic

####Schedule Risks
The schedule risks for this project are as follows: 
* **Under-estimation of the required time for the development of the project:** Parts of the development process may take longer than estimated causing an overflow into other areas of development leading to breakdowns. These breakdowns could cause the project to not be completed on time or not at all.
* **Failure to properly discern project scope and features:** Throughout the project other features and extensions may present themselves that have not been planned for. This could lead to extra time being needed for development.
* **Unforseen personal circumstances:** Personal circumstances such as illness or other situations may occur that hinder a team member's ability to perform their required tasks, setting the project behind schedule.

####Budget Risks
* **Unplanned costs:** Although this project has no monetary budget dure to it's nature, their may be unplanned costs that are incurred for various reasons.
* **Project expansion:** There may be unplanned expansions to the project that introduce additional costs (mainly time) that were not planned for.

####Operational Risks
* **Missing Knowledge:** Members of the team may not have the required knowledge or may find they need to learn new techonologies to complete development that they had not recognised earlier.
* **Missing commmunication:** Members may miss certain communications which could lead to confusion within the team.
* **Availability:** Team members' availability may change unexpectedly.

####Technical Risks
* **Changing project requirements/scope:** The scope of the project may change unexpectedly during development.
* **Underestimation of complexity:** The project complexity may have been underestimated.
* **Unforseen integration problems:** Various aspects of the project may fail to integrate as expected.

####Programmatic Risks
* **Project requirement changes:** The projects requirements may change unexpectedly.

####Mitigation Strategies
In order to mitgate these risks proper planning must be taken however not all risks can be prepared for. In these cases a plan for dealing with the risk when it occurs needs to be adopted. When risks occur a prority system needs to be undertaken in order to determine what is most important and what can be forfeited.

![Risk Table](http://i.imgur.com/PFca3gB.png)


###9. Software development process
A Disciplined Agile Delivery process will be followed for this project's development. This process focuses heavily on self-motivation and organisation as well as collaboration between team members. There is no concrete team hierachy, although team members od have certain roles such as product owner, team lead (often shared around) and team member. The process will focus on iterative development with unit testing throughout the development phase, concentrating on getting iterations of the software finished and working over documentation and paperwork.


###10. Team Makeup
The team roles are as follows:

**Product Owner:** Zac Plumridge

**Front-end developer:** Sean Nelson

**Back-end developer:** Jason Stanton

**Team lead:** Shared between team members each week.
 
###11. Communication Plans
The team will communicate online via Slack integrated with Trello. 

Trello will be used to manage team tasks. 

The team will meet at least once a week in person for a meeting. If they cannot meet in person a digital meeting will take place.
