# Microsprint 6

## 1. Value Proposition

For friend groups who lose time and goodwill juggling WhatsApp threads, separate expense apps, and scattered plan details, **Plansync** is the single shared space to plan outings and split costs together, turning itinerary and expenses into one connected object, distributing the organizing load instead of leaving it to one person, and keeping each group's history on hand so no one has to re-explain logistics or dig up an old activity every time they want to go out again.

## 2. UI Design

### 2.1 Color Palette

Our previous prototype relied entirely on black, white, and grey, which left every button, tag, and card competing for the same visual weight with nothing to signal what actually matters on a screen. For this iteration we introduced a warm coral as our primary accent, paired with a neutral grey scale for backgrounds and structure. Coral was chosen deliberately over a generic blue or purple: since Plansync is about friends and outings rather than productivity or finance, we wanted a color that reads as energetic and social. It also keeps us visually distinct from our own named competitors like WhatsApp, Splitwise, most calendar apps, which cluster around blue, purple, and teal.

| Color | Swatch | Hex | Usage |
|---|---|---|---|
| Coral (Primary) | ![#FF6B4A](https://dummyimage.com/24x24/FF6B4A/FF6B4A.png) | `#FF6B4A` | Primary CTAs (Log In, RSVP, Invite), active nav tab, "Confirmed" status badges, selected filter chips |
| Black | ![#000000](https://dummyimage.com/24x24/000000/000000.png) | `#000000` | Body text and headings only |
| Neutral Grey (Dark) | ![#4A4A4A](https://dummyimage.com/24x24/4A4A4A/4A4A4A.png) | `#4A4A4A` | Secondary text, metadata |
| Neutral Grey (Light) | ![#E5E5E5](https://dummyimage.com/24x24/E5E5E5/E5E5E5.png) | `#E5E5E5` | Card borders, dividers, inactive states |
| White | ![#FFFFFF](https://dummyimage.com/24x24/FFFFFF/CCCCCC.png) | `#FFFFFF` | Backgrounds, surfaces |

Participant avatars also move away from a single uniform grey to a small palette of coral compatible accent colors, one per person, so a group's members are distinguishable at a glance rather than reading as identical chips.

### 2.2 Fonts

For our project we are going to use an open source font called Inter which can be found in the following [link.](https://fonts.google.com/specimen/Inter) We believe this font is useful for our application since our objetive is to be able to deliver PlanSync to as many people which different contexts as possible thus a font which is straightforward, clear and simple will do the job.

The font looks like this:

<img alt="Screenshot 2026-09-09 at 3 27 20 PM" src="https://github.com/user-attachments/assets/a5796f80-1dc7-435c-bc1b-0d2a9f98f8f2" />

### 2.3 Icons and Images

For the icons we are going to stick to [Google's Material Icons](https://fonts.google.com/icons) since it is a big library of icons and it aligns with the general design of our apps which will follow Google's Material Design principles.

For the images in our app we will use public pictures found on Google Maps for the different activities. 

### 2.4 UI Prototype

[Figma Link](https://www.figma.com/proto/SVubHYJyaKGeyu6WVtBh4K/PlanSync-Redesign?node-id=2-819&p=f&t=IBwHhd6ZAhOaNs4Y-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2%3A819)

### 2.5 Navigational Patterns

The navigational patters used in the application are going to be the following in an order from general to more specific:

1. Lateral navigation (Navbar tab): This pattern is going to be applied in the overall app as we are going to have a navigation bar at the bottom of the screen at all times which will allow users to navigate to the most important pages of the app such as between the 'My plans' page and the 'Explore' page.

2. Forward navigation: When the user has already selected a page in the nav bar then the app will use forward navigation to redirect the user to a new page to keep on the user's requirement. For example when creating a new plan in the "My plans" page a new page will be layered on top which will be the plan creation form. 

3. Backwards navigation (Upward): If the user is on a page which was previously layered and wants to navigate backwards they will be able to return to the previous page with a return button. This is consisten with an Android application which stacks and pops the stacks to show 'depth' in app for user navigation and we thought it would be simpler that a chronological approach for the end user.

4. Call to action buttons: When there is a button that can make an action it will stand out and be descriptive to help the user know that an action can take place when choosing to click the button.