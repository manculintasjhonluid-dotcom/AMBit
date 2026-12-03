# AI Development Log — AMBit

## Purpose of Log
This document records how AI pair-programming was used to plan, structure, style, and debug **AMBit** step-by-step using plain HTML5, CSS3, and JavaScript.

---

## Session 1: Project Scoping & User Stories
* **Goal:** Define the problem statement, target users (students), and core user stories with acceptance criteria.
* **What I Did:** Drafted three core user stories covering (1) browsing/filtering skills, (2) offering a skill profile, and (3) posting an "I Need Help" request, including empty-state and validation edge cases.
* **Key Takeaway:** Breaking features into specific acceptance criteria made it clear what HTML elements and validation checks were needed before writing any code.

## Session 2: Multi-Page HTML Structure (`index.html`, `browse.html`, `profile.html`)
* **Goal:** Build semantic, accessible HTML skeletons for all three pages and link them consistently.
* **What I Did:** Created the navigation bar, hero section, category quick-links (`?category=...`), search/filter controls, card grid containers, and two submission forms with `<small>` placeholders for inline validation errors.
* **Key Takeaway:** Using consistent `id` and `class` names across all three pages prevented broken selectors later when styling and scripting.

## Session 3: Responsive Styling (`style.css`)
* **Goal:** Style the layout, skill/request cards, form inputs, validation states, and mobile breakpoints.
* **What I Did:** Applied CSS Grid (`repeat(auto-fit, minmax(...))`) for the card and form layouts, added distinct pill badges for providers vs. seekers, styled `.input-error` / `.error-msg` states, and added a `@media (max-width: 600px)` rule for mobile screens.
* **Key Takeaway:** Using `margin-top: auto` inside flex cards keeps every card footer aligned horizontally regardless of description length.

## Session 4: Dynamic Logic & `localStorage` (`script.js`)
* **Goal:** Make search, filtering, sorting, and form submissions work without a backend server.
* **What I Did:** 
  * Built `getSkills()` / `saveSkills()` and `getRequests()` / `saveRequests()` using `JSON.parse` and `JSON.stringify`.
  * Implemented live search, category/availability filtering, A–Z sorting, URL parameter detection (`URLSearchParams`), and empty-state toggling.
  * Created a reusable `validateField()` helper to validate both forms before saving new entries with `.unshift()`.
* **Key Takeaway:** Guard clauses like `if (!skillsGrid) return;` and `if (offerForm)` allow a single `script.js` file to safely run across multiple HTML pages without console errors.

## Session 5: End-to-End Testing & Documentation
* **Goal:** Verify all acceptance criteria and finalize repository documentation.
* **What I Did:** Tested blank form submissions, data persistence across browser refreshes, keyword/category filters, empty search resets, and mobile responsiveness. Completed `README.md` and `ai-log.md`.

## Session 6: Category Card Background Images (`index.html`, `style.css`)
* **Goal:** Add distinct background photos to each of the 5 Popular Skill Category cards while keeping the images properly framed and the text readable.
* **What I Did:** 
  * Organized the 5 category photos inside an `images/` folder and added unique modifier classes (`cat-programming`, `cat-graphic-design`, etc.) to each `.category-card` link in `index.html`.
  * Updated `.category-card` in `style.css` with `background-size: cover`, `background-position: center`, `overflow: hidden`, and Flexbox bottom-alignment.
  * Applied `linear-gradient` overlays paired with exact case-sensitive `url("images/...")` paths so white text remains high-contrast over every photo.
* **Key Takeaway:** Checking exact filename spelling and capitalization (such as `Programming.jpg` vs. lowercase files) prevents broken images when deploying to case-sensitive hosts like GitHub Pages.

## Session 7: Free/Paid Compensation Feature & Card Updates (`profile.html`, `script.js`, `README.md`)
* **Goal:** Allow students offering skills or posting "I Need Help" requests to choose between Free / Volunteer help or a Paid Rate / Budget (`₱`), validate the amount, and display it on browse cards.
* **What I Did:** 
  * Added **Compensation** dropdowns (`Free` vs. `Paid`) and disabled peso (`₱`) number inputs (`skillRate` and `requestBudget`) to both `offerSkillForm` and `needHelpForm` in `profile.html`.
  * Built `setupCompensationToggle()` and `validateCompensation()` in `script.js` to dynamically unlock the amount box when `"Paid"` is selected and require a positive number greater than `0` before saving to `localStorage`.
  * Updated `defaultSkills`, `defaultRequests`, `offerForm`, `requestForm`, `renderSkills()`, and `renderRequests()` so both skill offers and **"I Need Help"** requests store and display a `.comp-tag` (`"Free"` or `"₱..."`) on `browse.html`, and updated `README.md` with the new feature.
* **Key Takeaway:** Keeping helper functions like `setupCompensationToggle()` in the top-level scope rather than nested inside another function ensures event listeners attach immediately on page load, and matching exact quotation syntax in Git (`git commit -m "..."`) avoids terminal continuation prompts.

## Session 8: Help Requests in Search & Filters (`script.js`, `browse.html`)
* **Goal:** Make the search box, category filter, and A–Z sort work on "I Need Help" requests too, not only on offered skills.
* **What I Did:** 
  * Extended `filterAndSortSkills()` to build a second filtered list from `getRequests()`, matching the search text against each request's title, description, and seeker name.
  * Changed `renderRequests()` to accept an optional filtered list, and gave the requests section an `id="requestsSection"` so it hides when no requests match.
  * Moved the empty-state toggle into `filterAndSortSkills()` so "No matching skills or help requests found." only shows when both lists are empty, and made `deleteRequest()` re-run the filters so the current search stays applied.
  * Decided that choosing an availability filter hides requests, because requests have no availability field.
* **Key Takeaway:** Having one function decide what is shown, and calling it after every change (search, filter, reset, delete), keeps the page consistent and avoids duplicated rendering code.
## Session 9: Separate Offer and Request Pages (`offer.html`, `request.html`, `index.html`, `browse.html`)
* **Goal:** Address my instructor's feedback that having the "Offer a Skill" and "I Need Help" forms together on one page was confusing.
* **What I Did:** 
  * Split `profile.html` into `offer.html` and `request.html`, one form per page, and removed `profile.html` from the repository.
  * Updated the navigation on every page to Home / Browse Skills / Offer a Skill / Request Help, and added a "Request Help" button to the home page hero.
  * Added a small link under each form ("Need help instead?" / "Want to help others?") so someone on the wrong page can switch easily.
  * Added a `.form-card-request` modifier and a centered `.form-page` layout in `style.css`.
* **Key Takeaway:** Because `script.js` already used guard clauses, it worked on the new pages with no changes. Separating the forms also made each page's purpose clearer. (Sessions 2 and 7 refer to `profile.html`, which this session replaced.)
## Session 10: Green Color Palette & Typography (`style.css`, all HTML pages)
* **Goal:** Restyle the whole site using a Color Hunt palette (`#659287`, `#88BDA4`, `#B1D3B9`, `#E6F2DD`) and fonts that suit it.
* **What I Did:** 
  * Rewrote the `:root` CSS variables with the palette, and replaced the hard-coded hero, overlay, and modal colors so the whole site follows it.
  * Added darker green shades for buttons, headings, and the hero overlay, since white text on the palette's mid-teal was low contrast, and kept one terracotta accent for request posts so they stand apart from offers.
  * Chose **Fraunces** for headings and **DM Sans** for body text, loaded with Google Fonts links in every page's `<head>`, with Georgia and system fonts as fallbacks.
  * Fixed a CSS specificity problem by using `.form-card.form-card-request h2`, because a later `.form-card h2` rule was overriding the request heading color.
* **Key Takeaway:** Defining colors once as CSS variables made a full restyle quick, but a palette also has to be checked for text contrast, and a later rule with equal specificity overrides an earlier one.
## Session 11: README Rewrite with User Stories & Acceptance Criteria (`README.MD`)
* **Goal:** Make the README meet the project criteria: a clear problem, users, main feature, and pages, plus 3–5 user stories with IDs and 2–3 testable acceptance criteria each, including a "what if it goes wrong" case.
* **What I Did:** 
  * Wrote five user stories (US-01 to US-05) covering browse/filter, offering a skill, requesting help, viewing contact details, and deleting my own post.
  * Wrote acceptance criteria in Given/When/Then style based on what the code actually does, and marked at least one failure case per story (empty results, blank fields, invalid paid amount, cancelled delete).
  * Added a pages table, an updated file structure, how-to-run steps, and a Known Limitations note about `localStorage` and the lack of a backend.
* **Key Takeaway:** Writing acceptance criteria from the real behavior of the app made them easy to test, and it exposed a gap: a request's budget is saved but not yet shown on its card.
## Session 12: Study Guide & Presentation Prep
* **Goal:** Prepare to explain the project's features, code, and design decisions during the presentation.
* **What I Did:** Created a study guide covering the project's features, a function-by-function walkthrough of `script.js`, HTML and CSS concepts, design choices, the Git workflow, known limitations, likely questions with answers, and a self-test checklist. Updated this log.
* **Key Takeaway:** Tracing the full flow in `script.js` from clicking "Post Skill Profile" to seeing the card on Browse is the best way to check that I understand my own code.
 <!-- Git update test -->