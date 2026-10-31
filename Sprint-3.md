# Sprint 3
 
## 1. Corrections from VV Sprint 2
 
### Flutter:

**MVVM Structure correction**

During the Viva Voce of the Sprint 2 we had a important note from Camilo with regards to the separation of concerns regarding the MVVM pattern more specifically with the model of the application. Before we had the model be singular entities which were the dart equivalent repreesentation of the entities of the backend. Moreover, we had our repositories, functions and services in the root directory of the application doing the functions specified in the previous sprint. Camilo taugh us that it was important to have all of those separate concerns in a singular **Model** folder and that those other folders should be held within it. 
 
With that in mind, we reorganized our folder structure as follows:

* **Models (`/model/models`):** Contains application entities and custom types such as `Expense`, `PlanRoute` and `AuthFailure`.
* **Repositories (`/model/data`):** The single entry point for ViewModels to access the Model layer.
* **Caches (`/model/data/cache`):** Contains LRU caches for routes, place searches and user profiles.
* **Services (`/model/services`):** Handles interactions with backend providers and external SDKs, such as authentication, storage and connectivity.
* **Local Services (`/model/services/local`):** Manages local persistence through SQLite, JSON files and local stores.
* **Business Logic (`/model/logic`):** Contains pure application logic, including debt simplification, overdue calculations, validators and custom splits.
* **ViewModels (`/viewmodels`):** Manages view-specific state and logic through `ChangeNotifier`, including global ViewModels for shared application state.
* **Views (`/views`):** Contains the UI components, shared widgets, formatters and theme configuration.

The previous Utilities (`/utils`) folder was removed, and its contents were distributed across the corresponding layers.

**Authentication through AuthRepository**

We also refactored authentication to improve separation of concerns. Previously, `AuthService` combined Firebase Authentication with user repository operations, and three ViewModels handled Firebase authentication exceptions directly. Now, `AuthService` handles only Firebase Auth, while `AuthRepository` coordinates authentication with `UserRepository.currentUser` and translates provider-specific errors into `AuthFailure`. This allows new authentication providers, such as Google Sign-In, to be added without modifying the ViewModels.

**Editable route ordering**

Following the professor's proposal, we implemented the Reorder stops functionality, which lets participants rearrange the stops on the route map. When the new order is saved, the application updates the stop numbering and recalculates the route. Changes apply to the whole plan and are reflected in the plan details. Only participants with a "going" RSVP can reorder stops, and only in future plans.

### Kotlin:

During the Viva Voce of Sprint 2 we received feedback on both the correctness and the usability of the Kotlin app. We implemented the following corrections.

**1. Plans with a past date could be created.** The app never checked the date the user chose, so a plan could be saved with a day that had already passed. Now the calendar does not let the user pick days before today. When saving, the app also checks the chosen day and hour together, so a time that has already passed today is blocked too. If the plan would be in the past, it is not saved and a message asks the user to change the date or time.

**2. Date shifted by the time zone (UTC) when creating plans.** The calendar returns the chosen day as midnight in UTC, but the app read that moment using the phone's own time zone. In Colombia, which is 5 hours behind UTC, that made it the evening of the day before. So a plan picked for the 15th was saved for the 14th, and it could show the wrong date or end up in the wrong tab. The fix reads the day, month and year of the picked date in UTC, which is how the calendar made it, and then adds the chosen hour and minute in the phone's time zone. Now the plan is saved on the day the user picked, in any time zone. The same logic is used for plans created offline, so they also keep the correct day when they sync.

**3. The Activities view was confusing because its tabs mixed different criteria.** We reorganized it as follows:

- **Rename.** "My Activities" is now "Activities", including in the navigation bar on every screen.
- **All (new tab).** It shows every activity sorted by distance to the user. It has tag filters where several tags can be selected at once, plus an "All tags" chip.
- **For You.** It now shows only the activities recommended by our BigQuery model, in the order of the recommendation. The recommendations are saved on the phone with DataStore, so For You also works without internet.
- **Created.** Each card now shows a Public or Private label, so the user can see which of their activities are visible to others.
- **Private tab removed.** The Created labels replace it.


## 2. Implemented business questions

### Flutter
 
1. Tomas(Flutter): 

| Field | Description |
|---|---|
| **Business question** | What's the distribution of places where plans take place? |
| **Type** | Type 4 (Benefits from data) |
| **Owner** | Tomas Sierra |
| **Rationale** | This is a new **Type 4** business question that we created after the implementation of the sprint 2. We believe this was an important business question to have as the app loads the coordinates of the activites of each plan thanks to the GEOAPIFY connection feature. In that sense we believed our rationale was that for other businessess it would be very valuable to have a visualization of the distributions of places in a map. As an example Uber could see the solution to this BQ and tell their drivers to move towards places with a bigger number of plans in a certain range of dates to have a bigger chance of securing a ride. |
| **Data source** | The coordinates of each activity crossed with each plan of plasync loaded into BigQuery via the export |
| **Where it is shown** | You can see the result in the [flutter analytics LookerStudio board](https://datastudio.google.com/reporting/3b5907d5-73fa-4b0f-ada5-f51c795835b2) |

2. Amelia (Flutter): 

| Field | Description |
|---|---|
| **Business question** | Which cost-splitting methods (equal split, custom amount, itemized) are most and least used, and is any method underused enough to be a candidate for simplification or removal? |
| **Type** | Type 3 (Feature Lifecycle) |
| **Owner** | Amelia Serrano |
| **Rationale** | Expense splitting is a central part of the application's value proposition. Understanding which methods are used most frequently helps identify which features provide the most value to users and where development efforts should be focused. This business question supports feature lifecycle decisions by identifying opportunities to improve, simplify, or potentially remove underused functionality. |
| **Data source** | `plans/{planId}/expenses` exported to BigQuery through the Stream Firestore to BigQuery extension (`firestore_export.expenses_raw_latest`), joined with `plans_raw_latest`. |
| **Where it is shown** | The results are displayed in a Looker Studio report, including charts and tables showing the distribution of expenses by splitting method, total values, percentages, and date filters. |
| **Results** | I identified approximately 39 expenses split equally among all members of the group, 18 split among only some of the members, and 11 with custom amounts. All of these results come from test data, so they do not reflect how the app is actually used; they show that the feature works. |

3. Anais (Flutter):

| Field | Description |
|---|---|
| **Business question** | Which onboarding steps (like connecting a payment method, adding a first friend, creating a first plan) have the lowest completion rate, signaling friction points early in the feature lifecycle?|
| **Type** | Type 3 |
| **Owner** | Anais Castro |
| **Rationale** | This is a Type 3 business question that we implemented because the onboarding flow is where a new user decides whether the app is worth keeping. Connecting a payment method, adding a first friend and creating a first plan are the steps that turn a new account into an active one. Plansync is a social app, so a user who never adds a friend or creates a plan gets no value from it and will probably stop using it. We believed it was important to measure completion at these functionalities rather than only overall retention, because an overall number says users are leaving but not where or why. This tells the team which part of the flow to improve first. Catching these friction points early in the feature lifecycle is cheaper than fixing them after many users have already abandoned the app.|
| **Data source** | The users, plans and friend requests tables, joined to check whether each user has completed each onboarding step, loaded into BigQuery via the export.|
| **Where it is shown** | The results are displayed in a Looker Studio report, including charts and tables showing the distribution of expenses by splitting method, total values, percentages, and date filters. |

### Kotlin

4. Maria (Kotlin):

| Field | Description |
|---|---|
| **Business question** | What days of the week, months and years do users go out on plans the most? |
| **Type** | Type 4 (Benefits from data) |
| **Owner** | Maria Calle |
| **Rationale** | Knowing when people actually go out helps two groups. Users get a hint in Create Plan about the most popular day, which makes picking a date easier. For PlanSync, this information can be offered to venues and activity partners so they can run promotions on peak days, which supports our commission-on-bookings revenue model. The question is about the date of the outing, not the day the plan was created, because the date is what matters to a venue. |
| **Data source** | The `date` field of every plan in Firestore, from both the Kotlin and the Flutter apps. It reaches BigQuery through the Firestore BigQuery export (`plansync-bc8f6.firestore_export.plans_raw_latest`), the same pipeline as our other BQs. |
| **Where it is shown** | The day-of-the-week ranking is published to the Firestore document `insights/popular_days`. The Create Plan screen reads it through `InsightsRepository` and shows a "most popular day to go out" card. If the phone is offline, the card is filled from the local file `popular_days.json` (see 4.2.1.3). |

5. Valentina (Kotlin)

| Field | Description |
|---|---|
| **Business question** | Which onboarding steps (like connecting a payment method, adding a first friend, creating a first plan) have the lowest completion rate, signaling friction points early in the feature lifecycle? |
| **Type** | Type 1 (Telemetry) |
| **Owner** | Valentina Rueda |
| **Rationale** | We believe this is an important business question because PlanSync's value depends on users completing a few key steps while using the app, such as adding friends, creating plans and adding the information of a reimbursement method so the expense split works. If a step has a low completion rate, that step has friction, which means that it could be hard to find or confusing to users, and users who skip these steps are not using the app to its fullest potential. If we know which steps users tend to complete the least, this could help the team decide what to improve. |
| **Data source** | The users, friend_requests, activities and plans collections that are in Firestore are loaded into BigQuery. The, there is a firestore_export.onboarding_steps view that identifies each step in the app and it marks whether the user completed it. |
| **Where it is shown** | You can see the result in the [Kotlin analytics LookerStudio board](https://datastudio.google.com/reporting/dd569d13-70e3-4cc0-b493-70ae132e0fd8). This report shows us that, as of October 30, the step that has the least completion rate in PlanSync is the "Connect a payment method", where only 16.67% of users complete it. |
 
6. Andrea (Kotlin)

| Field | Description |
|---|---|
| **Business question** | What is the distribution of Android OS versions on which our app is installed? |
| **Type** | Type 1 (Telemetry) |
| **Owner** | Andrea Davila |
| **Rationale** | We believe this is an important business question as the Android version decides which features the app can safely use and which phones we have to keep supporting. If most of our users are on recent versions the team can adopt newer APIs with confidence. If a large share is still on old versions we know that dropping support for them would leave many users out. It also helps with testing as it tells us which versions are worth checking on a real phone before a release. |
| **Data source** | The Firebase Analytics SDK in the Kotlin app sends the automatic events (first_open, screen_view, user_engagement) with the device information. The daily export of Firebase Analytics to BigQuery loads them into an analytics dataset of the project plansync-bc8f6. The query counts the distinct users grouped by the operating system version of the device and keeps only the events whose app id is exactly com.example.plansync. The exact match is needed as the Flutter app of the team has the package com.example.plansync.flutter and it is exported to the same dataset. |
| **Where it is shown** | In the Kotlin analytics LookerStudio board, connected live to the BigQuery export. |
 
## 3. Eventual connectivity scenarios 
 
### 3.1.1 Antipatterns and Test conditions
 
The tables in **3.1.2** will reference both the antipatterns, mentioned in chapter 10 of the book. As well as some test conditions defined below in the following table:
 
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
 
**Flutter:**
 
| Field | Description |
|---|---|
| **ID** | 1. Login View |
| **Event Description** | While in the login view of the application the user will fill out their information yet the app will loose connectivity at some point between the user filling in the text and clicking the log in button |
| **System response** | The application will disable the log in button and will show a message that the connection has been lost and that the user will have to wait for the connection to go back up if they want to log into PlanSync |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | Network Only |
| **Storage type** | N/A |
| **Stored data type** | N/A |
 
| Field | Description |
|---|---|
| **ID** | 2. Plan View |
| **Event Description** | The user is on the 'my plans' view and the phone's connection was lost |
| **System response** | The application's ConnectivityService will identify that the connection was lost and the plan's repository will fallback to showing the file local storage and an offline banner of the plans to allow the user to remain on plansync even when offline. The view will refresh as soon as connection is back|
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.6, 7|
| **Caching + retrieving** | Cache local storage, falling back to network  |
| **Storage type** | File local storage when offline defaulting to network when online. Queued editions|
| **Stored data type** | JSON files |
 
| Field | Description |
|---|---|
| **ID** | 3. My Profile View |
| **Event Description** | The user is trying to view and edit their profile yet the phone lost connection before the user could send the edition to the server |
| **System response** | The view will show an offline banner telling the user that the changes will be stored on the phone while the connection comes back and queue the edition to the server. The profile page will fallback to the user's file if present and show a message if not |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.4, 4.6, 5.4 |
| **Caching + retrieving** | File local store cache falling back to network |
| **Storage type** | File local storage when offline defaulting to network when online. Queued editions |
| **Stored data type** | JSON files |
 
| Field | Description |
|---|---|
| **ID** | 4. My activities view |
| **Event Description** | The user is trying to view their activities and the phone stops recieving connectivitiy |
| **System response** | The app will show the user a banner of the connection loss. And the repositories, now knowing that the connection was lost will default to the local db for activities and the acitviities_list so that the user can remain in the page. After the connection is back the repositories will redirect to the firestore backend |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.4, 4.6, 5.4, 7 |
| **Caching + retrieving** | Local database cache falling back to network |
| **Storage type** | Local Relational Database tables |
| **Stored data type** | String, Number, float |
 
| Field | Description |
|---|---|
| **ID** | 5. Create/Edit activities |
| **Event Description** | The user is trying to create/edit an activity when suddendly the phone's connection stopped |
| **System response** | The app will notify the user of the loss of connection and query the changes locally both for the Local db and the images themselves via the image cache. After the user finished creating/editing the app will notify that the operation is waiting to sync and will do so when the connection comes back |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.4, 4.6, 5.4 |
| **Caching + retrieving** | Image Cache, LRU places cache falling back to network |
| **Storage type** | Local Relational Database tables and image cache |
| **Stored data type** | String, Number, float, File |

| Field | Description |
|---|---|
| **ID** | 6. Explore, Explore Map and Public Plan Detail |
| **Event Description** | The user opens Explore, its map or the detail of a public plan without a connection, or loses connectivity while browsing. |
| **System response** | All three views read the last Explore snapshot saved on the phone: Explore hides plans whose dates have passed, the map shows the saved pins (GPS keeps working), and the detail loads activities from the snapshot and photos from the image cache instead of loading indefinitely. Each view shows an offline banner, e.g. "You're offline. Showing plans from your last visit; dates and ratings may have changed." The views reload when the connection returns or when the user refreshes. If nothing was ever saved, the user sees "Connect to discover plans" or "Connect to see plans near you." |
| **Antipatterns avoided** | 2, 3.3, 4.1, 4.4, 4.5, 7 |
| **Caching + retrieving** | Strategy 5 (cache first, then network) + image cache (`CachedNetworkImage`) + map tile cache |
| **Storage type** | Local file (`explore.json`) + preferences (filters and map radius) |
| **Stored data type** | JSON files (`ExploreSnapshot`, `List<Activity>`) |

| Field | Description |
|---|---|
| **ID** | 7. Plan Route View |
| **Event Description** | The user opens a plan's route, switches between walking and driving, or reorders the stops while offline. |
| **System response** | The route is looked up in the LRU cache, then in the file saved for that plan and mode, then on the network (8-second timeout, decoded in an isolate). If none is available, the map draws straight lines with "The real route needs a connection." Map areas already viewed still load. A new stop order is saved in the local copy of the plan, queued, and marked "Waiting to sync" until it reaches the other participants. |
| **Antipatterns avoided** | 4.1, 4.2, 4.6, 5.4, 7, 9 |
| **Caching + retrieving** | Custom LRU cache limited by total route points + map tile cache valid for 30 days |
| **Storage type** | Local file per plan and mode (`routes/<planId>_<mode>.json`) + `split_outbox` write queue |
| **Stored data type** | JSON files (`PlanRoute`), `List<String>` (stop IDs) |

| Field | Description |
|---|---|
| **ID** | 8. Plan Expenses View |
| **Event Description** | The user opens a plan's expenses or chooses their payment method while offline. |
| **System response** | The list, the total and each person's payment methods load from the local database, with the banner "You're offline. Showing expenses as last saved." If the plan was never saved, the view shows "Connect to load this plan's expenses." A chosen payment method is saved on the phone, queued, and confirmed to the user with a message. |
| **Antipatterns avoided** | 2, 3.3, 4.5, 4.6, 7, 9 |
| **Caching + retrieving** | Local first, then server (only server responses update the local copy, never Firebase's cache) |
| **Storage type** | Local relational database (SQLite) + `split_outbox` write queue |
| **Stored data type** | `List<Expense>`, `Map<String, String>` |

| Field | Description |
|---|---|
| **ID** | 9. Manage Splits View |
| **Event Description** | The user opens a plan's splits, or marks a debt as paid or undoes it, while offline. |
| **System response** | Debts are calculated on the phone with `simplifyDebts` from the local expenses and payments, with the banner "You're offline. Balances use the expenses saved on your phone." A new payment gets an ID generated on the phone, so resending it never duplicates it, and it can be undone even while it is still queued. |
| **Antipatterns avoided** | 2, 4.5, 4.6, 7, 9 |
| **Caching + retrieving** | Local first, then server |
| **Storage type** | Local relational database (SQLite) + `split_outbox` write queue |
| **Stored data type** | `List<SplitRow>` (calculated), `Settlement` |

| Field | Description |
|---|---|
| **ID** | 10. Create/Edit Expense View |
| **Event Description** | The user saves, edits or deletes an expense while offline, including custom amount splits. |
| **System response** | The change appears immediately with the label "Waiting to sync" and is queued. The banner reads "You're offline. Expenses you save or delete stay on your phone and sync when you're back online." If the edited expense was deleted by another participant in the meantime, the edit is discarded and the user is notified. |
| **Antipatterns avoided** | 1, 2, 4.6, 9 |
| **Caching + retrieving** | N/A |
| **Storage type** | SQLite + `split_outbox` write queue |
| **Stored data type** | `Expense` |

| Field | Description |
|---|---|
| **ID** | 11. Reset Password View |
| **Event Description** | The user tries to send the reset email without a connection, or on Wi-Fi without internet access. |
| **System response** | The send button is disabled and the typed email is kept, with the message "Sending the reset email needs a connection. Your email stays here." The button is enabled again when the connection returns. On Wi-Fi without internet, the request stops after 8 seconds instead of loading indefinitely. |
| **Antipatterns avoided** | 1.2, 3.1, 7 |
| **Caching + retrieving** | N/A |
| **Storage type** | N/A |
| **Stored data type** | N/A |

**Kotlin:**

| Field | Description |
|---|---|
| **ID** | 1. Explore View |
| **Event Description** | The user is exploring public plans and the phone loses connection, or opens the view without connection |
| **System response** | The view shows an offline banner and the plans saved on the phone. Search and filters still work. If nothing was saved, it shows a message asking the user to connect. When the connection comes back, the plans are reloaded |
| **Antipatterns avoided** | Blocked app, Stuck progress notification, Non-informative message, Lost content, Unavailable functionality after connection recovery |
| **Caching + retrieving** | Cache then network |
| **Storage type** | File local storage |
| **Stored data type** | JSON files |

 
| Field | Description |
|---|---|
| **ID** | 2. Create Plan View |
| **Event Description** | The user fills in the plan creation form but loses connectivity before tapping Save (C4), saves while offline and then reconnects (C5), or closes the app with the plan still queued (C6). |
| **System response** | The screen keeps working offline and shows "You're offline — plan will save when reconnected". The activity picker is filled from the activities saved on the phone, GPS still detects the location, and if the address can't be looked up the coordinates are kept as the location. On Save, the ViewModel generates the plan's UUID on the client and queues a `PendingAction.CreatePlan` in `OfflineSyncService`. It then clears the draft and shows a "Saved offline" dialog, which the user can dismiss to stay on the screen. When the connection returns, `syncNow()` uploads the plan with the same ID (so it can never be created twice) and logs the `plan_created` event, and the pending state is cleared. If the server rejects the plan, a message tells the user which item failed. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | `PlanDraftRepository` saves the form to DataStore Preferences on every change and restores it when the screen opens, so the user can leave halfway and pick up where they left off. |
| **Storage type** | DataStore Preferences, plus the offline action queue saved as a JSON file through `PendingActionRepository` |
| **Stored data type** | The draft fields (name, date, hour, minute, location, participant count, visibility, activityIds, origin and sourceId), plus the serialized `CreatePlan` pending action |
 
| Field | Description |
|---|---|
| **ID** | 3. Invite Friends/Groups View |
| **Event Description** | The user opens the Invite screen offline after having used it before (C1), opens it offline without ever having loaded contacts (C2), or taps Invite while offline and then reconnects (C5). |
| **System response** | `InviteRepository` asks Firestore with `Source.SERVER` and an 8 second timeout. If that fails, the friends list is read from the local file `contacts_<uid>.json`, so the screen still works offline under the banner "You're offline — invites will sync when reconnected". If there is no file yet, `neverCached = true` shows "You're offline and no contacts are cached yet" instead of a silent empty list. Tapping Invite offline marks the contact as Invited right away, queues a `PendingAction.SendInvite` and shows "Invite queued — will be sent when back online". When the connection returns, `InviteViewModel` runs `syncNow()`, reloads the list and clears the banner. If the server rejects the invite, a Snackbar explains it and the list is reloaded, so the contact no longer shows as Invited. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4 |
| **Caching + retrieving** | Every successful fetch rewrites `contacts_<uid>.json`. The file stores contacts without the plan-specific "invited" mark, because the same friends list is reused across plans. Avatars are cached by Coil (see 4.2.2.2). |
| **Storage type** | Local JSON file per user, plus the offline action queue saved as a JSON file through `PendingActionRepository` |
| **Stored data type** | Each contact's id, name, handle and photo URL, plus the serialized `SendInvite` pending action with the planId and contactId |
 
 
| Field | Description |
|---|---|
| **ID** | 4. Plan Detail View |
| **Event Description** | The user opens a plan they have seen before while offline (C1), opens a plan that was never loaded on this phone (C2), loses the connection while on the plan (C4), is on Wi-Fi without internet (C7), or answers the RSVP offline and then reconnects (C5). |
| **System response** | `PlanRepository.getPlan()` asks Firestore with `Source.SERVER` and an 8 second timeout on `Dispatchers.IO`. If it times out or fails, `roomFallback()` reads the plan from the local Room database and the screen shows "You're offline — showing cached data". If Room has nothing either, `neverLoaded = true` shows "Connect to the internet to load this plan." instead of an endless spinner. An RSVP answered offline is queued as `PendingAction.SetRsvp` and the banner "RSVP saved offline — will sync when reconnected" appears. When the connection returns, the ViewModel runs `syncNow()`, reloads the plan and clears the banner. If the server rejects the RSVP, a Snackbar explains it without hiding the plan. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4 |
| **Caching + retrieving** | Every successful Firestore fetch writes the plan, its activities and its participants to the `plans`, `plan_activities` and `participants` tables in Room on `Dispatchers.IO`. Participant profiles are also kept in an LRU cache and avatars in Coil's cache (see 4.2.2). |
| **Storage type** | Room, a local SQLite relational database, plus the offline action queue for RSVPs |
| **Stored data type** | Plan metadata, activity list and participant list, plus the serialized `SetRsvp` pending action |
 
 
| Field | Description |
|---|---|
| **ID** | 5. Login View (Kotlin) |
| **Event Description** | The user opens the app offline while already signed in (C1), opens it offline while signed out (C3), or loses the connection while typing their email and password (C4). |
| **System response** | If a Firebase session already exists, the app skips Login and opens directly, so the rest of the app can show its saved data. If there is no session, Login needs the network: `LoginViewModel` listens to `NetworkMonitor.isOnline` and disables the Log In button while offline, with the banner "You're offline — login requires a connection". Whatever the user typed stays in the fields. When the connection returns, the button turns back on by itself without the user tapping anything. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | N/A. Credentials are never stored by the app; the existing Firebase session is what lets a signed-in user in offline. |
| **Storage type** | N/A |
| **Stored data type** | N/A |
 
 
| Field | Description |
|---|---|
| **ID** | 6. My Plans View |
| **Event Description** | The user is on the my plans view and the connection of the phone was lost, or the user opens the view while the phone is offline |
| **System response** | The NetworkMonitor of the application will identify that the connection was lost and the view model will fallback to showing the plans saved in a local file along with an offline banner, so the user can remain on PlanSync even when offline. If the phone says it is online but the request does not answer in 8 seconds the saved plans are shown too. If the user answers an invitation while offline the answer is queued and the plan moves to upcoming right away. The queue is sent and the view refreshes as soon as connection is back |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.6, 7 |
| **Caching + retrieving** | Weather ArrayMap cache |
| **Storage type** | File local storage when offline defaulting to network when online. Queued answers to invitations |
| **Stored data type** | JSON files |
 
| Field | Description |
|---|---|
| **ID** | 7. My Crew View |
| **Event Description** | The user is on the my crew view and the phone stops receiving connectivity, or the user opens the view while the phone is offline |
| **System response** | The app will show the user a banner of the connection loss. And the view model, now knowing that the connection was lost, will default to the local db for the groups and friends and to the saved values for the tab and the counters, so that the user can remain in the page. The buttons to create groups and to see group invites are disabled while offline and the banner tells the user that group functionalities are not available. If the phone says it is online but the request does not answer in 8 seconds the saved crew is shown too. After the connection is back the view model will redirect to the firestore backend |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.6, 7 |
| **Caching + retrieving** | Users LRU cache |
| **Storage type** | Local Relational Database tables and Preferences |
| **Stored data type** | String, Number, Boolean |
 
| Field | Description |
|---|---|
| **ID** | 8. Leave a Review |
| **Event Description** | The user is writing a review of a past plan when suddenly the connection of the phone stopped |
| **System response** | The app will notify the user of the loss of connection and save the review in a queue in a local file instead of sending it. The screen closes so the button does not hang and if the user opens the review again it shows what they wrote. When the connection comes back the queue is sent and the review is saved in the server |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.4, 4.6, 5.4 |
| **Caching + retrieving** | N/A |
| **Storage type** | File local storage. Queued reviews |
| **Stored data type** | JSON files |
 
| Field | Description |
|---|---|
| **ID** | 9. Friend Requests View |
| **Event Description** | The user is trying to accept or deny a friend request when suddenly the connection of the phone stopped, or the user opens the view while the phone is offline |
| **System response** | The view will show an offline banner and the list of requests will fallback to the saved list in a local file. When the user accepts or denies a request the answer is queued, the request disappears from the list and the counter in my crew goes down. If the phone says it is online but the answer does not complete in 8 seconds the answer is queued too. When the connection comes back the queue is sent and the new friend shows in my friends |
| **Antipatterns avoided** | 1.1, 2, 3.1, 4.3, 4.4, 4.6, 5.4 |
| **Caching + retrieving** | N/A |
| **Storage type** | File local storage when offline defaulting to network when online. Queued answers |
| **Stored data type** | JSON files |

| Field | Description |
|---|---|
| **ID** | 10. Activities View |
| **Event Description** | The user is browsing their activities and the phone loses connection, or opens the view without connection |
| **System response** | The view shows an offline banner with the time of the last update of the activities shown and keeps showing the activities saved on the phone. Tabs, tag filters and distance sorting still work. If nothing was saved, it shows a message asking the user to connect. When the connection comes back, the queued changes are uploaded and the list is reloaded |
| **Antipatterns avoided** | Blocked app, Stuck progress notification, Non-informative message, Lost content, Unavailable functionality after connection recovery, Unexpected result from background process |
| **Caching + retrieving** | Cache then network. LRU cache for single activities |
| **Storage type** | Room relational database and DataStore Preferences |
| **Stored data type** | Activities, likes and tags tables. Last update time and recommended ids |

| Field | Description |
|---|---|
| **ID** | 11. Activity Detail View |
| **Event Description** | The user is viewing an activity and wants to like or delete it, but the phone lost connection before the change could be sent to Firestore. |
| **System response** | The view shows the activity saved on the phone with an offline banner telling the user that likes will sync when the connection comes back. The like or delete is applied on the phone and queued to the server, and a message confirms it. However, changing the activity’s photo is disabled until the connection is reestablished. |
| **Antipatterns avoided** | Blocked app, Non-informative message, Lost content, Non-existent result notification, Unavailable functionality after connection recovery, Unclear behavior, Unexpected result from background process |
| **Caching + retrieving** | Cache then network. LRU cache, then Room. Images are cached with Coil |
| **Storage type** | Room relational database and LRU cache. Queued actions in a local file |
| **Stored data type** | Activity rows and JSON files |

| Field | Description |
|---|---|
| **ID** | 12. Create Activity View |
| **Event Description** | The user is creating or editing an activity, but the phone lost connection before the user could send it to the DB. |
| **System response** | The view shows an offline banner telling the user to type the address manually and that the activity will upload when the connection comes back. When the user taps “Save”, the activity is stored on the phone and queued to the server with an ID generated on the phone, so it is never created twice. A message confirms it was saved on the phone |
| **Antipatterns avoided** | Blocked app, Non-informative message, Non-existent result notification, Unavailable functionality after connection recovery, Unclear behavior, Unexpected result from background process |
| **Caching + retrieving** | Cache, falling back to network for the place search using an ArrayMap |
| **Storage type** | ArrayMap in memory and Room. Queued activity in a local file |
| **Stored data type** | Place search results, activity rows and JSON files |

| Field | Description |
|---|---|
| **ID** | 13. My Profile View |
| **Event Description** | The user is viewing their profile without connection, or tries to log out with changes that were not sent to the server |
| **System response** | The view shows an offline banner and the profile saved on the phone, including the changes that are still queued. If the user logs out with pending changes, an alert warns them that those changes will sync the next time they log in with internet |
| **Antipatterns avoided** | Blocked app, Non-informative message, Lost content, Unavailable functionality after connection recovery, Unexpected result from background process |
| **Caching + retrieving** | Network falling back to cache |
| **Storage type** | File local storage when offline, defaulting to network when online |
| **Stored data type** | JSON files |

| Field | Description |
|---|---|
| **ID** | 14. Edit Profile View |
| **Event Description** | The user is trying to edit their profile or delete a payment method yet the phone lost connection before the user could send the edit to the server |
| **System response** | The view shows an offline banner telling the user that the changes will be stored on the phone until the connection comes back, and queues the edit to the server. A message confirms it was saved offline. Changing the photo is disabled until the connection comes back |
| **Antipatterns avoided** | Blocked app, Non-informative message, Non-existent result notification, Unavailable functionality after connection recovery, Unclear behavior, Unexpected result from background process |
| **Caching + retrieving** | Network falling back to cache |
| **Storage type** | File local storage. Queued edits |
| **Stored data type** | JSON files |

| Field | Description |
|---|---|
| **ID** | 15. Add Payment Method View |
| **Event Description** | The user is adding a payment method, but the phone lost connection before the user could send it to the server |
| **System response** | The view shows an offline banner telling the user that the account will be saved on the phone and synced when the connection comes back. The account is queued to the server and shows up in the profile right away. A message confirms it was saved on the phone. |
| **Antipatterns avoided** | Blocked app, Non-informative message, Non-existent result notification, Unexpected result from background process |
| **Caching + retrieving** | N/A |
| **Storage type** | Queued edits in a local file |
| **Stored data type** | JSON files |
 
## 4. Local storage, Caching, Multi-threading, and Concurrency strategies used throughout this sprint.
 
Before the full list of features used in this sprint we will present the strategies used by each team member for their deliverable. In this list we will present the definition of each strategy and an exploration of one place that they were used on the app. However, in the feature table on section **5.** below we will document the full use of these strategies on each feature.
 
Flutter:
 
### 4.0.1 Queue for sending data
 
This is a strategy we used to manage the facts that many requests for our application are user interactible (i.e the plan creation form) thus it was important for us to allow an offline storage of all those request that should resolve once the connection comes back on. The implementation of this strategy was two abstract classes `WriteQueue` and `PendingWrite`. 
 
The `PendingWrite` class is basically an entry of the queue looks like this:
 
```dart
class PendingWrite<K extends Enum> {
  final int? id;
  final K kind;
  final String docId;
  final Map<String, dynamic> payload;
 
  const PendingWrite({
    this.id,
    required this.kind,
    required this.docId,
    required this.payload,
  });
}
```
 
It holds and `id` which is the identifier of that entry in the queue. `kind` which is an abstract enum allowing for the event to have a specific action (write, like, delete, etc). `docId` which is the document id of firebase and finally the payload which can basically be any json by transforming a map into it.
 
With this the `WriteQueue` abstract class then has 4 important methods.
 
1. `start()`: This method starts the queue and listens to the connectivity repository for changes in the connectivity status of the application to call the `flush() method`
2. `flush()`: This calls the method `send()` for all the enqueued PendingWrites.
3. `sumbit()`: This method queues another PendingWrite to the queue or sends if online.
4. `send()`: Sends the PendingWrite 

What this abstraction lets us implement queues repositories for each function we might need (i.e Edit activity, edit profile, send friend request) and altought itself isn't responsible for the business logic (that's the repositories' job) it will save any type of implementation we give it and take ask the repositories to send the information when the connection allows it.

##### Amelia - Expenses, payments and route order queue

For the expenses, payments, payment methods and route order features I implemented the SplitOutboxRepository, which is a subclass of the shared WriteQueue. Since the base class follows the Template Method pattern, it is the one in charge of saving, sending or queueing, retrying and emptying the queue in FIFO order. This means my subclass only had to define its own kinds, the send() method and describeDropped(), which tells the user what happened when a write had to be discarded.

The writes are saved in the split_outbox table with the columns id, kind, docId and payload, and the kinds are stored by name: expenseSave, expenseDelete, settlementAdd, settlementRemove, paymentChoose and planReorder. The docId has the form \<planId\>/\<id\>, which lets the app know whether a plan has pending writes without querying the database:

```dart
class SplitOutboxRepository extends WriteQueue<SplitWriteKind> {
  SplitOutboxRepository._internal()
      : super('split_outbox', SplitWriteKind.values);
  static final instance = SplitOutboxRepository._internal();

  static String docId(String planId, String id) => '$planId/$id';

  bool hasPendingFor(String planId) =>
      pendingDocIds.any((id) => id.startsWith('$planId/'));

  @override
  Future<void> send(PendingWrite<SplitWriteKind> write) async {
    final payload = write.payload;
    final planId = payload['planId'] as String;
    await switch (write.kind) {
      SplitWriteKind.expenseSave => _sendExpense(planId, payload),
      SplitWriteKind.expenseDelete =>
          _expenses.delete(planId, payload['expenseId'] as String),
      // settlementAdd, settlementRemove, paymentChoose, planReorder…
    };
  }
}
```

To avoid duplicates, the IDs are generated on the phone with doc().id and written with set, so sending the same write twice never creates a second document. Edits use update instead, so if another participant deleted an expense while I was editing it offline, the edit fails with not-found and is discarded with a notice to the user. The repositories reach the queue through a getter instead of a field, because the queue's constructor creates repositories itself. The queue starts in AuthGate, and it is checked and cleared when the user signs out in ProfileViewModel.

The repositories hide the queue completely, so the ViewModels never see a PendingWrite. This is the save method of the ExpenseRepository:

```dart
// ExpenseRepository
Future<bool> save(String planId, Expense expense, {required bool isNew}) async {
  await _local.saveExpense(planId, expense);
  return _queue.submit(PendingWrite(
    kind: SplitWriteKind.expenseSave,
    docId: SplitOutboxRepository.docId(planId, expense.id),
    payload: {'planId': planId, 'isNew': isNew, 'expense': expense.toJson()},
  ));
}
```

First the expense is saved locally so the view can show it immediately, and then it is submitted to the queue, which sends it right away if the phone is online or keeps it until the connection comes back.
 
### 4.1.1 Local Storage
 
For local storage we used various strategies that helped solve different features throughout the app.
 
#### 4.1.1.1 Local Relational Database
 
PlanSync used a local relational database for doing local storage of certain data used in the app such as activities, .... . The initialization of the local storage db took place in the `local_database.dart` file where the tables of the database where instantiated. The reason we made this a single shared file was so that the app didn't have to use multiple instances of the db singleton and the shared logic stayed in a single file. As the name of the strategy states this is basically a second backend for the application in where there is stored data and the repositories can access them through the local_store repositories instead of the usual firebase backend when needed.
 
##### Tomas - Activities through local relational database

In order to protect the features relating to activities with a local db the following tables were created:
 
```mermaid
erDiagram
    activities ||--o{ activity_lists : "activityId"
    activities {
        TEXT id PK
        TEXT ownerId
        TEXT name
        TEXT address
        REAL expectedPrice
        TEXT notes
        TEXT tags "JSON list"
        TEXT visibility "private | public"
        TEXT likedBy "JSON list"
        TEXT photoUrl "nullable"
        REAL lat "nullable"
        REAL lng "nullable"
    }
    activity_lists {
        TEXT uid PK
        TEXT list PK "owned | liked | recommended"
        TEXT activityId PK, FK
        INTEGER position
    }
```
 
**`activities`**
 
| Column | Type | Constraint |
|---|---|---|
| `id` | TEXT | PRIMARY KEY |
| `ownerId` | TEXT | NOT NULL |
| `name` | TEXT | NOT NULL |
| `address` | TEXT | NOT NULL |
| `expectedPrice` | REAL | NOT NULL |
| `notes` | TEXT | NOT NULL |
| `tags` | TEXT | NOT NULL (JSON-encoded `List<String>`) |
| `visibility` | TEXT | NOT NULL (`private` / `public`) |
| `likedBy` | TEXT | NOT NULL (JSON-encoded `List<String>`) |
| `photoUrl` | TEXT | nullable |
| `lat` | REAL | nullable |
| `lng` | REAL | nullable |
 
**`activity_lists`**
 
| Column | Type | Constraint |
|---|---|---|
| `uid` | TEXT | NOT NULL, PK |
| `list` | TEXT | NOT NULL, PK (`owned` / `liked` / `recommended`) |
| `activityId` | TEXT | NOT NULL, PK, REFERENCES `activities(id)` |
| `position` | INTEGER | NOT NULL |
 
###### Example
 
`activities`
 
| id | ownerId | name | expectedPrice | tags | visibility | likedBy |
|---|---|---|---|---|---|---|
| `a1` | `u_tomas` | Picnic in Simón Bolívar | 0 | `["outdoors","free"]` | public | `["u_tomas"]` |
| `a2` | `u_anais` | Andrés Carne de Res | 120000 | `["food","night"]` | public | `["u_tomas","u_amelia"]` |
| `a3` | `u_amelia` | Monserrate hike | 30000 | `["outdoors"]` | public | `[]` |
 
`activity_lists`
 
| uid | list | activityId | position |
|---|---|---|---|
| `u_tomas` | owned | `a1` | 0 |
| `u_tomas` | liked | `a1` | 0 |
| `u_tomas` | liked | `a2` | 1 |
| `u_tomas` | recommended | `a3` | 0 |
 
Reading the **Liked** tab:
 
```sql
SELECT a.* FROM activities a
JOIN activity_lists l ON l.activityId = a.id
WHERE l.uid = 'u_tomas' AND l.list = 'liked'
ORDER BY l.position
```
 
→ `a1` (Picnic in Simón Bolívar), `a2` (Andrés Carne de Res)
 
The reasoning for this design was to allow the local backend to maintain the existing relationship of the activities as they can be (liked, private, or recommended) while simplifying the need to make query of filtering a single table to diferentiate the three tabs and thus a second auxiliary table activities_list was used.
 
Other than this I had to define the queries which were going to be used by the activity repository one of them being the list which uses the query above to return the list of activities of a certain tab:
 
```dart
Future<List<Activity>> list(String uid, ActivityList list) async {
    final db = await LocalDatabase.instance;
    final rows = await db.rawQuery(
      '''
      SELECT a.* FROM activities a
      JOIN activity_lists l ON l.activityId = a.id
      WHERE l.uid = ? AND l.list = ?
      ORDER BY l.position
      ''',
      [uid, list.name],
    );
    return rows.map(_fromRow).toList();
```
 
In the repository itself uses this implementation in the _savedThenServer function which is an auxiliary functions to other methods of the repository:
 
```dart
Stream<List<Activity>> _savedThenServer(
    String uid,
    ActivityList list,
    Query<Map<String, dynamic>> query,
  ) async* {
    yield await _local.list(uid, list);
    yield* query
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final activities = snapshot.docs.map(_fromDoc).toList();
          await _local.saveList(uid, list, activities);
          return activities;
        });
  }
```
 
As we can see this function actually uses an interesting implementation of concurrency which is discussed in the section **4.1.4**
 
##### Anais - Crew through local relational database

The crew schema has three main tables:
- people stores person details, with id as the primary key.
- crew_groups stores group details, also keyed by id.
- group_members links people to groups. Its composite primary key prevents duplicate rows for the same person and group. Its status distinguishes actual members from invitees.

```SQL
CREATE TABLE group_members (
  groupId TEXT NOT NULL REFERENCES crew_groups(id),
  userId TEXT NOT NULL REFERENCES people(id),
  status TEXT NOT NULL CHECK (status IN ('member', 'invited')),
  PRIMARY KEY (groupId, userId)
)
```
 
This relationship lets the app query group membership without copying a full person or group into each membership row.
 
In crew_local_store.dart, friends() reads only rows marked as friends:
 
```dart
final rows = await db.query(
  'people',
  where: 'is_friend = 1',
  orderBy: 'name COLLATE NOCASE, lastName COLLATE NOCASE',
);
```
 
When saving the friend list, the store uses a transaction: it clears the prior friend flags, writes the new friend details, then marks that a result has been saved. The transaction keeps these related updates together.
 
```dart
await db.transaction((txn) async {
  await txn.update('people', {
    'is_friend': 0,
    'email': null,
    'phone': null,
    'methods': null,
  });
 
  for (final friend in friends) {
    await _saveUser(
      txn,
      friend,
      isFriend: true,
      includePrivateFields: true,
    );
  }
 
  await txn.insert('crew_cache_state', {
    'cacheKey': 'friends_saved',
    'value': 1,
  }, conflictAlgorithm: ConflictAlgorithm.replace);
});
```
 
_saveUser stores email, phone, and reimbursement methods only when includePrivateFields is true. This is how the directory can keep basic profile details while contact details are kept for friends.
 
saveGroups() writes group records and their membership rows in a transaction. Membership rows use status = 'member'; invited users are stored separately with status = 'invited'.
 
```dart
await txn.insert('group_members', {
  'groupId': group.id,
  'userId': userId,
  'status': 'member',
}, conflictAlgorithm: ConflictAlgorithm.replace);
```
 
The groups() query joins the group and membership tables, returning only groups where the user is an accepted member:
 
```SQL
SELECT DISTINCT g.id, g.name, g.description
FROM crew_groups AS g
INNER JOIN group_members AS gm ON gm.groupId = g.id
WHERE gm.status = 'member'
ORDER BY g.name COLLATE NOCASE
```
 
This is a good example of why the data is relational: the app can combine the group and membership records using a SQL join.
 
memberCounts() groups membership rows by group ID and counts only accepted members. Invited users do not inflate the count.
 
```SQL
SELECT groupId, COUNT(*) AS memberCount
FROM group_members
WHERE status = 'member'
GROUP BY groupId
```
 
This lets the app calculate all saved counts in one local query rather than making a separate server count request for each group.
 
crew_cache_state records whether a friends or groups result has been saved. That lets the UI distinguish “the saved list is empty” from “this device has never loaded the list,” which supports the different empty and connection-required messages.

##### Amelia - Expenses, payments and people through local relational database

For the expenses features I used the local relational database because expenses, settlements (the payments between participants) and people are all related through the plan, and the debts of each person come from crossing them. Keeping them in a file would have forced me to rewrite the whole list every time a single expense changed, while with tables I can update only the row that changed. These tables live in split_local_store.dart and are created in the shared local_database.dart.

The tables I created are expenses, settlements, plan_people (which stores each person's payment methods as JSON together with the chosen_method_id), split_saved and split_outbox, which is the table of the queue explained in **4.0.1**:

```sql
CREATE TABLE expenses (
  id TEXT PRIMARY KEY, plan_id TEXT NOT NULL, name TEXT NOT NULL,
  value REAL NOT NULL, paid_by_id TEXT NOT NULL, created_at INTEGER NOT NULL,
  split_among TEXT NOT NULL,
  split_method TEXT NOT NULL DEFAULT 'equal',   -- v9
  custom_amounts TEXT NOT NULL DEFAULT '{}'     -- v9
)

CREATE TABLE split_saved (plan_id TEXT NOT NULL, list TEXT NOT NULL,
  PRIMARY KEY (plan_id, list))
```

The split_saved table lets the app distinguish between a plan whose expenses were never saved on the phone (null, which shows the message "Connect to load this plan's expenses.") and a plan that simply has no expenses yet (an empty list). It is written in the same transaction as the list, so both always stay consistent. My tables were added in version 6 of the database, split_outbox in version 7, and the split_method and custom_amounts columns in version 9, all through ALTER TABLE migrations in _onUpgrade. With this data saved on the phone, the debts are calculated offline with simplifyDebts over the local expenses and settlements, and the custom amount splits add each person's own amount.

The repository reads the expenses with a **local first, then server** stream:

```dart
Stream<List<Expense>?> expensesForPlan(String planId) async* {
  yield await _local.expenses(planId); // null = never saved
  yield* _expenses(planId)
      .orderBy('createdAt', descending: true)
      .snapshots(includeMetadataChanges: true)
      .where((s) => !s.metadata.isFromCache) // never Firebase's cache
      .asyncMap((s) async {
        final expenses = s.docs.map(_fromDoc).toList();
        if (_queue.hasPendingFor(planId)) {
          return await _local.expenses(planId) ?? expenses;
        }
        await _local.saveExpenses(planId, expenses);
        return expenses;
      });
}
```

First it yields what is saved in SQLite, and then it listens to Firestore, ignoring the snapshots that come from Firebase's own cache. The important detail is the hasPendingFor check: while the plan still has writes waiting in the queue, the local copy wins over the server's data, so the user doesn't see their offline changes disappear before they are sent.
 
#### 4.1.1.2 Local Files
 
The strategy of local files for local storage involves saving app specific files to the phone of the user that can be re-read and used as a method to record and read data. For this implementation we created a `json_file_store.dart` file with the following implementations:
 
```dart
class JsonFileStore {
  Future<File> _file(String name) async {
    final dir = await getApplicationDocumentsDirectory();
    return File(join(dir.path, name));
  }
 
  Future<String?> read(String name) async {
    final file = await _file(name);
    if (!await file.exists()) return null;
    return file.readAsString();
  }
 
  Future<void> write(String name, String json) async {
    final file = await _file(name);
    await file.parent.create(recursive: true);
    await file.writeAsString(json);
  }
}
```
 
These functions can be accessed by any repository that wants to access the service of files. Of course each repository is in charge of using the file itself differently thus each member could implement a different feature.
 
##### Tomas - Saved user profile with a local file.

The profile of the user is saved offline in a file of the form `me_<uid>.json` where the **uid** simply represents the user id that the user has in the online backend thus making each file unique should two users use the same phone. The file itself contains the JSON representation of the user's dart model which is then the same as the firestore database representation. This file is quite simple as it can actually store the full object since the user doesn't have much information.
 
The code for the repository use of this strategy is shown below:
 
```dart
String _meFile(String uid) => 'me_$uid.json';
 
  Future<User?> _readMe(String uid) async {
    final text = await _files.read(_meFile(uid));
    if (text == null) return null;
    try {
      return User.fromJson(jsonDecode(text) as Map<String, dynamic>);
    } catch (_) {
      return null;
    }
  }
 
  Future<User?> currentUser(String uid) async {
    try {
      _connectivity.ensureOnline();
      final doc = await _users
          .doc(uid)
          .get(const GetOptions(source: Source.server))
          .timeout(const Duration(seconds: 8));
      if (!doc.exists) return null;
      final user = _getUserFromDoc(uid, doc.data()!);
      _userCache.put(user);
      await _saveLocal(user);
      return user;
    } catch (_) {
      final saved = await _readMe(uid);
      if (saved == null) rethrow;
      _userCache.put(saved);
      return saved;
    }
  }
```
 
First the `currentUser()` function asks for online connectivity which when it fails will fallback to the `readMe()` function which will decode the json that comes from reading the user's current file. Should no file exist then the function will throw and the repository will return an error which the VM can notify the view as the fact that the user must connect to see their profile. 
 
##### Anais - Friend requests, group invites, and plan invite suggestions

*Friend Requests*

friend_repository.dart stores incoming requests with the requester’s basic display details and outgoing requests as JSON in friend_requests_<uid>.json:
 
```dart
final contents = jsonEncode({
  'incoming': incoming.map((request) {
    final requester = requesters[request.fromUserId];
    return {
      ..._requestToJson(request),
      'requester': requester == null
          ? null
          : {
              'id': requester.id,
              'name': requester.name,
              'lastName': requester.lastName,
              'username': requester.username,
              'photoUrl': requester.photoUrl,
            },
    };
  }).toList(),
  'outgoing': outgoing.map(_requestToJson).toList(),
});
 
_files.write('friend_requests_$uid.json', contents);
```
 
The requester details let the incoming-request list show names and photos from saved data. The outgoing list also supports offline duplicate-request checks. Writes are chained through _requestFileWrite, so if several request updates happen close together, they are written in order instead of an older snapshot finishing last and overwriting newer data.
 
*Group Invitations*
 
group_repository.dart saves each pending invitation together with its group details in group_invites_<uid>.json:
 
```dart
final cached = invitations
    .where((invitation) => groupsById.containsKey(invitation.groupId))
    .map((invitation) => CachedGroupInvitation(
          invitation: invitation,
          group: groupsById[invitation.groupId]!,
        ))
    .map((entry) => entry.toJson())
    .toList();
 
final contents = jsonEncode(cached);
_files.write('group_invites_$uid.json', contents);
```
 
Including the group data means the offline screen can display the group name without needing to fetch that group from Firestore. The cachedInvitationsForUser method reads and decodes this file when needed.
 
*Plan Invite Suggestions*
 
plan_repository.dart saves suggestions from the analytics result in invite_suggestions_<uid>.json:
 
```dart
Future<void> saveInviteSuggestions(
  String uid,
  InviteSuggestionIds suggestions,
) => _files.write(
  _inviteSuggestionsFile(uid),
  jsonEncode(suggestions.toJson()),
);
```

The model’s toJson and fromJson methods serialize and restore the suggestion IDs. In plan_detail_viewmodel.dart, loadSuggestions() fetches and saves suggestions online, then reads the saved file offline or after a fetch failure. If neither source has suggestions, it sets the connection-required state.

##### Amelia - Explore snapshot and saved routes with local files

I used local files for two features. The first one is explore.json, which holds a complete snapshot of the Explore page: the public plans with their activities and ratings, the public activities and the IDs of the recommended plans. This file is used by three views, Explore, the Explore map and the public plan detail, so all of them can be shown offline from the same data. I chose a file instead of a table because the snapshot is always read and written as a whole, never one row at a time.

The second one is routes/\<planId\>_\<mode\>.json, which stores one route per plan and travel mode (walking or driving). Each route is saved together with its stopsKey, so if the stops of the plan change, the saved route no longer applies and is not shown. Both files are handled in explore_repository.dart and saved_route_repository.dart.

The Explore snapshot uses a **Cache first network second** strategy, even when the phone is online:

```dart
Stream<ExploreSnapshot> snapshot(String uid) async* {
  final saved = await savedSnapshot();
  if (saved != null) yield saved;
  try {
    _connectivity.ensureOnline();
    final fresh = await _snapshotFromServer(uid);
    await _files.write(_snapshotFile, jsonEncode(fresh.toJson()));
    yield fresh;
  } catch (_) {}
}
```

The function first yields the saved file, if there is one, so Explore opens instantly instead of waiting for a ratings query for every plan. Then, if the phone is online, it fetches a fresh snapshot from the server, overwrites the file and yields the new data. If the phone is offline the request fails silently and the user keeps seeing the saved snapshot.
 
#### 4.1.1.3 Save preferences
 
This is a simple local storage in that the phone stores key value infomation for specific in-app persistent use cases.
 
##### Tomas - Theme repository 

The themes repository uses an instance of the SharedPreferences of the app and either loads or saves the preference with key `themePreference` and the value is what the user choose (i.e light, dark, auto)
 
```dart
class ThemeRepository {
  static const _prefsKey = 'themePreference';
 
  final _prefs = SharedPreferencesAsync();
  final _sensor = LightSensorService();
 
  Future<ThemePreference> loadPreference() async {
    final saved = await _prefs.getString(_prefsKey);
    return ThemePreference.values.asNameMap()[saved] ?? ThemePreference.system;
  }
 
  Future<void> savePreference(ThemePreference preference) =>
      _prefs.setString(_prefsKey, preference.name);
 
  Stream<int> get lux => _sensor.lux;
}
 
```

##### Amelia - Explore filters and map radius

The Explore page lets the user filter plans by tag, date, price and rating, and the Explore map lets them choose the search radius around their location. I save these choices with SharedPreferencesAsync under the keys explore_tag, explore_date, explore_price, explore_rating and map_radius_km, so the user finds the same filters and radius the next time they open the app, even offline. Since these are small key-value settings, preferences were the natural choice. They are read and written by ExploreRepository and not by the ViewModel, to keep the access to local storage inside the Model layer.
 
### 4.1.2 Caching
 
#### 4.1.2.1 Least Recently Used cache (LRU)
 
The LRU was used as a means to cache different data in PlanSync. As flutter has no specific implementation of the LRU and also the fact that we as a team wanted to earn the maximum amount of points for this implementation we each implemented a version of the cache as a **Class** object which owns an _entries LinkedHashMap (flutter's representation of a map) object to represent the queue. The object will basically have two functions which are **put** and **get** which each team member implemented for their views' own necesities, as well as define other tailored parameters (eviction rules, size, etc) for their own cache functionality.
 
##### Tomas - Place Search Cache

When creating or editing an activity the user is able to connect to the GEOAPIFY API to search for a specific address they might to input into the system. More over when using this system by default the app is able to enrich the activity location with coordinates to do all sorts of stuff. The problem with this connection however is the fact that it needs an internet connection to work. The LRU solves this necessity by storing the last 20 results that GEOAPI gave the app while online and stores them so that if the connection when off while editing the app it is highly likely that the user is still goin to be able to fill the address with the GEOAPIFY details.
 
The LRU object looks like this:
 
```dart
import 'package:plansync/model/models/place.dart';
 
class PlaceSearchCache {
  static const capacity = 20;
  static const evictionWindow = 5;
 
  final _entries = <String, List<Place>>{};
 
  List<Place>? get(String query) {
    final places = _entries.remove(query);
    if (places != null) _entries[query] = places;
    return places;
  }
 
  void put(String query, List<Place> places) {
    _entries.remove(query);
    _entries[query] = places;
    if (_entries.length > capacity) {
      final oldest = _entries.keys.take(evictionWindow).toList();
      for (final key in oldest) {
        _entries.remove(key);
      }
    }
  }
}
```
 
The _entries object itself is the same as explained above and the customization has a capacity of 20 which means it can store at most 20 results at a time and should the queue be full as seen in like **19** the eviction window will take the 5 oldest entries and replace them with new ones.
 
The way the map itself works to get the cache data as seen in the **get()** function is tot ask for the query itself. So a query of "El Corral" might bring 10 possible "El Corral" restaurants and they will become the cached suggestions.
 
In the repository itself the search now first involves the LRU and then should the phone be online asks queries the API itself and the cycle continues:
 
```dart
 Future<List<Place>> search(String query) async {
    final key = query.trim().toLowerCase();
    final cached = _cache.get(key);
    if (cached != null) return cached;
    _connectivity.ensureOnline();
    final places = await _fetch(key).timeout(const Duration(seconds: 8));
    _cache.put(key, places);
    return places;
  }
```
 
##### Anais - User Profile Cache

When a screen needs a user’s profile (a name, a photo, a crew member in a list), UserRepository would normally have to read the user’s document from Firestore every time. To avoid that, and to keep profiles visible when the connection drops, the repository keeps an LRU cache of the last 50 user profiles it has seen. Each entry also expires after 10 minutes, so the app doesn’t keep showing outdated data for long while online.
 
The LRU object looks like this:
 
```dart
class UserCache {
  UserCache({
    this.capacity = 50,
    this.timeToLive = const Duration(minutes: 10),
  });
 
  final int capacity;
  final Duration timeToLive;
  final _entries = <String, _CachedUser>{};
 
  User? get(String id, {bool allowStale = false}) {
    final entry = _entries.remove(id);
    if (entry == null) return null;
    _entries[id] = entry;
    if (!allowStale && DateTime.now().difference(entry.savedAt) >= timeToLive) {
      return null;
    }
    return entry.user;
  }
 
  void put(User user) {
    _entries.remove(user.id);
    _entries[user.id] = _CachedUser(user, DateTime.now());
    while (_entries.length > capacity) {
      _entries.remove(_entries.keys.first);
    }
  }
}
```
 
The _entries object is a regular Dart map, which keeps insertion order, so the first key is always the least recently used entry and the last key is the most recently used. Both get and put remove the entry and insert it again, which moves it to the end of the map. When put pushes the cache over its capacity of 50, the first key is removed, so the user who has gone the longest without being read or saved is the one that disappears. Unlike the place search cache, which evicts several entries at once, this one evicts exactly one at a time.
 
What makes this cache different is the time-to-live. Each entry is wrapped in a _CachedUser that stores the user together with the moment it was saved. When get finds an entry older than 10 minutes it returns null, which tells the caller to fetch a fresh copy. The allowStale flag skips that age check, and an expired entry is not deleted when it is read, which is what makes the offline fallback possible.
 
The repository’s getUser is where the cache and the network come together. It first asks the LRU, allowing stale entries only when the phone is offline. If it finds something it returns it right away. If the phone is offline and nothing is cached it returns null. Otherwise it queries Firestore, stores the result with put and returns it. If the document no longer exists, the cached entry is removed. If the connection drops mid-request, it falls back to the stale entry, and any other error is rethrown.
 
```dart
Future<User?> getUser(String id) async {
  final online = _connectivity.isOnline;
  final cached = _userCache.get(id, allowStale: !online);
  if (cached != null) return cached;
  if (!online) return null;
 
  try {
    _connectivity.ensureOnline();
    final doc = await _users
        .doc(id)
        .get(const GetOptions(source: Source.server))
        .timeout(const Duration(seconds: 8));
    if (!doc.exists) {
      _userCache.invalidate(id);
      return null;
    }
    final user = _getUserFromDoc(id, doc.data()!);
    _userCache.put(user);
    return user;
  } catch (_) {
    if (!_connectivity.isOnline) {
      return _userCache.get(id, allowStale: true);
    }
    rethrow;
  }
}
```
 
The allowStale: !online argument is the key line. While online, an expired profile is refetched; while offline, there is nothing to refetch from, so showing a slightly old profile is better than showing nothing.
 
Finally, when a profile or photo is updated, the cached copy would be wrong, so those methods call invalidate before writing to Firestore. The next getUser for that user is then a cache miss and loads the updated data. Methods like createUser, saveProfile and currentUser instead call put directly so the new data is available immediately.

##### Amelia - Route Cache

When the user opens the route map of a plan, the app asks the Geoapify API for the route between the stops. Switching between plans or between walking and driving would mean requesting the same routes again and again, and without connection it wouldn't be possible at all. To avoid that, the RouteRepository keeps an LRU cache of the most recently used routes, located in route_cache.dart. It is a static final field, so it lives while the app is open, and the repository looks for a route in this order: first the LRU, then the saved file explained in **4.1.1.2**, then the network, and if none of them works, the map draws straight lines between the stops.

The customization of my cache is that its limit is not a number of routes but a **total number of points**. A long driving route can have 50 times the points of a short walking route, so if I counted entries, a few long routes could take over all the memory. This is the same idea that Android uses with LruCache.sizeOf and iOS with NSCache.totalCostLimit. The limit is maxPoints = 20000, which is around 10 typical routes:

```dart
void put(String key, PlanRoute route) {
  final old = _routes.remove(key);
  if (old != null) _totalPoints -= old.points.length;
  final cost = route.points.length;
  if (cost > maxPoints) return;
  while (_totalPoints + cost > maxPoints) {
    final oldest = _routes.keys.first;
    _totalPoints -= _routes.remove(oldest)!.points.length;
  }
  _routes[key] = route;
  _totalPoints += cost;
}
```

When a route is saved, its points are added to the total, and while the total exceeds the limit, the oldest routes are removed from the beginning of the map. A route that is bigger than the whole limit is simply not cached. As in the other caches, get() removes and reinserts the entry so it moves to the end of the map as the most recently used. The key combines the stopsKey with the travel mode, which means that the same stops with the same travel mode return the same route, no matter which plan they belong to.
 
#### 4.1.2.2 Image cache
 
The image cache was used to cache images throughout the application such as profile pictures, avatars, activities, among others.
 
##### Tomas - User profile picture

```dart
Future<bool> savePhoto(String uid, String pickedPath) async {
    final path = await _uploads.save('profile_$uid.jpg', pickedPath);
    return _queue.submit(
      PendingWrite(
        kind: WriteKind.profilePhoto,
        docId: uid,
        payload: {'path': path},
      ),
    );
  }
```
 
The user repository stores the image itself to the queue for when the connection resumes. However from the view uses the library `CachedNetworkImage` with the URL that the viewmodel provides and shows the cached value, if there is no cache then the view defaults to an icon.
 
```dart
Image(
  image: CachedNetworkImageProvider(
  vm.user.photoUrl!,),
  fit: BoxFit.cover,
  errorBuilder: (_, _, _) => placeholder,
```

##### Amelia - Activity photos and map tiles

The activity photos shown in the Explore cards and in the public plan detail go through the ActivityPhoto widget, in activity_photo.dart. When the photo comes from the network, the widget uses CachedNetworkImage (the branch that reads local files belongs to Tomas), so once a photo has been seen it stays available offline:

```dart
final network = url == null
    ? placeholder
    : CachedNetworkImage(
        imageUrl: url!, width: width ?? double.infinity, height: height,
        fit: BoxFit.cover,
        placeholder: (_, _) => placeholder,
        errorWidget: (_, _, _) => placeholder,
      );
```

The widget relies on the default cache manager of flutter_cache_manager, which stores the images as files on disk with an expiration period and a maximum number of objects. If there is no URL, or the image can't be loaded, a placeholder is shown instead. As support for this strategy, the route map and the Explore map share the tile cache of flutter_map with overrideFreshAge set to 30 days, so the map areas the user has already viewed can still be displayed offline.
 
### 4.1.3 Multithreading
 
When it comes to flutter it is a bit complicated to use multithreading in the usual format as flutter's applications run on a single thread and prevent branches for parallelism. However there are certain features that model mutlithreading with flutter's own limitations. The ones used are:
 
1. Isolate: This method allows flutter to create a separate process from the main application to work on a specific task. This is useful when flutter might need to leave a heavy background process running while also allowing the user to proceed with their use of the app.

##### Tomas - Plans file reading isolation 

The local storage strategy used to locally store the plans of the user was of files. However, unlike the files for the user's information, these files have much more information and are generally bigger than the user files I talked about before. For this reason I decided to implement a method in the `plan_repository` which decodes the file for the plans isolated from the main thread. 
 
The full pipeline works as follows:
 
The plans VM asks the repository for the plans of the user via the `plansForUserMethod`
 
```dart
Stream<List<Plan>> plansForUser(String uid) async* {
    final file = _plansFile(uid);
    final saved = await _readPlans(file);
    if (saved != null) yield saved;
    yield* _plans
        .where('participantsIds', arrayContains: uid)
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final plans = snapshot.docs
              .map((d) => _fromData(d.id, d.data()))
              .toList();
          await _files.write(
            file,
            jsonEncode([for (final p in plans) p.toJson()]),
          );
          return plans;
        });
  }
```
 
what's important for this strategy is the first two lines which attempt to read the file because of a **Cache first network second** strategy. The second line will call the `_readPlans()` function which looks like this:
 
```dart
 Future<List<Plan>?> _readPlans(String name) async {
    final text = await _files.read(name);
    if (text == null) return null;
    try {
      return await Isolate.run(() => decodePlans(text));
    } catch (_) {
      return null;
    }
  }
```
 
In the try block the function will await an Isolate process which runs the function `decodePlans()` which looks like this:
 
```dart
List<Plan> decodePlans(String text) => [
  for (final p in jsonDecode(text) as List)
    Plan.fromJson(p as Map<String, dynamic>),
];
```
 
The reason that the function `decodePlans()` created and sent on it's own is because if we tried to call the Isolate over the function `readPlans` then dart will send the context of that function which includes the firebase instance which would result in an error. In this case however, only the decoding itself is sent into the Isolate which 'isolates' the CPU heavy decoding process into it's own thread. After the process is done the pipeline goes backwards until the repository is ready to send the information out.

##### Anais - Friend search ranking

The ranking function is top-level in user_search.dart. It filters and orders users by match quality:

```dart
List<User> rankUsers(List<User> users, String query) {
  final normalized = query.trim().replaceFirst(RegExp(r'^@'), '').toLowerCase();
  if (normalized.isEmpty) return [];
}
```

In friend_viewmodel.dart, the ViewModel runs that function with Isolate.run for both online results and the saved offline directory:

```dart
final users = await _userRepository.storedSearchDirectory();
_searchResults = await Isolate.run(() => rankUsers(users, normalized));
```

The reason for this choice is that ranking a large directory is CPU work. Moving that work to an isolate keeps it from blocking the UI isolate while Flutter draws the interface and handles user input. The ViewModel awaits the result before updating the displayed search results.

The search method also uses a generation counter to avoid showing results for an older query if a newer query finishes first:

```dart
final generation = ++_searchGeneration;

// After awaiting work:
if (generation != _searchGeneration) return;
```

Futures with async/await are also used for operations such as Firestore reads, SQLite queries, JSON file access, and write-queue submissions. Those calls let the app wait for I/O without blocking the UI, but they are not the isolate-based CPU parallelism. Friend and invitation data also arrives through streams, so the app can respond to changing server data. For example, friend_repository.dart exposes streams for friends and pending requests.

##### Amelia - Route decoding isolation

When the app asks Geoapify for the route of a plan, the response can contain thousands of coordinates, especially for long driving routes. Decoding that JSON on the main thread froze the interface for a moment, so I moved the decoding to an isolate in route_repository.dart:

```dart
PlanRoute? decodeRoute(String body) =>
    parseGeoapifyRoute(jsonDecode(body) as Map<String, dynamic>);

Future<PlanRoute?> _decodeInIsolate(String body) =>
    Isolate.run(() => decodeRoute(body));
```

As in Tomas's case, decodeRoute() is a top-level function, because an isolate can only run top-level or static functions and sending a method of the repository would also send its context. Only the response body goes into the isolate, and the decoded PlanRoute comes back to the repository. Before the request is even made, ensureOnline() stops it from being sent while offline, and an 8-second timeout covers the case where the phone is connected to a Wi-Fi network without internet access.
 
### 4.1.4 Concurrency
 
In the project there are two ways we handled Futures (which are dart's representation of a variable or data that is yet to come)
 
1. Async/Await: These reserved words tell dart that the process that is happening within an **Async** function is going to happen asynchronously and that it can continue with other tasks of the app while this one finished. The **await** reserved word can be used to tell a process that we know is asynchronous to wait until it returns so that it can proceed. These words and the use of them is important for things such as db interaction of logic that happens after the user's interaction without the need for an immediate solution viewwise in the app.

##### Tomas - Plans for user

The repository uses the async/await strategy when asked to give the plans of a certain user. The function is the one I showed previously in the Isolate example:
 
```dart
Stream<List<Plan>> plansForUser(String uid) async* {
    final file = _plansFile(uid);
    final saved = await _readPlans(file);
    if (saved != null) yield saved;
    yield* _plans
        .where('participantsIds', arrayContains: uid)
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final plans = snapshot.docs
              .map((d) => _fromData(d.id, d.data()))
              .toList();
          await _files.write(
            file,
            jsonEncode([for (final p in plans) p.toJson()]),
          );
          return plans;
        });
  }
```
 
What it's important for this example however happens after a file is already decoded. The first clues that show that is is a process that is happening asynchronously is the contract itself. The function is going to return a Stream which is is just a many futures over a period of time. Due to the fact that it isn't just one future returning I needed to use async* which basically says to the caller "Expect one or many futures over this connection". After the contract the function does a **Cache then network** strategy by first decoding the local file and **yielding** the result. The concept of **yielding** is the function saying "I am returning this but I am not done" since in this case the connection will remain open after the offline data for if the app has connection the following yield* will return the actual firestore stream that has a connection to the actual firebase collection.
 
A simple analogy is as if the plans viewmodel created a funnel between themselves and the repository expecting some data over time and will keep it open until the VM itself disposes it. If the repository finds local data it will send through the funnel (yield) the first piece of data which is the offline plans saved on the phone. Later if the phone has connection the funnel will send data for as long as firestore notifies (yield*) or until the funnel itself is closed.
 
2. Handlers: Handlers in flutter are in practice doing something similar to async await however they are used more like promises in JavaScript with the .then() and .catchError() callers that make them more useful in scenarios where the Future data needs to be handled immediately for the return or there is much less asynchronous calls in the functions.

##### Tomas - Like an activity

When the user likes an activity the view tells the viewmodel that it needs to handle that. This is what the view model does:
 
```dart
Future<bool> toggleLike() {
    final liked = !isLiked;
    final before = activity;
    final likedBy = List<String>.from(activity.likedBy);
    liked ? likedBy.add(_uid) : likedBy.remove(_uid);
    activity = Activity(
      id: activity.id,
      name: activity.name,
      address: activity.address,
      expectedPrice: activity.expectedPrice,
      notes: activity.notes,
      tags: activity.tags,
      visibility: activity.visibility,
      ownerId: activity.ownerId,
      likedBy: likedBy,
      photoUrl: activity.photoUrl,
      lat: activity.lat,
      lng: activity.lng,
    );
    notifyListeners();
 
    return _repository
        .setLiked(_uid, activity, liked: liked)
        .then((sent) => !sent)
        .catchError((_) {
          activity = before;
          notifyListeners();
          return false;
        });
  }
```
 
It first get the activity that the viewmodel is currently holding and sets the like value to the opposite of the current (like/unlike) then it amends the list of likedBy to add the user that just liked the activity and then creates the new activity and saves it as the VM's new parameter and notifies. This first notification is an optimistic update as it tells the view "Hey update your view the like is good" however then the handler actually requests the repository to make the change via `setLiked()` then the handler says return the opposite of sent which really tells the viewmodel: Was the like queued offline or sent online? So that the view can act accordingly. The rest of the handler catches the error and falls back to the activity before the like accordingly and notifies the view.

##### Anais - Friend search, friend list and requests

Friend search reads the saved directory or fetches users, then waits for the result before updating the search results. The UI can continue responding while those asynchronous operations run.

```dart
final users = await _userRepository.storedSearchDirectory();
_searchResults = await Isolate.run(
  () => rankUsers(users, normalized),
);
```

This is from friend_viewmodel.dart. The ranking call itself uses an isolate; the await coordinates when its result is ready.

When the friend list is rebuilt, friend_repository.dart fetches the profiles for several friend IDs concurrently:

```dart
final docs = await Future.wait(
  friendIds.map(
    (id) => _users.doc(id).get(
      const GetOptions(source: Source.server),
    ),
  ),
);
```

Because those reads are independent, Future.wait starts them together and waits for all of them before assembling the friends list.

Friend and request lists are exposed as streams. The ViewModel subscribes and updates its state whenever a new snapshot arrives:

```dart
_requestsSub = _repository
    .pendingRequestsForUser(_uid)
    .listen((requests) async {
  _requests = requests;
  // Load requester details, save the snapshot, notify the view.
});
```

This keeps the UI synchronized with server changes without polling repeatedly. The repository’s stream methods are in friend_repository.dart; the subscriptions are in friend_viewmodel.dart.

The repository chains its friend-list rebuilds so those emissions don’t run overlapping save-and-emit operations:

```dart
pendingEmission = pendingEmission
    .then((_) => emit())
    .catchError((Object _) {});
```

This queues each emit() after the previous one. Friend-request JSON writes use a similar future chain to keep a slower earlier file write from overwriting a newer snapshot.

If a user types a new query while an older search is still running, the ViewModel checks a generation number before applying results:

```dart
final generation = ++_searchGeneration;

// After asynchronous work:
if (generation != _searchGeneration) return;
```

This prevents results for an old query from replacing the results for the latest query.

##### Amelia - Saving the route order, expenses and payments

In my features I used the three tools depending on whether the screen has to wait for the result or not. When the user reorders the stops of a route, chooses a payment method or marks a debt as paid, the screen shouldn't wait for the save to finish, so I used a **Future with handlers**. This is how the route ViewModel saves a new stop order:

```dart
return _repository
    .saveStopOrder(_uid, plan)
    .then((sent) => sent
        ? 'Route order saved'
        : "Route order saved on your phone. Everyone sees it when you're back online.")
    .catchError((Object _) {
      plan = previousPlan;
      _setStops(previousStops);
      loadRoute();
      return "Couldn't save the new order on your phone. The previous order is back.";
    });
```

The view already shows the new order before this call, and the handler only decides which message to show. If sent is true the order reached the server, and if it is false it was queued on the phone, so the user knows the other participants will see it once they are back online. If saving fails even on the phone, .catchError brings back the previous order, recalculates the route and tells the user.

On the other hand, I used **async/await** where the screen does need to wait for the result: saving the expense form before closing it, and sending the password reset email, which uses a try/catch for OfflineException and TimeoutException so the user gets a clear message instead of an endless loading state. Finally, I used **streams** for the Explore snapshot (file first, then network) and the expenses (local first, then server), both explained in **4.1.1**. The queue also emits a changes stream, so when a plan has no more pending writes, the ViewModel rereads the local copy and listens to the server again. Since all of these results can arrive after the user has left the screen, my ViewModels check a _disposed flag and don't notify the view once it has been closed.

**Kotlin:**
 
### 4.2.1 Local Storage
 
#### 4.2.1.1 Local Relational Database with Room
 
- Maria - Plan Detail through Room
I used Room 2.7.1 with KSP as a local relational database, so Plan Detail can be opened without a connection. The schema has three tables, and both child tables point to their plan through `planId`.
 
```mermaid
erDiagram
    plans ||--o{ plan_activities : "planId"
    plans ||--o{ participants : "planId"
    plans {
        TEXT id PK
        TEXT name
        TEXT date
        INTEGER costPerPerson
        TEXT status
        TEXT category
    }
    plan_activities {
        TEXT id PK
        TEXT planId FK
        TEXT name
        TEXT category
        TEXT description
        TEXT address
        TEXT iconType
        INTEGER price
    }
    participants {
        TEXT id PK
        TEXT planId FK
        TEXT initials
        INTEGER avatarColorIndex
        TEXT photoUrl
    }
```
 
| Table | Contents |
|---|---|
| `plans` | Plan id, name, date, cost per person, status and category |
| `plan_activities` | The activities of a plan: name, category, description, address, icon and price |
| `participants` | The people going to a plan: initials, avatar colour and photo URL |
 
I chose a relational database here because a plan is naturally three related lists: one plan, many activities, many participants. Storing them in separate tables lets me replace just the activities or just the participants of one plan, without rewriting everything else on the phone.
 
The DAO reads each table by `planId` and uses upserts, so a fresh fetch from Firestore replaces the old copy instead of adding duplicates:
 
```kotlin
@Dao
interface PlanDao {
    @Query("SELECT * FROM plans WHERE id = :planId")
    suspend fun getPlan(planId: String): PlanEntity?
 
    @Query("SELECT * FROM plan_activities WHERE planId = :planId")
    suspend fun getActivities(planId: String): List<PlanActivityEntity>
 
    @Query("SELECT * FROM participants WHERE planId = :planId")
    suspend fun getParticipants(planId: String): List<ParticipantEntity>
 
    @Upsert suspend fun upsertPlan(plan: PlanEntity)
    @Upsert suspend fun upsertActivities(activities: List<PlanActivityEntity>)
    @Upsert suspend fun upsertParticipants(participants: List<ParticipantEntity>)
 
    @Query("DELETE FROM plan_activities WHERE planId = :planId")
    suspend fun deleteActivities(planId: String)
 
    @Query("DELETE FROM participants WHERE planId = :planId")
    suspend fun deleteParticipants(planId: String)
}
```
 
`PlanDatabase` is a singleton (`PlanDatabase.get(context)`), so the whole app shares one connection to the database file.
 
`PlanRepository.getPlan()` writes through to Room. After every successful Firestore fetch it updates the three tables on the IO thread. Activities and participants are deleted first and then inserted again, so someone who left the plan or an activity that was removed doesn't stay in the local copy:
 
```kotlin
planDao?.let { dao ->
    withContext(Dispatchers.IO) {
        dao.upsertPlan(plan.toEntity())
        dao.deleteActivities(planDoc.id)
        dao.upsertActivities(activities.map { it.toEntity(planDoc.id) })
        dao.deleteParticipants(planDoc.id)
        dao.upsertParticipants(participants.map { it.toEntity(planDoc.id) })
    }
}
```
 
When Firestore can't be reached, `roomFallback()` rebuilds the plan from these three tables. If the plan was never saved on the phone, it returns `connect_to_load`, which the screen turns into the "Connect to the internet to load this plan." message.
 
- Andrea - My Crew through Room
For My Crew I used a second Room database called crew.db so the database of Plan Detail is not touched and there is no migration risk for it. It has three tables and every row has a cachedFor column with the id of the user. That column is part of each primary key so another account on the same phone never sees these rows.
 
```mermaid
erDiagram
    crew_groups ||--o{ crew_members : "groupId"
    crew_groups {
        TEXT cachedFor PK
        TEXT id PK
        TEXT name
        TEXT description
        INTEGER position
    }
    crew_friends {
        TEXT cachedFor PK
        TEXT id PK
        TEXT name
        TEXT email
        INTEGER avatarColorIndex
        TEXT photoUrl
        INTEGER position
    }
    crew_members {
        TEXT cachedFor PK
        TEXT groupId PK
        TEXT userId PK
        INTEGER position
        BOOLEAN hasProfile
        TEXT name
        TEXT lastName
        TEXT photoUrl
    }
```
 
| Table | Contents |
|---|---|
| `crew_groups` | The groups of the user: id, name, description and the position they had on screen |
| `crew_friends` | The friends of the user: id, name, email, avatar color, photo URL and position |
| `crew_members` | The members of each group. Name, last name and photo are stored only for the first 3 members of each group, as the card only shows 3 avatars |
 
I chose a relational database because the groups, the friends and the members are lists that change independently. A new photo for a friend should not force the groups to be rewritten. The position column keeps the order in which the lists were shown.
 
Each save replaces the rows of one user inside a single transaction, replaceAll deletes the user's activities and saves the new ones, but if something fails in the middle, the old list stays complete:
 
```kotlin
@Transaction
suspend fun replaceGroups(uid: String, groups: List<CrewGroupEntity>) {
    deleteGroups(uid)
    insertGroups(groups)
}
 
@Query("SELECT * FROM crew_groups WHERE cachedFor = :uid ORDER BY position")
suspend fun getGroups(uid: String): List<CrewGroupEntity>
```
 
The view model saves the groups and friends after a successful online load, the members after their profiles arrive and the friends again after their photos arrive. Nothing is saved from fallback data. When the phone is offline the view model reads these tables instead of asking Firestore.

- Valentina - Activities using Room

I used a Room database called activities.db for the Activities, Activity Detail and Create Activity views. It has three tables and every row has a cachedFor column with the id of the user, which is part of each primary key, so if two people log in on the same phone, each one only gets their own activities.

| Table | Contents |
|---|---|
| activities | Each activity with its name, address, price, visibility, owner, photo URL, coordinates and the position it had on screen |
| activity_likes | One row per user that liked an activity |
| activity_tags | One row per tag of an activity, with its position so the tags keep their order |

I chose a relational database because the likes and the tags are lists inside each activity that change on their own. Liking an activity only rewrites its rows in activity_likes, and the tag filters of the All tab can read the tags without rebuilding every activity. Both child tables have a foreign key with cascade, so deleting an activity also deletes its likes and tags:

```kotlin
@Entity(
    tableName = "activity_likes",
    primaryKeys = ["cachedFor", "activityId", "userId"],
    foreignKeys = [
        ForeignKey(
            entity = ActivityEntity::class,
            parentColumns = ["cachedFor", "id"],
            childColumns = ["cachedFor", "activityId"],
            onDelete = ForeignKey.CASCADE
        )
    ]
)
data class ActivityLikeEntity(
    val cachedFor: String,
    val activityId: String,
    val userId: String
)
```

The DAO has two transactions: replaceAll that replaces the whole list of a user after a successful load from Firestore, so the screen never reads half of an old list and half of a new one. save replaces a single activity after it is liked, edited or created offline:

```kotlin
@Transaction
suspend fun replaceAll(
    uid: String,
    activities: List<ActivityEntity>,
    likes: List<ActivityLikeEntity>,
    tags: List<ActivityTagEntity>
) {
    deleteActivities(uid)
    upsertActivities(activities)
    insertLikes(likes)
    insertTags(tags)
}
```

ActivityRepository reads these tables first when Activities opens, so the list shows right away even without a connection, and writes them again after every successful load.

 
#### 4.2.1.2 DataStore Preferences for Plan Drafts
 
- Maria - Create Plan draft
`PlanDraftRepository` uses Jetpack DataStore Preferences to keep the Create Plan form between sessions. I used key-value storage here because a draft is a small, fixed set of fields that is always read and written as a whole, so a database table would be more than it needs. Every field change calls `saveDraft()`, so the user never loses a half-filled form when they leave the screen, get a call or lose connection.
 
```kotlin
suspend fun save(draft: Draft) {
    store.edit { prefs ->
        prefs[KEY_NAME]         = draft.planName
        prefs[KEY_DATE]         = draft.selectedDateMillis ?: -1L
        prefs[KEY_HOUR]         = draft.selectedHour
        prefs[KEY_MINUTE]       = draft.selectedMinute
        prefs[KEY_LOCATION]     = draft.locationText
        prefs[KEY_COUNT]        = draft.participantCount
        prefs[KEY_PUBLIC]       = draft.isPublic
        prefs[KEY_ACTIVITY_IDS] = draft.selectedActivityIds.joinToString(",")
        prefs[KEY_ORIGIN]       = draft.origin.orEmpty()
        prefs[KEY_SOURCE_ID]    = draft.sourceId.orEmpty()
    }
}
```
 
When the screen opens, `CreatePlanViewModel` calls `loadDraft()`. It restores every field and matches the saved activity IDs against the activity list, so the activities the user had picked still show as selected. The draft is cleared once the plan is saved, whether it was sent right away or queued offline.
 
- Andrea - My Crew tab and counters
The CrewPreferencesRepository uses Jetpack DataStore Preferences to keep three small values of My Crew. I used key value storage as each value is a single text or number that is always read and written whole, so a database table would be more than it needs. The id of the user is part of every key name so another account on the same phone never reads them.
 
| Key | Value | Used for |
|---|---|---|
| tab | groups or friends | The tab that was selected when the user left, restored when My Crew opens |
| friend requests count | Int | The last known number of friend requests received |
| group invites count | Int | The last known number of group invitations received |
 
```kotlin
private val Context.crewPrefsStore by preferencesDataStore(name = "crew_prefs")
```
 
The selected tab is saved on the IO thread every time the user taps a tab and restored when the view model starts. A flag stops a late restore from overwriting a tab the user just tapped.
 
The counters are what makes this store useful for the eventual connectivity scenario. They are read at the start of every load, before any network call, so the saved number is on screen at once and the counter never goes blank. They are saved again after each successful online count. When the phone is offline the friend requests counter shows the saved number minus the number of answers waiting in the queue, so answering a request offline lowers it right away.

- Valentina - Last update time and recommendations in Activities

`ActivityPreferences` uses DataStore Preferences to keep two small values of the Activities view. It is saved as a key-value as each one is a single value that is always read and written whole. The id of the user is part of every key, so each account has its own values.


| Key | Value | Used for |
|---|---|---|
| last_updated_<uid> | Long | The time of the last successful load, shown in the offline banner |
| recommended_ids_<uid> | String | The ids of the activities recommended by our BigQuery model, so the For You tab still works offline |

```kotlin
private val Context.activityPreferencesStore by preferencesDataStore(name = "activity_preferences")

suspend fun getLastUpdated(uid: String): Long? = store.data.first()[lastUpdatedKey(uid)]

suspend fun setRecommendedIds(uid: String, ids: List<String>) {
    store.edit { it[recommendedKey(uid)] = ids.joinToString(",") }
}
```

Both values are read at the start of every load, before any network call, and saved again after each successful online load. If the recommendations can't be fetched, the view model uses the saved ids instead.


 
#### 4.2.1.3 Local JSON Files
 
- Maria - Invite contacts file
`InviteRepository` saves the user's friends list to a file called `contacts_<uid>.json`. The uid in the name keeps the lists of two accounts apart if they share a phone. The file stores each contact's id, name, handle and photo URL. It doesn't store whether the contact was invited, because that depends on the plan and the same friends list is reused for every plan.
 
```kotlin
suspend fun getSuggestedContacts(planId: String): List<Contact> {
    val uid = auth.currentUser?.uid ?: return emptyList()
 
    val fresh: List<Contact>? = try {
        withTimeout(8_000) { fetchFromFirestore(uid, planId) }
    } catch (_: Exception) { null }
 
    if (fresh != null) {
        contactsFile()?.let { file ->
            storage.write(file, fresh.map { it.copy(isInvited = false) }.toJsonString { it.toJson() })
        }
        return fresh
    }
 
    // Offline: serve from own JSON file
    val file = contactsFile() ?: return emptyList()
    return storage.read(file).toJsonList { it.toContact() }
}
```
 
All Firestore reads inside `fetchFromFirestore()` use `Source.SERVER`, and any failure throws an exception instead of returning an empty list. That way, the file is only rewritten after a real answer from the server, and a failed request can never overwrite the saved list with an empty one.
 
- Maria - Most popular day insight
`InsightsRepository` reads the `insights/popular_days` document (the result of my BQ, see section 2) with `Source.SERVER` and an 8 second timeout. It saves the sorted result to `popular_days.json`, and if the request fails or times out it reads that file instead. This keeps the "most popular day to go out" card in Create Plan working without a connection.
 
```kotlin
suspend fun getPopularDays(): List<PopularDay> {
    return try {
        val doc = withTimeout(8_000) {
            db.collection("insights").document("popular_days").get(Source.SERVER).await()
        }
        if (!doc.exists()) return readFromCache()
        val raw = (doc.get("days") as? Map<*, *>) ?: return readFromCache()
        val days = raw.mapNotNull { (k, v) ->
            val day = k as? String ?: return@mapNotNull null
            val count = (v as? Number)?.toInt() ?: return@mapNotNull null
            PopularDay(day, count)
        }.sortedByDescending { it.count }
        writeToCache(days)
        days
    } catch (_: Exception) {
        readFromCache()
    }
}
```
 
I used plain files for these two cases because each one is a single list that is always read and written as a whole, so it doesn't need queries or relations.
 
- Andrea - Saved plans, saved friend requests and the two answer queues
I used local files for four things in my views: the saved plans of My Plans, the saved list of Friend Requests, the queued reviews and the queued friend answers. Each file is named with the id of the user so two accounts on the same phone are kept apart. All of them are written through the LocalStorageProvider of the team, which reads and writes on the IO thread and protects the files with a mutex, and the JSON is built with the helpers in LocalJson.
 
The PlanSnapshotRepository saves and reads the plans of My Plans:
 
```kotlin
suspend fun getPlans(): Result<List<Plan>> {
    val uid = auth.currentUser?.uid
        ?: return Result.failure(Exception("No active session."))
    return runCatching { storage.read(fileName(uid)).toJsonList { it.toPlan() } }
}
 
suspend fun savePlans(plans: List<Plan>): Result<Unit> {
    val uid = auth.currentUser?.uid
        ?: return Result.failure(Exception("No active session."))
    return runCatching { storage.write(fileName(uid), plans.toJsonString { it.toJson() }) }
}
```
 
The two queues are separate from the pending action list of the team, as that list belongs to a teammate. The review queue edits its file with storage.update, which reads and writes under one mutex, so two writes at the same time cannot overwrite each other. It keeps one entry per plan and a second review for the same plan replaces the first:
 
```kotlin
suspend fun add(review: PendingReview): Result<Unit> {
    val uid = auth.currentUser?.uid
        ?: return Result.failure(Exception("No active session."))
    return runCatching {
        storage.update(fileName(uid)) { text ->
            val others = text.toJsonList { it.toPendingReview() }.filter { it.planId != review.planId }
            (others + review).toJsonString { it.toJson() }
        }
    }
}
```
 
Every function returns a Result so a failure when reading or writing a file is shown as a message and never crashes the screen. I used files instead of Room here as each one is a single list or queue that is always read and written whole.

- Valentina - Offline action queue, Explore plans and profile

I used local files for three things, all are in the LocalStorageProvider, which reads and writes on the IO thread.

1. PendingActionRepository stores every action made without a connection (save, like or delete an activity, edit the profile, add or delete a payment method) as a JSON list. Each action is added and removed with storage.update, so two actions queued at the same time never overwrite each other:

```kotlin
suspend fun add(action: PendingAction) {
    val file = fileName() ?: return
    storage.update(file) { json ->
        (json.toJsonList { it.toPendingAction() } + action).toJsonString { it.toJson() }
    }
}
```

2. The public plans of Explore, `explore_plans.json`. Firestore is queried using Source.SERVER, so offline data comes from this file and not from Firebase's own cache. The file is only rewritten after a successful answer from the server:

```kotlin
suspend fun getCachedPlans(): List<Plan> =
    runCatching { storage.read(cacheFile).toJsonList { it.toPlan() } }.getOrDefault(emptyList())

suspend fun cachePlans(plans: List<Plan>) {
    storage.write(cacheFile, plans.toJsonString { it.toJson() })
}
```

3. The profile of the user, `profile_<uid>.json`, used by Profile and Edit Profile when there is no connection. The pending profile edits are applied on top of it, so the user sees their latest changes. 

 
### 4.2.2 Caching
 
#### 4.2.2.1 LRU Cache for User Profiles
 
- Maria - Participant profiles in Plan Detail
`UserProfileCache` uses Android's `android.util.LruCache` to keep the participant profiles fetched from Firestore in memory.
 
| Parameter | Value | Why |
|---|---|---|
| Key | The user's uid | It's the same id Firestore uses, so a hit maps straight to one user document. |
| Value | `Pair<Participant, Long>` | The profile plus the time it was saved, which the time-to-live check needs. |
| `maxSize` | 200 entries | `sizeOf` returns 1, so the limit counts profiles. A profile is only a few strings, so 200 of them take very little memory but cover everyone in a typical user's plans. |
| Eviction | Least recently used | When the 201st profile comes in, the one that has gone longest without being read is dropped. |
| Time-to-live | 10 minutes | My customization, explained below. |
 
```kotlin
object UserProfileCache {
    private const val TTL_MS = 10 * 60 * 1000L
 
    private val cache = object : LruCache<String, Pair<Participant, Long>>(200) {
        override fun sizeOf(key: String, value: Pair<Participant, Long>) = 1
    }
 
    fun put(uid: String, participant: Participant) {
        cache.put(uid, Pair(participant, System.currentTimeMillis()))
    }
 
    fun get(uid: String): Participant? {
        val entry = cache.get(uid) ?: return null
        if (System.currentTimeMillis() - entry.second > TTL_MS) {
            cache.remove(uid)
            return null
        }
        return entry.first
    }
}
```
 
The customization is the time-based eviction on top of the usual size-based one. A plain LRU only drops an entry when the cache is full, so a profile could stay in memory for the whole session even after that person changed their name or photo. With the time-to-live, an entry older than 10 minutes is removed the next time it's read, and the profile is fetched again. Ten minutes is long enough to skip the round-trip while the user moves between Plan Detail, My Plans and back, but short enough that a changed profile shows up soon. Stale entries are not served offline because, when there is no connection, the participants already come from the Room copy of the plan (4.2.1.1).
 
In `PlanRepository.fetchGoingParticipants()`, a cache hit skips Firestore completely. Only the uids that miss the cache are fetched, in batches of 10 through a `whereIn` query (the Firestore limit), and each result is put back into the cache:
 
```kotlin
goingIds.forEach { uid ->
    val cached = UserProfileCache.get(uid)
    if (cached != null) participants.add(cached) else uncachedIds.add(uid)
}
// Only uncachedIds hit Firestore, 10 per whereIn query
```
 
- Andrea - Users in My Crew
The CrewRepository keeps the profiles it already fetched in an android.util.LruCache with 25 entries. The cache is in the companion object so it survives each view model creating a new repository.
 
```kotlin
companion object {
    private val userCache = LruCache<String, User>(25)
}
```
 
| Parameter | Value | Why |
|---|---|---|
| Key | The uid of the user | It is the id Firestore uses so a hit maps straight to one user document. |
| Value | User | The profile that My Crew and User Detail need. |
| maxSize | 25 entries | LruCache counts entries here, not bytes. A crew is a handful of people so 25 covers what one screen needs without keeping many profiles in memory. |
| Eviction | Least recently used | When the 26th profile comes in, the one that has gone longest without being read is dropped. |
 
The method that loads users takes the ones already in the cache, asks Firestore only for the missing ones in chunks of 30 (the limit of a whereIn query) and returns them in the order that was requested. If the friends and the group members together are more than 25 different people, the least recently used profiles are evicted while the list loads. The screen still works as anything missing is fetched again. The method that loads one user always goes to Firestore and refreshes the cache entry, so User Detail never shows outdated payment methods. The cache has no expiry so a profile edited elsewhere shows up after the app restarts. LruCache is thread safe by itself so the parallel loads of My Crew can use it.


- Valentina - Activities in memory

`ActivityMemoryCache` uses Android's LRU Cache to keep the activities that were opened in memory, so Activity Detail and Create Activity don't have to go to Room or Firestore every time.

| Parameter | Value | Why |
|---|---|---|
| Key | The activity id | It is the same id Firestore and Room use, so a hit maps straight to one activity. |
| Value | `Activity` | The full activity the screens need, with its likes and tags. |
| `maxSize` | 50 entries | LruCache counts entries here. |
| Eviction | Least recently used | If the cache is full, the activity that was opened longest ago is removed. |

```kotlin
object ActivityMemoryCache {
    private const val MAX_ACTIVITIES = 50

    private val cache = LruCache<String, Activity>(MAX_ACTIVITIES)

    fun get(activityId: String): Activity? = cache.get(activityId)

    fun put(activity: Activity) {
        cache.put(activity.id, activity)
    }

    fun refresh(activities: List<Activity>) {
        val cachedIds = cache.snapshot().keys
        activities.filter { it.id in cachedIds }.forEach(::put)
    }

    fun clear() = cache.evictAll()
}
```

When the full list arrives from Firestore, only the activities that are already in the cache are updated, so the cache never shows an old version of an activity but it also doesn't fill up with activities the user never opened. `getCachedActivity()` checks memory first, then the database, and puts the result back in memory. It is cleared when a user signs out.

 
#### 4.2.2.2 Image Cache with Coil
 
- Maria - Contact and participant avatars
The avatars in Plan Detail and Invite use Coil's `AsyncImage`. Coil checks its memory cache first, then its disk cache, and only then the network, so an avatar that was already loaded appears instantly when the user returns to the screen and is still there after the app is closed or the phone is offline.
 
```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(contact.photoUrl)
        .memoryCacheKey(contact.photoUrl)
        .diskCacheKey(contact.photoUrl)
        .crossfade(true)
        .build(),
    contentScale = ContentScale.Crop,
    modifier = Modifier.fillMaxSize()
)
```
 
I set both cache keys to the photo URL on purpose. When a user changes their photo, the URL changes, so the new key misses the cache and the new photo is downloaded instead of the old one being shown forever. If a user has no photo, or the image can't load offline, their initials are drawn underneath, so the avatar is never empty.
 
- Valentina - Activity and profile photos

The photos of Activities, Activity Detail, Profile and Edit Profile use a `CachedImage` composable with a Coil `ImageLoader`.

```kotlin
private fun build(context: Context) = ImageLoader.Builder(context)
    .memoryCache { MemoryCache.Builder(context).maxSizePercent(MEMORY_PERCENT).build() }
    .diskCache {
        DiskCache.Builder()
            .directory(context.cacheDir.resolve("image_cache"))
            .maxSizeBytes(DISK_SIZE_BYTES)
            .build()
    }
    .respectCacheHeaders(false)
    .crossfade(true)
    .build()
```


The loader is created once and shared by every screen. If a photo can't load, the placeholder is shown so the card is never empty.


#### 4.2.2.3 ArrayMap Cache for the Weather Forecast
 
- Andrea - Rain forecast in My Plans
The WeatherRepository keeps the chance of rain for the next 16 days in an android.util.ArrayMap inside the companion object. I chose an ArrayMap as the map is small (one entry per day) and it uses less memory than a HashMap for a few entries. It has a time to live of 3 hours as the forecast does not change much in that time and the Open-Meteo API does not need to be called every time My Plans opens. Access is wrapped in synchronized as the map can be read and written from different coroutines.
 
```kotlin
private fun readCache(onlyIfFresh: Boolean): Map<String, Int>? = synchronized(rainCache) {
    if (rainCache.isEmpty()) return null
    val age = System.currentTimeMillis() - loadedAt
    if (onlyIfFresh && age > CACHE_TTL_MS) return null
    rainCache.toMap()
}
 
companion object {
    private const val CACHE_TTL_MS = 3 * 60 * 60 * 1000L
    private val rainCache = ArrayMap<String, Int>(16)
    private var loadedAt = 0L
}
```
 
The method that gets the forecast follows three steps. First it returns the cache if it is fresh. If it is not, it fetches the forecast and replaces the cache. If the fetch fails and there is an old copy, it returns the old copy instead of an error so the rain information still shows when the connection is bad.

- Valentina - Google Places search in Create Activity

`CreateActivityViewModel` keeps the results of the Google Places address search in an ArrayMap. I chose an ArrayMap because it holds at most 30 searches and it uses less memory than a HashMap. The key is the query in lowercase and without spaces at the ends.

```kotlin
private const val MAX_CACHED_SEARCHES = 30
private val searchCache = ArrayMap<String, List<PlaceResult>>()

private fun rememberSearch(query: String, results: List<PlaceResult>) {
    if (searchCache.size >= MAX_CACHED_SEARCHES) searchCache.removeAt(0)
    searchCache[query] = results
}
```

Before calling the API, the view model checks the map. When there is an identical search to a previous one, the suggestions show right away and the API is not called, which saves requests when the user deletes and retypes part of the address. When the map is full, one entry is removed before adding the new one, so it never goes past 30 searches.


 
### 4.2.3 Multithreading
 
- Maria - Plan Detail loading
I used Kotlin coroutine dispatchers to send each kind of work to the thread pool that suits it.
 
1. `Dispatchers.Main` updates the UI state. `loadPlan()` starts explicitly on Main, so every `_uiState.update` runs on the thread that draws the screen.
2. `Dispatchers.IO` handles everything that waits on the network or the disk: the Firestore fetches and every Room read and write. This keeps blocking work off the Main thread, so the screen never freezes while a plan loads.
```kotlin
fun loadPlan(planId: String) {
    viewModelScope.launch(Dispatchers.Main) {
        _uiState.update { it.copy(isLoading = true, errorMessage = null, neverLoaded = false) }
 
        // IO: Firestore fetch, or the Room fallback when offline
        val result = withContext(Dispatchers.IO) { repository.getPlan(planId) }
 
        // Back on Main: publish the result to the screen
        result.onSuccess { plan -> _uiState.update { it.copy(isLoading = false, plan = plan) } }
    }
}
```
 
3. Inside `getPlan()`, the activities of a plan are fetched as nested coroutines on IO, all at the same time, with `async` and `awaitAll`. Instead of waiting for one round-trip after another, the screen waits about as long as the slowest single fetch, and `awaitAll` keeps the activities in their original order.
```kotlin
val activities = coroutineScope {
    activityIds.map { actId ->
        async(Dispatchers.IO) { fetchActivity(actId) }
    }.awaitAll()
}.filterNotNull()
```
 
4. `Dispatchers.Default` handles the cost per person, which is pure calculation (adding the activity prices and dividing by the number of people going), so it goes to the pool meant for CPU work rather than the IO pool.
```kotlin
val costPerPerson = withContext(Dispatchers.Default) {
    val total = activities.sumOf { it.price.toDouble() }
    if (goingIds.isNotEmpty() && total > 0) (total / goingIds.size).toInt() else 0
}
```
 
- Andrea - My Plans and My Crew loading
I used the same coroutine dispatchers as Maria in My Plans and My Crew and added work that runs at the same time.
 
1. Dispatchers.IO launches the loading and withContext(Dispatchers.Main) is used every time the UI state is updated, so the screen is always drawn from the Main thread.
2. In My Plans the load function starts three independent loads. The plans, the rain forecast and the best rated plan type do not wait for each other. The plans show and the loading indicator ends as soon as the plans arrive and the other two fill their own fields later.
```kotlin
fun loadPlans() {
    val online = networkMonitor.isCurrentlyOnline()
    if (online) {
        loadRainForecast()
        loadBestRatedTag()
    }
    viewModelScope.launch(Dispatchers.IO) {
        withContext(Dispatchers.Main) {
            _uiState.update { it.copy(isLoading = true, errorMessage = null) }
        }
        // plans are loaded here and then published on Main
    }
}
```
 
3. Nested coroutines with IO. The method that gets the ratings by tag reads the reviews of each past plan with async(Dispatchers.IO) inside coroutineScope, so all the reads happen in parallel instead of one after another. A failed read comes back as a Result failure and not as an exception, so one failure does not cancel the other reads.
```kotlin
val ratingsByPlan = coroutineScope {
    goingPlans.map { planDoc ->
        async(Dispatchers.IO) { getRatings(planDoc.id) }
    }.awaitAll()
}
```
 
4. In My Crew the groups and the friends are fetched at the same time with two async(Dispatchers.IO), each one inside withTimeoutOrNull(8_000). The two counters are started with launch in parallel too, so a slow counter never delays the lists.
```kotlin
val groupsJob = async(Dispatchers.IO) {
    withTimeoutOrNull(8_000) { repository.getGroups() }
        ?: Result.failure(Exception("Loading groups timed out."))
}
val friendsJob = async(Dispatchers.IO) {
    withTimeoutOrNull(8_000) { repository.getFriends() }
        ?: Result.failure(Exception("Loading friends timed out."))
}
```
 
5. Dispatchers.Default is used only for CPU work: filtering and sorting the plans by tab, grouping the ratings by tag and picking the best rated tag. These loops do no waiting so they go to the pool meant for computation.
```kotlin
val filtered = withContext(Dispatchers.Default) {
    plansForTab(current.allPlans, current.selectedTab)
}
```

- Valentina - Activities loading and sharing an activity

1. Coroutines with IO. When Activities loads, the activities, the recommendations from BigQuery and the location of the user are three independent tasks, so they start at the same time with `async` inside `withContext(Dispatchers.IO)`. The screen waits about as long as the slowest one instead of the sum of the three. 

```kotlin
val (result, recommended, location) = withContext(Dispatchers.IO) {
    val activities = async { if (isOnline) fetchAndCache() else Result.success(cached) }
    val recommended = async { if (isOnline) fetchRecommended() else cachedRecommended }
    val location = async { locationService.currentLocation() }
    Triple(activities.await(), recommended.await(), location.await())
}
```

2. `Dispatchers.Default`. Calculating the distance to every activity and filtering and sorting the list by tab and tags runs on the pool, so the screen doesn't freeze when the list is long.

```kotlin
val (distances, filtered) = withContext(Dispatchers.Default) {
    val distances = location?.let {
        current.allActivities
            .filter { it.lat != null && it.lng != null }
            .associate { activity -> activity.id to locationService.distanceKm(location, activity.lat!!, activity.lng!!) }
    }.orEmpty()
    distances to filterFor(current, distances)
}
```

3. IO then Main when sharing an activity. Sharing an activity downloads the photo of the activity to a file, so it starts on `Dispatchers.IO`. Opening the share sheet for the activity happens on the Main thread, so it switches with `withContext(Dispatchers.Main)`.

```kotlin
viewModelScope.launch(Dispatchers.IO) {
    val imageUri = try {
        if (isOnline) downloadPhoto(activity) else null
    } catch (e: IOException) {
        null
    }

    withContext(Dispatchers.Main) {
        _uiState.update { it.copy(isSharing = false) }
        getApplication<Application>().startActivity(shareIntent(activity, imageUri))
    }
}
```
If there is no connection or the download fails, the activity is shared as text only, so the functionality always works.



 
### 4.2.4 Concurrency
 
1. Syncing on reconnect. `PlanDetailViewModel`, `InviteViewModel` and `CreatePlanViewModel` all listen to `NetworkMonitor.isOnline`. When the phone comes back online, each one sends the queued actions, reloads its data and checks whether anything is still waiting, which is what clears the "will sync" banners.
```kotlin
viewModelScope.launch {
    networkMonitor.isOnline
        .distinctUntilChanged()
        .filter { it }
        .collect {
            OfflineSyncService.syncNow()
            currentPlanId?.let { id -> loadPlan(id) }
            _uiState.update { it.copy(pendingSync = OfflineSyncService.hasPendingActions()) }
        }
}
```
 
`distinctUntilChanged()` only lets a value through when connectivity actually changes, and `filter { it }` drops the offline events, so the block only runs on the switch from offline to online.
 
2. One sync at a time. My three ViewModels can all call `syncNow()` at the same moment when the connection returns. This is safe because `syncNow()` is guarded by a `Mutex` (added by Valentina in `OfflineSyncService`), so only one coroutine goes through the queue at a time and the same queued action is never uploaded twice. My part inside it is the line that reports rejected actions through `_syncErrors`, explained in point 3.
```kotlin
suspend fun syncNow() = mutex.withLock {
    for (action in pendingActions.getAll()) {
        val ok = upload(action)
        if (ok) {
            pendingActions.remove(action.id)
        } else if (NetworkMonitor.get(appContext).isCurrentlyOnline()) {
            _syncErrors.trySend("Sync failed: ${actionLabel(action)} was rejected by the server.")
            pendingActions.remove(action.id)
        } else {
            break // went offline mid-sync; retry on the next reconnect
        }
    }
}
```
 
3. Passing sync errors between coroutines with a `Channel`. The sync runs in the background, but the error has to reach whichever screen is open. `syncErrors` is a buffered `Channel`, so a message waits until a ViewModel collects it instead of getting lost when no screen is listening, and each message is delivered only once. Plan Detail and Invite show it in a Snackbar, and Create Plan in its error dialog.
```kotlin
private val _syncErrors = Channel<String>(Channel.BUFFERED)
val syncErrors: Flow<String> = _syncErrors.receiveAsFlow()
```
 
4. Idempotent offline writes. `CreatePlanViewModel` generates the `planId` as a UUID before launching the save coroutine. The same ID is used whether the plan is sent right away or queued, and the plan is written with `set()` on that ID instead of `add()`, so sending a queued plan twice can never create a duplicate.
```kotlin
val planId = UUID.randomUUID().toString()
// The same planId goes to OfflineSyncService.createPlanOffline() and to planRepository.createPlan()
```
 
5. Sending the queues on reconnect. The My Plans view model collects NetworkMonitor.isOnline and compares each value with the previous one. Only the change from offline to online sends the queued reviews and reloads the plans, so there is no double load when the screen opens already online. My Crew does the same with the queue of friend answers before loading the crew, so the new friend shows up.
```kotlin
viewModelScope.launch {
    var wasOnline: Boolean? = null
    networkMonitor.isOnline.collect { online ->
        _uiState.update { it.copy(isOnline = online) }
        if (wasOnline == false && online) {
            sendQueuedReviews()
            loadPlans()
        }
        wasOnline = online
    }
}
```
 
6. Sending a queue in order. The flush goes through the queued items one by one, removes each one only after the server accepted it and stops at the first failure. The failed items stay queued for the next try. Sending the same item twice is harmless as it writes the same document.
```kotlin
suspend fun flush(reviewRepository: ReviewRepository): Result<Unit> {
    val pending = getAll().getOrElse { return Result.failure(it) }
    for (review in pending) {
        reviewRepository.saveReview(review.planId, review.rating, review.comment)
            .getOrElse { return Result.failure(it) }
        remove(review.planId).getOrElse { return Result.failure(it) }
    }
    return Result.success(Unit)
}
```
 
7. Timeouts when the phone says it is online but the connection does not work. A Firestore write only completes when the server confirms it, so with a bad connection a button would wait forever. The loads and the friend answers run inside withTimeoutOrNull(8_000) and fall back to the saved data or to the queue. The counters in My Crew use a shorter limit of 2 seconds as nobody should wait for a secondary number. On timeout the saved number stays and no message is shown.
8. Safe writes to the same file. The two queues are edited with storage.update, which reads and writes under one mutex. If the user answers two friend requests quickly each coroutine waits for its turn and neither answer is lost.

9. One sync at a time for the offline queue. `OfflineSyncService` uploads the queue of offline actions. Only one coroutine goes through the queue at a time, the actions are uploaded in the order they were made, and the same action is never uploaded twice. If the phone goes offline in the middle, the loop stops and the remaining actions wait for the next reconnect.

10. Cancelling actions that never reached the server. If the user creates an activity offline and then deletes it before reconnecting, there is nothing to delete on the server. `deleteActivityOffline` removes the queued save and likes of that activity and only queues a delete if the activity was already uploaded to Firestore:

```kotlin
suspend fun deleteActivityOffline(activity: Activity) {
    val related = pendingActions.getAll().filter {
        (it is PendingAction.SaveActivity && it.activityId == activity.id) ||
            (it is PendingAction.SetLiked && it.activityId == activity.id)
    }
    val neverUploaded = related.any { it is PendingAction.SaveActivity && it.isNew }
    related.forEach { pendingActions.remove(it.id) }
    if (!neverUploaded) pendingActions.add(PendingAction.DeleteActivity(activity.id, activity.photoUrl))
    activityRepository.removeCachedActivity(activity.id)
}
```

11. `CreateActivityViewModel` gets the id of a new activity from Firestore (`activities.document().id`) before saving, which doesn't need a connection. The same id is used whether the activity is sent right away or queued, and uploading a queued activity twice can never create a duplicate.

12. Every letter typed in the address field cancels the previous search job and starts a new one after 300 ms. Only the last search uses the Places API:

```kotlin
searchJob?.cancel()
searchJob = viewModelScope.launch {
    delay(300)
    val results = placesRepository.search(value.trim(), locationService.currentLocation())
        .onSuccess { rememberSearch(query, it) }
        .getOrDefault(emptyList())
    _uiState.update { it.copy(placeSuggestions = results) }
}
```

13. Ignoring results that are no longer needed. The filtering of Activities uses `Dispatchers.Default`. If the user changes tab or tags while it runs, the result of the old filter is dropped instead of replacing the new one:

```kotlin
_uiState.update {
    if (it.selectedTab != current.selectedTab || it.selectedTags != current.selectedTags) it
    else it.copy(distancesKm = distances, filteredActivities = filtered)
}
```

14. The Activities, Activity Detail, Explore and Profile view models use `NetworkMonitor.isOnline` and compare the new value with the saved one. Only the change from offline to online sends the queue and reloads the screen.

```kotlin
networkMonitor.isOnline.collect { online ->
    val reconnected = online && !_uiState.value.isOnline
    _uiState.update { it.copy(isOnline = online) }
    if (reconnected) loadActivities()
}
```

# 5. List of implemented features
 
## 5.1 Flutter
 
| Name | Short description | Person in charge | Sprint 2 Characteristics | Multithread/Con. | Local Storage | Cache |
|------|-------------------|------------------|--------------------------|------------------|---------------|-------|
| Login | This feature allows the user to be authenticated into PlanSync via the Firebase Authentication service. | Tomas | Authentication feature | N/A | N/A | N/A |
| Sign up | This feature allows the user to create a PlanSync account. It authenticates the user after creation via the Firebase Authentication service. | Anais | Authentication feature | N/A | N/A | N/A |
| Recover password | This feature allows users who forgot their password to request a password reset link by email. It validates the email address, uses the Firebase Authentication password reset service and shows clear error messages. | Amelia | Authentication feature | The view model sends the reset email with async/await and a try/catch for offline and timeout errors, with an 8 second timeout for Wi-Fi without internet | N/A | N/A |
| Explore page | This feature lets the user discover the public upcoming plans and public activities of PlanSync. Plans recommended by the analytics pipeline appear first with a "For you" label, followed by all the other plans. Users can search by name or tag and filter by tag, date (this week, this month, later), estimated price and average review rating. Each plan shows its photo, estimated cost and rating, and opens its detail when tapped. | Amelia | Smart feature | The repository exposes the Explore snapshot as a stream that first emits the saved file and then the server's data, and loads plans, activities and recommendations at the same time with Future.wait | The Explore snapshot is stored in the explore.json file for offline use, and the selected filters are saved in the phone's preferences | The photos of plans and activities are cached with the image cache (CachedNetworkImage) so they can be shown offline |
| Explore map | This feature uses the phone's GPS to show the user's location on a map together with the public plans and activities within a selectable radius (2, 5 or 10 km). Plans recommended to the user are highlighted in gold and listed first. Tapping a marker opens the plan or activity detail, from which activities can be added to one of the user's plans. | Amelia | Feature that uses a sensor, context aware feature, external API feature | The map uses the same Explore snapshot stream, and gets the GPS location with async/await | The pins come from the explore.json file and the selected radius is saved in the phone's preferences | The map tiles already viewed are cached for 30 days so they can be shown offline |
| My plans page | This feature shows the user a list of their plans in three sections: upcoming, invites and past. The upcoming section shows the list of confirmed plans and a note indicating the user's attendance status. The invites tab shows the plans the user is currently invited to, and as a UX improvement responding to the BQ type 2, if the user's RSVP has gone more than 2 days without a reply the user is shown that fact. The past plans tab allows the user to see past plans and access features such as reviews and expenses. | Tomas | Feature that responds to a BQ type 2 | The repositories and viewmodels for plans uses async/awaits and handlers for various methods of the repositories | The plans are stored in json files on the user's device for offline use. These files update when the connection is back | N/A |
| Plan CRUD | This feature allows the user to create and edit plans to their needs. | Tomas | Simple feature | The repositories and viewmodels for plans uses async/awaits and handlers for various methods of the repositories | The plans are stored in json files on the user's device for offline use. These files update when the connection is back | N/A |
| Invite friends to plan | This feature allows users to invite their friends to a plan which will then show in their invited plans inbox. | Tomas and Anais | Simple feature | N/A | N/A | N/A |
| Friend recommendations | This feature allows the user to receive friend and group recommendations when inviting others to a plan, based on previous shared plans and invitations. | Anais | Feature that responds to a type 2 BQ, smart feature | N/A | N/A | N/A |
| Plan expenses CRUD | This feature lets the participants of a plan register, edit and delete the plan's expenses, indicating the name, the value, who paid and whether the expense is split among everyone or only some participants. Each participant can also choose which of the reimbursement methods saved in their profile (Bre-B key or bank account) the others should use to pay them in that plan. | Amelia | Simple feature | Choosing a payment method uses a Future with handlers (then and catchError), saving the expense form uses await, and offline changes go through a write queue that sends them in order when the connection is back | The expenses and payment methods are stored in the expenses and plan_people tables of the local relational database, and offline changes are saved in the split_outbox queue table | N/A |
| Split expenses | This feature calculates who owes whom in a plan using the minimum number of transfers, shows the preferred reimbursement method of each person with a copy button (and all their methods in a menu), and lets users mark debts as paid. As a UX improvement responding to the BQ type 2 "Has a user gone more than 3 days without paying what they owe in a plan?", debts still unpaid more than 3 days after the plan date are labeled as overdue for the person who is owed, and are stored in Firestore while they remain overdue. | Amelia | Feature that responds to a BQ type 2 | Marking a debt as paid or undoing it uses a Future with handlers, and the expenses and payments arrive through streams that first emit the local data and then the server's | The payments are stored in the settlements table of the local relational database, so the debts can be calculated on the phone while offline | N/A |
| Plan route map | This feature shows the activities of a plan in order on a map and draws the real walking or driving route between them using the Geoapify Routing API, together with the total distance and travel time. | Amelia | External API feature | The Geoapify response is decoded in a separate isolate (Isolate.run), and the request has an 8 second timeout | Each route is saved in a JSON file per plan and travel mode for offline use | The routes are kept in a custom LRU cache limited by total points, and the map tiles already viewed are cached for 30 days |
| Custom amount split | This feature allows the user to split an expense by assigning a specific amount to each person, validating that the amounts add up to the total of the expense. It is the base of the BQ type 3 about which splitting methods are used the most. | Amelia | Feature that supports a BQ type 3 | Saving the expense goes through the write queue using a Future with handlers, so custom splits can also be created offline | The split method and the amount of each person are stored in the split_method and custom_amounts columns of the expenses table | N/A |
| Reorder route stops | This feature allows the participants of a plan to reorder the stops on the route map. The new order is shared with all the participants and also works offline. | Amelia | Professor's feedback | Saving the new order uses a Future with handlers, and the route is recalculated with the decoding in a separate isolate | The new order is saved in the local copy of the plan and queued in the split_outbox table until it can be sent | The recalculated route is stored in the route LRU cache |
| Public plan detail | This feature shows the detail of a public plan opened from the Explore page or the Explore map, with its activities and their photos, and lets the user add those activities to one of their own plans. | Amelia | Simple feature | The view model loads the plan with async/await and handles errors, so the view no longer stays loading indefinitely when there is no connection | The plan and its activities are read from the explore.json snapshot for offline use | The activity photos are cached with the image cache (CachedNetworkImage) so they can be shown offline |
| Plan reviews | This feature allows the user to create or edit a review of a past plan by giving it a rating and a short message. | Tomas | Simple feature | N/A | The reviews have their own independent plans from file in the user's system to allow independent verification and writing in the queue. This files update offline and online. This allows the user to read and write reviews offline| N/A |
| My Activities | This feature allows the user to see their activities in three sections: For you, liked, and private. The For you page is a smart feature that uses processed BigQuery data from the analytics pipeline to suggest activities to the user based on the tags of activities they have previously liked. The other two pages are simple lists of the activities the user has liked and created. | Tomas | Smart feature | The activities repositories and viewmodels uses async/awaits and handlers for futures and streams with each one varying depending on the neccesity. | The activites are stored in the activities and activities_list tables in the local relational database for offline use | N/A |
| Activities CRUD | This feature allows the user to create, view the detail of and edit activities from the My Activities or Explore page. It uses the camera sensor to allow the user to take a picture to save as the activity logo, and uses the GEOAPIFY connection to allow the user to specify the address and location of the activity. | Tomas | Feature that uses sensors, external API feature | The activities repositories and viewmodels uses async/awaits and handlers for futures and streams with each one varying depending on the neccesity.  | The activites are stored in the activities and activities_list tables in the local relational database for offline use | The activities edition and creation form uses the places LRU cache to store the results from the GEOAPIFY query so that the user might be able to complete the form offline |
| My groups CRUD | This feature allows users to create groups, view the groups they belong to and each group's detail, and manage group invites. | Anais | Simple feature | N/A | N/A | N/A |
| My friends CRUD | This feature lets the user view their friends, manage friend requests and view a friend's profile detail with reimbursement method information. | Anais | Simple feature | N/A | N/A | N/A |
| Invite friends | This feature allows the user to send friend requests to other users. The requests show up on the receiver's requests page where they can choose to accept or deny. | Anais | Feature that uses a sensor | N/A | N/A | N/A |
| Invite to group | This feature lets users invite friends to a group. The receiver gets a group invite where they can choose to accept or deny. | Anais | Simple feature | N/A | N/A | N/A |
| Profile page | This feature allows the user to see their profile page and edit it by changing their name, phone or adding new reimbursement methods. This page also uses the camera sensor to allow the user to change their profile picture. | Tomas | Feature that uses a sensor | N/A | ]The profile is stored in a json file in the user's phone for offline use. The file itself is in the form of the user's model so its light weight and quick for use | N/A |
| Change application contrast with low light | This feature allows the app to change contrast when in automatic contrast mode by analysing the light emissions it receives in the front camera sensor. | Tomas | Context aware feature | N/A | N/A | N/A |
| Notifications | This feature sends notifications when a user receives a friend request or a group invite. It uses Firebase Cloud Messaging to deliver the messages. | Anais | External API feature | N/A | This feature saves the user's constrast change preferences for later use. | N/A |
| Nearby friends alert | This feature allows users to share live location with their friends. The feature doesn't show the actual location, but it alerts friends when they are nearby (1-2 km radius) | Anais | Context aware feature | N/A | N/A | N/A |
 
## 5.2 Kotlin
 
| Name | Description | Person | Sprint 2 Characteristics | Multithread/Con. | Local Storage | Cache |
|---|---|---|---|---|---|---|
| Login | Authenticates the user via Firebase Auth. Coral background, white card, underline text fields. | Maria | Authentication feature | N/A | N/A | N/A |
| Sign up | Creates a PlanSync account and stores the profile in Firestore. | Valentina | Authentication feature | N/A | N/A | N/A |
| Session persistence | A user with an active session goes straight into the app when it opens, without logging in again. | Andrea | Authentication feature | N/A | N/A | N/A |
| Explore page | Shows public plans with search and filters. Works offline. | Valentina | Simple feature | Reloads when the connection returns. | Local file | N/A |
| Plan Detail | Shows the full detail of a plan: activity timeline, participants, cost and status. | Maria | Simple feature | N/A | N/A | N/A |
| My Plans | Shows plans in three tabs: Upcoming, Pending Invites and Past, fetched from Firestore by user ID. Invitations can be accepted or declined from the Pending Invites tab, also while offline. | Andrea | Simple feature | The plans, the rain forecast and the best rated plan type load in parallel on Dispatchers.IO and the state is updated on Main. Sorting by tab runs on Dispatchers.Default. The reconnection is handled by comparing the previous and the current connection state. | The plans are saved in a local file for offline use and the answers to invitations are queued with the pending action list of the team. | The weather forecast is kept in an ArrayMap (see 4.2.2.3). |
| Shake to refresh | In My Plans, the phone's accelerometer detects a shake and reloads the plans and invitations without pressing any button. | Andrea | Sensor feature | N/A | N/A | N/A |
| Starting tab by state | When My Plans opens, it starts on Pending Invites if the user has pending invitations and on Upcoming otherwise. | Andrea | Context Aware feature | N/A | N/A | N/A |
| Weather forecast | Adds the chance of rain to the date text of the upcoming plans, using the free Open-Meteo API with the coordinates of Bogota. | Andrea | External API feature | The forecast is requested on Dispatchers.IO and does not delay the plans. | N/A | ArrayMap with a time to live of 3 hours and the old copy is used if the request fails. |
| Manage Splits | Shows what the user owes to each person in a past plan, with a switch to mark each debt as paid. | Andrea | Simple feature | N/A | N/A | N/A |
| RSVP flow | Auto-triggers an RSVP dialog on invited plans. Logs each response to Firestore to feed the RSVP rate BQ. | Maria | BQ type 2 feature | N/A | N/A | N/A |
| Create Plan | Creates a plan with name, date, time, visibility, activities and participant count. GPS pre-fills the location. Cost per person updates live. | Maria | Sensor feature, smart feature | N/A | N/A | N/A |
| Invite to plan | Searches contacts and invites them individually or as a group with a confirmation dialog. | Maria | Simple feature | N/A | N/A | N/A |
| Save plans | Stores the app's data in Firestore for the user profiles, activities, plans, tags, friends, analytics events and the recommendations returned by the pipeline. | Maria | External API feature | N/A | N/A | N/A |
| Activities | Lists activities in four tabs: All, For You, Liked and Created. Works offline. | Valentina | Simple feature | Parallel loading on IO, filtering on Default. | Room and DataStore | LRU cache and Coil |
| Activity Detail | Shows an activity with options to like, edit, share, delete or add it to a plan. Works offline. | Valentina | Simple feature | Offline actions are queued and synced. | Room and queue file | LRU cache and Coil |
| Add to Plan | Attaches an activity to an existing plan and updates Firestore. | Valentina | Simple feature | N/A | N/A | N/A| 
| My Crew | Shows groups and friends in two tabs, fetched from Firestore. Avatars show the profile photo when the person has one and their initials otherwise. It also works offline with the saved crew, the saved counters and the last selected tab. | Andrea | Simple feature | The groups and friends are fetched in parallel with async on Dispatchers.IO inside coroutineScope. The counters, the members and the photos load as independent child coroutines. | Groups, friends and members are saved in Room (crew.db). The selected tab and the two counters are saved in DataStore Preferences. | The profiles of friends and members are kept in an LruCache of 25 entries (see 4.2.2.1). |
| Add Friend | Searches users by username and sends them a friend request. | Andrea | Simple feature | N/A | N/A | N/A |
| Friend Requests | Lists the friend requests the user received and lets them accept or deny each one, also while offline. | Andrea | Simple feature | The queue is sent in order with a timeout of 8 seconds and it is sent again when the connection returns. | The list is saved in a local file and the answers are queued in another local file. | N/A |
| User Detail | Shows a friend profile with their reimbursement methods and a button to copy each one. | Andrea | Simple feature | N/A | N/A | The profile refreshes the entry of the LruCache of users (see 4.2.2.1). |
| Create Group | Creates a new group with a name and a description. Members are invited afterwards from the group detail screen. | Andrea | Simple feature | N/A | N/A | N/A |
| Group Overview | Shows a group's name, description, number of members and the members themselves, with a tile to invite more friends. | Andrea | Simple feature | N/A | N/A | N/A |
| Invite to Group | Lists the friends who can still be invited to a group and sends the invitation. | Andrea | Simple feature | N/A | N/A | N/A |
| Friend ranking when inviting | When inviting friends to a group, the list is sorted by how many plans the user has shared with each friend, so the most frequent ones appear first. | Andrea | Smart feature | N/A | N/A | N/A |
| Group Invites | Lists the group invitations the user received and lets them join or deny each one. Offline it shows a message and the buttons are disabled. | Andrea | Simple feature | N/A | N/A | N/A |
| Profile | Shows profile information and navigates to the edit screen. Works offline. | Valentina | Simple feature | Reloads when the connection returns. | Local file | Coil |
| Edit Profile/Profile Picture | Updates the user's profile and photo using the camera or the gallery. Works offline. | Valentina | Sensor feature | Offline edits are queued and synced. | Local file and queue file | Coil |
| Add Payment Method | Adds a reimbursement method to the user's profile. Works offline. | Valentina | Simple feature | Queued and synced when the connection returns. | Queue file | N/A |
| Create Activity | Creates or edits an activity in Firestore. Works offline. | Valentina | Simple feature | Old address searches are cancelled. | Room and queue file | ArrayMap and LRU cache |
| Recommend an activity for a plan based on liked activities | Recommends activities based on the ones the user has liked when creating a plan. | Valentina | Smart Feature | N/A | N/A | N/A |
| Recommends activities based on how close they are to them | Shows the closest activities first and how far they are. | Valentina | Context Aware feature | Distances calculated on Default. | N/A | N/A |
| Places API | Suggests places with the Google Places API when the user types an address. | Valentina | External API feature | Old searches are cancelled. | N/A | ArrayMap |
| Most liked activity types | Recommends activities with tags the user has liked, using the analytics pipeline. | Valentina | BQ Type 2 feature | Loaded in parallel on IO. | DataStore | N/A |
| Leave a Review | Leaves a rating and message review on a past plan, also while offline. | Andrea | Simple feature | The queued reviews are sent in order when My Plans detects the reconnection and when the review screen opens online. | The reviews are queued in a local file. | N/A |
| Rating by plan type | Calculates the average rating of each type of plan from the reviews of the plans the user took part in. | Andrea | BQ Type 2 feature | The reviews of each past plan are read in parallel with async on Dispatchers.IO and the grouping by tag runs on Dispatchers.Default. | N/A | N/A |
| Delete activity | The creator of an activity can delete it. Works offline. | Valentina | Simple feature | Queued and synced when the connection returns. | Room and queue file | LRU cache |
| Share activity | Shares an activity with its photo through other apps. | Valentina | Simple feature | Photo downloaded on IO, share sheet opened on Main. | Temporary file | N/A |


# 6. Ethics video

The ethics video for the sprint can be found in this youtube link: https://youtu.be/nDQrHyzPKwg

# 7. Collaboration

The contributions to the subteams can be found in the group's [project](https://github.com/orgs/ISIS-3510-G22/projects/1) which records every pull request and issue that was tackled by the team. The contributions in both subteams can be seen in their pull requests for [Flutter](https://github.com/ISIS-3510-G22/Flutter/pulls) and [Kotlin](https://github.com/ISIS-3510-G22/Kotlin/pulls).

### NOTA: Algunos commits de Flutter se realizaron con un correo diferente al usuario de Amelia por un error de configuración, por esto hay dos correos con su nombre. Uno es de su cuenta de github y el otro de su creado por su mac. 

# 8. App Release 

Flutter: https://appdistribution.firebase.google.com/testerapps/1:580156532608:android:0d64372da7f06ffa0e0365/releases/5e1a2tbpopk68?utm_source=firebase-console

Kotlin: https://appdistribution.firebase.google.com/testerapps/1:580156532608:android:588cf6852e7e6e540e0365/releases/01khg8ls7doeo?utm_source=firebase-console
