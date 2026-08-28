# 1. Description of the problem and solution

**Problem**

Coordinating group outings with friends is unequal, in terms of effort and commitment, and hence frustrating. Planning becomes complex through WhatsApp chats, expenses are tracked manually or in a separate apps like Splitwise, and there's no persistent, shared context for a friend group across multiple outings. These issues can lead to inconsistencies in terms of location, meet up time and even, the people who are going to go to the plan in the first place. Moreover another clear issue is choosing the activities of the plan itself. People have a hard time deciding what to do for their plans for different reasons such as: costs, activities themes, etc.

**Solution**

We are ProyectSync and are developing a way to help any person find, create and manage plans with their friends or family. Our app centers on the "outing", a shareable object composed of many different user selected individual activities, each with its own informational tags, costs for expense splitting and more. Friend groups get a persistent, shared space where outings live, expenses are tracked automatically at the activity level, and past and future plans stay organized in one place. Our app combines coordination and cost splitting into a single, cohesive experience, and lets users discover and join plans within their groups rather than starting from scratch each time. 

# 2. Analytics persona

<img width=100% alt="Analytics_Persona drawio" src="https://github.com/user-attachments/assets/84c7df72-39e6-4194-a4a4-467c17e05037" />

[Image Link](https://drive.google.com/file/d/1NPddO88PxQAj-NMvIpBK87Xe0tBWA1yF/view?usp=share_link)

# 3. Problems - Alternatives - Solutions (PAS)

| # | Problem | Alternative | Solution |
| -- | --------- | ---------- | -------------|
| 1 | People like finding new and interesting activities to do. However, it is overwhelming and difficult to find the things that they really like | People can search the web, ask friends, and even go out and try things they see in real time | Give the people a place where they have access to many different activities which have been created by other people with similar interests to them. |
| 2 | People forget to reply to invitations to plans and most of the time get incorrect or outdated information | People can use calendars and notifications in their phones that alert them to an invitation | An app that places all invitations in one place with alerts that reminds the user of the current state of their RSVPs |
| 3 | "I'm always the one who ends up organizing the outing: picking the place, making the group chat, chasing people for answers. If I don't do it, nothing happens." | "I create a poll in WhatsApp and pin it, but people ignore it or reply days later. Eventually I just pick something myself because waiting for everyone to decide takes too long." | A shared plan space where anyone in the group can propose activities and the group can vote or confirm together, so the responsibility of organizing isn't stuck on one person. |
| 4 | "After a trip or a dinner out, I have to remind people multiple times to pay me back, and it gets awkward chasing my own friends for money." | "I use Splitwise to track who owes what, but then I still have to message each person separately to actually ask for the money, and some just never pay." | An app where costs are tied to the specific outing and automatically split among the people who joined, with built-in reminders so the group is responsible for settling up. |
| 5 | “My friends and I can never seem to agree on a date and time when everybody can hang out because everyone has other plans they already agreed to.”  | “Everyone keeps sending texts back and forth on WhatsApp with the date and time that works best for them.”| Share a calendar between the whole group with available times that each person has during the week, so the app automatically suggests the best date and time to plan an outing.|
| 6 | “When going to a restaurant with my friends, we want to go to new places but we always spend hours trying to choose where to go because nobody can decide.”  | “We scroll endlessly on social media trying to find a place that we haven’t tried yet and that has good reviews. We send these recommendations on WhatsApp trying to decide on one place, but people don’t like to take responsibility and make a choice for everyone.” | Have a roulette on the app with all the restaurants that have good reviews and that the users haven’t tried yet. The user spins the roulette and whatever it lands on is the chosen restaurant for the group outing.   |
| 7 | Someone in the group bails on a plan at the last minute, and by then it's too late for the rest of us to change anything or find someone to fill in. | We just complain about it in the chat afterward, or quietly stop inviting that person next time, there are no real consequences in the moment, so it keeps happening. | Let the organizer set an optional cancellation policy for each plan, so pulling out last minute has a real, visible cost instead of just group resentment. |
| 8 | Someone is part of three different friend groups, and they end up double-booking themselves because each group plans separately. They only realize the conflict once two of them are already expecting me the same day. | They keep mental notes or old screenshots of what I've already agreed to, and just hope I remember before saying yes to something new. | Give each user a personal view that pulls together every plan they've confirmed across all their groups, so a new invite is automatically checked against what they've already committed to before they say yes. |
| 9 | When different people pay for different parts of the same outing (for example: Uber, tickets, food) they lose track of who actually owes who what amount at the end.| "I try to remember it or write it down in my notes app, but someone still has to write or remember every single payment made by every person, which nobody bothers to do consistently, and then manually calculate how to split the amounts." | An app where anyone in the group can log an expense tied to that specific outing as it happens, and the app automatically calculates one final payment per person. |
| 10 | "I'm new to the city, so when it's my turn to suggest a plan, I don't actually know which places work logistically for everyone. For example, what's affordable, easy to get to, or has space for a group." | "I check Google Maps, Instagram, and ask around individually, then try to cross-reference all of that myself before proposing anything, which takes forever and I still might get it wrong." | When creating or browsing a plan, the app surfaces logistics-relevant info for each event (for example: cost per person, transit/parking options, capacity), so proposing a place doesn't require separate research across multiple apps. |
| 11 | People in the same friend group often have different preferences, budgets, and interests, making it difficult to find and choose something that everyone will enjoy | The group discusses different plans in the chat, people suggest their preffered options, but this can lead to long conversations without a clear understanding of what everyone actually wants. | Create a preference system where each member can select their interests, preferred activities, budget, and other relevant criteria. Suggestions are then made based on the whole group's preferences. |
| 12 | Important details about a plan, like time, location, activity, or who's attending, can get buried in frequently used group chats. It makes it difficult to remember and find what was actually agreed upon | People search through WhatsApp chats to find the information, but details can be outdated and they can be hard to find. | Give every outing its dedicated plan page where all the important information is stored and updated in one place. Everyone can easily see the details without having to search through the group chat. |

# 4. Context Canvas

<img alt="ContextCanvas" src="https://github.com/user-attachments/assets/380bbef9-1d85-4808-ae5c-96e41016e192" />

[Link to image](https://drive.google.com/file/d/1iov_0YQWH7yN7IDSLJ2wm0AfmGo8k56y/view?usp=sharing)

# 5. Business Questions

**Type 1: App's Telemetry**
* Which specific step in the app (for example: creating an activity, splitting a cost, sending a plan invite) has the highest error rate, and does it correlate with a particular device/OS combination?

**Type 2: Direct User Experience**
* At which step of the "create a plan/activity" flow do users most frequently abandon before completing it?
* How long does it take users, on average, to complete a cost split for an activity, and which input fields generate the most re edits or corrections?
* What % of users who view a discoverable plan actually tap "join," and where in that flow does drop off happen?
* Which screens do users spend the most time on, and does longer time correlate with task completion or with confusion and hesitation?
* What are the common characteristics (tags) on an individual user activities?
* How long has the user been invited to a plan without giving an RSVP?
* What are the most common activities added to plans in a given week?

**Type 3: Feature Lifecycle**
* Which cost splitting methods (equal split, custom amount, itemized) are most and least used, and is any method underused enough to be a candidate for simplification or removal?
* Which onboarding steps (like connecting a payment method, adding first friend, creating first plan) have the lowest completion rate, signaling friction points early in the feature lifecycle?
* Which activity types added within a plan (like transport, food) are used frequently enough to justify dedicated templates, versus rarely used ones that could be merged or cut?

**Type 4: Benefits from Data**
* What combination of group characteristics and spending patterns (group size, number of activities, average cost per activity) most strongly predict whether a plan is completed rather than abandoned?

**Type: Hybrid**
* Do persistent group context features (saved groups, recurring plans) show declining engagement or worsening performance metrics as groups reuse them over multiple outings, and does that decline signal a need for feature redesign?

# 6. VD Map