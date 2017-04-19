# Welcome to the CS211-Final-Project wiki!  
## Proof-of-Concept (PoC) Report requirements:  
The purpose of the proof-of-concept report is to provide a weekly progress update that summarizes your progress, how you spent your time and upcoming plans.  

Title: "Proof-of-Concept - Final Project Weekly Update"  

First two pages: Heading "Proof-of-Concept Weekly Update":  
Subheading: "PoC Goals & Progress" - Bulleted milestones with progress and time accounting for each. You should have spent 4 hours on the final project this week.  
Subheading: "PoC Hard & Interesting" - Describe what was hard or interesting this week.  
Subheading "PoC Next Weeks Plan" - Bulleted milestones for next week  
Subheading: "PoC Screenshots" - Include screen captures of your running Proof-of-Concept application. If screenshots do not apply, please seek instructor guidance.  
Updated schedule and milestones  

Please submit as a single PDF  
***
### "Proof-of-Concept - Final Project Weekly Update"  
#### "Proof-of-Concept Weekly Update":  
We are making a To Do List combined with a white noise player and a timer. 
##### "PoC Goals & Progress"
* GUI - 2 hours  
We made a To Do List panel and Completed Tasks panel on the left side of the application. When a task is ticked off in the To Do List panel, it will automatically move to the Completed Tasks panel. Similarly, when a task is ticked off in the Completed Tasks panel, it will automatically move back to the To Do List panel. Furthermore, you can add and delete tasks inside the To Do List panel. On the center of the application, we have a timer and current task display. Below which, we have buttons that control the playing of different white noises. At the beginning, if you click the button, the music would start playing. Then, if you click the button again, the music will stop. 

* Data structure backend - 2 hours  
We set up priority queues and hooked up with an addTask button to add tasks based on the start time of tasks set by the user. 
Thus we have two priority queues, one for the to do tasks, one for the completed tasks. We pop and peek to add and delete back and forth. Furthermore, we display the most current task in the middle of the screen and update it with the timer.

##### "PoC Hard & Interesting" 
* Hard part were trying to set the alignment of components in panels with different layouts and trying to add icons to JButtons.
* Interesting part was to add different music files to the application.  
 
##### "PoC Next Weeks Plan"  
* Remind the user with a pop-up panel when a task starts and ends. When the end time designated by the user passed, the current task will move to the bottom of the To Do List panel. The user may then decide to tick it off or delete it. It is allowed to add multiple tasks in the same time period. 

* Hook up with MySQL database
This is for enabling the application to remember the tasks even after it is closed. 

##### "PoC Screenshots" 
