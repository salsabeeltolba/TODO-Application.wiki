Welcome to the TODO-Application wiki!

Description of Problem:
A TODO list application that is able to add, view, and delete tasks. Tasks have four statuses (Pending, Started, Completed or Late), and a due date needs to be assigned to each task. There is a status counter which filters the tasks based on status.
Requirements
Functional Requirements:
1.	Ability to add task.
2.	Ability to view task.
3.	Ability to delete task.
4.	Ability to assign due date to each task.
5.	Ability to choose a status for each task.
6.	Ability to get a status report on each of the statuses.

Non-Functional Requirements: 
1.	Usability- Application is easy to use
2.	Reliability- Application is reliable
3.	Accessibility- Application is easily accessible
4.	Effectiveness- Application is effective
5.	Efficiency- Application is efficient
6.	Accuracy- Application is accurate


System Architecture Diagram 	


			
Data Flow Diagram


 

					
Use case                						


Use Case	Add Task
ID	01
Description	The user opens the website and enters a task name in the “Enter New Task” field, then the user presses the Add Task button. Thus a new task is created
Actors	User
Preconditions	Website and database are in a working condition
Basic Flow	1.	User opens browser and goes to the application webpage
2.	The user clicks on the add task button 
3.	A new task is created in the list and the database
4.	The updated list is displayed
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is full; thus the user is unable to add new tasks before removing old ones.
Post Conditions	A task is added to the to do list and the database has been updated




Use Case	View Task
ID	02
Description	The user opens the website and views her/ his todo tasks
Actors	User
Preconditions	Website and database are in a working condition
Basic Flow	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is empty
4.	The application displays empty task list
Post Conditions	The user is able to view her/ his todo tasks. 


Use Case	Delete Task
ID	03
Description	The user opens the website and views her/ his todo tasks, then selects a task they would like to delete and delete it. 
Actors	User
Preconditions	Website and database are in a working condition
Basic Flow	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
3.	The user clicks on the delete task button next to a task
4.	The task is deleted from the list and the database
5.	The updated list is displayed 
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is empty
4.	When the user clicks on delete task, the button does not work and the task is not deleted
5.	The task is only deleted on the list but not on the database or vice versa
Post Conditions	A task that is not needed anymore is removed from the todo list and the database













Use Case	Assign a due date for each task
ID	04
Description	The user is able to assign a due date for each of the tasks
Actors	User
Preconditions	Website and database are in a working condition, todo task his has at least one task
Basic Flow	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
3.	The user clicks on the Add due date button
4.	The user adds a due date to the task
5.	The updated list is displayed with the due date for the task
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is empty
4.	The application displays empty task list
5.	The due date button is not working
6.	The application does not display the due date
Post Conditions	A task has a due date listed and the database is updated with the new due date.

Use Case	Choose a status for each task
ID	05
Description	The user is able to choose a status for each of the tasks
Actors	User
Preconditions	Website and database are in a working condition, todo task his has at least one task
Basic Flow	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
3.	The user clicks on one of four status buttons.
4.	The chosen status button will show in color while the other three buttons will be in gray.
5.	The updated list is displayed with the status of the tasks.
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is empty
4.	The application displays empty task list
5.	The status buttons are not working properly
6.	The application does not display the status
7.	The application does not display the correct status
Post Conditions	A task has a selected status and the database is updated with the current status








Use Case	Get a status report on each of the statuses.
ID	06
Description	The user is able to get a status report of each of the statuses
Actors	User
Preconditions	Website and database are in a working condition
Basic Flow	1.	User opens browser and goes to the application webpage
2.	User selects a task from the generate report option and selects go
3.	The user is linked to a new page where they will get a status report on the selected status.
Priority	High
Exception Flows	1.	The user is unable to open the application webpage
2.	The Database is down
3.	The task list is empty
4.	The user is not linked to the correct status report of the status they choose
5.	The status report does not generate
Post Conditions	The user gets a status report of the statuses they wish to see. 

Sequence Diagram   					6 sequence diagrams
Database Design      					one for the system, 3+ tables
Class diagram   	 					one for the system, 3+ classes
Test Case   						6 operations to be tested

Test Case	Add Task
ID	001
Test Scenario	The user opens the website and enters a task name in the “Enter New Task” field, then the user presses the Add Task button. Thus a new task is created
Test Date	01/14/2018
Test Steps	1.	User opens browser and goes to the application webpage
2.	The user clicks on the add task button 
3.	A new task is created in the list and the database
4.	The updated list is displayed
Expected Result	A task is added to the to do list and the database has been updated
Actual Results: 	Pass/ Fail



Test Case	View Task
ID	002
Test Scenario	The user opens the website and views her/ his todo tasks
Test Date	01/14/2018
Test Steps	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
Expected Result	The user is able to view her/ his todo tasks.
Actual Results: 	Pass/ Fail


Test Case	Delete Task
ID	003
Test Scenario	The user opens the website and views her/ his todo tasks, then selects a task they would like to delete and delete it.
Test Date	01/14/2018
Test Steps	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
3.	The user clicks on the delete task button next to a task
4.	The task is deleted from the list and the database
5.	The updated list is displayed
Expected Result	A task that is not needed anymore is removed from the todo list and the database
Actual Results: 	Pass/ Fail


Test Case	Assign a due date for each task
ID	004
Test Scenario	The user is able to assign a due date for each of the tasks
Test Date	01/14/2018
Test Steps	6.	User opens browser and goes to the application webpage
7.	User is able to see her/ his to do tasks
8.	The user clicks on the Add due date button
9.	The user adds a due date to the task
10.	The updated list is displayed with the due date for the task
Expected Result	A task has a due date listed and the database is updated with the new due date.
Actual Results: 	Pass/ Fail


Test Case	Choose a status for each task
ID	005
Test Scenario	The user is able to choose a status for each of the tasks
Test Date	01/14/2018
Test Steps	1.	User opens browser and goes to the application webpage
2.	User is able to see her/ his to do tasks
3.	The user clicks on one of four status buttons.
4.	The chosen status button will show in color while the other three buttons will be in gray.
5.	The updated list is displayed with the status of the tasks.
Expected Result	A task has a selected status and the database is updated with the current status
Actual Results: 	Pass/ Fail








Test Case	Get a status report on each of the statuses.
ID	006
Test Scenario	The user is able to get a status report of each of the statuses
Test Date	01/14/2018
Test Steps	1.	User opens browser and goes to the application webpage
2.	User selects a task from the generate report option and selects go
3.	The user is linked to a new page where they will get a status report on the selected status.
Expected Result	The user gets a status report of the statuses they wish to see.
Actual Results: 	Pass/ Fail


