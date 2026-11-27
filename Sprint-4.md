# Sprint 4

## 1. Corrections from Sprint 3

The following are corrections we made to both applications thanks to the feedback received from both the TA and the professor during the Sprint 3 VV and app review.

### Flutter

#### 1.1 Group Invitations
Group membership and pending-invite updates now stream into the group detail, group list, and invite page. Online duplicate-invite checks use the server and refresh stale local membership data.

#### 1.2 Sign-up Validation
Fields now validate when focus leaves them, instead of when the create button is pressed. Character limit was also added to passwords, must be within 8-64 characters.

#### 1.3 Review button change 

The review button will now changes its label to 'Update review' when the user has already reviewed a plan. This is done in order to help the user better understand what plans he has or hasn't reviewed yet.

#### 1.4 Navbar notification

The **My Plans** and **My Crew** icons in the navbar now have a small notification icon when there are events that need the user's attention such as a plan or friend invite.

#### 1.5 Theme selector overflow and text contrast

The theme selector's text used to overflow thanks to a checkmark that was used to notify selection. The selection is now only handled by the color and thus the text no longer overflows. On the other hand changing the theme to dark showed some hard coded colors that made it difficult to read the text, those were also adjusted.

#### 1.6 Login anti-pattern

During the demo with the TA he identified that the login view allowed a user to log in without having written the password or the email. This in turn made a wrongful petition to firebase which made the app return a non descriptive message to the user. The fix was to disable the login button while the email and password were not introduced correctly and alert the user of that.

#### 1.7 Tag creation character limit

The TA identified during the demo that the tags had a very long limit on their creation but noted that it makes sense to have a smaller one. We changed the limit to 20 characters to solve this issue.

## 2. Value proposition justification

PlanSync's value proposition is to give friend groups one share place to plan outings, coordinate activities, and split expenses, while preserving group history. The implemented features support that proposition in various ways. As for planning and coordinations, users can create and edit plans, invite friends, manage groups, and RSVP. The Explore page and it's map help users find public plans and activities, while friend recommendations and personalized activity recommendations can make it easier to decide who to invite and what to do. Itinerary and expense manage is handled as well. Activities are attached to planes, and the route map lets participants view and reorder stops. Participants can record expenses, choose how to split them, se who owes who, and mark debts as paid. This consolidates logistics and expenses in one singular flow. Users can also revisit past plans, reviews, and expenses. Group outing history and attendance rankings preserve a group's history, while monthly recaps summarize a user's activity and spending. The app also provides reliability and reduced friction through offline storage, caches, and queued writes that help plans and expense actions remain accessible when connectivity is poor. These features support the promise of keeping information together and reducing the need to make plans from separate conversations and apps.

The Explore feed and recommendation features provide a strong foundation for the proposed revenue model: sponsored activity placements. PlanSync can recommend relevant activities and plans, rather than show random promotions, while keeping the ads/sponsors feeling natural within the context of the app.

The Looker Studio results show how users are engaging with PlanSync's planning discovery, and expense features. Outings are most common on Tuesdays and Saturdays, while food, sports, outdoor, and chill activities are the most popular categories. Users primarily split expenses equally, and creating a first plan has a higher onboarding completion rate than adding a friend or connecting a payment method. The reports also show popular locations and patterns in plan activity counts and expected costs. Together, these findings can guide improvements to onboarding and recommendations, and help PlanSync explore relevant local partnerships.

The final implementation delivers the core idea: planning, itineraries, invitations, expense splitting, and group history all centralized in one app. It also expands that initial proposition with recommendations, maps, nearby-friend alterts, recaps, and offline support.


## 3. Performance scenarios and micro-optimizations

The following are performance scenarios measured on the two applications which were used to test the app in terms of memory and gpu performance as well as overdrawing. Each performance scenario uncovered some micro-optimizations we could introduce in our app.

### Flutter

Flutter's scenarios in all cases were recorded using the Flutter's DevTools in both profile and debug mode to analyse various performance metrics. The specifications of the device used are:

Operating System | Android 11
-- | --
Model | SM-A705MN
Total Memory (RAM) | 5.66 GB
Total Disk Space | 128 GB (24.75GB used)
Display Size | 1080x2400 px
Refresh Rate | 60 Hz
Renderer | Skia

A small note is the fact that flutter does not render multiple times per frame and thus the regular Android overdrawing tools would not be useful. In exchange we used flutter's redraw rainbow tool which shows changes in render from frame to frame which is still useful for our analysis.

#### 3.1 Plans view scrolling and avatars

The first performance scenario analyzed the view of My Plans in order to identify any flaws in one of the most important views of the app in terms of the value proposition which is to see the user's plans.

The steps of this scenario are the following:

1. Start in the explore page which is the first page a user sees when entering the app, and move with the navbar to the My Plans page.
2. Change the selected plans to past to list all of the past plans of the user.
3. Scroll slowly for about 5 to 8 plans 
4. Scroll fast until the end of the list 

We used an account which had seeded many different tests plans to allow this scenario to work properly. By scrolling slowly and then fast we wanted to analyze how the app reacted to those variations in terms of rendering.

The results of the performance scenario are:

<p align="center">
  <img width="800" alt="memory_full" src="https://github.com/user-attachments/assets/da8f909b-6784-4ddb-9f04-06f9824a7577" />
  <br><em>Figure 1. DevTools memory, whole flow</em>
</p>

<p align="center">
  <img width="800" alt="memory_start" src="https://github.com/user-attachments/assets/684ea08d-8ab1-404a-85bd-01b744e746a8" />
  <br><em>Figure 2. Memory at the start of the flow</em>
</p>

<p align="center">
  <img width="800" alt="memory_end" src="https://github.com/user-attachments/assets/41690a4d-5de2-41f0-b25e-6dbd0bd96307" />
  <br><em>Figure 3. Memory at the end of the flow</em>
</p>

<p align="center">
  <img width="800" alt="flamechart" src="https://github.com/user-attachments/assets/3a7f1c6b-cac8-4432-b4cf-49046d8f7a9c" />
  <br><em>Figure 4. CPU flame chart, whole flow</em>
</p>

<p align="center">
  <img width="800" alt="flamechart_filtered" src="https://github.com/user-attachments/assets/3d460c32-e164-48db-8650-ef975c8750a6" />
  <br><em>Figure 5. CPU flame chart, filtered</em>
</p>

<p align="center">
  <img width="800" alt="explore_to_plans" src="https://github.com/user-attachments/assets/d149df21-03ab-4c53-8bef-cc174c1364e9" />
  <br><em>Figure 6. Frame chart: Explore → My Plans</em>
</p>

<p align="center">
  <img width="800" alt="past" src="https://github.com/user-attachments/assets/5f065eac-09e1-4ba7-97f4-f100787d19fb" />
  <br><em>Figure 7. Frame chart: opening Past</em>
</p>

<p align="center">
  <img width="800" alt="slow_scroll" src="https://github.com/user-attachments/assets/f39dee0e-16a8-456c-ac5c-a209109f36e2" />
  <br><em>Figure 8. Frame chart: slow scroll</em>
</p>

<p align="center">
  <img width="800" alt="fast_scroll" src="https://github.com/user-attachments/assets/6eff78a1-a1af-424e-8a1f-9d1fbe04d320" />
  <br><em>Figure 9. Frame chart: fast scroll</em>
</p>

<table align="center">
  <tr>
    <td align="center">
      <img width="250" alt="repaintBeforeScroll" src="https://github.com/user-attachments/assets/385d5f92-68b8-429e-b314-d4e03ce2a9fc" />
      <br><em>Figure 10. Highlight repaints, before scrolling</em>
    </td>
    <td align="center">
      <img width="250" alt="repaintAfterScroll" src="https://github.com/user-attachments/assets/5661991b-2828-40b0-bda7-3ab501bc1ad8" />
      <br><em>Figure 11. Highlight repaints, after scrolling</em>
    </td>
    <td align="center">
      <img width="250" alt="oversized" src="https://github.com/user-attachments/assets/1b80cb6e-6b24-4395-86e2-ce7f5829343e" />
      <br><em>Figure 12. Highlight oversized images</em>
    </td>
  </tr>
</table>

| Aspect | Analysis |
| ------ | -------- |
| Memory consumption | As we can observe in **Figures 1,2 and 3** the memory consumption of the app during this performance scenario was good. In general the RSS stayed constant which can be due to the fact that images (which would likely make the RSS grow) are encoded once and remain in memory. Additionally, the heap of the scenario moved quite little due again to the fact that not many additional objects are created during this scenario. More over as seen specifically in **Figures 2 and 3** the allocated memory that started at the beginning of the scenario was the same as the one allocated in the end which implies that in the timeframe of this test, memory wasn't leaked. In that order of ideas we conclude that the scenario passes in terms of memory consumption.| 
| CPU | In terms of CPU we can observe in **Figure 4** that it is not an odd result. In general the process that takes up a big chunk of CPU power is the _drawFrame function which makes sense since when scrolling the app is constantly rendering. As a second test we filtered the dart and flutter libraries functions and left the chart with only the native libraries in **Figure 5** to make it easier to identify the names of the functions which consumed the most we also took the bottom up table view in **Figure 5.1** to see that the function which consumed the most CPU excuding system functions was the ChangeNotifier which is the ViewModel telling the view that it needs to change, This once again makes sense considering that while changing tabs and screens the ViewModels are telling the views to change their render. We conclude that in this scenario CPU usage is mostly what was expected and there were no identified problems|
| Performance | **Figures 6 through 9** have the performance metrics in terms of UI and Raster drawing. In all steps of the scenario the UI remained below the threshold which is 16.7 ms to draw the frame. However, during each step the raster thread took more of the permitted time to complete and thus that frame was skipped. |
| Overdrawing | We can observe in **Figures 10 and 11** that when scrolling past plan #18 the only things that are redrawn in the next frame are the new plans' PlanCards that are being loaded into view. This is good it implied that the application is not re drawing unnecessary information that isn't being used from one frame to the next. |
| Image load | We did a final test as shown in **Figure 12** which activates the oversized image tool in the debug mode of the application. This tool loads an inverted and negative view of each image it identifies is being decoded at a larger sized than needed. In this case all of the avatars from the plans' images were rendered inverted which means that they are not being encoded in an optimized manner, in fact the console stated that they were shown 84×84, but decoded at 1944×2592, which is around 26,207 KB extra from what we could save.|

Overall the conclusion was that the performance scenario returned positive results except for two things: the larger than necessary image decoding, and the raster thread time overshoot. Starting with the latter, the raster thread is mostly out of our hands when it comes to optimizing it as it is mostly the render engine's responsibility to work with those. Moreover we believe that since the raster overshoot mostly happened at the beginning of a change (starting to scroll, changing screen, etc) and it is a jank frame that only takes from 22 to 30 ms to fail the app is at no risk of something like an ANR an thus it can work as normal from the users' point of view.

Continuing with the former, we can actually propose a micro-optimization to account for the unnecessary decoding size in the image avatars. The solution for this as seen in the figure below is to use a new private constant _radius which is set to 16.0 and then multiply that by 2 to get the diameter of the full avatar circle which is then multiplied by the pixel ratio of the device. This assures that the image is decoded at the ideal true pixel density of each device and there is no memory overshot derived from an unnecessarily big decoding. Then in the view we use the ResizeImage provider as a shell over the CachedNetworkImage to assure the image is rendered in the optimal size.

<p align="center">
  <img width="700" alt="Microoptimizaiton" src="https://github.com/user-attachments/assets/e782d39a-6b1e-4427-9a39-34b9a6d72864" />
  <br><em>Figure 13. Git diff of the changes in UserAvatar</em>
</p>

In order to measure if the micro-optimization actually had an effect on decoding size and decoding optimization the app was run once again and the redraw rainbow tool and oversized image highlighter tool were activated. The results are in the figures below, which show that the repaints between frames didn't change, and since the images are no longer inverted we can conclude that they weren't flagged by the tool which is good as the memory mentioned previously is now saved. Finally since this widget is used in other places (such as the Plan Detail View) we can also conclude that any place that uses the UserAvatar widget will benefit from this micro-optimization.

<table align="center">
  <tr>
    <td align="center">
      <img width="250" alt="repaintBeforeScroll" src="https://github.com/user-attachments/assets/b27baa61-01f8-488a-b7a2-bd1cfbedb19a" />
      <br><em>Figure 14. Highlight repaints after the fix, before scrolling</em>
    </td>
    <td align="center">
      <img width="250" alt="repaintAfterScroll" src="https://github.com/user-attachments/assets/a4320145-ab80-431a-9185-20874970d716" />
      <br><em>Figure 15. Highlight repaints after the fix, after scrolling</em>
    </td>
    <td align="center">
      <img width="250" alt="oversized" src="https://github.com/user-attachments/assets/cd499a92-c558-4ed9-acee-faaf26886dfd" />
      <br><em>Figure 16. Highlight oversized images after the fix</em>
    </td>
  </tr>
</table>



#### 3.2 Friend search debouncer


## 4. New views

### Flutter

#### 4.1 Our Outings - Anais
Opened from Group detail. Shows outings together, the latest outing data, and a ranking of group members by attendance. It only includes plans the signed-in user is attending where at least one other group member is also going. MatchOutings runs in an isolate, it filters eligible plans, builds outing records, and counts attendance. History is saved in SQLite with marker to distinguish no saved data from an empty history. A group-keyed LRU cache holds up to 10 histories and is cleared when the user signs out. The repository fetches plans from the server with an 8s timeout, it falls back to local storage if the fetch fails. The view refreshes when connectivity returns and distinguishes loading, offline with no saved history, offline with saved history, and an online empty group.

#### 4.2 My recap - Tomas



## 5. List of implemented features

### Flutter
| Name | Short description | Person in charge | Sprint 2 Characteristics | Multithread/Con. | Local Storage | Cache | Sprint |
|------|-------------------|------------------|--------------------------|------------------|---------------|-------|--------|
| Login | This feature allows the user to be authenticated into PlanSync via the Firebase Authentication service. | Tomas | Authentication feature | N/A | N/A | N/A | Sprint X2 |
| Sign up | This feature allows the user to create a PlanSync account. It authenticates the user after creation via the Firebase Authentication service. | Anais | Authentication feature | N/A | N/A | N/A | Sprint 2 |
| Recover password | This feature allows users who forgot their password to request a password reset link by email. It validates the email address, uses the Firebase Authentication password reset service and shows clear error messages. | Amelia | Authentication feature | The view model sends the reset email with async/await and a try/catch for offline and timeout errors, with an 8 second timeout for Wi-Fi without internet | N/A | N/A | Sprint 2 |
| Explore page | This feature lets the user discover the public upcoming plans and public activities of PlanSync. Plans recommended by the analytics pipeline appear first with a "For you" label, followed by all the other plans. Users can search by name or tag and filter by tag, date (this week, this month, later), estimated price and average review rating. Each plan shows its photo, estimated cost and rating, and opens its detail when tapped. | Amelia | Smart feature | The repository exposes the Explore snapshot as a stream that first emits the saved file and then the server's data, and loads plans, activities and recommendations at the same time with Future.wait | The Explore snapshot is stored in the explore.json file for offline use, and the selected filters are saved in the phone's preferences | The photos of plans and activities are cached with the image cache (CachedNetworkImage) so they can be shown offline | Sprint 2 |
| Explore map | This feature uses the phone's GPS to show the user's location on a map together with the public plans and activities within a selectable radius (2, 5 or 10 km). Plans recommended to the user are highlighted in gold and listed first. Tapping a marker opens the plan or activity detail, from which activities can be added to one of the user's plans. | Amelia | Feature that uses a sensor, context aware feature, external API feature | The map uses the same Explore snapshot stream, and gets the GPS location with async/await | The pins come from the explore.json file and the selected radius is saved in the phone's preferences | The map tiles already viewed are cached for 30 days so they can be shown offline | Sprint 2 |
| My plans page | This feature shows the user a list of their plans in three sections: upcoming, invites and past. The upcoming section shows the list of confirmed plans and a note indicating the user's attendance status. The invites tab shows the plans the user is currently invited to, and as a UX improvement responding to the BQ type 2, if the user's RSVP has gone more than 2 days without a reply the user is shown that fact. The past plans tab allows the user to see past plans and access features such as reviews and expenses. | Tomas | Feature that responds to a BQ type 2 | The repositories and viewmodels for plans uses async/awaits and handlers for various methods of the repositories | The plans are stored in json files on the user's device for offline use. These files update when the connection is back | N/A | Sprint X |
| Plan CRUD | This feature allows the user to create and edit plans to their needs. | Tomas | Simple feature | The repositories and viewmodels for plans uses async/awaits and handlers for various methods of the repositories | The plans are stored in json files on the user's device for offline use. These files update when the connection is back | N/A | Sprint 2 |
| Invite friends to plan | This feature allows users to invite their friends to a plan which will then show in their invited plans inbox. | Tomas and Anais | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Friend recommendations | This feature allows the user to receive friend and group recommendations when inviting others to a plan, based on previous shared plans and invitations. | Anais | Feature that responds to a type 2 BQ, smart feature | N/A | N/A | N/A | Sprint 2 |
| Plan expenses CRUD | This feature lets the participants of a plan register, edit and delete the plan's expenses, indicating the name, the value, who paid and whether the expense is split among everyone or only some participants. Each participant can also choose which of the reimbursement methods saved in their profile (Bre-B key or bank account) the others should use to pay them in that plan. | Amelia | Simple feature | Choosing a payment method uses a Future with handlers (then and catchError), saving the expense form uses await, and offline changes go through a write queue that sends them in order when the connection is back | The expenses and payment methods are stored in the expenses and plan_people tables of the local relational database, and offline changes are saved in the split_outbox queue table | N/A | Sprint 2 |
| Split expenses | This feature calculates who owes whom in a plan using the minimum number of transfers, shows the preferred reimbursement method of each person with a copy button (and all their methods in a menu), and lets users mark debts as paid. As a UX improvement responding to the BQ type 2 "Has a user gone more than 3 days without paying what they owe in a plan?", debts still unpaid more than 3 days after the plan date are labeled as overdue for the person who is owed, and are stored in Firestore while they remain overdue. | Amelia | Feature that responds to a BQ type 2 | Marking a debt as paid or undoing it uses a Future with handlers, and the expenses and payments arrive through streams that first emit the local data and then the server's | The payments are stored in the settlements table of the local relational database, so the debts can be calculated on the phone while offline | N/A | Sprint 2 |
| Plan route map | This feature shows the activities of a plan in order on a map and draws the real walking or driving route between them using the Geoapify Routing API, together with the total distance and travel time. | Amelia | External API feature | The Geoapify response is decoded in a separate isolate (Isolate.run), and the request has an 8 second timeout | Each route is saved in a JSON file per plan and travel mode for offline use | The routes are kept in a custom LRU cache limited by total points, and the map tiles already viewed are cached for 30 days | Sprint 2 |
| Custom amount split | This feature allows the user to split an expense by assigning a specific amount to each person, validating that the amounts add up to the total of the expense. It is the base of the BQ type 3 about which splitting methods are used the most. | Amelia | Feature that supports a BQ type 3 | Saving the expense goes through the write queue using a Future with handlers, so custom splits can also be created offline | The split method and the amount of each person are stored in the split_method and custom_amounts columns of the expenses table | N/A | Sprint 2 |
| Reorder route stops | This feature allows the participants of a plan to reorder the stops on the route map. The new order is shared with all the participants and also works offline. | Amelia | Professor's feedback | Saving the new order uses a Future with handlers, and the route is recalculated with the decoding in a separate isolate | The new order is saved in the local copy of the plan and queued in the split_outbox table until it can be sent | The recalculated route is stored in the route LRU cache | Sprint 2 |
| Public plan detail | This feature shows the detail of a public plan opened from the Explore page or the Explore map, with its activities and their photos, and lets the user add those activities to one of their own plans. | Amelia | Simple feature | The view model loads the plan with async/await and handles errors, so the view no longer stays loading indefinitely when there is no connection | The plan and its activities are read from the explore.json snapshot for offline use | The activity photos are cached with the image cache (CachedNetworkImage) so they can be shown offline | Sprint 2 |
| Plan reviews | This feature allows the user to create or edit a review of a past plan by giving it a rating and a short message. | Tomas | Simple feature | N/A | The reviews have their own independent plans from file in the user's system to allow independent verification and writing in the queue. This files update offline and online. This allows the user to read and write reviews offline| N/A | Sprint 2 |
| My Activities | This feature allows the user to see their activities in three sections: For you, liked, and private. The For you page is a smart feature that uses processed BigQuery data from the analytics pipeline to suggest activities to the user based on the tags of activities they have previously liked. The other two pages are simple lists of the activities the user has liked and created. | Tomas | Smart feature | The activities repositories and viewmodels uses async/awaits and handlers for futures and streams with each one varying depending on the neccesity. | The activites are stored in the activities and activities_list tables in the local relational database for offline use | N/A | Sprint 2 |
| Activities CRUD | This feature allows the user to create, view the detail of and edit activities from the My Activities or Explore page. It uses the camera sensor to allow the user to take a picture to save as the activity logo, and uses the GEOAPIFY connection to allow the user to specify the address and location of the activity. | Tomas | Feature that uses sensors, external API feature | The activities repositories and viewmodels uses async/awaits and handlers for futures and streams with each one varying depending on the neccesity.  | The activites are stored in the activities and activities_list tables in the local relational database for offline use | The activities edition and creation form uses the places LRU cache to store the results from the GEOAPIFY query so that the user might be able to complete the form offline | Sprint 2 |
| My groups CRUD | This feature allows users to create groups, view the groups they belong to and each group's detail, and manage group invites. | Anais | Simple feature | N/A | N/A | N/A | Sprint 2 |
| My friends CRUD | This feature lets the user view their friends, manage friend requests and view a friend's profile detail with reimbursement method information. | Anais | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Invite friends | This feature allows the user to send friend requests to other users. The requests show up on the receiver's requests page where they can choose to accept or deny. | Anais | Feature that uses a sensor | N/A | N/A | N/A | Sprint X |
| Invite to group | This feature lets users invite friends to a group. The receiver gets a group invite where they can choose to accept or deny. | Anais | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Profile page | This feature allows the user to see their profile page and edit it by changing their name, phone or adding new reimbursement methods. This page also uses the camera sensor to allow the user to change their profile picture. | Tomas | Feature that uses a sensor | N/A | ]The profile is stored in a json file in the user's phone for offline use. The file itself is in the form of the user's model so its light weight and quick for use | N/A | Sprint 2 |
| Change application contrast with low light | This feature allows the app to change contrast when in automatic contrast mode by analysing the light emissions it receives in the front camera sensor. | Tomas | Context aware feature | N/A | N/A | N/A | Sprint 2 |
| Notifications | This feature sends notifications when a user receives a friend request or a group invite. It uses Firebase Cloud Messaging to deliver the messages. | Anais | External API feature | N/A | This feature saves the user's constrast change preferences for later use. | N/A | Sprint 2 |
| Nearby friends alert | This feature allows users to share live location with their friends. The feature doesn't show the actual location, but it alerts friends when they are nearby (1-2 km radius) | Anais | Context aware feature | N/A | N/A | N/A | Sprint 2 |
| Group outing history | User can view the group's plan history that they're a part of. Plans are ordered newest first, showing outing names, dates, and attendees. | Anais | N/A | matchOutings runs in an isolate, it filters eligible plans, builds outing records, and counts attendance. | History is saved in SQLite | A group-keyed LRU cache holds up to 10 histories | Sprint 4 |
| Group member ranking | The user is able to view a ranking of group members based on attendance to past outings. | Anais | N/A | matchOutings runs in an isolate, it counts attendace and ranks it by most active members. | N/A | N/A | Sprint 4 |
| My recap | In this feature the user is able to recap their activity in PlanSync for a given month telling them how much they spent, what activities and plans they went to | Tomas | N/A | The recap creation is run on a separate Isolate than the main thread to avoid an ANR should the recap take a while to be created | N/A | An LRU created for the Recap saves the information from each month's recap to load it from memory first before reliing on the network | Sprint 4 |

## 6. Business Questions

### Flutter

| Field | Description |
|---|---|
| **Business question** | What combination of group characteristics and spending patterns (group size, number of activities, average cost per activity) most strongly predicts whether a plan is completed rather than left in the planning stage? |
| **Type** | Type 4 (Benefits from data) |
| **Owner** | Anais Castro |
| **Rationale** | The question identifies which plan traits are associated with plans that go beyond planning. Comparing group size, activity count, and expected cost can help the team spot patterns. For example, whether plans with more people going or fewer activities are more likely to be completed. Those patterns could inform how planning features are designed and which types of plans to expose most in Explore. |
| **Data source** | This BQ combines plans (plan date, activity ID, and RSVP status) with activities (expected price for each activity). |
| **Where it is shown** | You can see the result in the [flutter analytics LookerStudio board](https://datastudio.google.com/reporting/3b5907d5-73fa-4b0f-ada5-f51c795835b2) |

| Field | Description |
|---|---|
| **Business question** | What type of activity is most used across all plans in PlanSync in a specific week? |
| **Type** | Type 4 (Benefits from data) |
| **Owner** | Tomas Sierra |
| **Rationale** | The question can work as insights that PlanSync could show/sell to other companies which are creating possible activities by telling them what activity tags are 'hot'. For example an escape room companiy could be interested in knowing that during the holidays many people are using activities marked as 'family' or 'christmas' to maybe alter their rooms to make them christmas themed for the family and thus attracting more people to their business. |
| **Data source** | This BQ combines plans (plan date, activity ID, and date) with activities (tags of each activity) to create a pie chart that shows the distribution of tags for different weeks of the year. |
| **Where it is shown** | You can see the result in the [flutter analytics LookerStudio board](https://datastudio.google.com/reporting/3b5907d5-73fa-4b0f-ada5-f51c795835b2) |

## 7. Release of the app

## 8. Ethics video