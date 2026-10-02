# Sprint 2

## 1. Business Questions

The BQ that each member implemented are:

### Flutter 
1. Anais: Which people do a user usually invite to a plan?
2. Amelia: Has a user gone more than 3 days without paying what he owes in a plan?
3. Tomas: How long has the user been invited to a plan without giving an RSVP?

## 2. Analytics Pipeline

This is the diagram of our analytics pipeline which will follow a [ELT](https://www.ibm.com/think/topics/elt) (Extract - Load - Transform). It was decided to use this approach against ETL for the following reasons:

1. We have more than one data source (Telemetry, Custom events, Business data, ...) thus it made sense to first have all of that information in one place before applying a transformation since then we can use all the data.
2. ELT allows for faster data movement as the transformations happen at the end allowing for the data to arrive at the data warehouse quickly.

<img alt="Analytics Pipeline" src="https://github.com/user-attachments/assets/1f2f625e-e579-4988-a686-9d782dbef5f7" />

Each step of the pipeline works in the following manner:

1. Extract: 

In this phase the application itself will export two types of data into the pipeline: 

- Behavioral Data: In the form of registered custom events set by us the developers that capture a specific action we might want to know from a user's interaction with the app, or telemetry information from it. 
- Business Data: In the form of documents that are stored in the app's firestore database documents

2. Load

The Firestore database and Firebase analytics will move the raw data into the BigQuery service which will serve as a data warehouse where useful queries and transformations can take place.

3. Transform

The BigQuery service can make queries and transformations on the raw data provided in the previous stage to answer the business questions. This data is then moved on the pipeline in two fronts: The first which involves a Looker studio board which can show the BigQuery transformations in a useful manner (BQ 1,3,4) and then BigQuery itself can go back into the firestore database to store insights which can be showed to the users (BQ 2).

Whenever a business question requires a deeper analysis (i.e Most visited areas) to create the insight then the data will move through the whole pipeline. However if the data is simpler to compute (i.e How many days has a user gone without doing an RSVP) then firestore can make those simple calculation with cloud functions  triggered on document writes providing the insights in a simpler manner.


## 3. Architectural Design

### 3.1 Overall Architecture

#### 3.1.1 Classes Diagram

<img alt="DiagramaClasesFINAL" src="https://github.com/user-attachments/assets/d0f92073-dfc9-41ca-9160-f88cf7c14ae9" />

[Link to image in drive](https://drive.google.com/file/d/1aDVETV9Ae2xQdZ48jxQ00Vi-jK0lzIuy/view?usp=sharing)


This diagram shows the different classes and relations between them that we used throughout this project. We believe that this diagram was necessary for the architecture design of the project as it is the baseline for developing the models and underlying database of the application. The reasoning for the classes set on this diagram are based on the the value proposal that we are offering and the main features covered in the context diagram of the previous sprint. As the viewer can observe the diagram revolves around the user who of course is the main source of information of the application and almost every class depend on it one way or another. The user has access to plans through three relationships: The first being the ownership (one to many), participation (many to many) and invitations (many to many through the invitation class). A user is the creator of many activities and also can like many activities not necessarily his. Then a FriendRequest and Group requests uses the user with regards to the receiving and outgoing ends. Finally user has many reimbursement methods which informs other users on how to repay him during the plan expenses. With regards to the plan itself it has the components already mentioned which allow the plan to exist plus expenses, overdue debts and settlements to offer the user a 'Splitwise' like feeling. Finally the plans and activities are tagged with unique identifiers that allows users in the application to classify them and allows things like the analytics pipeline to offer suggestions to the user. All and all this diagram was made with the user and the plan in mind and allows PlanSync to deliver many features that will be explained in more detail later on. 


#### 3.1.2 Components Diagram

#### 3.1.3 Deployment Diagram

<img width="100%" alt="PlanSync Deployment Diagram drawio" src="https://github.com/user-attachments/assets/4dc72271-0a27-4083-875c-4fb1bd2f7b59" />

### 3.2 Architectural Pattern

We chose the MVVM architectural pattern for PlanSync. This pattern is broadly composed of three pilars:

1. Model: This layer hold the plain domain entities (User, Group, ...).

2. ViewModel: This layer is responsible for the orchestration of business logic by using services or repositories for example, as well as the one responsible for maintaining the state of its assigned view.

3. View: The view layer contains the UI that the final user interacts and observes. Each view has their own ViewModel which will give them all the necessary data that the view needs to show the user.

The specific reasons as to why the selection of this pattern relies on two important facts: First, the View-ViewModel state management felt like it fitted with the business requirements of PlanSync such as how a plan can be updated at any tiem and all the users should get the updated version shown to them. Second the MVVM pattern  separation of concerns logic implies that there is low coupling between layers of the application making development, testing and other situations easily scalable and manageable.

The specific implementations on each framework are as follows:

#### 3.2.1 Flutter Specifications:

1. Model (/models): The models are going to be plain Dart entities.

2. Data repositories (/data): This is the intermediary layer between the ViewModel and the Models. These repositories are going to be in the /data folder and they are going to be the ones in charge of connecting to the database and creating the respective models.

3. Services (/services): These are going to be app wide services exposed to ViewModels that can be reused on different part of the applications. These services can also access the different repositories to get the information similar to the view models with the only difference that they are not responsible for a view's state.

4. ViewModels (/viewmodels): The view models are going to manage view specific business logic as well as the state of their assigned views with the use of flutter's built in ChangeNotifiers. We choose not to introduce a separate domain layer for the ViewMno odels as between the services and the ViewModels' logic the full domain layer would be covered and in favor of keeping the logic lean we choose to skip it.

5. Views (/views): These are going to be flutter widgets that are going to serve as the UI that the user sees and interacts with.

6. Utilities (/utils): Are widgets or functions that many views use and can be recycled and unified for less repetitive code.

The inspiration for this solution is on part thanks to Hungrimind's [video](https://www.youtube.com/watch?v=62P2fbxo45M) on flutter MVVM architecture.

#### 3.2.2 Kotlin Specifications:

1. Model (/model): The models are going to be plain Kotlin data classes, mirroring the same domain entities used on the Flutter side.

2. Data repositories (/data): This is the intermediary layer between the ViewModel and the Models. These repositories live in the /data folder and are in charge of connecting to Firestore and mapping the raw documents into the respective models.

3. Services (/services): These are app wide services exposed to ViewModels that can be reused across different parts of the application, such as a NotificationService or a LocationService wrapping a phone sensor. These services can also access the different repositories to get information, similar to the ViewModels, with the only difference being that they are not responsible for a view's state.

4. ViewModels (/viewmodel): The ViewModels are going to manage view specific business logic as well as the state of their assigned views, using Android's built in androidx.lifecycle.ViewModel together with Kotlin StateFlow. As with the Flutter side, we chose not to introduce a separate domain layer, since between the services and the ViewModels' logic the full domain layer is already covered, and skipping it keeps the logic lean.

5. Views (/ui): These are going to be Jetpack Compose composables that serve as the UI the user sees and interacts with, collecting state from their ViewModel via collectAsStateWithLifecycle() and recomposing reactively when it changes.

We came up with this solution primarily by looking at Android's official [Guide to app architecture](https://developer.android.com/topic/architecture), which recommends this same MVVM based structure as the standard approach for native Android apps.

### 3.3 Design Patterns

Different design patters were chosen to fulfill the necessities of both the architecture in general and the selected architecture design.

#### 3.3.1 Flutter Specifications

**Observer Pattern**

This pattern fits right in with the selection of architecture as the Views (Observers) constantly get updates from the ViewModels (Notifiers) with respect to changes to the application data. This pattern is going to be implemented using flutter's built in ChangeNotifier framework which allows for an observer to receive information from a notifier through notifyListeners(). 

**Singleton Pattern**

This pattern is quite important for the application database management as it is common and a good practice to use dependency injection when dealing with a database access across a project. In that sense, we can create a singleton instance of the Firebase connection which is injected into the repositories as needed to prevent duplicate connections or conflicting listeners on the database.

**Factory Pattern**

PlanSync has a clear intention on its values proposal to help the plan makers and assistant have a good communication in the form of various notifications (RSVP, expenses, etc). Thus, we believe that using a factory to centralize the construction of all these implementation of the abstract idea of a notification is a good idea.

#### 3.3.2 Kotlin Specifications

**Observer Pattern**

This pattern fits the architecture the same way it does on Flutter: the Views (Observers), built as Compose composables, receive updates from the ViewModels (Notifiers) whenever the application data changes. This is implemented using Kotlin StateFlow, which the Views collect through collectAsStateWithLifecycle(), automatically recomposing whenever a new value is emitted.

**Singleton Pattern**

Just as on the Flutter side, managing database access through dependency injection is good practice, so we create a singleton instance of the Firebase connection using a Kotlin object declaration, which Kotlin guarantees to be lazily initialized and thread safe. This instance is injected into the repositories as needed, preventing duplicate connections or conflicting listeners on the database.

**Factory Pattern**

PlanSync's Kotlin implementation follows the same notification strategy as the Flutter app, since users need to be notified about several different events such as RSVPs, expenses and invites, we use a factory to centralize the construction of each of these notification types. Concretely, the notifications are modeled as a Kotlin sealed class hierarchy, and the factory returns the correct subtype based on the event that triggered it.

### 3.3 Tactics

For the tactics we are going to detail some quality atributes and how different design considerations help achieve them

1. Security: User authentication is handled with Firebase Auth, which issues a JWT short-lived token that is given to the app by the Firebase SDK. This token is then used by the application when doing any interaction that needs authentication. Since Firebase Auth manages password storage and hashing we are not responsible for any concerns regarding the possible misuse of that sensitive information in-app.

2. Modifiability: Thanks to the modular architecture of the MVVM pattern the app is assured to have a great level of modifiability going forward should the app grow and allow more features in the future.

3. Availability and Data consistency: The app is going to cache different forms such as plan creation or edition so that if the app loses connection mid-edit then it can still finish the work and publish it once back online.

4. Performance: Queries that involve many objects such as when exploring activities will be paginated to allow a quicker response time from the backend and a more responsive UI feel.

## 4. List of implemented features

### 4.1 Flutter

| Name | Short description | Person in charge | Characteristics |
|-----------|------------|--------------|--------------|
| Login | This feature allows the user to be authenticated into PlanSync via the Firebase Authentication service.| Tomas | Authentication feature |
| Sign up  | This feature allows the user to create a PlanSync account. It authenticates the user after creation via the Firebase Authentication service. | Anais | Authentication feature |
| Recover password | | Amelia | Authentication feature |
| Explore page | | Amelia | Simple Feature |
| Explore map| | Amelia | Feature that uses a sensor, context aware feature, external API feature  |
| My plans page | This feature shows the user a list of their plans in three sections: The upcoming section, the invites section and the past section. Is section is special as it allows the user to see different information. In the upcoming section the user sees the upcoming list of plans and a little note that shows their current attendance status. The invites tab shows the user the plans that he is currently invited to and as UX improvement as a response to the BQ type 2 if the user's RSVP is more than 2 days without reply the user will be shown that fact. Finally the past plans tab allows the user to see the past plans and access other features such as the reviews and expenses. | Tomas | Feature that responds to a BQ type 2 |
| Plan CRUD | This feature allows the user to create and edit the plan to their needs. | Tomas | Simple Feature |
| Invite friends to plan | This feature allows users to invite their friends to a plan which will in turn show in their invited plans inbox mentioned previously | Tomas and Anais | Simple Feature |
| Friend recommendations | This feature allows the user to receive friend and group recommendations when inviting others to a plan, based on previous shared plans and invitations. | Anais | Feature that responds to a type 2 BQ, smart feature |
| Plan expenses CRUD | | Amelia | Simple Feature |
| Split expenses | | Amelia | Simple Feature |
| Plan reviews | This feature allows the user to create or edit a review of a past plan by giving it a rating and a small message | Tomas | Simple Feature |
| My Activities | This feature allows the user to see their activities in three sections: For you, liked, and private. The For you page is a Smart feature that uses the processes Big Query data from the analytics pipeline and suggest a user some activities based on the tags of activities they have previously liked. The other two pages are simple lists of the activities that the user has liked and created respectively. | Tomas | Smart feature  |
| Activities CRUD | This feature allows the user to create, view a detail and edit activities from the my activities or the explore page it uses the camera sensor tu allow the user to take a picture to save as the logo for the activity and uses the GEOAPIFY connection to allow the user to specify the address and location of the activity to be used in other features | Tomas | Feature that uses Sensors, external API feature |
| My groups CRUD | This feature allows users to create groups, view the groups they belong to and each group's detail, and manage group invites. | Anais | Simple Feature |
| My friends CRUD | This feature lets the user view their friends, manage friend requests and view friend's profile detail with reimbursement method information. | Anais | Simple Feature |
| Invite friends | This feature allows the user to send friend requests to other users, the requests show up on the receivers requests page where they can choose to accept or deny. | Anais | Feature that uses a sensor |
| Invite to group | This feature lets users invite friends to a group. The receiver gets a group invite where they can choose to accept or deny. | Anais | Simple Feature |
| Profile page | This feature allows the user to see their profile page and edit it by changing their name, phone or add new reimbursement methods. This page also uses the camera sensor to allow the user to change their profile picture | Tomas | Feature that uses a sensor |
| Change application contrast with low light | This feature allows the app to change contrast when in automatic contrast mode by analysing the light emissions it receives in the frontal camera sensor.| Tomas | Context aware feature |
| Notifications | This feature sends notifications when a user receives a friend request or a group invite. It uses Firebase Cloud Messaging to deliver the messages. | Anais | External API feature |


## 5. Ethics video

## 6. Contributions

The contributions to the subteams can be found in the group's [project](https://github.com/orgs/ISIS-3510-G22/projects/1) which records every pull request and issue that was tackled by the team. The contributions in both subteams can be seen in their pull request for [flutter](https://github.com/ISIS-3510-G22/Flutter/pulls) and [kotlin](https://github.com/ISIS-3510-G22/Kotlin/pulls)


** Note: ** In the flutter repository there was a misscommit with the Node_modules while testing a feature and thus the lines added by a contributor were inflated. However, the group decided to not overwrite the commit history as it was too complicated and a risk to the real commits history which we believe was more important. 


