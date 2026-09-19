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

### 2.6 UI Prototype - Figma:

The updated Figma for the MS7 can be seen in this [interactible](https://www.figma.com/proto/SVubHYJyaKGeyu6WVtBh4K/PlanSync-Redesign?node-id=2-819&t=VVx20xQldMLgHgQl-0&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2%3A819)

## 3 UI Prototype - Code Views:

During this MS each group member was responsible for implementing at least **two** views on the real prototype. The implementations are compiled in the following table

| Framework | Description | View on the real prototype | Member in charge of implementation |
|------------|--------------|------------|-----------------|
| Flutter | The view for creating a profile |<img width="292" height="642" alt="Screenshot 2026-09-18 at 6 16 47 PM" src="https://github.com/user-attachments/assets/d9c055e9-751b-49cf-934e-e3ac7ab61e4f" /> | Anais |
| Flutter | The view of my crew (groups) | <img width="292" height="642" alt="Screenshot 2026-09-18 at 8 29 53 PM" src="https://github.com/user-attachments/assets/09932862-7641-4221-9d66-408012158351" />| Anais |
| Flutter | The explore page to find plans and activities | <img width="292" height="642" alt="Screenshot 2026-09-18 at 8 33 32 PM" src="https://github.com/user-attachments/assets/f8b43f64-f7d9-4c7d-a29b-fa484d1e7075" /> | Amelia |
| Flutter | The view for recovering the password |<img width="292" height="642" alt="image" src="https://github.com/user-attachments/assets/209412ba-306e-4072-a66a-29b1d4ba2d4e" /> | Amelia |
| Flutter | The view for recovering the password |<img width="292" height="642" alt="image" src="https://github.com/user-attachments/assets/59f713af-97b0-4341-8d74-1d4b1685c37f" />| Amelia |
| Flutter | The view for signing up | <img width="292" height="642" alt="Screenshot 2026-09-18 at 8 24 02 PM" src="https://github.com/user-attachments/assets/04e40673-06eb-403b-8710-0784a86407df" /> | Tomas |
| Flutter | The view for My Activities | <img width="292" height="642" alt="Screenshot 2026-09-18 at 8 21 07 PM" src="https://github.com/user-attachments/assets/fe3269fe-5ee6-40af-b749-17135393134e" /> | Tomas |
| Kotlin | The view for the plan detail page | <img width="292" height="642" alt="image" src="https://github.com/user-attachments/assets/6bd39115-45ef-4a01-b4cd-d1a2d2e3dbbe" /> | Maria |
| Kotlin | The view for the login page | <img width="292" height="642" alt="image" src="https://github.com/user-attachments/assets/d21413cb-2d3c-4ca7-a300-7c47deac4f3c" /> | Maria |
| Kotlin | The view for the explore page | <img width="262" height="642" alt="Screenshot 2026-09-18 at 5 25 56 PM" src="https://github.com/user-attachments/assets/e6b81775-8ba4-4fde-b96a-aadd0c168b7c" /> | Valentina |
| Kotlin | The view for the my plans page | <img width="262" height="642" alt="image" src="https://github.com/user-attachments/assets/3f8042f0-69b0-4ddf-9e32-e46602285997" /> | Andrea |
| Kotlin | The view for the Profile page |<img width="292" height="642" alt="Screenshot 2026-09-18 at 5 26 09 PM" src="https://github.com/user-attachments/assets/73ebf682-dfe2-4fce-8c50-185e1556627b" />| Valentina |
| Kotlin | The view for the My Crew page | <img width="292" height="642" alt="image" src="https://github.com/user-attachments/assets/5ee2937e-998e-49a4-a5a6-c966d2970406" /> | Andrea |






