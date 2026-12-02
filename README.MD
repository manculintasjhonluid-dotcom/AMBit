# AMBit — Campus Peer-to-Peer Skill Exchange

## Problem
Students often struggle to find reliable classmates who can tutor or collaborate on coursework such as programming, graphic design, video editing, or writing. Offers of help and requests for help end up scattered across group chats, where they are easy to miss and hard to search.

## Users
* **Students who offer help (providers):** classmates with a skill they are willing to share, for free or for a fee.
* **Students who need help (seekers):** classmates who want a tutor or collaborator and don't know who to ask.

## Main Feature
A searchable, filterable **skill exchange board**. Students can browse and filter both skill offers and "I Need Help" requests in one place, post their own offer or request, and view a provider's contact details.

## Pages
| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Landing page with a hero section, call-to-action buttons, and quick links to five skill categories |
| Browse Skills | `browse.html` | Search, filter, and sort skill offers and help requests; open a skill's contact pop-up |
| Offer a Skill | `offer.html` | Form to post a skill profile (separate page from requests) |
| Request Help | `request.html` | Form to post an "I Need Help" request (separate page from offers) |

## User Stories & Acceptance Criteria

### US-01: Browse and filter
**As a** student looking for help, **I want to** search and filter skill offers and help requests by keyword, category, and availability, **so that** I can quickly find the right classmate or see what others need.

* **AC-01.1:** Given posts exist, when I type a keyword in the search box, then only skills and requests whose title, description, or name contain that keyword are shown.
* **AC-01.2:** Given I choose a category (or arrive from a category card on the home page), then only skills and requests in that category are shown.
* **AC-01.3 (what if it goes wrong):** Given my search and filters match nothing, then the message "No matching skills or help requests found." appears with a **Reset Filters** button that restores the full list.

### US-02: Offer a skill
**As a** student with a skill, **I want to** post a skill profile with my availability and contact details, **so that** classmates can find me and ask for help.

* **AC-02.1:** Given I fill in every required field and submit, then a success message appears and the skill shows up on Browse Skills, even after refreshing the page.
* **AC-02.2 (what if it goes wrong):** Given I leave a required field blank, then submission is blocked and an error message appears under each empty field.
* **AC-02.3 (what if it goes wrong):** Given I choose "Paid Rate" and enter 0 or leave the amount empty, then submission is blocked and an error asks for an amount greater than 0.

### US-03: Request help
**As a** student who is stuck, **I want to** post an "I Need Help" request describing what I need, **so that** a classmate with the right skill can contact me.

* **AC-03.1:** Given I fill in every required field and submit, then a success message appears and the request shows under "Recent 'I Need Help' Requests" on Browse Skills.
* **AC-03.2 (what if it goes wrong):** Given I leave a required field blank, then submission is blocked and an error message appears under each empty field.
* **AC-03.3:** Given I choose "Free / Volunteer Help", then the budget box stays disabled; given I choose "Offering Budget", then it unlocks and requires an amount greater than 0.

### US-04: View contact details
**As a** student who found a suitable skill, **I want to** open a skill card to see its full details and contact info, **so that** I know how to reach the provider.

* **AC-04.1:** Given I click a skill card, then a pop-up shows the category, title, provider, description, availability, rate, and contact info.
* **AC-04.2:** Given the pop-up is open, when I click the × button or the dark area outside it, then the pop-up closes.
* **AC-04.3 (what if it goes wrong):** Given a skill was posted as Free, then the rate shows "Free" instead of a blank or "undefined".

### US-05: Delete my own post
**As a** student who posted a skill or request, **I want to** delete my own post, **so that** outdated listings don't mislead others.

* **AC-05.1:** Given a post was created in my browser, then it shows a "(You)" tag and a **Delete** button; posts made by others and the sample posts do not show a Delete button.
* **AC-05.2:** Given I click Delete and confirm, then the post disappears and stays gone after a refresh.
* **AC-05.3 (what if it goes wrong):** Given I click Delete but cancel the confirmation, then the post is kept.

## Tech Stack
* **HTML5:** Semantic multi-page layout
* **CSS3:** Responsive Flexbox and CSS Grid layout, CSS variables for the green color palette, and a mobile media query (`style.css`)
* **Vanilla JavaScript (ES6+):** Dynamic DOM rendering, live search and filtering, form validation, and `localStorage` persistence (`script.js`)

## File Structure
```text
AMBit/
├── index.html      # Landing page, hero section, and quick category links
├── browse.html     # Searchable directory of skill providers and help requests
├── offer.html      # "Offer a Skill" submission form
├── request.html    # "I Need Help" request form
├── style.css       # Shared responsive styling and validation states
├── script.js       # Filtering, validation, and localStorage state logic
├── images/         # Hero and category card photos
├── README.MD       # Project documentation
└── ai-log.MD       # AI-assisted development log
```

## How to Run
Open `index.html` in a browser. No server or install is needed.

## Known Limitations
AMBit is a front-end prototype with no backend. Posts are saved in each browser's `localStorage`, so they are visible only on the device that created them, and "ownership" of a post (the Delete button) is tied to that browser.