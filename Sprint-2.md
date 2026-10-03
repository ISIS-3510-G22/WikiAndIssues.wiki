# Sprint 2                                                                                                                                                                                                   
                                                                                                                                                                                                               
  ## 1. Business Questions                                                                                                                                                                                   

  The BQ that each member implemented are:

  ### Flutter
  1. Anais: Which people do a user usually invite to a plan? 

This is a type 2 question and the rationale for this is that PlanSync can show the user a list of recommendations for friends or groups to make the plan making experience more appealing.

  2. Amelia: Has a user gone more than 3 days without paying what he owes in a plan?

This is a type 2 business question and the rationale for this is that you one of PlanSync’s biggest value proposal is to help the user divide the expenses correctly thus by alerting the user when the app identifies that they haven’t payed then the user experience is empowered.

  3. Tomas: How long has the user been invited to a plan without giving an RSVP?

This is a business question type 2 and the rationale is that it replies to the value proposal of the app which is to help users make their plans with more simplicity and thus showing them that they haven’t replied to an RSVP can assure a good user experience.


  ### Kotlin
  1. Maria: What percentage of users confirm their RSVP within 48 hours of receiving a plan invitation?

This is a business question type 2 since depending of the percentage we as PlanSync can improve on the RSVP flow and improve the user experience of those actions 



  2. Valentina: What are the types of activities that a user usually has in their plans?

This is a business question of type 2 and the rationale is that whenever a user is creating plans then it makes sense for PlanSync to be able to recommend activities that are similar to the usual elections to make their experience better.

  3. Andrea: Which type of plan has the best average rating in the user's past plans?

This is a business question type 2 and 4 as altought it was primarily implemented as a type 2 by showing the user the average rating so that they can improve and make similar plans to get a high rating. This could also be sold to organizations to make user appealing plans in the future.


  ## 2. Analytics Pipeline

  This is the diagram of our analytics pipeline which will follow a [ELT](https://www.ibm.com/think/topics/elt) (Extract - Load - Transform). It was decided to use this approach against ETL for the following
   reasons:

  1. We have more than one data source (Telemetry, Custom events, Business data) thus it made sense to first have all of that information in one place before applying a transformation since then we can use
  all the data.
  2. ELT allows for faster data movement as the transformations happen at the end, allowing the data to arrive at the data warehouse quickly.

  <img alt="Analytics Pipeline" src="https://github.com/user-attachments/assets/1f2f625e-e579-4988-a686-9d782dbef5f7" />

  Each step of the pipeline works in the following manner:

  1. Extract:

  In this phase the application itself will export two types of data into the pipeline:

  - Behavioral Data: In the form of registered custom events set by us the developers that capture a specific action we might want to know from a user's interaction with the app, or telemetry information
  from it.
  - Business Data: In the form of documents that are stored in the app's Firestore database.

  2. Load

  The Firestore database and Firebase Analytics will move the raw data into the BigQuery service which will serve as a data warehouse where useful queries and transformations can take place.

  3. Transform

  The BigQuery service can make queries and transformations on the raw data provided in the previous stage to answer the business questions. This data is then moved on the pipeline in two fronts: The first
  involves a Looker Studio board which can show the BigQuery transformations in a useful manner (BQ 1, 3, 4) and then BigQuery itself can go back into the Firestore database to store insights which can be
  shown to the users (BQ 2).

  Whenever a business question requires a deeper analysis (i.e. most visited areas) to create the insight, the data will move through the whole pipeline. However if the data is simpler to compute (i.e. how
  many days a user has gone without doing an RSVP) then Firestore can make those calculations with Cloud Functions triggered on document writes, providing the insights in a simpler manner.

  On the Kotlin side, RSVP events are written to a dedicated Firestore `events` collection every time a user confirms, declines or defers a plan invitation. Each document stores the event type, the plan ID,
  the user ID and a timestamp, which gives BigQuery the raw data needed to compute the RSVP confirmation rate business question.

**Note: In this sprint we decided not to involve looker studio yet.**

  ## 3. Architectural Design

  ### 3.1 Overall Architecture

  #### 3.1.1 Classes Diagram

  <img alt="DiagramaClasesFINAL" src="https://github.com/user-attachments/assets/d0f92073-dfc9-41ca-9160-f88cf7c14ae9" />

  [Link to image in drive](https://drive.google.com/file/d/1aDVETV9Ae2xQdZ48jxQ00Vi-jK0lzIuy/view?usp=sharing)


  This diagram shows the different classes and relations between them that we used throughout this project. We believe that this diagram was necessary for the architecture design of the project as it is the
  baseline for developing the models and underlying database of the application. The reasoning for the classes set on this diagram are based on the value proposal that we are offering and the main features
  covered in the context diagram of the previous sprint. As the viewer can observe the diagram revolves around the user who of course is the main source of information of the application and almost every
  class depends on it one way or another. The user has access to plans through three relationships: ownership (one to many), participation (many to many) and invitations (many to many through the invitation
  class). A user is the creator of many activities and can also like many activities not necessarily their own. Then a FriendRequest and GroupRequest use the user with regards to the receiving and outgoing
  ends. Finally the user has many reimbursement methods which inform other users on how to repay them during plan expenses. With regards to the plan itself it has the components already mentioned which allow
   the plan to exist, plus expenses, overdue debts and settlements to offer the user a Splitwise-like experience. Finally the plans and activities are tagged with unique identifiers that allow users in the
  application to classify them and allow the analytics pipeline to offer suggestions. All in all this diagram was made with the user and the plan in mind and allows PlanSync to deliver many features that
  will be explained in more detail later on.


  #### 3.1.2 Components Diagram

<img width=100% alt="PlanSync_Component_Diagram" src="https://github.com/user-attachments/assets/97e14857-00d2-44cc-9bff-e7675e5a3d6f" />

[Link](https://drive.google.com/file/d/1pXkJDIgPjFNYdp2JiyMaZ87eC4iv-TD9/view?usp=sharing)

This diagram shows the different components that make up PlanSync and the dependencies between them. We believe that this diagram was necessary for the architecture design of the project as it defines how the code of each client is organized and which parts of the system are allowed to talk to each other. The reasoning behind the components set on this diagram is based on the value proposal that we are offering and the features developed so far, which we grouped by area: authentication, explore, plans, expenses, activities, crew and profile. As the viewer can observe, both clients follow the MVVM pattern. In the Flutter client, the views (Flutter widgets) only talk to their ViewModels through Provider, the ViewModels use the repositories of the data layer, and these rely on services, models and utilities such as the debt simplifier used to split expenses with the minimum number of transfers. In the same way, the Kotlin client is organized in Jetpack Compose screens, ViewModels that expose their state, repositories and a location service. Then, only the data layer and the services communicate with the outside: on one side with the phone's hardware (GPS, camera, ambient light sensor, Bluetooth LE and local storage), and on the other side with external map and place services, Geoapify for the Flutter client and Google Places for the Kotlin client. Finally, both clients depend on the backend in Firebase through the Firebase SDK, where Firebase Authentication, Cloud Firestore and Cloud Storage keep the users and their data, Cloud Functions and Firebase Cloud Messaging deliver push notifications, and the analytics pipeline (Firebase Extensions and BigQuery views) writes the recommendations and suggestions back to Firestore. All in all this diagram was made with the separation of responsibilities in mind and allows PlanSync to grow its features without mixing the interface with the data and the services.

  #### 3.1.3 Deployment Diagram

 
<img width=100% alt="PlanSync_Deployment_Diagram (1)" src="https://github.com/user-attachments/assets/a343f64e-fa98-45af-9e89-d71536ed7aaf" />

[Link](https://drive.google.com/file/d/1Yf5Lfy4YCUVE3AZSu-tWic8JOvwTz0Dd/view?usp=sharing)

This diagram shows the different nodes, artifacts and communication channels that make up the deployment of PlanSync. We believe that this diagram was necessary for the architecture design of the project as it defines where each part of the system runs and how both of our clients reach the services that support every feature of the application. The reasoning behind the nodes set on this diagram is based on the value proposal that we are offering and the features built during this sprint, which rely on the user's phone, our Firebase backend and external map and place providers. As the viewer can observe, the diagram revolves around the backend on Firebase / Google Cloud Platform, which almost every feature depends on one way or another. On the client side, the Flutter app is deployed as an Android package that follows an MVVM architecture and uses the phone's GPS, camera, ambient light sensor, Bluetooth LE and local storage, while the native Kotlin app is built with Jetpack Compose and MVVM and uses the device location, the camera and the Android Geocoder, both communicate with the backend over HTTPS through the Firebase SDK. Inside the backend, Firebase Authentication handles sign in, Cloud Firestore stores the business data (users, plans with their expenses, settlements and reviews, activities, friends, groups and the interaction events logged by the Kotlin client) and Cloud Storage keeps the profile and activity photos. Then, writes to Firestore trigger Cloud Functions that send push notifications through Firebase Cloud Messaging when a user receives a friend request or a group invite. With regards to analytics, the Stream Firestore to BigQuery extension copies every change into BigQuery, where our views compute the activity and plan recommendations and the invite suggestions, and the Export BigQuery to Firestore extension writes those results back to Firestore every 24 hours so both apps can offer their smart features, while Looker Studio dashboards query BigQuery directly. Finally, the clients connect to external services: the Flutter app uses the Geoapify REST APIs for address autocompletion, map tiles and plan routes, and the Kotlin app uses the Google Places API for place autocompletion and details. All in all this diagram was made with the user's device and the backend in mind and allows PlanSync to deliver many features that will be explained in more detail later on.

  ### 3.2 Architectural Pattern

  We chose the MVVM architectural pattern for PlanSync. This pattern is broadly composed of three pillars:

  1. Model: This layer holds the plain domain entities (User, Group, etc.).

  2. ViewModel: This layer is responsible for the orchestration of business logic by using services or repositories, as well as for maintaining the state of its assigned view.

  3. View: The view layer contains the UI that the final user interacts with and observes. Each view has its own ViewModel which gives it all the data it needs to show the user.

  The specific reasons for selecting this pattern rely on two important facts: First, the View-ViewModel state management felt like it fit the business requirements of PlanSync, such as how a plan can be
  updated at any time and all users should see the updated version immediately. Second, the MVVM separation of concerns implies low coupling between layers, making development, testing and future changes
  easier to manage.

  The specific implementations on each framework are as follows:

  #### 3.2.1 Flutter Specifications:

  1. Model (/models): The models are going to be plain Dart entities.

  2. Data repositories (/data): This is the intermediary layer between the ViewModel and the Models. These repositories are going to be in the /data folder and they are going to be the ones in charge of
  connecting to the database and creating the respective models.

  3. Services (/services): These are going to be app wide services exposed to ViewModels that can be reused on different parts of the application. These services can also access the different repositories to
   get information, similar to the ViewModels, with the only difference being that they are not responsible for a view's state.

  4. ViewModels (/viewmodels): The ViewModels are going to manage view specific business logic as well as the state of their assigned views with the use of Flutter's built in ChangeNotifiers. We chose not to
   introduce a separate domain layer for the ViewModels as between the services and the ViewModels' logic the full domain layer is already covered, and in favor of keeping the logic lean we chose to skip it.

  5. Views (/views): These are going to be Flutter widgets that serve as the UI the user sees and interacts with.

  6. Utilities (/utils): Are widgets or functions that many views use and can be recycled and unified for less repetitive code.

  The inspiration for this solution is in part thanks to Hungrimind's [video](https://www.youtube.com/watch?v=62P2fbxo45M) on Flutter MVVM architecture.

  #### 3.2.2 Kotlin Specifications:

  1. Model (/model): The models are plain Kotlin data classes, mirroring the same domain entities used on the Flutter side.

  2. Data repositories (/data): This is the intermediary layer between the ViewModel and the Models. These repositories live in the /data folder and are in charge of connecting to Firestore and mapping the
  raw documents into the respective models.

  3. Services (/services): These are app wide services exposed to ViewModels that can be reused across different parts of the application, such as a NotificationService or a LocationService wrapping a phone
  sensor. These services can also access the different repositories to get information, similar to the ViewModels, with the only difference being that they are not responsible for a view's state.

  4. ViewModels (/viewmodel): The ViewModels manage view specific business logic as well as the state of their assigned views, using Android's built in androidx.lifecycle.ViewModel together with Kotlin
  StateFlow. As with the Flutter side, we chose not to introduce a separate domain layer, since between the services and the ViewModels' logic the full domain layer is already covered, and skipping it keeps
  the logic lean.

  5. Views (/ui): These are Jetpack Compose composables that serve as the UI the user sees and interacts with, collecting state from their ViewModel via collectAsStateWithLifecycle() and recomposing
  reactively when it changes.

  We came up with this solution primarily by looking at Android's official [Guide to app architecture](https://developer.android.com/topic/architecture), which recommends this same MVVM based structure as
  the standard approach for native Android apps.

  ### 3.3 Design Patterns

  Different design patterns were chosen to fulfill the necessities of both the architecture in general and the selected architectural design.

  #### 3.3.1 Flutter Specifications

  **Observer Pattern**

  This pattern fits right in with the selection of architecture as the Views (Observers) constantly get updates from the ViewModels (Notifiers) with respect to changes to the application data. This pattern
  is going to be implemented using Flutter's built in ChangeNotifier framework which allows an observer to receive information from a notifier through notifyListeners().

  **Singleton Pattern**

  This pattern is quite important for the application database management as it is common and good practice to use dependency injection when dealing with database access across a project. In that sense, we
  can create a singleton instance of the Firebase connection which is injected into the repositories as needed to prevent duplicate connections or conflicting listeners on the database.

  **Factory Pattern**

  PlanSync has a clear intention in its value proposal to help plan makers and attendees communicate well in the form of various notifications (RSVP, expenses, etc.). We believe that using a factory to
  centralize the construction of all these implementations of the abstract idea of a notification is a good approach.

  #### 3.3.2 Kotlin Specifications

  **Observer Pattern**

  This pattern fits the architecture the same way it does on Flutter: the Views (Observers), built as Compose composables, receive updates from the ViewModels (Notifiers) whenever the application data
  changes. This is implemented using Kotlin StateFlow, which the Views collect through collectAsStateWithLifecycle(), automatically recomposing whenever a new value is emitted.

  **Singleton Pattern**

  Just as on the Flutter side, managing database access through dependency injection is good practice, so we create a singleton instance of the Firebase connection using a Kotlin object declaration, which
  Kotlin guarantees to be lazily initialized and thread safe. This instance is injected into the repositories as needed, preventing duplicate connections or conflicting listeners on the database.

  **Factory Pattern**

  PlanSync's Kotlin implementation follows the same notification strategy as the Flutter app. Since users need to be notified about several different events such as RSVPs, expenses and invites, we use a
  factory to centralize the construction of each of these notification types. Concretely, the notifications are modeled as a Kotlin sealed class hierarchy, and the factory returns the correct subtype based
  on the event that triggered it.

  ### 3.4 Tactics

  For the tactics we are going to detail some quality attributes and how different design considerations help achieve them.

  1. Security: User authentication is handled with Firebase Auth, which issues a short-lived JWT token that is given to the app by the Firebase SDK. This token is then used by the application when doing any
  interaction that needs authentication. Since Firebase Auth manages password storage and hashing, we are not responsible for any concerns regarding the possible misuse of that sensitive information in-app.

  2. Modifiability: Thanks to the modular architecture of the MVVM pattern the app is assured to have a great level of modifiability going forward should the app grow and allow more features in the future.

  3. Availability and Data consistency: The app is going to cache different forms such as plan creation or edition so that if the app loses connection mid-edit it can still finish the work and publish it
  once back online.

  4. Performance: Queries that involve many objects such as when exploring activities will be paginated to allow a quicker response time from the backend and a more responsive UI feel.

  ## 4. List of implemented features

  ### 4.1 Flutter

| Name | Short description | Person in charge | Characteristics |
|------|-------------------|------------------|-----------------|
| Login | This feature allows the user to be authenticated into PlanSync via the Firebase Authentication service. | Tomas | Authentication feature |
| Sign up | This feature allows the user to create a PlanSync account. It authenticates the user after creation via the Firebase Authentication service. | Anais | Authentication feature |
| Recover password | This feature allows users who forgot their password to request a password reset link by email. It validates the email address, uses the Firebase Authentication password reset service and shows clear error messages. | Amelia | Authentication feature |
| Explore page | This feature lets the user discover the public upcoming plans and public activities of PlanSync. Plans recommended by the analytics pipeline appear first with a "For you" label, followed by all the other plans. Users can search by name or tag and filter by tag, date (this week, this month, later), estimated price and average review rating. Each plan shows its photo, estimated cost and rating, and opens its detail when tapped. | Amelia | Smart feature |
| Explore map | This feature uses the phone's GPS to show the user's location on a map together with the public plans and activities within a selectable radius (2, 5 or 10 km). Plans recommended to the user are highlighted in gold and listed first. Tapping a marker opens the plan or activity detail, from which activities can be added to one of the user's plans. | Amelia | Feature that uses a sensor, context aware feature, external API feature |
| My plans page | This feature shows the user a list of their plans in three sections: upcoming, invites and past. The upcoming section shows the list of confirmed plans and a note indicating the user's attendance status. The invites tab shows the plans the user is currently invited to, and as a UX improvement responding to the BQ type 2, if the user's RSVP has gone more than 2 days without a reply the user is shown that fact. The past plans tab allows the user to see past plans and access features such as reviews and expenses. | Tomas | Feature that responds to a BQ type 2 |
| Plan CRUD | This feature allows the user to create and edit plans to their needs. | Tomas | Simple feature |
| Invite friends to plan | This feature allows users to invite their friends to a plan which will then show in their invited plans inbox. | Tomas and Anais | Simple feature |
| Friend recommendations | This feature allows the user to receive friend and group recommendations when inviting others to a plan, based on previous shared plans and invitations. | Anais | Feature that responds to a type 2 BQ, smart feature |
| Plan expenses CRUD | This feature lets the participants of a plan register, edit and delete the plan's expenses, indicating the name, the value, who paid and whether the expense is split among everyone or only some participants. Each participant can also choose which of the reimbursement methods saved in their profile (Bre-B key or bank account) the others should use to pay them in that plan. | Amelia | Simple feature |
| Split expenses | This feature calculates who owes whom in a plan using the minimum number of transfers, shows the preferred reimbursement method of each person with a copy button (and all their methods in a menu), and lets users mark debts as paid. As a UX improvement responding to the BQ type 2 "Has a user gone more than 3 days without paying what they owe in a plan?", debts still unpaid more than 3 days after the plan date are labeled as overdue for the person who is owed, and are stored in Firestore while they remain overdue. | Amelia | Feature that responds to a BQ type 2 |
| Plan route map | This feature shows the activities of a plan in order on a map and draws the real walking or driving route between them using the Geoapify Routing API, together with the total distance and travel time. | Amelia | External API feature |
| Plan reviews | This feature allows the user to create or edit a review of a past plan by giving it a rating and a short message. | Tomas | Simple feature |
| My Activities | This feature allows the user to see their activities in three sections: For you, liked, and private. The For you page is a smart feature that uses processed BigQuery data from the analytics pipeline to suggest activities to the user based on the tags of activities they have previously liked. The other two pages are simple lists of the activities the user has liked and created. | Tomas | Smart feature |
| Activities CRUD | This feature allows the user to create, view the detail of and edit activities from the My Activities or Explore page. It uses the camera sensor to allow the user to take a picture to save as the activity logo, and uses the GEOAPIFY connection to allow the user to specify the address and location of the activity. | Tomas | Feature that uses sensors, external API feature |
| My groups CRUD | This feature allows users to create groups, view the groups they belong to and each group's detail, and manage group invites. | Anais | Simple feature |
| My friends CRUD | This feature lets the user view their friends, manage friend requests and view a friend's profile detail with reimbursement method information. | Anais | Simple feature |
| Invite friends | This feature allows the user to send friend requests to other users. The requests show up on the receiver's requests page where they can choose to accept or deny. | Anais | Feature that uses a sensor |
| Invite to group | This feature lets users invite friends to a group. The receiver gets a group invite where they can choose to accept or deny. | Anais | Simple feature |
| Profile page | This feature allows the user to see their profile page and edit it by changing their name, phone or adding new reimbursement methods. This page also uses the camera sensor to allow the user to change their profile picture. | Tomas | Feature that uses a sensor |
| Change application contrast with low light | This feature allows the app to change contrast when in automatic contrast mode by analysing the light emissions it receives in the front camera sensor. | Tomas | Context aware feature |
| Notifications | This feature sends notifications when a user receives a friend request or a group invite. It uses Firebase Cloud Messaging to deliver the messages. | Anais | External API feature |
| Nearby friends alert | This feature allows users to share live location with their friends. The feature doesn't show the actual location, but it alerts friends when they are nearby (1-2 km radius) | Anais | Context aware feature |


### 4.2 Kotlin

| Name | Description | Person | Characteristics |
|---|---|---|---|
| Login | Authenticates the user via Firebase Auth. Coral background, white card, underline text fields. | Maria | Authentication feature |
| Sign up | Creates a PlanSync account and stores the profile in Firestore. | Valentina | Authentication feature |
| Session persistence | A user with an active session goes straight into the app when it opens, without logging in again. | Andrea | Authentication feature |
| Explore page | Shows a feed of public plans and activities from Firestore. | Valentina | Simple feature |
| Plan Detail | Shows the full detail of a plan: activity timeline, participants, cost and status. | Maria | Simple feature |
| My Plans | Shows plans in three tabs: Upcoming, Pending Invites and Past, fetched from Firestore by user ID. Invitations can be accepted or declined from the Pending Invites tab. | Andrea | Simple feature |
| Shake to refresh | In My Plans, the phone's accelerometer detects a shake and reloads the plans and invitations without pressing any button. | Andrea | Sensor feature |
| Starting tab by state | When My Plans opens, it starts on Pending Invites if the user has pending invitations and on Upcoming otherwise. | Andrea | Context Aware feature |
| Weather forecast | Adds the chance of rain to the date text of the upcoming plans, using the free Open-Meteo API with the coordinates of Bogota. | Andrea | External API feature |
| Manage Splits | Shows what the user owes to each person in a past plan, with a switch to mark each debt as paid. | Andrea | Simple feature |
| RSVP flow | Auto-triggers an RSVP dialog on invited plans. Logs each response to Firestore to feed the RSVP rate BQ. | Maria | BQ type 2 feature |
| Create Plan | Creates a plan with name, date, time, visibility, activities and participant count. GPS pre-fills the location. Cost per person updates live. | Maria | Sensor feature, smart feature |
| Invite to plan | Searches contacts and invites them individually or as a group with a confirmation dialog. | Maria | Simple feature |
| Save plans | Stores the app's data in Firestore for the user profiles, activities, plans, tags, friends, analytics events and the recommendations returned by the pipeline. | Maria | External API feature |
| My Activities | Lists the user's activities with options to view detail or create new ones. | Valentina | Simple feature |
| Activity Detail | Shows full activity detail with options to edit or add to a plan. | Valentina | Simple feature |
| Add to Plan | Attaches an activity to an existing plan and updates Firestore. | Valentina | Simple feature |
| My Crew | Shows groups and friends in two tabs, fetched from Firestore. Avatars show the profile photo when the person has one and their initials otherwise. | Andrea | Simple feature |
| Add Friend | Searches users by username and sends them a friend request. | Andrea | Simple feature |
| Friend Requests | Lists the friend requests the user received and lets them accept or deny each one. | Andrea | Simple feature |
| User Detail | Shows a friend's profile with their reimbursement methods and a button to copy each one. | Andrea | Simple feature |
| Create Group | Creates a new group with a name and a description. Members are invited afterwards from the group detail screen. | Andrea | Simple feature |
| Group Overview | Shows a group's name, description, number of members and the members themselves, with a tile to invite more friends. | Andrea | Simple feature |
| Invite to Group | Lists the friends who can still be invited to a group and sends the invitation. | Andrea | Simple feature |
| Friend ranking when inviting | When inviting friends to a group, the list is sorted by how many plans the user has shared with each friend, so the most frequent ones appear first. | Andrea | Smart feature |
| Group Invites | Lists the group invitations the user received and lets them join or deny each one. | Andrea | Simple feature |
| Profile | Shows profile information and navigates to the edit screen. | Valentina | Simple feature |
| Edit Profile/Profile Picture | Updates user’s information in their profile. Uses the phone’s camera to change the profile picture or the user can select a photo from their library. | Valentina | Sensor feature |
| Add Payment Method | Adds a reimbursement method to the user's Firestore document. | Valentina | Simple feature |
| Create Activity | Creates an activity with name, category, description and address in Firestore. | Valentina | Simple feature |
| Recommend an activity for a plan based on liked activities | When a user is creating a plan, the app recommends them activities based on other activities that they have liked. | Valentina | Smart Feature |
| Recommends activities based on how close they are to them | When a user is browsing activities on the app, the activities closest to their location will appear first and it also shows them how far they are, if they agree to sharing their location. | Valentina | Context Aware feature |
| Places API | The app is connected to and uses the Google Places API to suggest nearby places when the user types an address, and it can autofill the activity's name, address and exact location. | Valentina | External API feature |
| Most liked activity types | With the analytics pipeline, the app recommends public activities with tags that match the ones the user has liked, and shows them as suggestions when the user creates a plan. | Valentina | BQ Type 2 feature |
| Leave a Review | Leaves a rating and message review on a past plan. | Andrea | Simple feature |
| Rating by plan type | Calculates the average rating of each type of plan from the reviews of the plans the user took part in. | Andrea | BQ Type 2 feature |

  ## 5. Ethics video

[Ethics Video - Sprint 2](https://youtu.be/QU3d_pn0jxo)

  ## 6. Contributions

  The contributions to the subteams can be found in the group's [project](https://github.com/orgs/ISIS-3510-G22/projects/1) which records every pull request and issue that was tackled by the team. The
  contributions in both subteams can be seen in their pull requests for [Flutter](https://github.com/ISIS-3510-G22/Flutter/pulls) and [Kotlin](https://github.com/ISIS-3510-G22/Kotlin/pulls).


**Note:** In the flutter repository there was an error with the node_modules which made an imbalance on the lines of code commited. However this error was quickly fixed but the lines remained in the git history. As a group it was decided to not overwrite history to skip that commit as to avoid deleting the complete history ans make it impossible to see the real history of the project