# MS7

## 1. Value Proposition

PlanSync is the single shared space for friend groups to plan outings and split costs together, replacing scattered WhatsApp threads, separate expense apps, and forgotten plan details with one connected object per outing, turning itinerary and expenses into something the whole group can see, distributing the organizing load instead of leaving it to one person, and keeping every group's history on hand so no one has to re explain logistics or dig up an old activity every time they want to go out again.

**How do the smart features help generate value?**

PlanSync's Explore tab surfaces a curated, filterable set of Featured Plans, ranked by rating, price, duration, and group type fit. This turns "what should we do" from an open ended group debate into a short list the organizer can act on directly, and it becomes more useful as the group uses the app more, since recommendations can draw on what similar groups have booked and rated highly.

**How do the CAS features help generate value?**

The Map View surfaces every activity in a plan relative to the user's location and the group's chosen venues, so logistics like distance and travel time between stops are visible before the day of the outing. RSVP prompts and plan reminders are also time aware, surfacing as an outing approaches instead of requiring someone to manually chase attendance, reducing the coordination burden that today falls on whoever organized the plan.

---

## 2. UI/UX

### 2.1 Colour Palette

Primary accent: coral **#FF6B4A**, used consistently across primary buttons, active tab and filter states, selected chips, badges, and category tags. Chosen over deep teal and amber alternatives during the MS6 redesign, coral reads as energetic and social, fits an app about friends and outings better than a productivity tool palette, passes WCAG AA contrast with black text on white, and is visually distinct from the blue, purple, teal already used by PlanSync's named competitors such as WhatsApp, Splitwise and most calendar apps.

### 2.2 Fonts

Inter throughout, with Bold and SemiBold for screen titles and plan names, Medium for section labels (concretely "PLAN TYPE," "PARTICIPANTS"), and Regular for body copy and metadata.

### 2.3 Icons

A single outline icon set is used app wide in things like the compass, search, filter sliders, calendar, map pin, tag and person, rendered in neutral gray by default and switching to coral when active or selected.

### 2.4 Images and Illustrations

PlanSync uses real photos for activities and venues rather than illustration, reinforcing the app's social and aesthetic positioning and giving each plan a recognizable identity at a glance.

### 2.5 Navigational Patterns

Primary navigation is a 5 item bottom tab bar: Explore, My Plans, Activities, Groups, Profile, with the active tab highlighted in coral on both icon and label. Within a tab, secondary navigation uses horizontal sub tabs for My Plans: Upcoming / Pending Invites / Past, and My Activities: Saved / Public. Creation and editing flows for Create Plan, Create Activity, Create Group, Edit Profile, Add New Account, Create Profile, push to a full screen form reached via a back arrow in the header, while lightweight confirmations like RSVP and invite confirmation use a centered modal dialog over a dimmed background.

### 2.6 UI Prototype: Mockups

#### Onboarding
<img alt="Onboarding" src="https://github.com/user-attachments/assets/a9673df8-cadc-4800-9375-d10d4ac4f7eb" style="max-width:50%; height:auto; display:block; margin:0 auto;" />

#### Explore & Discovery
<img alt="Explore and activities" src="https://github.com/user-attachments/assets/93561ff8-6b9a-4083-8b2c-992100c5a3b3" style="max-width:50%; height:auto; display:block; margin:0 auto;" />

#### Activities
<img alt="Activities" src="https://github.com/user-attachments/assets/164b16f9-efc4-4d26-ad9a-bb52dc3549aa" style="max-width:50%; height:auto; display:block; margin:0 auto;" />

#### Plans & Scheduling
<img alt="Plans" src="https://github.com/user-attachments/assets/8b91cb76-6c6b-45a8-b4a7-aa137b2e791c" style="max-width:50%; height:auto; display:block; margin:0 auto;" />

#### Groups
<img alt="Groups" src="https://github.com/user-attachments/assets/487bb345-8b94-4aac-8730-13e083a0cf6d" style="max-width:50%; height:auto; display:block; margin:0 auto;" />

#### Profile & Payments
<img alt="Profile" src="https://github.com/user-attachments/assets/298a4424-08e5-4887-b9ac-f3b9e9f835f0" style="max-width:50%; height:auto; display:block; margin:0 auto;" />