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

#### 1.8 Near you map without connection

Without a connection, the "Near you" map of Explore took up to 15 seconds to open and sometimes ended on the "We need your location" message, even though the saved plans and activities were already available. This happened because the map waited for a new high-accuracy GPS fix with a 15 second limit, and without a network Android cannot use network location to speed it up. Now, when there is no connection, the map uses the last known location of the phone. When there is a connection, the new GPS fix has a 4 second limit, and if it does not arrive (for example, on Wi-Fi without internet) the map falls back to the last known location. I also fixed the dispose of the map controller. `LocationService` only gained optional parameters, so the Nearby friends alert is not affected. As a result, the map now opens offline in less than 5 seconds.

#### 1.9 Explore filters

While reviewing the Explore filters, I found several problems that made the results confusing or empty. The following table summarizes each problem and its correction.

| Problem | Correction |
|---|---|
| Choosing any "When" option or a rating emptied the Activities list. | Activities ignore the date filters, since they do not have a date, and a note explains it to the user. |
| "4+" and "3+" almost always returned 0 plans, because Explore only shows upcoming plans and those do not have reviews yet. | The rating filter was removed. |
| "This week" and "This month" failed when the month changed. | They were replaced by rolling ranges: 7 days, 30 days and Later. |
| The coral button next to the search bar did nothing, and there was no way to clear the filters. | It is now a "Clear filters" button, which also clears the search. |
| "No activities match your filters" also appeared when there were no activities at all. | There are now different messages for "nothing matches the filters" and "there is nothing yet". |
| Offline, with only past plans saved, the page said "No public plans". | It now shows its own offline message. |
| The search text was not trimmed, and the hint only mentioned "plans or tags". | The text is trimmed and the hint also mentions activities. |
| The price ranges had no explanation, and plans without prices counted as Free. | A price legend was added, and those plans no longer count as Free. |

The average review rating filter was listed as part of the Explore page in previous sprints. It was removed because, as explained above, it could not return results on a page that only lists upcoming plans.

 
### Kotlin
 
#### 1.8 Feedback when actions are queued offline - Maria
 
During the Sprint 3 review we noticed that when the user did something without internet, such as answering an RSVP or creating a plan, the action was saved in our queue but nothing on the screen told them. The user could think the action was lost and repeat it. Now every one of my screens shows a banner saying that the action was saved and will be sent when the connection comes back. The banner disappears once the queue is sent.
 
#### 1.9 Participants field in Create Plan - Maria
 
The participants field started with a 1 already written in it. When the user typed another number, for example 5, the app added it after the 1 and the field showed 51, so the user had to delete the 1 by hand. Now the field starts empty and shows 1 only as a hint. Whatever the user types replaces it, and if the field is left empty the plan is saved with 1 participant.
 
#### 1.10 Dark mode on Login and Plan Detail - Andrea
 
During the Sprint 3 app review, the TA noticed that in dark mode the first screen and the Plan Detail screen showed up in light mode while the other screens were dark. Both screens used fixed light colors that do not change with the phone's theme, the app's dark theme did not define its background and card colors, and the window behind the app had no dark version, so it could flash light when the app opened. Now the dark theme defines its background, card and text colors, Plan Detail and Login use the theme's colors instead of fixed ones, and a dark window was added for dark mode. In light mode both screens look the same as before.
 
#### 1.11 Keyboard covering the sign-up form
 
When creating an account, the keyboard covered the password field and the Create button, which was a feedback that we received from the TA from the apk that was turned in during Sprint 3. The app draws edge to edge, so the keyboard was being drawn on top of the form. We fixed this problem on multiple views, so the Sign up, Edit Profile and Create Activity screens now add the keyboard insets, so the field and the bottom buttons stay above the keyboard.

#### 1.12 Phone number validation
 
Another feedback that we received from the TA was that the phone number was not validated, so the app accepted a 20-digit number. The phone field now only accepts digits, up to a maximum of 10, and an account cannotbe created unless the number has exactly 10 digits. The same rule applies in Edit Profile.

#### 1.13 Adding an activity to a plan offline

Adding an activity to a plan from Activity Detail did not work when the user was offline, so the action is now saved in the offline queue. The plan shows the activity as "Added" using the saved copy of My Plans, and the change is sent to Firebase when the connection returns.

#### 1.14 Plan type filter in Explore

The plan type filter of Explore always returned the same plans.The filter now uses the number of people in the plan, so a "Solo" plan is 1 person, "Couple" is 2 or more and "Group" is 3 or more people. 

 
## 2. Value proposition justification
 
PlanSync's value proposition is to give friend groups one share place to plan outings, coordinate activities, and split expenses, while preserving group history. The implemented features support that proposition in various ways. As for planning and coordinations, users can create and edit plans, invite friends, manage groups, and RSVP. The Explore page and it's map help users find public plans and activities, while friend recommendations and personalized activity recommendations can make it easier to decide who to invite and what to do. Itinerary and expense manage is handled as well. Activities are attached to planes, and the route map lets participants view and reorder stops. Participants can record expenses, choose how to split them, se who owes who, mark debts as paid, and now the view Balances shows the net amount the user owes or is owed by each friend across all their plans, and lets them settle it plan by plan. We also follow up on unpaid debts because when a plan ended more than 3 days ago and someone still owes money, the app shows it as overdue. This keeps the expense split useful after the outing, which is when people usually forget to pay each other back. This consolidates logistics and expenses in one singular flow. Users can also revisit past plans, reviews, and expenses. Group outing history and attendance rankings preserve a group's history, while monthly recaps summarize a user's activity and spending. The app also provides reliability and reduced friction through offline storage, caches, and queued writes that help plans and expense actions remain accessible when connectivity is poor. These features support the promise of keeping information together and reducing the need to make plans from separate conversations and apps.
 
The Explore feed and recommendation features provide a strong foundation for the proposed revenue model: sponsored activity placements. PlanSync can recommend relevant activities and plans, rather than show random promotions, while keeping the ads/sponsors feeling natural within the context of the app.
 
The Looker Studio results show how users are engaging with PlanSync's planning discovery, and expense features. Outings are most common on Tuesdays and Saturdays, while food, sports, outdoor, and chill activities are the most popular categories. Users primarily split expenses equally, and creating a first plan has a higher onboarding completion rate than adding a friend or connecting a payment method. The reports also show popular locations and patterns in plan activity counts and expected costs. Together, these findings can guide improvements to onboarding and recommendations, and help PlanSync explore relevant local partnerships.
 
The final implementation delivers the core idea: planning, itineraries, invitations, expense splitting, and group history all centralized in one app. It also expands that initial proposition with recommendations, maps, nearby-friend alterts, recaps, and offline support.
 
 
## 3. Performance scenarios and micro-optimizations
 
The following are performance scenarios measured on the two applications which were used to test the app in terms of memory and gpu performance as well as overdrawing. Each performance scenario uncovered some micro-optimizations we could introduce in our app.
 
### Flutter
 
Flutter's scenarios in all cases were recorded using the Flutter's DevTools in both profile and debug mode to analyse various performance metrics. The specifications of the device used in all escenarios are:
 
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
The analysis of each aspect of the scenario is summarized in the following table.
 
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
 
 
#### 3.2 Debouncing the Add Friend Search

The second performance scenario analyzed the effect of the debouncer added to the user search, in order to verify that the optimization reduces repeated search work while the user types.

Before the optimization, `_onSearchChanged` called `searchUsers` for each text change.

<p align="center">
  <img width="800" alt="search_before" src="https://github.com/user-attachments/assets/e7209163-c99f-4287-ac45-e98409c551bb" />
  <br><em>Figure 17. searchUsers call, before debouncer</em>
</p>

With the debouncer, every keystroke cancels and restarts a 300 ms timer, so the search only runs after the user pauses typing. This should reduce repeated search work.

<p align="center">
  <img width="800" alt="search_after" src="https://github.com/user-attachments/assets/519560bd-25ed-44ba-bd92-56c04325e07a" />
  <br><em>Figure 18. searchUsers call, using debouncer with 300ms timeout</em>
</p>

The steps of this scenario are the following:

1. Go to "My Crew"
2. Open the "My Friends" tab
3. Open "Add Friends"
4. Search a name (the one used for the tests was Marcela) on the search bar.

We ran the same typing sequence on the version before the debouncer and on the version after it, and recorded each run with the Logger, the CPU Profiler, the Memory and Network views of DevTools. A temporary `debugPrint` was added to `searchUsers` to record each call.

<p align="center">
  <img width="800" alt="logger_before" src="https://github.com/user-attachments/assets/cc74f0c2-adb8-476b-a029-6358a4331621" />
  <br><em>Figure 19. DevTools logging, before debouncer</em>
</p>
<p align="center">
  <img width="800" alt="logger_after" src="https://github.com/user-attachments/assets/5cf1276e-0df7-46c5-8b22-cd298918f993" />
  <br><em>Figure 20. DevTools logging, after debouncer</em>
</p>
<p align="center">
  <img width="800" alt="cpu_before" src="https://github.com/user-attachments/assets/a22b02ae-68fe-4e40-949c-25d9720cbc73" />
  <br><em>Figure 21. DevTools CPU Profiler call tree, before debouncer</em>
</p>
<p align="center">
  <img width="800" alt="cpu_before" src="https://github.com/user-attachments/assets/0bc46036-ed16-4a0b-8e4e-8746dc5bac19" />
  <br><em>Figure 22. DevTools CPU Profiler call tree, after debouncer</em>
</p>
<p align="center">
  <img width="800" alt="cpu_before" src="https://github.com/user-attachments/assets/318262f4-77cc-40de-a7a6-bb8bbda92f16" />
  <br><em>Figure 23. DevTools CPU Flame Chart, before debouncer</em>
</p>
<p align="center">
  <img width="800" alt="cpu_after" src="https://github.com/user-attachments/assets/a8145139-8917-4079-bb1a-aeee2091600d" />
  <br><em>Figure 24. DevTools CPU Flame Chart, after debouncer</em>
</p>
<p align="center">
  <img width="800" alt="memory_before" src="https://github.com/user-attachments/assets/02bebcc5-f2dd-4a1c-804e-ccfe4fa994f7" />
  <br><em>Figure 25. DevTools Memory, before debouncer</em>
</p>
<p align="center">
  <img width="800" alt="memory_after" src="https://github.com/user-attachments/assets/50d6d38d-8921-42dd-8673-66651aab8dff" />
  <br><em>Figure 26. DevTools Memory, after debouncer</em>
</p>


The analysis of each aspect of the scenario is summarized in the following table.

| Aspect | Analysis |
| ------ | -------- |
| Search calls (Logger) | The Logger is the most direct evidence, since it shows a message every time `searchUsers` is called. In **Figure 19** the log shows the query growing from "m" through "marcela" which shows that multiple searches were fired while typing. In **Figure 20** the log only shows "marcela", the final query, which is consistent with the search waiting until typing stops. There are 7 calls before and 1 after, an 86% reduction. The expected result is observed: fewer calls for the same typing sequence. |
| CPU | The CPU Profiler is not a direct counter of search calls. As seen in Figure 23 and Figure 24 the capture duration went from 162.0 ms to 89.4 ms and the CPU samples from 422 to 215, which is about 45% less recorded duration and 49% fewer samples. In both captures, as well as in Figures 21 and 22, _drawFrame dominates the CPU with a similar share (96.77 ms, 59.72% before and 54.50 ms, 60.93% after). _dispatchPlatformMessage fell from 7.30 ms (4.50%) to 5.41 ms (6.05%), but this entry covers platform message handling broadly and is not search-only. _RawReceivePort._handleMessage increased from 4.99 ms (3.08%) to 7.90 ms (8.84%), which is not evidence of extra isolate work, since the timer callback is handled through the event loop and this row also includes other messages. This suggests less activity during the capture, still I treat it as supporting evidence and not as a definitive 45% CPU reduction. |
| Memory | As seen in Figures 25 and 26 both versions show one garbage collection, and the Dart/Flutter allocation readings stay in a similar range (roughly 16 to 20 MB), so these captures do not establish a meaningful memory change. The RSS readings differ (about 473 MB before and 403 MB after), but this can be explained by different app or system baselines and does not prove that the debouncer reduced memory use. |
| Network | For both before and after the debouncer, since the friend list was already cached. There is no observed network read reduction in this test, so the measured benefit of the debouncer here is fewer search invocations, not fewer reads. |

Overall, the conclusion is that the debouncer reduces repeated searchUsers work while a person types. The Logger is the best evidence of this effect, and the CPU Profiler provides secondary evidence of lower activity during the after capture. On the other hand, the Performance, Memory and Network results show no demonstrated improvement in jank, memory or network reads, so the optimization is mostly credited with reducing the number of search invocations.

#### 3.3 Explore list and plan route 
 
This section presents two performance scenarios, each with a micro-optimization measured before and after the change. Both were recorded on the same device described above, but in these captures DevTools reports the Impeller renderer. The conditions were the following:
 
| Item | Value |
|---|---|
| Mode | Profile mode, Flutter DevTools 2.61.0, "Track widget builds" enabled |
| Data | 45 public activities in Explore, and one of my own plans with 2 to 3 stops with a location for the route |
| Tools | Performance (frame chart, Frame Analysis and Timeline Events), CPU Profiler (Call Tree and Flame Chart) and Memory (Diff Snapshots) |
 
Each measurement was taken in a single run, so small percentages should be read as a trend and not as an exact result.
 
##### 3.3.1 Explore: cards built on demand
 
<p align="center">
  <img width="266" height="591" alt="image" src="https://github.com/user-attachments/assets/8869b39d-c428-4998-8a6b-a1b0a81072d0" />
  <br><em>Figure 31. Explore on the phone, with 45 public activities</em>
</p>
The steps of this scenario are the following:
 
1. Start in My Plans and open Explore with the navbar.
2. Select the "30 days" filter.
3. Select the "$" price filter.
4. Press "Clear filters".
5. Type "bar" in the search bar.
6. Scroll down to the end of the list and back up.
When analyzing the code before the change, I found that all the cards of the page were inside a `ListView(children: [...])` built with two `for` loops. This means that every time Explore opened or a filter changed, the app created every plan and activity card, including the ones far outside the screen.
 
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/c10a256f-74c2-4614-b842-dda096db2f9f" />
  <br><em>Figure 32. Before, opening Explore (frame 131, Build 12.4 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/401133bd-db9a-4f3a-8360-474fc233fdcb" />
  <br><em>Figure 33. Before, applying filters (frame 463, Build 14.5 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/aebdec11-df46-4c7c-8111-1b86444c0966" />
  <br><em>Figure 34. Before, CPU Flame Chart of the whole flow (718.2 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/928db196-d7b4-41aa-98cd-9434f7b7f64d" />
  <br><em>Figure 35. Before, CPU Call Tree (_drawFrame 427.45 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/53692632-e62c-4825-8366-4995523ad1a2" />
  <br><em>Figure 36. Before, Memory with 46 live ActivityCard instances</em>
</p>
The micro-optimization replaces the `ListView` with a `CustomScrollView` and a `SliverList.builder`, so each card is built only when it is about to appear on screen. This follows the first recommendation of the Performance bugs class: avoid creating unnecessary objects.
 
<table align="center">
  <tr>
    <td align="center">
      <img width=80% alt="image" src="https://github.com/user-attachments/assets/0f2d111a-cc97-48d8-a81e-f1d6d8c20a75" />
      <br><em>Figure 37. Git diff of the Explore page (part 1)</em>
    </td>
    <td align="center">
      <img width=80% alt="image" src="https://github.com/user-attachments/assets/31dec9ba-3fe6-4ea9-8efe-3a92c25468ab" />
      <br><em>Figure 37. Git diff of the Explore page (part 2)</em>
    </td>
  </tr>
</table>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/87b0a750-d17d-405e-b9a4-514e9195cb10" />
  <br><em>Figure 38. After, opening Explore (frame 213, Build 13.7 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/24afa9d9-983d-4bf5-9e07-9783424c25f8" />
  <br><em>Figure 39. After, Memory with 7 live ActivityCard instances</em>
</p>

| Metric | Before | After |
|---|---|---|
| Live ActivityCard instances (Explore just opened, after GC) | 46 | **7 (−85%)** |
| Instances retained by mounted elements | 41 | 0 |
| Reachable heap | 20.6 MB | 20.4 MB |
| Build time of the opening frame | 12.4 ms | 13.7 ms |
| Heaviest UI frame while filtering | 18.2 ms | 18.7 ms |
 
| Aspect | Analysis |
| ------ | -------- |
| Memory | As seen in **Figures 36 and 39**, the number of live `ActivityCard` instances went from 46 to 7, and the instances retained by mounted elements went from 41 to 0. The cards outside the screen are no longer kept in memory. The reachable heap barely changed (20.6 MB to 20.4 MB), since each card is a light object. |
| Performance | As seen in **Figures 32, 33 and 38**, the frame times did not improve. The opening frame went from 12.4 ms to 13.7 ms and the heaviest frame while filtering went from 18.2 ms to 18.7 ms, which is within the variation of a single run. |
| CPU | The CPU Profiler (**Figures 34 and 35**) explains why the frame times did not change: most of the cost was in the layout of the text (`flushLayout`, about 45 ms), while building the cards (`ActivityCard.build`) took about 1 ms. Building fewer cards therefore has little effect on the frame time. |
 
In conclusion, the micro-optimization strongly reduces the number of live widgets, but it does not reduce the time per frame, because the cost of the page is in the text layout and not in building the cards. This also tells us that the next improvement for Explore should target the layout of the cards' text.
 
##### 3.3.2 Plan route: the map only rebuilds and repaints when its data changes
 
The steps of this scenario are the following:
 
1. Open the detail of a plan and then its Route.
2. Change the travel mode to B, then to A, and then to B again, waiting 2 seconds between each change.
3. Go back to the plan detail.
The route cache was warmed up before recording, so the requests to Geoapify did not affect the measurement. When analyzing the code before the change, I found the following:
 
- The view used `context.watch` at the root, so every `notifyListeners` of the ViewModel (first `isLoading = true` and then the new route) rebuilt the whole `FlutterMap`, including the tiles, the polyline and the markers.
- Each mode change produced a cascade of 4 to 5 frames.
- `stopPoints` created a new list on every call.
- The panels with shadows were repainted together with the map.
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/2afa141e-de20-4c01-ab17-b900719f3624" />
  <br><em>Figure 40. Before, opening the route (frame 667, Build 20.1 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/8131ef94-bd20-4a17-8dc1-0689787f30b9" />
  <br><em>Figure 41. Before, changing the travel mode (frame 776, Build 6.6 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/fd72a069-07bb-4de1-8a71-a167a5e85487" />
  <br><em>Figure 42. Before, CPU Flame Chart (338.0 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/6100921f-e7eb-4db2-a2d4-c942ed20fecd" />
  <br><em>Figure 43. Before, CPU Call Tree (_drawFrame 157.93 ms)</em>
</p>
The micro-optimization has four parts, all based on the first recommendation of the Performance bugs class and on the "fewer rebuilds" practice for Flutter:
 
- `context.select` is used for each part of the view, so the map only listens to the route line, the stops and the map style.
- `stopPoints` and `stopsVersion` are cached in the ViewModel, so the list is only created again when the stops change.
- A `RepaintBoundary` separates the map from the panels.
- The initial camera fit is calculated only once.

<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/b8310703-024b-43f2-9887-d06610a6955f" />
  <br><em>Figure 45. After, opening the route (frame 342, Build 16.8 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/66754b8d-7cad-4a45-a194-0590825471f2" />
  <br><em>Figure 46. After, changing the travel mode (frame 370, Build 4.7 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/de719c74-1023-4e08-9c4e-5ba0e362d00e" />
  <br><em>Figure 47. After, CPU Flame Chart (308.7 ms)</em>
</p>
<p align="center">
  <img width=80% alt="image" src="https://github.com/user-attachments/assets/e4a0d2ee-fe1c-43a4-89b7-b3087f7562e5" />
  <br><em>Figure 48. After, CPU Call Tree (_drawFrame 131.04 ms)</em>
</p>

| Metric | Before | After | Change |
|---|---|---|---|
| Maximum UI time per mode change (average of 3) | 9.8 ms | 5.9 ms | −40% |
| Heavy frames per mode change | 4–5 (~24 ms) | 2–3 (~14 ms) | −42% |
| Mode change frame (776 → 370) | Build 6.6 · Raster 6.2 ms | Build 4.7 · Raster 4.4 ms | Build −29% |
| Opening frame (667 → 342) | Build 20.1 ms | Build 16.8 ms | −16% |
| Active CPU (Duration) | 338.0 ms | 308.7 ms | −9% |
| `_drawFrame` | 159.4 ms | 131.0 ms | −18% |
| `Element.rebuild` | 46.5 ms | 36.8 ms | −21% |
| `flushPaint` | 66.8 ms | 49.8 ms | −25% |
| `RenderPhysicalModel.paint` (panels with shadows) | 54.6 ms | 6.9 ms | −87% |
 
| Aspect | Analysis |
| ------ | -------- |
| Performance | As seen in **Figures 41 and 46**, each mode change now produces 2 to 3 heavy frames instead of 4 to 5, and the maximum UI time per change went from 9.8 ms to 5.9 ms. With `context.select`, the map no longer rebuilds when only the loading state changes. The opening frame also went from 20.1 ms to 16.8 ms of build time (**Figures 40 and 45**). |
| CPU | In the Call Trees (**Figures 43 and 48**), `_drawFrame` went from 159.4 ms to 131.0 ms, `Element.rebuild` from 46.5 ms to 36.8 ms and `flushPaint` from 66.8 ms to 49.8 ms. The largest change was in `RenderPhysicalModel.paint`, which paints the panels with shadows, going from 54.6 ms to 6.9 ms. This shows that the `RepaintBoundary` stopped the panels from repainting together with the map. |
| Map tiles | The `TileLayer` cost stayed about the same (around 7 ms). This is expected, since the map does have to update when the new route arrives. |
 
In conclusion, the micro-optimization produces fewer and lighter frames on each mode change, and the panels are no longer repainted with the map. During the analysis, DevTools also showed the warning "Intrinsic passes were performed 4 times" when opening the route. It was not addressed in this sprint and remains as a future improvement.

 
### Kotlin
 
The Kotlin scenarios were recorded with the Android Studio Profiler using the Capture System Activities task, which records a System Trace. The traces were exported and analysed with SQL in the Perfetto UI. Every run used the same build mode and the same steps, so the numbers can be compared with each other. The specifications of the device used are
 
Operating System | Android 15 (API 35)
-- | --
Device | Pixel 6 emulator with Google Play image
Host | MacBook Air with Apple Silicon (arm64)
Profiling mode | Run as debuggable, complete data
 
The low overhead mode could not be used because it needs a system image that is not debuggable, and the Google Play emulator image is not. Absolute times in debuggable mode are a bit higher than in a release build, but both runs were measured in the same mode.
 
#### 3.3 Saving drafts while typing in Create Plan - Maria
 
Since this sprint every unfinished plan is saved as a draft in Room so the user can resume it later from My Drafts. The first version saved the draft every time a field changed, which meant one database write per keystroke while the user typed the plan name. Typing a name is the most common action in Create Plan, so I wanted to measure how much work this was creating.
 
To be able to measure it, I added `android.os.Trace` sections around the code I wanted to profile. Each section shows up as a named slice in the System Trace, so I could count how many times it ran and how long it took.
 
The steps of this scenario are the following
 
1. Log in and open Create Plan from My Plans.
2. Start the Capture System Activities task in the Profiler.
3. Type "Birthday Dinner" in the plan name field at a normal speed.
4. Wait two seconds and stop the recording.
5. Export the trace and open it in the Perfetto UI.
The scenario was run twice. The first run used the BEFORE commit, which only adds the trace sections, and the second run used the AFTER commit, which adds the optimization and keeps the exact same trace sections.
 
| Run | Commit | What it contains |
|---|---|---|
| BEFORE | `9f17eb2` | Trace sections only, one Room write per change |
| AFTER | `9a318cd` | Debounced draft saving with the same trace sections |
 
To count the writes and their duration I used this query in Perfetto
 
```sql
SELECT name, COUNT(*) AS times, ROUND(AVG(dur)/1e6,2) AS avg_ms, ROUND(SUM(dur)/1e6,2) AS total_ms
FROM slice WHERE name LIKE 'CreatePlan.%'
GROUP BY name;
```
 
<table align="center">
  <tr>
    <td align="center">
      <img width="450" alt="Figure17_before_count" src="https://github.com/user-attachments/assets/d0147b01-f9a9-47f3-838b-c39ff893216b" />
      <br><em>Figure 17. BEFORE, 15 calls to saveDraft</em>
    </td>
    <td align="center">
      <img width="450" alt="Figure18_after_count" src="https://github.com/user-attachments/assets/7e36ba66-be06-4802-a2c6-d4b092320925" />
      <br><em>Figure 18. AFTER, 4 calls to saveDraft</em>
    </td>
  </tr>
</table>
 
 
<table align="center">
  <tr>
    <td align="center">
      <img width="450" alt="Figure19_before_timeline" src="https://github.com/user-attachments/assets/2609244c-a4b6-4bc8-af79-a25390a1ca99" />
      <br><em>Figure 19. BEFORE, saveDraft slices on the main thread</em>
    </td>
    <td align="center">
      <img width="450" alt="Figure20_after_timeline" src="https://github.com/user-attachments/assets/45d17615-51a1-4bac-9540-b20a3da8a49b" />
      <br><em>Figure 20. AFTER, saveDraft slices on the main thread</em>
    </td>
  </tr>
</table>
 
 
The average duration of each slice went up after the change, from 0.57 ms to 3.13 ms. When I opened one of the AFTER slices I saw that most of that time the main thread was Sleeping, waiting for Room to finish the write on its own thread, so the duration was measuring waiting time and not work. In the BEFORE trace the slices were 100% Running. Because of that I measured only the time the main thread was actually running inside `saveDraft` with this query
 
```sql
SELECT s.name,
       COUNT(DISTINCT s.id) AS times,
       ROUND(SUM(MIN(t.ts + t.dur, s.ts + s.dur) - MAX(t.ts, s.ts)) / 1e6, 2) AS running_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread_state t ON t.utid = tt.utid AND t.state = 'Running'
     AND t.ts < s.ts + s.dur AND t.ts + t.dur > s.ts
WHERE s.name = 'CreatePlan.saveDraft'
GROUP BY s.name;
```
 
<table align="center">
  <tr>
    <td align="center">
      <img width="450" alt="Figure21_before_running" src="https://github.com/user-attachments/assets/1bd76067-eab6-435f-89fc-85376d2e39b4" />
      <br><em>Figure 21. BEFORE, main thread running time</em>
    </td>
    <td align="center">
      <img width="450" alt="Figure22_after_running" src="https://github.com/user-attachments/assets/13b93de9-8260-4caa-af3b-e13fe895cc9a" />
      <br><em>Figure 22. AFTER, main thread running time</em>
    </td>
  </tr>
</table>
 
| Metric while typing "Birthday Dinner" | BEFORE | AFTER | Change |
|---|---|---|---|
| Room writes, calls to saveDraft | 15 | 4 | -73% |
| Main thread running time inside saveDraft | 7.71 ms | 2.35 ms | -70% |
 
The micro-optimization is a debounce. Every time a field changes, the ViewModel cancels the save that was waiting and starts a new one that waits 400 ms. Only when the user stops typing for 400 ms the latest state of the form is written to Room. That is why the AFTER run has 4 writes and not 1, since I paused a few times while typing. If the user leaves Create Plan before the 400 ms pass, the pending write is done right away so the last change is not lost.
 
<p align="center">
  <img width="700" alt="Figure23_debounce_diff" src="https://github.com/user-attachments/assets/6f07ff9e-2798-4db2-a8c8-339f667002db" />
  <br><em>Figure 23. Git diff of the debounce in CreatePlanViewModel</em>
</p>
 
With this change the app writes to the database 73% fewer times while typing, which means less disk work, less battery and less wear on the phone's storage, and the main thread spends about a third of the time it spent before. The draft is still saved, the user does not notice any difference and nothing was removed from the feature.
 
I also replaced the filter of the recommended activities in Create Plan. It used to check every selected activity for every recommended one, and now it builds a set with the selected ids once and checks each recommendation against it, so the work grows linearly instead of with the product of both lists. I did not include it as a measured result because the test account had no recommended activities, so the list was empty and the profiler had nothing to show.
 
#### 3.4 Date formatting in My Plans - Andrea
 
Every plan card in My Plans built its date text with a new SimpleDateFormat. planDateText created one for the text under the plan name and rainChanceFor created another to look up the rain forecast of the plan's day. Both run while the cards are composed, so a new formatter was created for every card and again every time a card was recomposed, for example when the user scrolled or changed tab. The pattern and the locale never change, so those objects were created only to be thrown away.
 
The scenario was recorded with the Android Studio Profiler (Track Memory Consumption, Java/Kotlin Allocations) on a Pixel 10 emulator with Android 16 (API 36), using a debuggable build, the same account and the same plans (2 in Upcoming and 6 in Past). The metric is the number of allocations of java.text.SimpleDateFormat. To make the runs comparable, the interaction was automated with an adb script: 5 rounds of tapping Past, scrolling the list up 3 times and down 3 times, and tapping Upcoming (40 touches). It was run three times before and three times after the change.
 
Before the change, the script created between 43 and 56 formatters, with a median of 53. The count changes a little between runs because it depends on how many recompositions happen while the list moves.
 
<p align="center">
  <img width="800" alt="medicion-A-1-script" src="https://github.com/user-attachments/assets/f298e1c1-9384-404f-a321-873bedb76090" />
  <br><em>Figure 24. Before, run 1: 56 allocations</em>
</p>
<p align="center">
  <img width="800" alt="medicion-A-2-script" src="https://github.com/user-attachments/assets/a8c4d82a-2b9a-414b-ba7b-36dd11fe3f1e" />
  <br><em>Figure 25. Before, run 2: 43 allocations</em>
</p>
<p align="center">
  <img width="800" alt="medicion-A-3-script" src="https://github.com/user-attachments/assets/1097a923-685a-422d-bcbf-c6661d1b4fc1" />
  <br><em>Figure 26. Before, run 3: 53 allocations</em>
</p>

```kotlin
private fun planDateText(plan: Plan): String {
    val dateTime = plan.dateTime ?: return plan.date
    val pattern = if (plan.status == PlanStatus.PAST) "MMM d · h:mm a" else "MMM d"
    return SimpleDateFormat(pattern, Locale.US).format(dateTime)
}
 
private fun rainChanceFor(plan: Plan, forecast: Map<String, Int>): Int? {
    if (plan.status != PlanStatus.CONFIRMED) return null
    val dateTime = plan.dateTime ?: return null
    return forecast[SimpleDateFormat("yyyy-MM-dd", Locale.US).format(dateTime)]
}
```
 
The micro-optimization creates each formatter once, as a file-level value, and reuses it. This follows the practice of avoiding unnecessary object creation, since building a SimpleDateFormat is costly and here the result was always the same. The text shown to the user does not change.
 
```kotlin
private val pastDateFormat = SimpleDateFormat("MMM d · h:mm a", Locale.US)
private val upcomingDateFormat = SimpleDateFormat("MMM d", Locale.US)
private val dayKeyFormat = SimpleDateFormat("yyyy-MM-dd", Locale.US)
 
private fun planDateText(plan: Plan): String {
    val dateTime = plan.dateTime ?: return plan.date
    val format = if (plan.status == PlanStatus.PAST) pastDateFormat else upcomingDateFormat
    return format.format(dateTime)
}
 
private fun rainChanceFor(plan: Plan, forecast: Map<String, Int>): Int? {
    if (plan.status != PlanStatus.CONFIRMED) return null
    val dateTime = plan.dateTime ?: return null
    return forecast[dayKeyFormat.format(dateTime)]
}
```

After the change, the same script created no SimpleDateFormat in any of the three runs.
 
<p align="center">
  <img width="800" alt="medicion-B-1-script" src="https://github.com/user-attachments/assets/eadeed78-2feb-4505-9936-d4eef20893f6" />
  <br><em>Figure 27. After, run 1: 0 allocations</em>
</p>
<p align="center">
  <img width="800" alt="medicion-B-2-script" src="https://github.com/user-attachments/assets/2f097c74-8ed8-45ba-bcd8-2b8296f7a022" />
  <br><em>Figure 28. After, run 2: 0 allocations</em>
</p>
<p align="center">
  <img width="800" alt="medicion-B-3-script" src="https://github.com/user-attachments/assets/00380917-287a-4eae-bcb6-5df6ca79649b" />
  <br><em>Figure 29. After, run 3: 0 allocations</em>
</p>

| Run | Before | After |
|---|---|---|
| 1 | 56 | 0 |
| 2 | 43 | 0 |
| 3 | 53 | 0 |
| Median | **53** | **0** |
 
The result is clearly outside the range of the "before" runs. It reaches 0 because the only other place that creates a formatter for plans is PlanRepository, which runs when the plans are loaded, and the script never reloads them. Sharing a SimpleDateFormat is only safe when it is used from one thread. Here the three formatters are private to the file and are only used while the screen is composed, on the main thread. A shared formatter also keeps the time zone the phone had when the app started, so a time zone change shows up after the app restarts.
 
#### 3.5 Opening the expense form - Valentina
 
This performance scenario analyzed the Expense form, which is opened every time a participant of a past plan wants to add or edit an expense of a past plan. The feature of registering expenses is a key in PlanSync's purpose, so we want the form to be ready for users as fast as possible, even when there is a slow connection.

The scenario was recorded with the Android Studio Profiler using the Capture System Activities task, and the traces were analyzed with Perfetto. The device used was a Pixel 10a emulator running Android 17 (API 37) on a MacBook Pro Apple M1 Pro, with the profiling mode set to "Run as debuggable, complete data". To measure the profiling of the Expense form, I wrapped the loading of the form in an ExpenseForm.loadParticipants trace section and every Firestore read inside it in an ExpenseForm.firestoreRead section. Since the loading is suspended while it waits for Firestore, I used Trace.beginAsyncSection / endAsyncSection through a small PerfTrace.traced helper.
The steps of this scenario are the following:

1. Log in and open a past plan with 4 activities, then go to Expenses (Plan Expenses screen).
2. Start the Capture System Activities task in the Profiler.
3. Tap +, wait until the form shows the participants in "Who paid" and go back. Repeat it 5 times.
4. Wait two seconds, stop the recording, export the trace and open it in Perfetto.

The results of the performance scenario before the micro-optimization are:


<p align="center">
  <img width="800" alt="before_timeline" src="https://github.com/user-attachments/assets/ab5f69f4-535b-4f96-a2b2-4483f4a1e59a" />
  <br><em>One opening of the form, so the plan is read and then 4 activity reads, 686 ms</em>
</p>
<p align="center">
  <img width="600" alt="before_query" src="https://github.com/user-attachments/assets/ef142a6b-b44f-481f-be86-8e737e181ac9" />
  <br><em> 25 Firestore reads in 5 openings, 670.24 ms on average</em>
</p>
<p align="center">
  <img width="600" alt="before_frames" src="https://github.com/user-attachments/assets/65cf5071-a95a-451e-9455-21b5d52dc023"  />
  <br><em> Frames of the recording by jank type</em>
</p>

Every opening of the form has 5 Firestore reads, which is 25 for the whole scenario. The form only needs to know who is going to the plan, but it uses PlanRepository.getPlan(), which is built for Plan Detail. That function reads the plan and then every activity of the plan, one read per activity, so the number of reads grows with the number of activities. The activity reads can only start after the plan document arrives, because the plan holds the activity ids. Even though the 4 activity reads run in parallel, the user waits for two network calls before the form is ready, which has a duration of 670.24 ms on average. Almost every frame of the recording is flagged, but this mostly comes from the emulator running in a debuggable mode. The loading already runs off the main thread, so it does not block the interface. Overall, the Expense form did much more work than it needed because it read every activity of the plan and rewrote it in Room only to get the list of participants, and the user had to wait for two calls to the server every time that this happened.

<p align="center">
  <img width="583" alt="getGoingIds" src="https://github.com/user-attachments/assets/803d8bc1-f993-4af5-bedc-3879ebee35a1" />
  <br><em>getGoingIds in PlanRepository, a single read of the plan document</em>
</p>

<p align="center">
  <img width="748" alt="loadParticipants" src="https://github.com/user-attachments/assets/d2291833-025b-4384-98bc-ae378629a310" />
  <br><em>The expense form uses getGoingIds and falls back to getPlan (Room) when the read fails</em>
</p>



We implemented a micro-optimization for this, so we added PlanRepository.getGoingIds(), which gets only the plan document and returns the ids of the invitations with RSVP "going". The form now uses it instead of getPlan(). Now, if the read fails, the form falls back to getPlan(), which finds the plan from Room database, so the eventual connectivity of the form is not affected.


<p align="center">
  <img width="800" alt="after_timeline" src="https://github.com/user-attachments/assets/6e7763e1-d557-473a-b355-2e537393ab5b" />
  <br><em>. One opening of the form after the micro-optimization, there is only a single plan read, 265 ms</em>
</p>
<p align="center">
  <img width="600" alt="after_query" src="https://github.com/user-attachments/assets/026142a8-d526-42df-84e8-7362cab25a04"/>
  <br><em> 5 Firestore reads in 5 openings after the fix, 272.44 ms on average</em>
</p>
<p align="center">
  <img width="600" alt="after_frames" src="https://github.com/user-attachments/assets/63984824-a094-4b84-a16c-eb966ef01294" />
  <br><em> Frames of the recording by jank type after the micro-optimization</em>
</p>

If we compare the 5 openings of the Expense form before and after the micro-optimization, we can see that the number of Firestore reads dropped from 25 to 5, the average time to load the participants dropped from 670.24 ms to 272.44 ms, and the total time waiting for Firestore dropped from 7863.71 ms to 1359.83 ms. Each opening of the participants in the form, now only has to make a single call to the server instead of two. The frames are very similar to the ones before the fix with a small difference, but this can be attributed to normal emulator variation from the different runs. The Expense form now stops rewriting the plan in Room every time it is opened, and, with this micro-optimization, opening the expense form makes fewer Firestore reads, which also means fewer billed reads and less mobile data for the user, and the form is ready in less than half the time. 

 
## 4. New views
 
### Flutter
 
#### 4.1 Our Outings - Anais
Opened from Group detail. Shows outings together, the latest outing data, and a ranking of group members by attendance. It only includes plans the signed-in user is attending where at least one other group member is also going. MatchOutings runs in an isolate, it filters eligible plans, builds outing records, and counts attendance. History is saved in SQLite with marker to distinguish no saved data from an empty history. A group-keyed LRU cache holds up to 10 histories and is cleared when the user signs out. The repository fetches plans from the server with an 8s timeout, it falls back to local storage if the fetch fails. The view refreshes when connectivity returns and distinguishes loading, offline with no saved history, offline with saved history, and an online empty group.
 
#### 4.2 My recap - Tomas
 
 The My recap view is a way for a user of PlanSync to see their monthly recap of their use of the application. As seen in the picture below the recap consists of things such as: How many plans the user went to, an estimate of what was expended during the month, activites done, among others. We believe this feature aligns with the value proposition of PlanSync as it is a way to show users in a quick and simple manner information that will likely help them decide future plans, activities, budgets, etc.



<p align="center">
  <img width="346" alt="Screenshot 2026-11-27 at 9 45 29 PM" src="https://github.com/user-attachments/assets/6ee8e872-f7a7-427e-a6a7-f3dc75c984b5" />
  <br><em>Recap view</em>
</p>

 
This feature is quite simple in the sense that it uses the already existing repositories of activities and plans as the input for the data. The recap itself is a function which is executed on a **separate Isolate** from the main one of the app. This was done this way to allow for the recap to take as much time as needed without blocking the application, moreover since a recap for a very active user could be harder on the app than a user with little activity the separate isolate allows for a multithreading strategy that makes the feature seamless for both users alike. In terms of **local storage** we used the already existing SQLite connection to create two new tables which are documented below
 
```mermaid
erDiagram
    recap_months ||--o{ recap_places : "uid, month"
    activities ||--o{ recap_places : "activityId"
    recap_months {
        TEXT uid PK
        TEXT month PK "YYYY-MM"
        INTEGER plans
        INTEGER activities
        REAL spend
        TEXT topTags "JSON list, top 3"
        INTEGER updatedAt "epoch ms"
    }
    recap_places {
        TEXT uid PK
        TEXT month PK
        TEXT activityId PK, FK
        INTEGER times
    }
    activities {
        TEXT id PK "Sprint 3 table, other columns omitted"
    } 
 
```
 
The first table **recap_months** is used to store the information that is shown at the top of the recap view which is mostly plain numbers or a simple string list like the topTags. The second table **recap_places** is used to to store the list of the visited activities and how many times the user went to those activities which is shown in the rest of the recap view. In terms of **caching** we created a new LRU called RecapCache which works similarly to the other LRU's mentioned in Sprint 3 with a map to organize the priority queue. In this case the capacity of the LRU is much smaller as it will save (month, recap) pairs and we believe that within the timeline a 6 month storage in cache of the recap is enough for the user. Finally this view supports EoC in a cache first fallback on network which first checks if there is any information to use in the LRU, then if the Connectivity VM says there is network then it will ask the server for the plans and activities information, other wise it will fallback to the SQLite information which will update when the connection is back with the server's information.

#### 4.3 Balances - Amelia
 
Balances is opened from Profile → "Balances". Before this view, a user could only see their debts plan by plan, so knowing how much they owed a friend in total meant opening every plan. Balances adds up all of the user's plans and shows the net amount with each friend, which is the list of pending payments promised in Sprint 1. At the top, the view shows the totals "You owe" and "You're owed". Below, there is one row per friend whose net amount is not zero, with the chips All, You owe and Owed to you to filter the list. Each row that changed since the user's last visit shows a "+$X since your last visit" label. When the user taps a friend, the view shows the plans that make up that amount, and from there the user can settle each plan or open its Manage splits.
 
The view also handles the following states: loading, offline without saved data, a new account or everything settled ("You're all settled up"), and an empty filter ("Nothing in this filter").

<table align="center">
  <tr>
    <td align="center">
      <img width=100% alt="balances_list" src="https://github.com/user-attachments/assets/77f0e697-f660-48c5-8407-fc82589153be" />
      <br><em>Figure 49. Balances list</em>
    </td>
    <td align="center">
      <img width=100% alt="balances_filter" src="https://github.com/user-attachments/assets/99bcb224-da16-4319-b813-21250556a162" />
      <br><em>Figure 50. Balances filtered by "You owe"</em>
    </td>
    <td align="center">
      <img width=100% alt="balances_friend_detail" src="https://github.com/user-attachments/assets/99894d27-0270-4caf-9505-9e5779853326" />
      <br><em>Figure 51. Friend detail</em>
    </td>
  </tr>
</table>
<table align="center">
  <tr>
    <td align="center">
      <img width=100% alt="balances_offline" src="https://github.com/user-attachments/assets/27e47ffb-8bf0-423f-82ed-150e50d61778" />
      <br><em>Figure 52. Balances offline</em>
    </td>
    <td align="center">
      <img width=100% alt="balances_paying" src="https://github.com/user-attachments/assets/ceefe58c-101e-437d-8a4b-60dcb16ff1ea" />
      <br><em>Figure 53. Paying a friend from balances</em>
    </td>
  </tr>
</table>

The balances module uses four strategies: for multithreading, myBalances runs balancesCents and simplifyDebts in Isolate.run only for changed plans (the heaviest pure computation, scaling with plans times expenses), the ViewModel uses .then and .catchError to keep the UI responsive, and the repository fetches expenses and settlements across plans in parallel with async/await and Future.wait, auto-reloading on reconnection; for local storage, database version 12 adds balance_plans, balances, and balance_saved in SQLite to support GROUP BY user_id HAVING SUM(cents) != 0 and a JOIN with balance_plans, stores the filter in balances_filter, and saves last-seen balances in balances_seen_<uid>.json since it is read/written whole per user and holds prior rather than current state; for caching, PlanBalanceCache is a segmented LRU (10 probation + 10 protected) storing per-plan transfers so a full balances scan does not evict plans repeatedly opened by Manage splits, invalidates entries via a hash of all calculation inputs (catching amount, payer, or split edits that expense counts or timestamps miss), is shared with Manage splits, clears on sign-out, and sets memCacheWidth to avatar size in our CachedNetworkImage; and for eventual connectivity, the view tries Source.server with an 8-second timeout before falling back to saved data with a saved-time banner, offline settlements enter the settlements queue and immediately show as "Waiting to sync", and the view reloads automatically when connectivity returns.
 
 
### Kotlin
 
#### 4.3 My Drafts - Maria
 
<p align="center">
  <img width="300" alt="Figure24_my_drafts" src="https://github.com/user-attachments/assets/4456f09c-9f3b-44a2-a9c9-01543e897e72" />
  <br><em>Figure 24. My Drafts view</em>
</p>
 
My Drafts is opened from the Drafts button at the top of Create Plan. Every plan the user started and left without saving is kept as a draft, and this view lists them with their name, the last time they were edited and the step where the user stopped, for example Named plan, Date selected or Activities added. From here the user can resume a draft, which opens Create Plan with all the fields filled in, or discard it. A draft is deleted automatically when its plan is saved, also when it is saved offline.
 
At the top of the list there is an insight card that tells the user at which step most plans are abandoned. This card is the answer to my business question of this sprint, see section 6.
 
The strategies used in this view are
 
| Strategy | How it is used |
|---|---|
| Local storage | The drafts are stored in a `drafts` table in Room. Each row belongs to the user who created it, so if someone else logs in on the same phone they never see another person's drafts. The insight is also saved in the file `create_plan_abandonment.json`. |
| Caching | The insight is kept in an `LruCache` with a time to live of 1 hour. It lives in the repository and not in the ViewModel, so going in and out of the view does not query Firestore again. |
| Multithreading | When the view opens, the drafts are read from Room and the insight is fetched at the same time with two `async` calls on `Dispatchers.IO`. The drafts are then mapped to the list items on `Dispatchers.Default` and the state is updated on `Dispatchers.Main`. |
| Eventual connectivity | The drafts work fully offline because they are local. The insight is read from the server with an 8 second timeout, and if it fails it is read from the local file. If there is no saved insight either, the card is hidden instead of showing an error. An offline banner tells the user they are seeing saved data. |
 
#### 4.4 Forgot Password - Andrea
 
Before this sprint the "FORGOT PASSWORD?" button of Login did nothing, so a user who forgot their password had no way to get back into their account, which means they could not use any of the features of PlanSync. Forgot Password is opened from that button. The user writes their email and taps "Send link", and Firebase Authentication sends them an email with a link to choose a new password. The screen has the same layout as Sign Up, with a round back button and a centered title at the top, and a Cancel button and a coral "Send link" button at the bottom, and it handles the keyboard so the buttons stay visible while the user types.
 
The view validates the email before sending (it cannot be blank and it must have a valid format) and turns the possible errors (invalid email, no network, too many requests) into clear messages. The success message does not say whether the account exists, so the screen cannot be used to find out which emails have an account. Login is not a destination of the navigation graph, so this screen is opened from MainActivity with a flag, in the same way as Sign Up.

<table align="center">
  <tr>
    <td align="center">
      <img width="250" height="595" alt="reset_pass_1" src="https://github.com/user-attachments/assets/7527c75b-fdf7-49d9-9691-816801eda863" />
      <br><em>Figure 30. Forgot Password</em>
    </td>
    <td align="center">
      <img width="250" height="595" alt="reset_pass_2" src="https://github.com/user-attachments/assets/eb537153-e634-4a5c-9849-115355de0915" />
      <br><em>Figure 31. Request sent, cooldown shown</em>
    </td>
  </tr>
</table>

The strategies used in this view are
 
| Strategy | How it is used |
|---|---|
| Eventual connectivity | If the user asks for the link without internet, the request is saved in a local file and the screen explains that it will be sent when the connection comes back. When NetworkMonitor reports that the phone is online again, or when the screen is opened with a saved request, the saved email is sent. If the sending fails, the request stays saved for the next reconnection. The link is only sent while the app is open. |
| Local storage | The pending request is stored in the text file pending_password_reset.txt through LocalStorageProvider. It holds a single email, because nobody is logged in on this screen and a new request replaces the old one. The time of the last sent link is stored with DataStore Preferences (store password_reset_prefs, key last_reset_sent_at). |
| Multithreading | The 60 second wait between links is counted by a coroutine on Dispatchers.Default that recalculates the seconds left every second, and the file work runs on Dispatchers.IO inside LocalStorageProvider. The call to Firebase is wrapped in a suspending function so it does not block the main thread, and the state of the screen is updated from the ViewModel. |
 
After a link is really sent (online, or from the saved request), the time is saved in DataStore and for the next 60 seconds the button shows "Wait Ns" and is disabled. Because the wait is calculated from the saved time and not from a timer, the countdown continues if the user closes and reopens the app. Saving a request offline or a failed sending does not start the wait. The wait is stored per device and it does not store the email.
 
#### 4.5 My Debts - Valentina
 
My Debts is a way for a user to see in a single screen every debt they have not paid more than 3 days after a plan has ended. The view shows a card at the top with the total the user owes, and a list with each overdue debt that has the plan, the person they owe, the amount and how many days it is overdue. Each debt also has a "Mark as paid" button, which the user can tap to make it easier for them to mark this as paid and the debt disappears. The view is opened from the My Debts button in Profile. This new screen fits with our value proposition because splitting expenses only works if people actually pay each other back, and this new screen reminds the user of what they still owe without having to open each plan individually. 


<p align="center">
  <img width="300" alt="my_debts" src="https://github.com/user-attachments/assets/fe396871-cdc3-4fbe-8d10-96e55fb81890" />
  <br><em>My Debts view</em>
</p>

I also built the rest of the “My Expenses” feature, so, from a past plan, the user can open “Expenses” to see every expense and who paid it, and create, edit or delete an expense from the plan. I also added two tabs to Manage Splits: "What I owe" and "Owed to you", which shows how much each person still owes the user. Both tabs show the overdue warning when a user has not paid and the plan has ended for more than three days. The debts are calculated in the SplitCalculator, so Manage Splits, My Debts and the overdue warning in the Past tab of My Plans calculate the debts the same way.

<table align="center">
  <tr>
    <td align="center">
      <img width="300" alt="plan_expenses" src="https://github.com/user-attachments/assets/3591f60f-68c0-4405-bd8a-24eb5c4139fb" />
      <br><em> Plan Expenses view</em>
    </td>
    <td align="center">
      <img width="300" alt="manage_splits" src="https://github.com/user-attachments/assets/653be2ad-ea6c-4699-9198-d4a53e2f167d" />
      <br><em>Manage Splits view, "What I owe" tab with the overdue warning</em>
    </td>
  </tr>
</table>

For multithreading, the view only processes the plans that ended more than 3 days ago. The expenses and payments of those plans are loaded at the same time with one async per plan using Dispatchers.IO. The debts are calculated on Dispatchers.Default, and the screen is then updated on Dispatchers.Main. This way the calculation never blocks the user interface. For local storage, the expenses and payments of each plan are saved in two JSON files per user and per plan. Therefore, when there is no connection, the list of plans comes from the saved copy of My Plans.We also created the SplitMemoryCache, which keeps the expenses and payments of up to 30 plans in two LruCache. This way, if a user jumps between Plan Expenses, Manage Splits and My Debts does not have to call Firestore every time. Every change the user makes clears the cache of that plan so they always see their own changes. This view also has eventual connectivity, so, when there is a connection, the data is read first from the cache, then from the server, and then from the local files. Without a connection, the saved data is shown, the server is not called, and there is a banner that tells the user they’re offline. If the user marks a debt as paid offline, the payment is saved in the offline queue, and the payment is sent when the connection comes back.


 
## 5. List of implemented features

### Flutter
| Name | Short description | Person in charge | Sprint 2 Characteristics | Multithread/Con. | Local Storage | Cache | Sprint |
|------|-------------------|------------------|--------------------------|------------------|---------------|-------|--------|
| Login | This feature allows the user to be authenticated into PlanSync via the Firebase Authentication service. | Tomas | Authentication feature | N/A | N/A | N/A | Sprint X2 |
| Sign up | This feature allows the user to create a PlanSync account. It authenticates the user after creation via the Firebase Authentication service. | Anais | Authentication feature | N/A | N/A | N/A | Sprint 2 |
| Recover password | This feature allows users who forgot their password to request a password reset link by email. It validates the email address, uses the Firebase Authentication password reset service and shows clear error messages. | Amelia | Authentication feature | The view model sends the reset email with async/await and a try/catch for offline and timeout errors, with an 8 second timeout for Wi-Fi without internet | N/A | N/A | Sprint 2 |
| Explore page | This feature lets the user discover the public upcoming plans and public activities of PlanSync. Plans recommended by the analytics pipeline appear first with a "For you" label, followed by all the other plans. Users can search by name or tag, filter by tag, date (7 days, 30 days, later) and estimated price, and clear all the filters with one button. Each plan shows its photo, estimated cost and rating, and opens its detail when tapped. | Amelia | Smart feature | The repository exposes the Explore snapshot as a stream that first emits the saved file and then the server's data, and loads plans, activities and recommendations at the same time with Future.wait | The Explore snapshot is stored in the explore.json file for offline use, and the selected filters are saved in the phone's preferences | The photos of plans and activities are cached with the image cache (CachedNetworkImage) so they can be shown offline | Sprint 2 |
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
| Group member ranking | The user is able to view a ranking of group members based on attendance to past outings. | Anais | N/A | matchOutings runs in an isolate, it counts attendance and ranks it by most active members. | N/A | N/A | Sprint 4 |
| My recap | In this feature the user is able to recap their activity in PlanSync for a given month telling them how much they spent, what activities and plans they went to | Tomas | N/A | The recap creation is run on a separate Isolate than the main thread to avoid an ANR should the recap take a while to be created | We use two tables recap_months and recap_places to record the information that the recap viewmodel needs to notify the view. The first table saves the numerical and simple data information of the top of the view and the second stores the pair of activities and how many times the user went to those to show the list in the rest of the recap view. | An LRU created for the Recap saves the information from each month's recap to load it from memory first before relying on the network | Sprint 4 |
| Balances | This feature shows the net amount the user owes or is owed by each friend across all their plans, with filters and a "since your last visit" label. Tapping a friend shows the plans behind that amount, where each one can be settled or opened in Manage splits. | Amelia | New view | Debts are simplified in a separate isolate (Isolate.run) only for the plans that changed, the expenses and settlements of all the plans are read in parallel with Future.wait, and the view model loads the result with then and catchError | The balances are stored in the balance_plans, balances and balance_saved tables of the local relational database, the filter in the phone's preferences, and the balances of the last visit in balances_seen_<uid>.json | PlanBalanceCache, a segmented LRU (probation 10 + protected 10) invalidated with a hash of the plan's data and shared with Manage splits | Sprint 4 |
 
 
### Kotlin
| Name | Short description | Person in charge | Sprint 2 Characteristics | Multithread/Con. | Local Storage | Cache | Sprint |
|------|-------------------|------------------|--------------------------|------------------|---------------|-------|--------|
| Login | Authenticates the user with Firebase Authentication. Offline, if there is no saved session the button is disabled with a message explaining that a connection is needed. | Maria | Authentication feature | N/A | N/A | N/A | Sprint 2 |
| Plan Detail | Shows the full detail of a plan with its activity timeline, participants, cost and status. | Maria | Simple feature | The activities of the plan are fetched in parallel with `async` on `Dispatchers.IO` and `awaitAll` instead of one by one | If the server does not answer in 8 seconds the plan is read from its local copy in Room | The photos of the participants are cached by Coil in memory and on disk, using the photo URL as key | Sprint 2, strategies in Sprint 3 |
| RSVP flow | Opens the RSVP dialog automatically on plans the user is invited to and logs each answer for the RSVP rate BQ. | Maria | BQ type 2 feature | Answers given offline are queued and sent in order when the connection returns | The queue is saved in `pending_actions_<uid>.json` | N/A | Sprint 2, strategies in Sprint 3 |
| Create Plan | Creates a plan with name, date, time, visibility, activities and participant count. GPS fills in the location and the cost per person updates live. | Maria | Sensor feature, smart feature | Reverse geocoding runs on `Dispatchers.IO` and the result is shown on `Dispatchers.Main`. Plans created offline go to the queue | Unfinished forms are saved as drafts in Room, in Sprint 3 this was a single draft in DataStore | N/A | Sprint 2, strategies in Sprint 3 and 4 |
| Invite to plan | Searches contacts and invites them one by one or as a group with a confirmation dialog. | Maria | Simple feature | Contacts are read from the server with an 8 second timeout | The contacts are saved in `contacts_<uid>.json` so the list works offline | N/A | Sprint 2, strategies in Sprint 3 |
| Save plans | Stores the app's data in Firestore for profiles, activities, plans, tags, friends, analytics events and the recommendations returned by the pipeline. | Maria | External API feature | N/A | N/A | N/A | Sprint 2 |
| Most popular day to go out | Shows in Create Plan the day of the week when users go out the most, to help pick a date. | Maria | Feature that responds to a BQ type 4 | The insight is read on `Dispatchers.IO` with an 8 second timeout | The last insight is saved in `popular_days.json` | N/A | Sprint 3 |
| My Drafts | Lists the plans the user left unfinished, with the step where they stopped, and lets them resume or discard each one. | Maria | New view | Drafts and insight are loaded in parallel on `Dispatchers.IO`, mapped on `Dispatchers.Default` and shown on `Dispatchers.Main` | `drafts` table in Room, separated by user | N/A | Sprint 4 |
| Create plan abandonment insight | Shows in My Drafts the step of Create Plan where most users abandon the flow. | Maria | Feature that responds to a BQ type 2 | Read on `Dispatchers.IO` with an 8 second timeout | The last insight is saved in `create_plan_abandonment.json` | `LruCache` with a time to live of 1 hour | Sprint 4 |
| Debounced draft saving | Saves the Create Plan draft once the user stops typing for 400 ms instead of on every keystroke. | Maria | Micro-optimization | The pending save is a coroutine `Job` that is cancelled and restarted on every change | Room | N/A | Sprint 4 |
| Sign up | This feature allows the user to create a PlanSync account and stores their profile in Firestore.  | Valentina | Authentication feature | N/A | N/A | N/A | Sprint 2 |
| Explore page | This feature lets the user discover the public plans of PlanSync and users can search plans by name and filter them by category, price and plan type. | Valentina | Simple feature | The view model reloads the plans from the server when the connection comes back | The plans are stored in the explore_plans.json file on the user's phone for offline use. | N/A | Sprint 2 |
| My Activities | This feature allows the user to see the activities in four tabs: All, For You, Liked and Created.  | Valentina | Simple feature | The activities and recommendations are loaded in parallel with async on Dispatchers.IO, and the tabs are filtered on Dispatchers.Default | The activities are stored in the Room database, and the last update time and recommendations are saved in DataStore | The activities are kept in an LRU cache in memory, and the photos are cached by Coil | Sprint 2 |
| Activity Detail | This feature shows the detail of an activity with options to like, edit, share, delete or add it to a plan. | Valentina | Simple feature | The actions done offline are saved in a queue and sent in order when the connection comes back | The activity is read from the Room database, and the offline actions are saved in the queue file | The activity is read from the LRU cache first, and the photo is cached by Coil | Sprint 2 |
| Add to Plan | This feature allows the user to add an activity to one of their plans from Activity Detail.  | Valentina | Simple feature | The additions to a plan that are done offline are saved in the queue and sent when the connection comes back. | The plans are read from the saved copy of My Plans, and the additions are saved in the queue file | N/A | Sprint 2 |
| Activities CRUD | This feature allows the user to create, edit and delete activities. The creator of an activity is the only one who can delete it. It works offline. | Valentina | Simple feature | The address searches that are no longer needed are cancelled, and the activities that are created, edited or deleted offline are saved in the queue | The activities are stored in the Room database, and the offline changes are saved in the queue  | The address suggestions from the Google Places API are kept in an ArrayMap, and the activities in a LRU cache | Sprint 2 |
| Share activity | This feature allows the user to share an activity with its photo through other apps of the phone, such as text messages | Valentina | Simple feature | The photo is downloaded on Dispatchers.IO and the share sheet is opened on Dispatchers.Main | The photo is saved in a temporary file to be shared | N/A | Sprint 3 |
| Recommend an activity for a plan based on liked activities | This feature recommends activities to the user when they create a plan, based on the past activities they have liked. | Valentina | Smart feature | N/A | N/A | N/A | Sprint 2 |
| Recommend activities based on how close they are | This feature sorts and shows the closest activities first on My Activities and how far they are from the user, if the user gives the app permission to share their location. | Valentina | Context aware feature | The distances are calculated on Dispatchers.Default | N/A | N/A | Sprint 2 |
| Places API | This feature uses the Google Places API to suggest nearby places when the user types an address, and it can autofill the activity's name and address. | Valentina | External API feature | The address searches that are no longer needed are cancelled | N/A | The recent address suggestions are kept in an ArrayMap | Sprint 2 |
| Most liked activity types | This feature uses the analytics pipeline to recommend public activities with tags that match the ones the user has liked. | Valentina | Feature that responds to a BQ type 2 | The recommendations are loaded in parallel on Dispatchers.IO | The recommended ids are saved in DataStore | N/A | Sprint 2 |
| Profile page | This feature allows the user to see their profile and open Edit Profile and My Debts. It works offline. | Valentina | Simple feature | The view model reloads the profile when the connection comes back | The profile is stored in a JSON file on the user's phone.| The profile photo is cached by Coil | Sprint 2 |
| Edit Profile | This feature allows the user to change their name, phone number and profile picture. They can use the camera or their phone’s photo gallery to change their profile picture.  | Valentina | Feature that uses a sensor | The changes done offline are saved in the queue, and an online save that takes more than 8 seconds is also queued so the button never stays waiting | The profile is stored in the profile file and the changes in the queue  | The profile photo is cached by Coil | Sprint 2 |
| Add Payment Method | This feature allows the user to add a reimbursement method to their profile.  | Valentina | Simple feature | The payment methods that are added offline are saved in the queue and sent to the server when the connection comes back | The new methods are saved in the queue file | N/A | Sprint 2 |
| Plan expenses CRUD | This feature lets the participants of a past plan see its expenses and who paid each one, and create, edit and delete expenses with a name, a value and who paid. | Valentina | Simple feature | The changes done offline are saved in the queue, and an expense created and deleted offline is never sent to the server | The expenses of each plan are stored in a JSON file | The expenses are also kept in an LRU cache with a time to live of 2 minutes | Sprint 4 |
| Manage Splits tabs | This feature adds two tabs to the Manage Splits view: What I owe, where the user marks their debts as paid, and Owed to you, which shows how much each person still owes the user. Both tabs show an overdue warning when the payment is overdue more than 3 days. | Valentina | Feature that responds to a BQ type 2 | The expenses and payments are loaded at the same time with async, and the payments done offline are saved in the queue | The expenses and payments are stored in  JSON files | The expenses and payments are kept in SplitMemoryCache that is an LRU Cache | Sprint 4 |
| My Debts | This feature shows the user every debt they have not paid more than 3 days after a plan ended, with the total they owe and a button to mark each debt as paid. | Valentina | Feature that responds to a BQ type 2 | The plans are processed in parallel with one async per plan on Dispatchers.IO, and the debts are calculated on Dispatchers.Default | The expenses and payments are read from  JSON files and the plans from the saved copy of My Plans | The expenses and payments are kept in SplitMemoryCache that is an LRU Cache, and the names come from the users LRU cache | Sprint 4 |
| Session persistence | The app opens already logged in when there is a saved Firebase session, so the user does not log in every time. | Andrea | Authentication feature | N/A | N/A | N/A | Sprint 2 |
| My Plans | Shows the user's plans in three tabs: Upcoming, Pending Invites and Past. Past has buttons to manage the split and leave a review, and Pending Invites opens a popup to answer the invite. It also shows the rain chance of upcoming plans and the best rated plan type. | Andrea | Simple feature | The plans, the rain forecast and the best rated type are loaded in three coroutines on Dispatchers.IO and the state is updated on Dispatchers.Main. Filtering and sorting go on Dispatchers.Default and the reviews of past plans are read in parallel with async and awaitAll. Offline, the saved plans are shown with a banner and the invite answers are saved in the queue. A request that takes more than 8 seconds falls back to the saved plans | The plans are saved in my_plans_{uid}.json, one file per user | The rain forecast is kept in an ArrayMap with a 3 hour time to live | Sprint 2, strategies in Sprint 3 |
| Shake to refresh | Shaking the phone reloads the plans and the invites. | Andrea | Sensor feature | N/A | N/A | N/A | Sprint 2 |
| Starting tab by state | My Plans opens on Pending Invites if there are invites waiting for an answer, and on Upcoming otherwise. | Andrea | Context aware feature | N/A | N/A | N/A | Sprint 2 |
| Weather forecast | Upcoming plan cards show the chance of rain of the plan's day, using the Open-Meteo API. | Andrea | External API feature | The forecast is loaded on Dispatchers.IO without delaying the plans | N/A | The forecast is kept in an ArrayMap for 3 hours and an older copy is used if the request fails | Sprint 2, strategies in Sprint 3 |
| Manage Splits | Opens from a past plan, shows how much the user owes in that plan and lets them mark each debt as paid. | Andrea | Simple feature | N/A | N/A | N/A | Sprint 2 |
| My Crew | Shows the user's groups and friends in two tabs, with avatars and the counters of new group invites and friend requests. | Andrea | Simple feature | Groups and friends are loaded at the same time with two async on Dispatchers.IO, then the members, photos and counters are loaded in parallel. Offline, the saved crew is shown with a banner and group functions are disabled with a message | The groups, friends and members are saved in the Room database crew.db, one set of rows per user. The selected tab and the counters are saved in DataStore | The user profiles are kept in an LruCache of 25 users | Sprint 2, strategies in Sprint 3 |
| Add Friend | Searches users by username and sends a friend request. | Andrea | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Friend Requests | Lists the friend requests the user received and lets them accept or deny each one. | Andrea | Simple feature | Answers given offline are saved in a queue and sent when the connection returns, and the request leaves the list immediately | The list is saved in friend_requests_{uid}.json and the queue in pending_friend_answers_{uid}.json | N/A | Sprint 2, strategies in Sprint 3 |
| User Detail | Shows a friend's profile with their reimbursement methods and a button to copy the account. | Andrea | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Create Group | Creates a group with a name and a description, and the creator is added as a member. | Andrea | Simple feature | Disabled offline with a clear message instead of leaving the form waiting | N/A | N/A | Sprint 2, strategies in Sprint 3 |
| Group Overview | Shows a group's name, description, member count and member tiles, with a tile to invite more people. | Andrea | Simple feature | N/A | N/A | N/A | Sprint 2 |
| Invite to Group | Lists the friends that are not in the group and have no pending invite, so the user can invite them. | Andrea | Simple feature | Disabled offline with a clear message | N/A | N/A | Sprint 2, strategies in Sprint 3 |
| Group Invites | Lists the group invites the user received and lets them join or deny. | Andrea | Simple feature | Offline it shows a banner, disables the buttons and reloads when the connection returns | N/A | N/A | Sprint 2, strategies in Sprint 3 |
| Friend ranking when inviting | When the user invites people to a plan, their friends are sorted by the number of plans they are both going to. | Andrea | Smart feature | N/A | N/A | N/A | Sprint 2 |
| Leave a Review | Lets the user rate a past plan and write a message, and shows their existing review to edit it. | Andrea | Simple feature | A review written offline is saved in a queue, the screen closes immediately and it is sent when the connection returns | The queue is saved in pending_reviews_{uid}.json and the plan title offline comes from the saved My Plans file | N/A | Sprint 2, strategies in Sprint 3 |
| Rating by plan type | Shows in the Past tab the plan type with the best average rating, from the reviews of the plans the user attended. | Andrea | Feature that responds to a BQ type 2 | The reviews of each past plan are read in parallel with async and awaitAll on Dispatchers.IO and the grouping by tag goes on Dispatchers.Default | N/A | N/A | Sprint 2, strategies in Sprint 3 |
| Forgot Password | Lets a user who forgot their password ask for a reset link by email. It validates the email, saves the request when offline and sends it when the connection returns, and allows one link per minute. | Andrea | New view | The saved request is sent when the phone is back online, the countdown runs on Dispatchers.Default and the file work on Dispatchers.IO | The pending request is stored in pending_password_reset.txt and the time of the last link in DataStore | N/A | Sprint 4 |
| RSVP wait label | Each card of the Pending Invites tab shows how long the user has been invited without answering. | Andrea | Feature that responds to a BQ type 2 | The number of days is calculated on Dispatchers.Default | It works offline because the saved plans keep the invitation date | N/A | Sprint 4 |
| Date formatters created once | The date formatters of the My Plans cards are created once and reused. | Andrea | Micro-optimization | N/A | N/A | N/A | Sprint 4 |
| Dark mode on Login and Plan Detail | Login and Plan Detail follow the dark mode of the phone, and the app has a complete dark color scheme and a dark window theme. | Andrea | Design detail | N/A | N/A | N/A | Sprint 4 |

 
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

| Field | Description |
|---|---|
| **Business question** | What are the days of the week, month, year that users tend to go out for plans the most? |
| **Type** | Type 4 (Benefits from data) |
| **Owner** | Amelia Serrano |
| **Rationale** | Knowing the peak days helps in two ways. Inside the app, PlanSync can send reminders or suggest plans on the days when users are more likely to go out. Outside the app, businesses such as restaurants or parks can use these days to plan promotions or staff, which connects with the sponsored activity placements revenue model. |
| **Data source** | The `plans` collection in Firestore is exported with the Stream Firestore to BigQuery extension to `firestore_export.plans_raw_latest`. From it, the view `plan_outings` creates one row per person with an RSVP of going in a plan. The date is converted to Bogotá time. Both public and private plans are included, since only the dates are used and no personal data. The view also has a `status` field with the values Happened and Scheduled. |
| **Where it is shown** | You can see the result in the [flutter analytics LookerStudio board](https://datastudio.google.com/reporting/3b5907d5-73fa-4b0f-ada5-f51c795835b2) |
| **Results** | As shown in Figure 54, Tuesday and Saturday are tied as the days when users go out the most (38 outings each), followed by Wednesday (35), while Sunday is the lowest (11). By day of the month, the peak is day 30 (14 outings), followed by days 2, 17 and 21 (11 each). Across the year, the highest point is in mid-October, around October 22, with 7 outings in a single day. |
 
 
### Kotlin
 
| Field | Description |
|---|---|
| **Business question** | At which step of the "create a plan" flow do users most frequently abandon before completing it? |
| **Type** | Type 2 (Direct user experience) |
| **Owner** | Maria Calle |
| **Rationale** | Creating a plan is the main action of PlanSync, and if people start a plan and leave halfway the app is losing exactly the users it needs. Knowing the step where most of them stop tells the team which part of the form to simplify first. This question is different from Valentina's Sprint 3 onboarding question. Hers measures which milestones a user never reaches across the whole app, such as adding a first friend. Mine looks inside one single form and finds the exact field where people give up. |
| **Data source** | Create Plan logs a `create_plan_step` event every time the user reaches a new step, 1 when the plan gets a name, 2 when a date is selected and 3 when activities are added. If the user leaves without saving, a `create_plan_abandoned` event is logged with the last step reached. Plans created offline do not count as abandoned. The events are stored in the `events` collection in Firestore. For this sprint I enabled a new instance of the Stream Firestore to BigQuery extension for that collection, `firestore-bigquery-export-events`, so the events reach BigQuery in the table `plansync-bc8f6.firestore_export.events_raw_latest`. The export was enabled on November 27, so the results include the flows abandoned since that date. The query `analytics/create_plan_abandonment.sql` counts the abandoned flows per step in the last 90 days. |
| **Where it is shown** | The result of the query is shown in Figure 25. The My Drafts view reads the document `insights/create_plan_abandonment` through `InsightsRepository` to show the insight card, and offline it reads `create_plan_abandonment.json`. Until that document is published by the pipeline the card stays hidden instead of showing an error. |
| **Results** | As shown in Figure 25, most abandoned flows stop at step 1, right after the user names the plan and before choosing a date, with 5 abandoned flows against 1 for each of the other two steps. This suggests the date is the hardest decision in the form, which supports the most popular day hint we added to Create Plan in Sprint 3 and points to the date picker as the first part of the form to improve. These results come from the flows abandoned since the export was enabled on November 27, so they are still a small sample. |
 
<p align="center">
  <img width="700" alt="Figure25_abandonment_bq" src="https://github.com/user-attachments/assets/a4da91e1-7a34-4cba-a5ff-3f09de041908" />
  <br><em>Figure 25. Result of the abandonment query in BigQuery</em>
</p>
 
| Field | Description |
|---|---|
| **Business question** | How long has the user been invited to a plan without giving an RSVP? |
| **Type** | Type 2 (Direct user experience) |
| **Owner** | Andrea Davila |
| **Rationale** | PlanSync is meant to make planning with friends simpler, and one unanswered invite can hold back the whole group. Showing each user how long a plan has been waiting for their answer is a direct way to remind them to respond, so the organizer can confirm the plan sooner and the user does not forget the invite among other messages. |
| **Data source** | The answer is calculated on the phone with data the app already has: the invitation date of the user's own invitation, the invitation status (it must still be "invited") and the current time. Only plans in the Pending Invites tab that have not already happened are counted, and the days are whole days. No new field or read was added to Firestore, and it also works offline because the saved copy of the plans keeps the invitation dates. |
| **Where it is shown** | In every card of the Pending Invites tab of My Plans, as a small coral line under the plan information: "Invited today - no answer yet", "Invited 1 day ago - no answer yet" or "Invited N days ago - no answer yet". The line disappears when the user answers, because the plan leaves the tab. |
| **Results** | Each pending invite shows the number of days it has been waiting, so the user sees which invites are the oldest and can answer those first. |

<p align="center">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/edb8a9ca-7bd5-4706-9c2e-0b434483cd56" />
  <br><em>Pending Invites with the time waiting for an answer</em>
</p>
 
| Field | Description |
|---|---|
| **Business question** | Has a user gone more than 3 days without paying what he/she owes in a plan? |
| **Type** | Type 2 |
| **Owner** | Valentina Rueda |
| **Rationale** | Splitting expenses is one of the main features of PlanSync, but this only works if people pay each other back. When a debt stays unpaid for too long, the person who paid has to message others and chase them to get their money back, which is exactly the uncomfortable situation that we don't want to happen. If we answer this BQ, the app reminds users of what they owe, and show the people inside the app who still hasn't paid them back. 3 days gives the users time to pay after the outing before this is marked as overdue. |
| **Data source** | It is calculated on the phone for the signed-in user, so it does not need the analytics pipeline. It uses the date of each plan and the expenses and settlements subcollections of the plan. SplitCalculator, which is a LruCache, calculates what each person owes the other and subtracts the payments, and a debt is overdue when the plan ended more than 3 days ago and there is still a payment that is left. |
| **Where it is shown** | In the My Debts view, in both tabs of Manage Splits, and as an "Overdue payments" warning on the cards of the Past Plans. |

<p align="center">
  <img width="300" alt="my_debts" src="https://github.com/user-attachments/assets/2b0b036f-9aad-4bc2-95e0-9b7eea416223" />
  <br><em> My Debts view, with the total overdue and the debts grouped by plan</em>
</p>
 
## 7. Release of the app
 
The Kotlin app was shared with the TAs through Firebase App Distribution under the release name `isis3510-22-kotlin-Sprint4`, with a description that includes useful locations and a trial user. A new user can also be created from the Sign up screen.
 
The Flutter app was shared with the TAs through Firebase App Distribution and was released as version `0.2.0 (2)` on November 27, 2026, with the release notes `isis3510-22-flutter-Sprint4`. A new user can also be created from the Sign up screen.
 
## 8. Ethics video
 
[YouTube link of the Sprint 4 ethics video here](https://youtu.be/IBH4kgVn7Yc)
 
## 9. Collaboration
 

The contributions to the subteams can be found in the group's [project](https://github.com/orgs/ISIS-3510-G22/projects/1) which records every pull request and issue that was tackled by the team. The contributions in both subteams can be seen in their pull requests for [Flutter](https://github.com/ISIS-3510-G22/Flutter/pulls) and [Kotlin](https://github.com/ISIS-3510-G22/Kotlin/pulls).