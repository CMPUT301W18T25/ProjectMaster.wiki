Questions: 
1.	Home page? (current design is fine) 
2.	Can requester edit accepted/bidded task? 
task can be edited and deleted before assignment. also deletion is possible after finished. But when the state is "assigned" then there should be no option to delete it.
3.	What is the status requirement of edit and delete? (see q2)
4.	Is it possible to delete offline? (same as q2)
5.	The bid price base on what?  (could be any price)
6.	Modify my bidding price?	(before assignment)
7.	Log in and password sign up? (asked)
8.	Is a user name unique locally or on database? (on-line database)
9.	US 05.02.01 what kind of result de we need? Tasks that I  have bidded on? Or requested or bidded that is gotten from search? What is the requested tasks here?
(TA’s responce ”I think the list of bidded tasks, but I am not sure, You can get clarification from the professor.
The requirements can be changed slightly in the upcoming weeks and you can get clarification from eclass. Your design is not final. You will update and modify in the upcoming weeks according to my feedback.”)
##### Use Case 1:  Post a new task,*added photo and location
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Add task to requester task list  |
| **Trigger** | Requester clicks button to add new task|
| **PreCondition** | Task requester has app; Task requester has signed in;Needs to specify title and brief description of task; base price|
| **PostCondition**| 1. Task is added to existing task list <br>2.Task status is changed to requested |
| **Flow** |1.	Requester clicks button to add new task<br>2.App prompts user for information about task (title, description)<br>3.Requester enters the desired information<br>4.Requester can optionally add list of photos under 65536 bytes<br>5.Requester can optionally add geolocation of location of task<br>6.Requester clicks finish button<br>7.App checks information<br>8.Local task list for requester is updated<br>9.Elasticsearch database is updated to include new task|
| **Exceptions** | Exception 3: User enters incorrect input<br>3.1 App shows message warning the user of the error<br>3.2 App goes back to step 2 of basic flow| |
| **Related Artifacts** |US01.01.01|
##### Use Case 2:  View the list of requesters’ tasks
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Show list of tasks that requester has requested|
| **Trigger** |Clicks on button to view list of my tasks|
| **PreCondition** | 1.The requester is registered in the app and logged in.<br>2. Tasks must belong to requester<br>3. Requester must have requested at least 1 task|
| **PostCondition**| 1.The requester views all his requested tasks<br>2.Tasks are viewable |
| **Flow** |1. Requester clicks on ‘View my tasks’<br>2. App displays list of tasks that belong to the requester|
| **Exceptions** |1. Requester has no internet connection<br>1.1 Displays list of local tasks<br>1.2 Displays warning message, saying that no connection is present| |
| **Related Artifacts** |US01.02.01|

##### Use Case 3: Edit a task *added photo and location
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester,Pre-existing task|
| **Goal** |Edit an existing task|
| **Trigger** |Requester clicks an existing task|
| **PreCondition** |Need an existing task<br>Task requester has signed in<br>Task status is not done and accepted <br>Requester clicks on task|
| **PostCondition**| 1.Task is edited<br>2. Local task list is changed to display updated task<br>3.Task on elasticsearch database is updated |
| **Flow** |1.	Requester clicks on existing task<br>2.	App shows details for that task<br>3.	Requester clicks on ‘Edit Task’ button<br>4.	Requester inputs changes he wants for task<br>5.	Requester can optionally add/edit list of photos under 65536 bytes<br>6.	Requester can optionally add/edit geolocation of location of task<br>7.	User accepts task changes<br>8.	App checks for errors in user input<br>9.	Task is updated<br>10.	Local task list is updated to show newly edited task<br>11.Elastic-search database is updated to include edited task when Internet is available|
| **Exceptions** |5.1User enters incorrect input<br>5.2 App shows message warning the user of the error<br>5.2 App goes back to step 4 of basic flow<br>Exception: User cancels edit request<br>App goes back to home screen<br>Exception 9: Tasks can’t be saved online (user doesn’t have internet connection)<br>9.1 Local task list is updated<br>9.2 Once user regains internet connection, elastic-search database is synced with local list| |
| **Related Artifacts** |US01.03.01|

##### Use Case 4: Delete a task *added photo and location
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester,Pre-existing task,Assume some status?|
| **Goal** |Delete an existing task|
| **Trigger** |Requester clicks an existing task|
| **PreCondition** |Need an existing task<br>Task requester has signed in <br>Task status is NOT accepted <br>Requester clicks on task|
| **PostCondition**| 1.Task is delete<br>2.Task list is changed to display updated task<br>3.Task on elastic-search database if deleted|
| **Flow** |1.	Requester clicks on existing task<br>2.	App shows details for that task<br>3.	Requester clicks on Delete Task’ button<br>4.	App prompts user if he really wants to delete task<br>5.	User clicks yes/no<br>6.	Task is deleted<br>7.	Local task list is updated to delete task<br>8.	Elastic-search database is updated|
| **Exceptions** |Exception 5: User clicks ‘no’ when asked if they want to delete task<br>*5.1 Task is not deleted<br>5.2 App goes back to home screen<br>6: Elastic-search database can’t be updated to delete task (user doesn’t have Internet connection)<br>6.1 Local task list is updated to remove task<br>6.2 Once user regains internet connection, elastic-search database is synced with local list| |
| **Related Artifacts** |US01.04.01|

##### Use Case 5: View details of an existing task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Existing task, Task requester or task provider  |
| **Goal** |View the details of a pre-existing task  |
| **Trigger** | User clicks on an existing task to view that task’s details |
| **PreCondition** | There is at least one task in task list |
| **PostCondition**|1. User can see the details of a given task<br>2. Edit and delete button are shown|
| **Flow** |1.	User clicks on a task <br>2.	Details for the task are shown in a different view|
| **Related Artifacts** |US02.01.01 |


##### Use Case 4:
|  Category | Description | 
|---|---| 
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** | <br> |
| **PostCondition**| <br> |
| **Flow** | <br> |
| **Exceptions** | <br> | |
| **Related Artifacts** | |

Users Profile
## 6. 
### Use case name: Making user profile
### Actors:
-	Any user
### Goal: Creates a new profile for a user
### Triggers:
-	User clicks on create new profile
### Preconditions: 
-	User must be on app
### Postconditions:
-	New profile is created for user
-	Data of that profile is saved to file 
### Basic flow:
1.	User clicks on ‘Create new profile’
2.	App displays new view, containing input request for username, contact info
3.	User accepts new info
4.	Profile info is saved to file
5.	New profile for user is created
6.	Elastic-search database if edited to include new profile
### Exceptions:
	*Exception *3: Username is not unique, or username and/or contact info are not entered
		*3.1 App shows error message
		*3.2 User is prompted to re-enter correct information

Related artifacts: US03.01.01

7. 
Use case name: Editing contact information from profile
Actors:
-	Any user
Goal: Edit contact information of current user
Triggers:
-	User clicks on edit profile
Preconditions: 
-	User must have an existing profile
Postconditions:
-	Contact information from profile is edited
-	New data of that profile is saved to file 
Basic flow:
1.	User clicks on Edit profile’
2.	App displays new view, containing input request for changing profile info
3.	User enters new profile info
4.	User accepts changes
5.	Data is saved to file
7.	New profile for user is created
8.	Profile on elasticsearch database is edited accordingly
Exceptions:
	Exception 3: Username is not unique, or username and/or contact info are not entered
		3.1 App shows error message
		3.2 User is prompted to re-enter correct information

Related artifacts: US03.02.01


8. 
Use case name: Accessing another user profile
Actors:
-	Any user
Goal: Access the information of another user profile
Triggers:
-	User clicks on an another user’s profile
Preconditions: 
-	User knows where an another user’s profile is
Postconditions:
-	User can view the information of desired profile
Basic flow:
1.	User clicks on another user profile
2.	App displays info for that profile in a new view

Related artifacts: US03.03.01

Searching
9. 
Actors:
-	Task provider
Goal: Find all tasks with keywords entered by task provider
Triggers:
-	Task provider enters keywords for tasks he wants to find, then searches for these tasks
Preconditions: 
-	User must be task provider
Postconditions:
-	Task provider is shown a list of all tasks that relate to the keyword that he specified with status requested or bidded
-	Task list show each task with task requester username, title, status, and lowest bid
-	List is given by a series of words, separated by a space
Basic flow:
1.	Task provider enters the search for tasks menu
2.	Provider enters a list of keywords
3.	Provider presses ‘Search’
4.	List of tasks that relate to the list of keywords is shown to the provider
5.	App allows provider to click on tasks in this list, so that he can further bid on them
Exception:
	Exception 3: Provider enters an empty list of keywords
		3.1 App causes search button to be greyed out until user enters 1 or more keywords

Related artifacts: US04.01.01, US04.02.01

		
Task Bidding
Use case name: Make a bid
Actors: 
-	Task provider
Goal: Provider bids on a task provided by a requester
Triggers: 
-	Send the bid price to the requester
Preconditions: 
-	The provider is registered in the app and logged in
-	Task provider must be connected to the internet
Postconditions:
-	Elastic-search database is updated
-	Task requester is notified of the new bid
Basic flow:
1.	The task provider clicks on the task that he wishes to bid on
2.	App displays details for that app, as well as a prompt asking for a bid price
3.	Provider enters bid price
4.	Provider selects ‘Bid on task’
5.	Task requester is notified on the new bid
6.	Elastic-search database is updated to display new bid amount
Exception:
	Exception 4: Provider enters incorrect bid price format
		4.1 App will display error message
		4.2 App goes back to step 2
	Exception 	6: Task was assigned while provider was bidding on it
		6.1 App displays error message to provider, saying that the task is already assigned
		6.2 App goes back to the search result list

Related artifacts: US05.01.01



Use case name : View the result of bidding
Actors: 
-	Task provider
-	At least 1 task must be present
Goal: Show list of tasks that provider has bidden on
Triggers: Clicks on button to view list of bidding tasks
Preconditions: 
1.The provider is registered in the app and logged in.
2. Task must be bidded on by provider
3. Task status must be either assigned or bidded
Postconditions:
1.	The driver sends a bid to the requester
2.	On the map/history list, the task renews the status to ‘bidding’ 
Basic flow:
	1. Provider sees the requests nearby or the provider searches some specific task
	2. Provider chooses a task
	3. System provides information of the task and ask for bidding price
	4. Provider gives a bidding price and submits it.
	5. System sends the bidding price to the requester and shows the lowest bidding price
	6. Provider can change the bidding price based on other providers’ bidding price
Exception:

Related artifacts: US05.02.01


Use case name: notified of a bid on the tasks
Actors:
-	Task requester
Goal: when there is a new bid on his tasks, he should see a notification
Triggers:
-	It will show as an apprise automatically as long as the app is still working
Preconditions: 
-	The requester has some bidding tasks
-	Some task from the requester is bidded by a provider
Postconditions:
-	The requester can know that there is a new bid
Basic flow:
1.	The provider bid on the request’s task
2.	Elastic-search database is updated with the newest bid information
3.	The app rise the notification

Related artifacts: US05.03.01


Use case name: View my bidded tasks
Actors: 
-	Task requester
Goal: Allows requester to view all his bidded tasks
Triggers: 
-	Requester presses the button to view the bidded
Preconditions: 
-	The provider is registered in the app and logged in
-	Task provider must be connected to the internet
Postconditions:
-	List of bidded tasks are shown
Basic flow:
1.The task provider clicks on the button to show bidded tasks
2.App displays all his bidded tasks in list
Exception:
	Exception 2: There is no bidded tasks
			2.1. Show “no bidded tasks”

Related artifacts: US05.04.01

		
Use case name: View bids on one task
Actors: 
-	Task requester
Goal: Allows requester to view all bids on a single one his tasks
Triggers: 
-	Requester clicks on a task from the task list 
Preconditions: 
-	The provider is registered in the app and logged in
-	Task requester must be in the task list view
Postconditions:
-	
Basic flow:
1.	Task requester clicks on a single task from the task list (US 05.04.01)
2.	App displays all bids of that task in a new view

Related artifacts: US05.05.01

4. 
Use case name: Accept a bid from provider
Actors:
-	Registered task from requester
-	Task requester
Goal: Accepting a bid given by a provider for a certain task
Triggers:
-	Task requester accepts a bid from provider
Preconditions: 
-	There exists some task from requester
-	There is a bid on that task
-	Task status must be bidding 
-	internet?*
Postconditions:
-	Task requester pays the task provider the amount that was bid on the service
-	Change task status to assigned
-	Notify task provider that his bid has accepted
Basic flow:
1.	Requester clicks on a task
2.	Selects ‘Accept Bid’ option for lowest bid in task details
3.	App prompts user if he wants to accept bid (yes/no popup)
4.	User selects either yes or no from popup message
5.	Task status is changed to assigned
6.	Task provider is notified of the task assigned to him
7.	Local task list is updated to task status
8.	Elastic-search database is updated with status
Exception:
	Exception 3: User presses ‘no’ on popup
		3.1 App navigates user back to home screen
		3.2 Task status it not changed
		3.3 Task provider is not notified

Related artifacts: US05.06.01

Use case name: Decline a bid on one task
Actors: 
-	Task requester
Goal: Decline a bid of one of his own task
Triggers: 
-	Requester clicks on decline button of a bid
Preconditions: 
-	The provider is registered in the app and logged in
-	Task belongs to requester
-	App is connected to Internet
Postconditions:
-	The declined bid is deleted (Do we need to notify provider?)
Basic flow:
1.Task requester clicks on decline button
2.The bid disappears in current task
3.System updates task info on server
Exception:
	Exception 3: Requester is offline
		3.1 Display warning message
		3.2 Stay on current task view

Related artifacts: US05.07.01
	
Task Assigned
4. 
Use case name: View list of tasks that provider is assigned
Actors:
-	Registered task from requester
-	Task provider
Goal: Display current tasks assigned to a task provider
Triggers:
-	Task provider clicks on button to show all of his tasks
Preconditions: 
-	Provider has at least 1 task assigned to him
-	internet?*
Postconditions:
-	Task provider can view all tasks assigned to him
Basic flow:
1.	Task provider clicks on ‘View Assigned Tasks’
2.	App displays list of all tasks assigned to the provider in a new view

Related artifacts: US06.01.01

4. 
Use case name: View list of assigned tasks of a  requester
Actors:
-	At least 1 assigned task from requester
-	Task requester
Goal: Display tasks from task requester that have been assigned to providers
Triggers:
-	Requester requests for the list
Preconditions: 
-	Requester has at least 1 task that has been assigned
-	internet?*
Postconditions:
-	Task requester can view all tasks that have been assigned to providers
-	Task list presents provider username, task title, status and bid
Basic flow:
1.	Task requester clicks on ‘View My Assigned Tasks’
2.	App displays list of all tasks from requester that have been assigned to various providers

Related artifacts: US06.02.01

Task Done

4. 
Use case name: Set complete status of task
Actors:
-	Complete task
-	Task requester
Goal: Set status of a complete tas
Triggers:
-	Sets status
Preconditions: 
-	Requester must have an assigned task
-	internet?*
Postconditions:
-	Task status turns to either ‘done’ or ‘requested’
Basic flow:
1.	Requester opens details for a task that has been completed by provider
2.	Requester sets status of task to be either done or requested
3.	 If set to requested, task is incomplete, task is moved back to the list so that new providers can complete it
4.	If set to done, then task is complete

Related artifacts: US07.01.01

Use case name: offline behavior
Actors: Any user
Goal: add or edit tasks while off the network, and have changes synchronized once the Internet is good
Triggers: add or edit tasks
Preconditions: 
-	lose internet, 
-	the user needs to add or edit the tasks
Postconditions:
-	the local database/file is renewed
-	when the app is online, the elastic-search database will be renewed based on the local record
Basic flow:
-	App loses the internet
-	User add or edit tasks
-	App stores the record into local database
-	When the internet is back, the elastic-search database will be renewed

Related artifacts: US08.01.01


Photographs
Use case name: View a photo
Actors:
-	Task provider
-	Task requester
Goal: View full image of a attached photo	
Triggers:
-	Click on a photo
Preconditions: 
-	A task view is opened
Postconditions:
-	A full image is displayed in a new page
Basic flow:
1.User tap a photo
2.System opens the photo in a new page
Exceptions: NONE

Related artifacts: US09.02.01

Use case name: Upload a photo

Actors:
-	Task requester
Goal: Attached a photo to a task	
Triggers:
-	Click on add a photo button
Preconditions: 
-	Requester has the photo to uploads
Postconditions:
-	Valid photos are uploaded successfully
Basic flow:
1.User tap adding-photo button
2.System opens album to choose photos
3.Requester choose photos to be uploaded
4.Requester click on finish
5.System uploads all chosen photos
Exceptions: 
	5.check for each photo that if it is larger than equal to 65536 bytes
	5.1 if true then cancel upload current one
	5.2 else upload it

Related artifacts: US09.01.01, US09.03.01


Geolocation
4. 
Use case name: Set geolocation of task
Actors:
-	Existing task
-	Task requester
Goal: Set geolocation to an existing task
Triggers:
-	Clicks ‘Add Geolocation’ button
Preconditions: 
-	Must have pre-existing task
-	internet?*
Postconditions:
-	Geolocation is assigned to selected task
Basic flow:
1.	Requester clicks on ‘Add Geolocation’ to a new task
2.	App opens new window that allows user to add new location
3.	Requester enters desired location to task and accepts the location
4.	App saves the location, both locally and on the elasticsearch server
Exception:
	Exception 4: User has no internet connection
		4.1 Saves changes locally
		4.2 Syncs with server once internet connection has been regained

Related artifacts: US10.01.01

4. 
Use case name: View geolocation of a task
Actors:
-	Task provider
Goal: Find a task on map
Triggers:
-	Clicks ‘Geolocation’ button
Preconditions: 
-	Must be a registered user
-	Tasks must be registered or bidded
-	Task must have an assigned location
-	Internet connection
Postconditions:
-	Provider is shown a map with locations of the task
Basic flow:
1.	Provider clicks on ‘Find tasks’ button
2.	App displays map with tickers and labels for the task
Exception:
	Exception 4: User has no internet connection
		4.1 App displays error messag3e saying that connection is required
		4.2 Map is not shown

Related artifacts: US10.02.01

4. 
Use case name: Display tasks of all geolocation within 5km of current position on map
Actors:
-	Existing task
-	Task provider
Goal: Find all tasks on a map
Triggers:
-	Clicks ‘Find Tasks’ button
Preconditions: 
-	Must be a registered user
-	Tasks must be registered or bidded
-	Task must have an assigned location
-	Internet connection
Postconditions:
-	Provider is shown a map with locations of all tasks within 5km
Basic flow:
1.	Provider clicks on ‘Find tasks’ button
2.	App displays map with tickers and labels for each close task
Exception:
	Exception 4: User has no internet connection
		4.1 App displays error messag3e saying that connection is required
		4.2 Map is not shown

Related artifacts: US10.03.01
4. 
Use case name: Mark a task as important with a star
Actors:
-	User
Goal: Add a task to important list
Triggers:
-	Clicks 'Star' button
Preconditions: 
-	Must be a registered user
-       Task must exist
Postconditions:
-	The task is added to important list
Basic flow:
1.	Provider clicks on ‘Star’ button
2.	App displays pop-up window to choose important level(1-5)
Exception:
	Exception 4: User has no internet connection
		4.1 App displays error messag3e saying that connection is required
		4.2 Map is not shown

Related artifacts: Wow


##### Use Case 4:
|  Category | Description | 
|---|---| 
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** | <br> |
| **PostCondition**| <br> |
| **Flow** | <br> |
| **Exceptions** | <br> | |
| **Related Artifacts** | |