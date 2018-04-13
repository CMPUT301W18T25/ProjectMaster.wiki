##### Use Case 1:  Post a new task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Add task to requester task list  |
| **Trigger** | Requester selects "Post New Task" button to add new task|
| **PreCondition** | Task requester has app; Task requester has signed in;Needs to specify title and brief description of task; base price|
| **PostCondition**| 1. Task is added to existing task list <br>2.Task status is changed to requested |
| **Flow** |1.	Requester selects "Post New Task" button to add new task<br>2.App prompts user for information about task (title, description)<br>3.Requester enters the desired task title and descriptions<br>4.Requester can optionally add list of photos under 65536 bytes<br>5.Requester can optionally add geolocation of location of task<br>6.Requester selects submit button<br>7.App checks information<br>8.Local task list for requester is updated<br>9.Elasticsearch database is updated to include new task|
| **Exceptions** | Exception 3: User enters incorrect input<br>3.1 App shows message warning the user of the error<br>3.2 App goes back to step 2 of basic flow<br>3.2 The task title exceeds 30 chars<br>3.3 descriptions exceeds 300 chars| |
| **Related Artifacts** |US01.01.01, US01.01.02, US01.01.03|
##### Use Case 2:  View the list of requesters’ tasks
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Show list of tasks that requester has requested|
| **Trigger** |Select on "View/Edit" button to view list of my tasks|
| **PreCondition** | 1.The requester is registered in the app and logged in.<br>2. Tasks must belong to requester<br>3. Requester must have requested at least 1 task|
| **PostCondition**| 1.The requester views all his requested tasks<br>2.Tasks are viewable |
| **Flow** |1. Requester selects on ‘View/Edit’<br>2. App displays list of tasks that belong to the requester|
| **Exceptions** |1. Requester has no internet connection<br>1.1 Displays list of local tasks<br>1.2 Displays warning message, saying that no connection is present| |
| **Related Artifacts** |US01.02.01|

##### Use Case 3: Edit a task 
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** |Edit an existing task|
| **Trigger** |Requester selects an existing task|
| **PreCondition** |Need an existing task<br>Task requester has signed in<br>Task status is not done and accepted <br>Requester selects on task|
| **PostCondition**| 1.Task is edited<br>2. Local task list is changed to display updated task<br>3.Task on elasticsearch database is updated |
| **Flow** |1.	Requester selects on existing task<br>2.	App shows details for that task<br>3.	Requester selects on ‘Edit Task’ button<br>4.	Requester inputs changes he wants for task<br>5.	Requester can optionally add/edit list of photos under 65536 bytes<br>6.	Requester can optionally add/edit geolocation of location of task<br>7.	User accepts task changes<br>8.	App checks for errors in user input<br>9.	Task is updated<br>10.	Local task list is updated to show newly edited task<br>11.Elastic-search database is updated to include edited task when Internet is available|
| **Exceptions** |5.1User enters incorrect input<br>5.2 App shows message warning the user of the error<br>5.2 App goes back to step 4 of basic flow<br>Exception: User cancels edit request<br>App goes back to home screen<br>Exception 9: Tasks can’t be saved online (user doesn’t have internet connection)<br>9.1 Local task list is updated<br>9.2 Once user regains internet connection, elastic-search database is synced with local list| |
| **Related Artifacts** |US01.03.01|

##### Use Case 4: Delete a task 
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** |Delete an existing task|
| **Trigger** |Requester selects an existing task|
| **PreCondition** |Need an existing task<br>Task requester has signed in <br>Task status is NOT accepted <br>Requester selects on task|
| **PostCondition**| 1.Task is delete<br>2.Task list is changed to display updated task<br>3.Task on elastic-search database if deleted|
| **Flow** |1.	Requester selects on existing task<br>2.	App shows details for that task<br>3.	Requester selects on Delete Task’ button<br>4.	App prompts user if he really wants to delete task<br>5.	User selects yes/no<br>6.	Task is deleted<br>7.	Local task list is updated to delete task<br>8.	Elastic-search database is updated|
| **Exceptions** |Exception 5: User selects ‘no’ when asked if they want to delete task<br>*5.1 Task is not deleted<br>5.2 App goes back to home screen<br>6: Elastic-search database can’t be updated to delete task (user doesn’t have Internet connection)<br>6.1 Local task list is updated to remove task<br>6.2 Once user regains internet connection, elastic-search database is synced with local list| |
| **Related Artifacts** |US01.04.01|

##### Use Case 5: View details of an existing task
|  Category | Description | 
|---|---| 
| **Participating Actors** |User|
| **Goal** |View the details of a pre-existing task  |
| **Trigger** | User selects on an existing task to view that task’s details |
| **PreCondition** | There is at least one task in task list |
| **PostCondition**|1. User can see the details of a given task<br>2. Edit and delete button are shown|
| **Flow** |1.	User selects on a task <br>2.	Details for the task are shown in a different view|
| **Related Artifacts** |US02.01.01 |

#### Users Profile
##### Use Case 6: Making user profile
|  Category | Description | 
|---|---| 
| **Participating Actors** |User  |
| **Goal** |Creates a new profile for a user  |
| **Trigger** |User selects on "Sign Up"  |
| **PreCondition** |User must be on app |
| **PostCondition**|1. New profile is created for user <br>2. Data of that profile is saved to file |
| **Flow** |1.	User selects on ‘Sign Up’ <br>2.	App displays new view, containing input request for username, email address and phone number<br>3.	User accepts new info<br>4.	Profile info is saved to file<br>5.	New profile for user is created<br>6.	Elastic-search database if edited to include new profile |
| **Exceptions** |3: Username is not unique, or username and/or contact info are not entered<br>3.1 App shows error message<br>3.2 User is prompted to re-enter correct information<br>4: Length of username that user entered is greater than 8 characters<br> 4.1 App shows error message<br>4.2 User is prompted to re-enter correct information | |
| **Related Artifacts** |US03.01.01, US03.01.02, US03.01.03 |

##### Use Case 7: Editing contact information from profile
|  Category | Description | 
|---|---| 
| **Participating Actors** |User |
| **Goal** |Edit contact information of current user  |
| **Trigger** |User selects on "Edit Profile"  |
| **PreCondition** |User must have an existing profile |
| **PostCondition**|1. Contact information from profile is edited <br>2. New data of that profile is saved to file |
| **Flow** |1.	User selects on Edit profile’<br>2.	App displays new view, containing input request for changing profile info<br>3.	User enters new profile info<br>4.	User accepts changes<br>5.	Data is saved to file<br>6.	New profile for user is created<br>7.	Profile on elasticsearch database is edited accordingly|
| **Exceptions** | <br> |3: Username is not unique, or username and/or contact info are not entered<br>3.1 App shows error message<br>3.2 User is prompted to re-enter correct information |
| **Related Artifacts** |US03.02.01 |

##### Use Case 8: Accessing another user profile
|  Category | Description | 
|---|---| 
| **Participating Actors** |User  |
| **Goal** |Access the information of another user profile  |
| **Trigger** |User selects on an another user’s name  |
| **PreCondition** |User knows where an another user’s profile is |
| **PostCondition**|User can view the information of desired profile |
| **Flow** |1.	User selects on another user's name <br>2.	App displays info for that profile in a new view |
| **Related Artifacts** |US03.03.01 |

##### Use Case 9: Searching
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider  |
| **Goal** |Find all tasks with keywords entered by task provider  |
| **Trigger** |Task provider enters keywords for tasks he wants to find, then searches for these tasks  |
| **PreCondition** |User must be task provider |
| **PostCondition**|Task provider is shown a list of all tasks that relate to the keyword that he specified with status requested or bidded<br>Task list show each task with task requester username, title, status, and lowest bid<br>List is given by a series of words, separated by a space |
| **Flow** |1.	Task provider enters the search for tasks menu<br>2.	Provider enters a list of keywords<br>3.	Provider presses ‘Search’<br>4.	List of tasks that relate to the list of keywords is shown to the provider<br>5.	App allows provider to select on tasks in this list, so that he can further bid on them |
| **Exceptions** |3: Provider enters an empty list of keywords<br>3.1 App causes search button to be greyed out until user enters 1 or more keywords| |
| **Related Artifacts** |US04.01.01, US04.02.01 |

#### Task Bidding
##### Use Case 10: Make a bid
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider  |
| **Goal** |Provider bids on a task provided by a requester  |
| **Trigger** |Send the bid price to the requester  |
| **PreCondition** |The provider is registered in the app and logged in<br>Task provider must be connected to the internet |
| **PostCondition**|Elastic-search database is updated <br>Task requester is notified of the new bid |
| **Flow** |1.	The task provider selects on the task that he wishes to bid on<br>2.	App displays details for that app, as well as a prompt asking for a bid price<br>3.Provider enters bid price<br>4.	Provider selects ‘Bid on task’<br>5.Task requester is notified on the new bid<br>6.Elastic-search database is updated to display new bid amount|
| **Exceptions** |	Exception 4: Provider enters incorrect bid price format<br>4.1 App will display error message<br>4.2 App goes back to step 2<br>6: Task was assigned while provider was bidding on it<br>6.1 App displays error message to provider, saying that the task is already assigned<br>6.2 App goes back to the search result list | |
| **Related Artifacts** |US05.01.01 |	
	

##### Use Case 11: View a list of tasks that the provider has bidded on
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider |
| **Goal** |Show list of tasks that provider has bidden on  |
| **Trigger** |Selects on button "Bid History" to view list of bidded tasks  |
| **PreCondition** |1.The provider is registered in the app and logged in.<br>2. Task must be bidded on by provider<br>3. Task status must be either assigned or bidded  |
| **PostCondition**|1.The provider view all the bidded tasks |
| **Flow** |1. Provider selects on the 'Bid History' button<br>3. System provides information of all the bidded tasks, and each one has its task requester username, title, status, lowest bid so far, and my bid |
| **Related Artifacts** |US05.02.01 |

##### Use Case 12: notified of a bid on the tasks
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |when there is a new bid on his tasks, he should see a notification  |
| **Trigger** |It will show as an apprise automatically as long as the app is still working  |
| **PreCondition** |1. The requester has some bidding tasks <br>2. Some task from the requester is bidded by a provider |
| **PostCondition**|The requester can know that there is a new bid |
| **Flow** |1.	The provider bid on the request’s task<br>2.	Elastic-search database is updated with the newest bid information<br>3.	The app rise the notification|
| **Related Artifacts** |US05.03.01 |

##### Use Case 13: View my bidded tasks
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Allows requester to view all his bidded tasks  |
| **Trigger** |Requester presses the button to view the bidded  |
| **PreCondition** |The provider is registered in the app and logged in <br>Task provider must be connected to the internet |
| **PostCondition**|List of bidded tasks are shown |
| **Flow** |1.The task provider selects on the button to show bidded tasks<br>2.App displays all his bidded tasks in list  |
| **Exceptions** |2: There is no bidded tasks<br>2.1. Show “no bidded tasks” <br> | |
| **Related Artifacts** |US05.04.01 |

##### Use Case 14: View bids on one task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Allows requester to view all bids on a single one his tasks  |
| **Trigger** |Requester selects on a task from the task list   |
| **PreCondition** |The provider is registered in the app and logged in <br>Task requester must be in the task list view |
| **PostCondition**|None |
| **Flow** |1.	Task requester selects on a single task from the task list (US 05.04.01)<br>2.	App displays all bids of that task in a new view |
| **Related Artifacts** |US05.05.01 |


##### Use Case 15: Accept a bid from provider
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Accepting a bid given by a provider for a certain task  |
| **Trigger** |Task requester accepts a bid from provider  |
| **PreCondition** |There exists some task from requester<br>There is a bid on that task<br>Task status must be bidding <br>internet?*  |
| **PostCondition**|Task requester pays the task provider the amount that was bid on the service<br>Change task status to assigned<br>Notify task provider that his bid has accepted |
| **Flow** |1.	Requester selects on a task<br>2.	Selects ‘Accept Bid’ option for lowest bid in task details<br>3.	App prompts user if he wants to accept bid (yes/no popup)<br>4.	User selects either yes or no from popup message<br>5.	Task status is changed to assigned<br>6.	Task provider is notified of the task assigned to him<br>7.	Local task list is updated to task status<br>8.	Elastic-search database is updated with status  |
| **Exceptions** |3: User presses ‘no’ on popup<br>3.1 App navigates user back to home screen<br>3.2 Task status it not changed<br>3.3 Task provider is not notified <br> | |
| **Related Artifacts** |US05.06.01 |

##### Use Case 16: Decline a bid on one task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Decline a bid of one of his own task  |
| **Trigger** |Requester selects on cancel button for declining a bid  |
| **PreCondition** |The provider is registered in the app and logged in <br>Task belongs to requester<br>App is connected to Internet |
| **PostCondition**|The declined bid is deleted (Do we need to notify provider?) |
| **Flow** |1. Task requester select on 'Bid History' button 2. The app shows the list of the tasks 3.Task requester selects into one task and select on 'cancel' button<br>2.The bid disappears in current task<br>3.System updates task info on server  |
| **Exceptions** |3: Requester is offline<br>3.1 Display warning message<br>3.2 Stay on current task view <br> | |
| **Related Artifacts** |US05.07.01 |

#### Task Assigned
##### Use Case 17: View list of tasks that provider is assigned
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider  |
| **Goal** |Display current tasks assigned to a task provider  |
| **Trigger** |Task provider selects on button to show all of his tasks  |
| **PreCondition** |Provider has at least 1 task assigned to him <br>internet?* |
| **PostCondition**|Task provider can view all tasks assigned to him  |
| **Flow** |1.	Task provider selects on ‘View Assigned Tasks’<br>2.	App displays list of all tasks assigned to the provider in a new view |
| **Related Artifacts** |US06.01.01 |

##### Use Case 18: View list of assigned tasks of a  requester
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Display tasks from task requester that have been assigned to providers  |
| **Trigger** |Requester requests for the list  |
| **PreCondition** |Requester has at least 1 task that has been assigned<br>internet?*  |
| **PostCondition**|Task requester can view all tasks that have been assigned to providers <br>Task list presents provider username, task title, status and bid |
| **Flow** |1.	Task requester selects on ‘View My Assigned Tasks’<br>2.	App displays list of all tasks from requester that have been assigned to various providers  |
| **Related Artifacts** |US06.02.01 |

#### Task Done
##### Use Case 19: Set complete status of task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Set status of a complete task  |
| **Trigger** |Sets status  |
| **PreCondition** |Requester must have an assigned task <br>internet?* |
| **PostCondition**|Task status turns to either ‘done’ or ‘requested’ |
| **Flow** |1.	Requester opens details for a task that has been completed by provider<br>2.	Requester sets status of task to be either done or requested<br>3.	 If set to requested, task is incomplete, task is moved back to the list so that new providers can complete it<br>4.	If set to done, then task is complete |
| **Related Artifacts** |US07.01.01 |

##### Use Case 20: offline behavior
|  Category | Description | 
|---|---| 
| **Participating Actors** |User  |
| **Goal** |add or edit tasks while off the network, and have changes synchronized once the Internet is good  |
| **Trigger** |add or edit tasks  |
| **PreCondition** |lose internet <br>the user needs to add or edit the tasks |
| **PostCondition**|the local database/file is renewed <br>when the app is online, the elastic-search database will be renewed based on the local record |
| **Flow** |1. App loses the internet <br>2. User add or edit tasks<br>3. App stores the record into local database<br>4. When the internet is back, the elastic-search database will be renewed |
| **Related Artifacts** |US08.01.01 |

#### Photographs
##### Use Case 21: View a photo
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider, Task requester  |
| **Goal** |View full image of a attached photo  |
| **Trigger** |Select on a photo  |
| **PreCondition** |A task view is opened |
| **PostCondition**|A full image is displayed in a new page |
| **Flow** |1.User tap a photo<br>2.System opens the photo in a new page  |
| **Related Artifacts** |US09.02.01 |

##### Use Case 22: Upload a photo
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Attached a photo to a task  |
| **Trigger** |Select on add a photo button  |
| **PreCondition** |Requester has the photo to uploads |
| **PostCondition**|Valid photos are uploaded successfully |
| **Flow** |1.User tap adding-photo button<br>2.System opens album to choose photos<br>3.Requester choose photos to be uploaded<br>4.Requester select on finish<br>5.System uploads all chosen photos |
| **Exceptions** |5.check for each photo that if it is larger than equal to 65536 bytes<br>5.1 if true then cancel upload current one<br>5.2 else upload it  | |
| **Related Artifacts** |US09.01.01, US09.03.01 |

#### Geolocation
##### Use Case 23: Set geolocation of task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task requester  |
| **Goal** |Set geolocation to an existing task  |
| **Trigger** |Selects ‘Add Geolocation’ button  |
| **PreCondition** |Must have pre-existing task <br>internet?* |
| **PostCondition**|Geolocation is assigned to selected task |
| **Flow** |1.	Requester selects on ‘Add Geolocation’ to a new task<br>2.	App opens new window that allows user to add new location<br>3.	Requester enters desired location to task and accepts the location<br>4.	App saves the location, both locally and on the elasticsearch server  |
| **Exceptions** |4: User has no internet connection<br>4.1 Saves changes locally<br>4.2 Syncs with server once internet connection has been regained  | |
| **Related Artifacts** |US10.01.01 |

##### Use Case 24: View geolocation of a task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider  |
| **Goal** |Find a task on map  |
| **Trigger** |Selects ‘Geolocation’ button  |
| **PreCondition** |1. Must be a registered user<br>2. Tasks must be registered or bidded<br>3. Task must have an assigned location<br>4. Internet connection <br> |
| **PostCondition**|Provider is shown a map with locations of the task|
| **Flow** |1.	Provider selects on ‘Find tasks’ button<br>2.	App displays map with tickers and labels for the task  |
| **Exceptions** |4: User has no internet connection<br>4.1 App displays error messag3e saying that connection is required<br>4.2 Map is not shown <br> | |
| **Related Artifacts** |US10.02.01 |

##### Use Case 25: Display tasks of all geolocation within 5km of current position on map
|  Category | Description | 
|---|---| 
| **Participating Actors** |Task provider  |
| **Goal** |Find all tasks on a map  |
| **Trigger** |Selects ‘Find Tasks’ button  |
| **PreCondition** |1. Must be a registered user<br>2. Tasks must be registered or bidded<br>3. Task must have an assigned location<br>4. Internet connection <br> |
| **PostCondition**|Provider is shown a map with locations of all tasks within 5km |
| **Flow** |1.	Provider selects on ‘Find tasks’ button<br>2.	App displays map with tickers and labels for each close task  |
| **Exceptions** |4: User has no internet connection<br>4.1 App displays error messag3e saying that connection is required<br>4.2 Map is not shown <br> | |
| **Related Artifacts** |US10.03.01 |

##### Use Case 26: Each user should have a password to log in and sign up
|  Category | Description | 
|---|---| 
| **Participating Actors** |User  |
| **Goal** |Set password for an user account while signing up  |
| **Trigger** |Press sign up button |
| **PreCondition** |1. User must know password|
| **PostCondition**|Password is added to new account |
| **Flow** |1. User Press sign up button <br>2. User press finish button <br>3. System accept keywords|
| **Exceptions** |4: User has no internet connection<br>4.1 App displays error message saying that connection is required| |
| **Related Artifacts** |Wow1 |

##### Use Case 27: The requester can provide an expected bid
|  Category | Description | 
|---|---| 
| **Participating Actors** |Requeser, Provider  |
| **Goal** |The requester provides an expected bid and the providers can see it |
| **Trigger** |Press post task button|
| **PreCondition** |1. User should know his expected bid|
| **PostCondition**|The expected bid has been set up and providers can see it in task details|
| **Flow** |1. Requester fill the expected bid price <br>2. User press post task button<br>3. System accept task details including expected price|
| **Exceptions** |4: User has no internet connection<br>4.1 App displays error messages saying that connection is required| |
| **Related Artifacts** |Wow2 |

##### Use Case 28: The user can choose tasks from the map view and view details.
|  Category | Description | 
|---|---| 
| **Participating Actors** |User |
| **Goal** |The user can press on an icon on the map and view the task details|
| **Trigger** |Click on a icon from the map view|
| **PreCondition** |1. There are available tasks 2. The user enter the map view from the main page|
| **PostCondition**|1.The page of task details show|
| **Flow** |1.The user presses an icon on the map <br>2.Program shows the task detail <br>|
| **Exceptions** |4: User has no internet connection<br>| |
| **Related Artifacts** |Wow3 |

##### Use Case 29: The user can view a specific task on the map whenever the user can view the task detail
|  Category | Description | 
|---|---| 
| **Participating Actors** |User  |
| **Goal** |The user can view a specific task location on the map when he can view the task details |
| **Trigger** |Click on 'View map' button from the page showing the task details|
| **PreCondition** |1. The user is viewing the task details|
| **PostCondition**|1.The task location is shown on the map|
| **Flow** |1. The user press 'view map' button <br>2.Program shows the map and an icon displaying the location of the task<br>|
| **Exceptions** |4: User has no internet connection<br>| |
| **Related Artifacts** |Wow4 |

##### Use Case 30: When taking a photo use camera, the photo can directly be added into the new task
|  Category | Description | 
|---|---| 
| **Participating Actors** |Requester |
| **Goal** |The requester can take photo by camera and post the photo directly |
| **Trigger** |Requester press the icon of camera when posting new task|
| **PreCondition** |1. The requester has a new task to post<br> |
| **PostCondition**|The photo taken by the camera is saved into task.|
| **Flow** |1. The requester press 'Post New Task' button<br>2. The system displays the page to post new task<br>3.The requester press camera icon <br>4. The photo is directly added in the new task|
| **Exceptions** |4: User has no internet connection<br>| |
| **Related Artifacts** |Wow5 |

<!--- format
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
--->