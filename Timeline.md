# Timeline of 0HM310 Project of Group 2 (Mike, Joppe and Zohra)

This wiki page documents the progress of the Societal Factors course project. Weekly updates highlight the advancements in applying theoretical concepts to the project and the development of its recreation in Unity.

## Week 1
In the first week the focus was on understanding the theory discussed during the lecture regarding the use-cases. Thereby downloading, installing and getting the Unity project running. 

## Week 2
Whilest figuring out how the project in Unity works, we also discussed potential and feasible use-cases amoung ourselves. The use-cases mentioned during the lectures (and covered in the textbook) are interstate driving, autonomous valet parking and full automation.
As a group we found that one suggested use-case didn't fully capture our interest. However, there were certain aspects, such as changing lanes and environmental awareness with regards of the other (vulnerable) road users that were interesting.
Keeping these aspects in mind along with our own experiences, the following scenarios were created:

1.  **Crossing a busy crosswalk**
Upon leaving the train station of Eindhoven and continuing toward the TU/e Campus, you're initially faced with a zebra crossing that is often very crowded. Cars and taxi's that drop people of at the train station have to also cross this zebra crossing. As a human driver, getting through this crosswalk can be challenging if you don’t take the initiative to advance. So as a 'human' driver you must maintain eye contact with pedestrians and try to 'approach' the pedestrians as comfortable as possible, otherwise you could remain stuck for hours.
As a human, you're able to judge when it's safe to make advances by observing pedestrians, for example (prematurely) cutting across the path of someone who is about to enter the crosswalk.
But in the case of an autonomous vehicle, how will the pedestrians react or respond to the vehicle that makes the same advances with the same (programmed) logic as a human, without a 'human' to interact with?

2. **Lane changing on the high way**
When driving in the right lane of the highway you're mostly likely met with a truck which by law must stay in the right lane unless overtaking or performing a specific maneuver. Trucks are also restricted to a maximum speed of 80 km/h. As a driver of a regular vehicle, you're allowed to drive up to 100 km/h, meaning at some point, you'll need to overtake the truck by changing to the left lane. 
Like in real life, in this scenario there's another vehicle already traveling in the left lane at a higher speed compared to yours because you've slowed down for the truck. 
The challenge lies in determining what consitutes a comfortable lane change where all involved parties are also safeguarded. 

Ultimately, the decision was made to proceed with scenario 2: "Lane changing on the highway." This choice was based on the potential for a broader project scope and the opportunity to investigate more theoretical concepts compared to scenario 1.

## Week 3
This week the scenario definition was finalized and uploaded to the Wiki's Hope Page. Additional aspects were considered for the scope of the project, such as valuating whether it is appropriate for an autonomous vehicle to briefly exceed the speed limit in the favour of overall safety. Another aspect was what is considered a 'comfortable' lane change, not only for the passengers inside the autonomous vehicle but also for the passengers in the other vehicle.
The implementation of the scenario in Unity proved to be quite challenging. The complexity of both the scenario and the Unity project in combination with the absence of the supervising teacher, resulted in a setback in the overall planning.
Due to the delays in implementing the project in Unity, the decision was made to divide tasks. One member will explore alternative methods for implementing the scenario in Unity, while another continues working with the existing project set up by the teacher.

## Week 4
This week the full focus was on the implementation of the scenario. An alternative method was discovered by using Volvo's Unity template of their test track in Sweden. This template provided a new platform for the simulation of the scenario. As a result, more time was invested in understanding the simulatior's functionality and potential. 
Work done in the teacher's Unity project was paused this week, as the team concetrated on trying to apply the needed logic/programming for the scenario in a blank Unity project. This also involved learning Unity from scratch by using YouTube tutorials and step by step advancing for example from 2D examples to 3D examples, with how to implement prefabs of other projects or  to adding 'standard dynamics' to a model. Through practice and debugging, the underlying workprinciples of Unity became much clearer. 

## Week 5
At the end of this week on Friday we had a guest lecture from Marieke Martens. At the end of this lecture she shared her thoughts and opinions on our project. Apparently she had wrote an article exactly on one of our theoretical aspects, which was if it's appropiate for the autonomous vehicle to exceed the speed limit for a small time frame in favour of the overal safety. This helped our approach on the project, knowing there was also theoretical reasoning available. 
Furthermore she mentioned to add some sort of testing method to measure the 'comfortableness' of the passengers. We mentioned we thought about looking into what was considered a comfortable distance for two vehicles on the highway. We didn't think about the acceleration factor, that if we give the autonomous vehicle the option to increase speed, what the limit of acceleration should be. And if the that was considerate comfortable. Multiple sources (including our other course Smart Vehicle) has mentioned that an acceleration of max 1.1 m/s^2 is deemed comfortable enough for passengers in a car. 
In addition to the theoretical part, we also had advancements in the practical part, the simulation of the scenario. With the Unity project of the teacher, an AV is made by simply following waypoints, with possibilities to stop and interchange speeds. Whilest looking further to find or code a script to automatically generate waypoints, also is looked into if it's possible to have two waypoint sets in which the AV can interchange in and with the press of a certain keyboardbutton the AV switches lanes. 
With regards to the Volvo project, the additions of waypoints is achieved and the waypoints are followed by a block. 


## Week 6
Advies van Bazilinksy over toevoegen van een button + problemen met toegang tot project van Joppe, deels daarmee verder deels zelf + bazilinksy

## Week 7
 