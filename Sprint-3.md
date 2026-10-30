# Sprint 3

## 1. Corrections from VV Sprint 2

Flutter:

During the Viva Voce of the Sprint 2 we had a important note from Camilo with regards to the separation of concerns regarding the MVVM pattern more specifically with the model of the application. Before we had the model be singular entities which were the dart equivalent repreesentation of the entities of the backend. Moreover, we had our repositories, functions and services in the root directory of the application doing the functions specified in the previous sprint. Camilo taugh us that it was important to have all of those separate concerns in a singular **Model** folder and that those other folders should be held within it. 

With that in mind our root folder now looks like this:

Model (/model): The model for the MVVM pattern which will hold the business logic of the application

Data repositories (/model/data): This is the intermediary layer between the ViewModel and the entities. These repositories are going to be in the /data subfolder of the model and they are going to be the ones in charge of connecting to the database and creating the respective models.

Services (/model/services): These are going to be app wide services exposed to repositories that can be reused on different parts of the application and implement a specialized service that the app needs. 

ViewModels (/viewmodels): The ViewModels are going to manage view specific logic as well as the state of their assigned views with the use of Flutter's built in ChangeNotifiers. We chose not to introduce a separate domain layer for the ViewModels as between the repositories, services and the ViewModels' logic the full domain layer is already covered, and in favor of keeping the logic lean we chose to skip it.

Global ViewModels (/viewmodels/global): These special viewmodels with manage app wide logic and state that many views can access to get information not unique to a certain view such as the app's theme or as we will explain further down the offline connectivity state of the app.

Views (/views): These are going to be Flutter widgets that serve as the UI the user sees and interacts with.

Utilities (/utils): Are widgets or functions that many views use and can be recycled and unified for less repetitive code.

## 2. Eventual connectivity scenarios 

Flutter:

### 2.1.1 Antipatterns and Test conditions

The tables in **2.1.2** will reference both the antipatterns, mentioned in chapter 10 of the book. As well as some test conditions defined below in the following table:


| # | Condition | How to reproduce on a real phone |
|---|---|---|
| C1 | Offline at launch, used before | Use the view online → airplane mode → force-stop → open |
| C2 | Offline, view never opened (nothing stored) | Sign in online, never open the view → airplane mode → open it |
| C3 | Offline at launch, signed out | Sign out online → airplane mode → open |
| C4 | Connection lost while on the view | Open the view → airplane mode |
| C5 | Action offline, then reconnect | Airplane mode → act → check the UI → airplane mode off → check a second phone |
| C6 | App killed with queued items | Airplane mode → act → force-stop → airplane mode off → open |
| C7 | Wi-Fi without internet | Join the hotspot of a phone with mobile data off (exercises the 8 s timeouts) |
| C-BT | Bluetooth with no internet | Both phones in airplane mode with Bluetooth turned back on |

### 3.1.2 Eventual Connectivity scenarios

In order to protect our app's views from loosing functionality due to a loss in connection we defined the following eventual connectivity scenarios for each one. 

| Field | Description |
|---|---|
| **ID** | 1. Login View |
| **Event Description** | While in the login view of the application the user will fill out their information yet the app will loose connectivity at some point between the user filling in the text and clicking the log in button|
| **System response** | The application will disable the log in button and will show a message that the connection has been lost and that the user will have to wait for the connection to go back up if they want to log into PlanSync |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | N/A |
| **Storage type** | N/A |
| **Stored data type** | N/A |

## 4. Catching, Multi-threading, Concurrency, and local storage strategies used throughout this sprint.

Before the full list of features used in this sprint we will present the strategies used by each team member for their deliverable.
Flutter:

### 4.1.1 Catching

#### 4.1.1.1 Least Recently Used cache (LRU)

The LRU was used as a means to cache different data in PlanSync. As flutter has no specific implementation of the LRU and also the fact that we as a team wanted to earn the maximum amount of points for this implementation we each implemented a version of the cache as a **Class** object which ownes an _entries LinkedHashMap (flutter's representation of a map) object to represent the queue. The object will basically have two functions which are **put** and **get** which each team member implemented for their views' own necesities, as well as define other tailored parameters (eviction rules, size, etc) for their own cache functionality.

- Tomas: Place Search Cache

<img width="693" height="657" alt="image" src="https://github.com/user-attachments/assets/0400b9c8-4b24-4484-aff8-31aba98294ec" />


#### 4.1.1.2

### 4.1.2 Multithreading

When it comes to flutter it is a bit complicated to use multithreading in the usual format as flutter's applications run on a single thread and prevent branches for parallelism. However there are certain features that model mutlithreading with flutter's own limitations. The ones used are:

1. Isolate: This method allows flutter to create a separate process from the main application to work on a specific task. This is usefull when flutter might need to leave a heavy background process running while also allowing the user to proceed with their use of the app.

### 4.1.3 Concurrency

The two ways we handeled Futures (which are dart's representation of a variable or data that is yet to come) are

1. Async/Await: These reserved words tell dart that the process that is happening within an **Async** function is going to happen asynchronously and that it can continue with other tasks of the app while this one finished. The **await** reserved word can be used to tell a process that we know is asyncronous to wait until it returns so that it can proceed. These words and the use of them is important for things such as db interaction of logic that happens after the user's interaction without the need for an immediate solution viewwise in the app.

2. Handlers:  Handlers in flutter are in practice doing something similar to async await however they are used more like promises in JavaScript with the .then() and .catchError() callers that make them more usefull in scenarios where the Future data needs to be handled immediatly for the return or there is much less asyncronous calls in the functions.