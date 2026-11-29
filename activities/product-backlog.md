# Product Backlog

## Team Information

- Team name: Retakers  
- Project title: CATS App  
- Primary user group for the first release: MSU-IIT Students  
- Format: User stories with one use case

| Member | GitHub username | Personal CSC181 repository |
| :---- | :---- | :---- |
| Gustilo, Emman Kristian L. | TianGustilo | https\://github.com/TianGustilo/CSC181-Gustilo-Repository |
| Montilla, Eliezer L. | eliezermonts | https\://github.com/Eliezer-Montilla/CSC181\_Repository |
| Nuruddin, Nadzgen S. | nadzgen | https\://github.com/nadzgen/CSC181\_Nuruddin |
| Smith, Yaseen P. | ysnsmthiit | https\://github.com/ysnsmthiit/CSC181\_Smith |

<!-- Add rows for all members. -->

&nbsp;

## 1\. Interview Summary

\[List the interviews or observations your team conducted. Use roles and codes, not names or contact details. Include at least two stakeholder groups.\]

| Code | Stakeholder role | Date | Method | Interviewer(s) |
| :---- | :---- | :---- | :---- | :---- |
| S1 | **MSU-IIT Student**&nbsp; | **2026-10-23** | **Online Messaging (Messenger)** | **Montilla** |
| O1 | **Accredited Student Organization Officer**&nbsp; | **2026-10-21&nbsp;** | **Face to face interview** | **Gustilo** |
| C1 | **Student Council Officer&nbsp;** | **2026-10-21&nbsp;** | **Face to Face interview** | **Gustilo, Smith, Nuruddin, Montilla** |
| C2&nbsp; | **College Student Council Officer** | **2026-10-21&nbsp;** | **Face-to-face interview** | **Gustilo** |
| A1 | **OSDS Administrative Staff (Office of Student Development and Services)** | **2026-10-21&nbsp;** | **Face-to-face preliminary walk-in inquiry** | **Montilla, Smith** |

## 2\. From Interview Notes to Needs

\[Record at least 8 findings. Follow the worked example on Week 4, slide 10\. Type is F (functional), Q (quality / non-functional), or C (constraint). See Week 4, slide 7.\]

| ID | Source | What we heard or saw | Underlying need | Requirement idea | Type |
| :---- | :---- | :---- | :---- | :---- | :---- |
| F1 | S1 | "Announcements and reminders are constantly passed on in each respective group chat. However, some events get overlooked or undermined because other important details dominate the group chat discussions. On other social media platforms, the feed updates almost every time, so some events get refreshed to the point that they never come out of the feed again."&nbsp; | Students need a persistent, chronological event listing where upcoming activities do not get buried under active Messenger chats or disappearing social media feeds. | Display upcoming verified campus events in a dedicated, date-sorted list view. | F |
| F2 | S1 | "One of the main features that would be best for a single web app is a filter option for each college so events are easily tracked, plus a listing of events for the whole MSU-IIT." | Students want to quickly narrow down activities relevant to their own college while keeping visibility into campus-wide events. | Provide a college filter control alongside an "All MSU-IIT" campus-wide view on the main events listing. | F |
| F3 | S1 | "A reminder notification for upcoming events, depending on which college you are in, would also be important." | Students need an immediate visual cue for imminent events in their college so they do not forget to attend after seeing an earlier post. | Display an in-app "Happening Soon" countdown banner for upcoming events, filterable by the student's college. | F |
| F4 | S1 | "In almost all cases, students decide whether or not to go to an event based on their friends or how many people will attend... So a count of how many people will attend the program or event would be most beneficial in deciding whether or not I will join." | Students rely on visible peer turnout and crowd energy when deciding whether to attend a campus activity. | Let signed-in students mark "Going" or "Not Going" on an event and show the live total "Going" count on every event card and detail page. | F |
| F5 | O1 | "It depends on whether the platform is established and can be trusted... Trust is a really big factor: good quality events make students trust the officers to lead great events, which motivates them to attend future events." | Students and officers need proof that listed organizations are legitimate and active, backed by a visible record of past events. | Provide verified organization profile pages showing each group's mission, recruitment info, faculty adviser name, and past event history. | F |
| F6 | O1 | "Our resources are very limited; we cannot impose liabilities, unlike the college student council." Officers already create pubmats and share details on Facebook/Messenger, so adoption depends on low extra workload. | Cash-strapped student organizations need a fast, low-effort way to publish events by reusing their existing publicity materials and specifying who can join. | Keep event posting to a single short form that reuses existing pubmat images (URL or upload), title, date/time, venue text, category/interest tags, target audience/exclusivity (Open to All vs. College/Org-only, optional slot cap), and links. | Q |
| F7 | C1, C2 | Officers currently find out about other orgs' schedules only through separate manual venue bookings (C1) or busy group chats where announcements get buried (C2), causing officers to miss conflicting event dates and risk low turnouts. | Councils and org officers need a shared campus view of scheduled event dates before finalizing plans so they can spot date overlaps early without building a room-reservation system. | Display the date, time, and venue on every listed event and show a lightweight warning if another event is already posted on the same date. | F |
| F8 | C1 | "Teasers and postings for big events, with themes and dates all on social media. Word of mouth is also important." Major campus and college events need higher visibility than routine announcements.&nbsp; | Student councils need a dedicated way to spotlight flagship events (such as Palakasan or College Weeks) with themes and teasers above regular daily posts.&nbsp; | Provide a pinned "Featured / Flagship Events" section at the top of the events page highlighting major council events with theme tags, teasers, and dates.&nbsp; | F |
| F9 | C1 | "Based on last year, the sign-out requirement serves as the evaluation" for large campus-wide activities. | Event organizers need a lightweight digital way to collect attendee feedback after an event ends to evaluate turnout quality and improve future events. | Enable a post-event feedback form on completed events where attendees can submit ratings/comments and organizing officers can review responses. | F |
| F10 | C2 | "Posting announcements on social media is more effective in reaching students outside our college compared to just sharing them in group chats. Group chats usually reach only a specific group of students." | Organizers need cross-college visibility in one public platform while still making it effortless to share event links back to Messenger and Facebook. | Make public events browsable across all colleges and include a one-click "Copy Shareable Link" button on every event page for sharing to Messenger and Facebook. | F |
| F11 | C2 | "Pubmats... mostly focus on the event itself and do not always show the effort and preparation behind it... such as the planning, coordination, and hard work of the committees involved." | Non-publicity officers and organizing committees need visible credit for the behind-the-scenes planning and coordination required to run an event. | Include an "Organizing Committees" field when creating or editing an event and display those credited committees on the event detail page. | F |
| F12 | A1 | Formal interviews and access to official OSDS accreditation or activity permit workflows require a formal request letter to the OSDS Director and a mandatory Data Privacy and Ethics plan even at the proposal stage, which exceeds our 8–10 week semester timeline. | The prototype must minimize personal data collection and comply with campus privacy expectations without relying on official university databases or OSDS permit systems this semester. | Restrict accounts to @g.msuiit.edu.ph emails using minimal profile data (preset display names, no sensitive personal records) and operate independently of official My.IIT/OSDS systems via manual officer verification. | C |
| F13 | S1 | Relies on phone messaging and social media feeds daily and wants a single web app they can "actually bookmark and use regularly" without app-download friction. | Students need immediate access to event schedules from both mobile and desktop web browsers without installing a native app. | Deliver the platform as a mobile-responsive web application accessible directly via standard mobile and desktop browsers. | Q |
| F14 | O1 | Student organizations operate with "very limited" budgets and resources and cannot afford paid tools or hosting fees. | Both student organizations and our student development team need the platform to run without paid subscriptions or commercial infrastructure. | Host and run the web application and database entirely on free-tier/local infrastructure at zero cost to student organizations and students. | C |

Assumption log

\[List things the team believes but has not confirmed. See Week 3, slide 19.\]

| ID | Assumption | Risk if wrong (High/Medium/Low) | How we will check it |
| :---- | :---- | :---- | :---- |
| A1 | Students will regularly open CATS App and use the "Going" button even while event announcements continue to circulate on Facebook and Messenger. | High | Run task-based usability testing and a backlog walkthrough with MSU-IIT students across multiple colleges during Sprint 2\. |
| A2 | Organization and council officers will spend 2–3 minutes posting events on CATS App alongside their existing Facebook posting routine. | High | Time at least 3 org/council officers creating an event using an existing pubmat during Sprint 2 usability testing. |
| A3 | Restricting sign-ups to @g.msuiit.edu.ph emails and manually verifying initial officer accounts is sufficient to prevent spam or fake org listings during this semester's prototype. | Medium | Review the officer verification flow during our stakeholder walkthrough and test unauthorized/invalid sign-up edge cases in Sprint 1\. |
| A4 | Free-tier cloud hosting and lightweight storage will handle concurrent student browsing and image uploads smoothly during testing and final defense. | Low | Deploy a working build in Sprint 1 and test page load times and form submissions on both mobile data and campus Wi-Fi. |
| A5 | Adding category/interest tags and audience eligibility labels (Open to All vs. College/ Org \-only) will help students find relevant events faster than filtering by college alone | Medium | Observe whether student testers use category tags and eligibility badges when searching for events during Sprint 2 usability testing. |

## 3\. User Stories

\[Write 10 to 15 stories. Every story cites at least one finding ID. Mark the INVEST check Yes only after the team has reviewed the story. See Week 4, slides 14–17.\]

| ID | User story | Source finding(s) | Epic | INVEST check |
| :---- | :---- | :---- | :---- | :---- |
| US-01 | As an MSU-IIT student, I want to sign up and log in using my @g.msuiit.edu.ph email address with a preset display name, so that I can interact with campus events without exposing extra personal details. | F12 | Account & Organization Onboarding | Yes |
| US-02 | As an accredited student organization officer or student council officer, I want to create and edit my council/organization’s profile with our mission, recruitment details, faculty adviser name, and past events, so that students can verify our legitimacy and see our track record. | F5 | Account & Organization Onboarding | Yes |
| US-03 | As an accredited student organization officer or student council officer, I want to publish an event using a short form with a title, pubmat image, date/time, venue text, category tags, target audience (open to all or specific college/org), optional slot cap, and organizing committees, so that I can publish an event in under 3 minutes using our existing pubmat. | F6, F10, F11 | Event Publishing & Schedule Coordination&nbsp; | Yes |
| US-04 | As a student council officer, I want to mark a major campus-wide or college-wide event as “Featured” with a theme tag and teaser, so that Flagship activities like Palakasan or College weeks stand out above routine announcements. | F8 | Event Publishing & Schedule Coordination&nbsp; | Yes |
| US-05 | As an accredited student organization officer or student council officer, I want to see a warning when I select an event date that already has other posted campus events, so that I can spot date overlaps early without needing a room-booking system. | F7 | Event Publishing & Schedule Coordination | Yes |
| US-06 | As an MSU-IIT student or officer, I want to view upcoming verified events in a single date-sorted list showing each event's date, time, venue, category tags, and eligibility, so that announcements do not get buried under Messenger group chats or fast-refreshing social feeds. | F1, F7 | Campus Event & Organization Discovery | Yes |
| US-07 | As an MSU-IIT student, I want to filter upcoming events by college, "All MSU-IIT", or interest category, so that I can quickly find activities relevant to my degree program and interests. | F2 | Campus Event & Organization Discovery | Yes |
| US-08 | As an MSU-IIT student, I want to see a "Happening Soon" countdown banner for imminent events in my college, so that I am reminded to attend before an event starts. | F3 | Campus Event & Organization Discovery | Yes |
| US-09 | As an MSU-IIT student, I want to browse and search verified student organization profiles, so that I can learn what each group does and how to join. | F5 | Campus Event & Organization Discovery | Yes |
| US-10 | As an MSU-IIT student, I want to mark "Going" or "Not Going" on an event and see the live total "Going" count, so that I can gauge expected crowd turnout and decide whether to attend. | F4 | Event Turnout, Sharing & Feedback | Yes |
| US-11 | As an accredited student organization officer or student council officer, I want to copy a direct shareable link for any published event with one click, so that I can easily share the event page into Messenger group chats and Facebook posts. | F10 | Event Turnout, Sharing & Feedback | Yes |
| US-12 | As an MSU-IIT student, I want to submit a rating and comment on an event after it finishes, so that I can share feedback with the organizing team. | F9 | Event Turnout, Sharing & Feedback | Yes |
| US-13 | As a student council officer or accredited student organization officer, I want to view the post-event feedback submitted for my organization or council's completed events, so that we can evaluate student engagement alongside our traditional sign-out sheets. | F9 | Event Turnout, Sharing & Feedback | Yes |
| US-14 | As an MSU-IIT student, I want to customize my personal profile picture, username, and bio, so that I can personalize my identity on the platform. | F12 | Out-of-Scope Enhancements (Won't) | Yes |
| US-15 | As an MSU-IIT student, I want to send direct messages to organization officers inside the app, so that I can ask questions about events without switching to Messenger. | F1, F14 | Out-of-Scope Enhancements (Won't) | Yes |

Epics and how we split them

\[List each epic and the stories it was split into. Name the splitting approach: by workflow step, by business rule, by data type, or happy path first. See Week 4, slide 18.\]

| Epic | Split into | How we split it |
| :---- | :---- | :---- |
| Account & Organization Onboarding | US-01, US-02 | By workflow step and role: Separated student account authentication (US-01) from officer organization profile creation (US-02) so students can sign in immediately in Sprint 1 while full org profiles follow in Sprint 2\. |
| Event Publishing & Schedule Coordination | US-03, US-04, US-05 | Happy path first and by business rule: Started with the core single-form event creation (US-03) for Sprint 1, then separated flagship event featuring (US-04) and same-date overlap warnings (US-05) as independent Sprint 2 rules. |
| Campus Event & Organization Discovery | US-06, US-07, US-08, US-09 | Happy path first and by data type: Built the core date-sorted event feed first (US-06), then separated college/category filtering (US-07), countdown banners (US-08), and organization directory search (US-09) into small, testable increments. |
| Event Turnout, Sharing & Feedback | US-10, US-11, US-12, US-13 | By workflow step: Separated pre-event RSVP counts (US-10) and link sharing (US-11) from post-event student feedback submission (US-12) and officer feedback review (US-13). |

Stories we rewrote

\[Give at least two examples of a story the team rewrote or split, and why. See Week 4, slide 17.\]

1. Before: As an organization officer, I want to create my org profile, post events, check date conflicts, and read student feedback in one dashboard. After: Split into US-02 (create/edit org profile), US-03 (publish event), US-05 (same-date overlap warning), and US-13 (view post-event feedback). Reason: Missing Small and Independent. Bundling four separate workflows into one story made it too large for a single sprint and prevented prioritizing core posting ahead of post-event feedback.  
2. Before: As a user, I want the database to load and filter all campus events quickly so I can see what is happening. After: Split and rewritten into US-06 (As an MSU-IIT student, I want to view upcoming verified events in a single date-sorted list...) and US-07 (As an MSU-IIT student, I want to filter upcoming events by college, "All MSU-IIT", or interest category...). Reason: Missing Negotiable, Valuable, and Testable. Used generic "user", prescribed technical database behavior instead of user value, used the weak word "quickly", and combined two actions ("load and filter").

## 4\. Acceptance Criteria

\[Write at least 3 specific, testable criteria for every story. Mark unhappy paths with (unhappy). For Must-have stories, also write at least 2 Given–When–Then scenarios: one normal case and one unhappy path. Avoid weak words (Week 4, slide 12). See Week 4, slides 20–21.\]

### US-01: Sign up and log in

Acceptance criteria:

- [ ] Students can sign up using their `@g.msuiit.edu.ph` email address.  
- [ ] The system assigns a preset display name to the student's account.  
- [ ] Registered students can log in using their MSU-IIT email account.  
- [ ] The system rejects registration using an email address outside the MSU-IIT email domain. (unhappy)  
- [ ] If authentication fails, the system displays an error message and allows the student to try again. (unhappy)

Scenario 1: Successful registration

```gherkin
Given a student has a valid @g.msuiit.edu.ph email account
When the student successfully completes the sign-up process
Then the system creates an account with a preset display name
```

&nbsp;

Scenario 2: Invalid email domain

```gherkin
Given a student is on the sign-up page
When the student attempts to register using a @gmail.com email address
Then the system rejects the registration
And displays a message requiring an MSU-IIT email address
```

&nbsp;

### US-02: Create and Edit Organization Profile

Acceptance criteria:

- [ ] A verified officer can log in using the organization's official `@g.msuiit.edu.ph` email account, separate from their personal student account.  
- [ ] A verified officer can add and update the organization's name, logo, description, and mission.  
- [ ] The organization profile displays its upcoming and past events.  
- [ ] Saved changes are reflected on the organization profile visible to students.  
- [ ] If a required field is left blank, the system displays an error message and does not save the changes. (unhappy)

Scenario 1: Update organization profile

```gherkin
Given an officer has an existing organization profile
When the officer updates the organization's description and saves it
Then the updated description is displayed on the organization profile
```

&nbsp;

Scenario 2: Incomplete profile creation

```gherkin
Given an officer is editing the organization profile
When the officer leaves the organization name blank and clicks Save
Then the system displays a message indicating the missing field
And the changes are not saved
```

&nbsp;

### US-03: Publish an Event

Acceptance criteria:

- [ ] Officers can create event posts containing a title, pubmat image, date, time, and venue.  
- [ ] Officers can select predefined category and audience tags, set an optional participant limit, and list the organizing committees.  
- [ ] Officers can attach existing publicity materials as images.  
- [ ] Published posts appear on the event feed showing the organization's name (and on the organization's profile once US-02 is implemented).  
- [ ] If required event details are missing, the system identifies the missing fields and prevents publication. (unhappy)  
- [ ] If an unsupported image file format is uploaded, the system displays an error and rejects the image. (unhappy)

Scenario 1: Successful event publication

```gherkin
Given an officer is logged in using the organization account
When the officer publishes a post with the required event details
Then the post appears on the event feed and the organization's profile
```

&nbsp;

Scenario 2: Incomplete event details

```gherkin
Given an officer is creating an event post
When the officer attempts to publish it without specifying the event date
Then the system displays a message indicating the missing date
And the post is not published
```

&nbsp;

### US-04: Feature Major Events

Acceptance criteria:

- [ ] Student council officers can mark their major event posts as Featured.  
- [ ] Officers can include a theme tag and teaser for featured events.  
- [ ] Featured events appear in a dedicated section above the regular event feed.  
- [ ] Selecting a featured event opens its corresponding event post.  
- [ ] If an error occurs while featuring an event, the system retains the post in the regular event feed and displays an error message. (unhappy)

Scenario 1: Feature an event

```gherkin
Given a student council officer has published a Palakasan event post
When the officer marks the event as Featured
Then the event appears in the Featured Events section
```

&nbsp;

Scenario 2: Unsuccessful event featuring

```gherkin
Given a council officer is marking an event as Featured
When the system fails to save the changes
Then the system displays an error message
And the event remains in the regular event feed
```

&nbsp;

### US-05: Event Schedule Overlap Warning

Acceptance criteria:

- [ ] The system checks existing published events when an officer selects a date for an event post.  
- [ ] If another event is scheduled on the same date, the system displays a warning. (unhappy)  
- [ ] The warning displays the title, date, and time of the existing event.  
- [ ] Officers can proceed with the selected date or choose another date.  
- [ ] The warning is updated whenever the officer changes the event date.

Scenario 1: No overlapping events

```gherkin
Given there are no published events scheduled for December 5
When an officer selects December 5 as the event date
Then no schedule overlap warning is displayed
```

&nbsp;

Scenario 2: Overlapping event dates

```gherkin
Given an existing event is scheduled for December 5
When an officer selects December 5 for another event
Then the system displays a warning containing the existing event's details
And allows the officer to proceed or select another date
```

&nbsp;

### US-06: View Upcoming Events

Acceptance criteria:

- [ ] Students and organizations can browse upcoming event posts from verified organizations and student councils through a centralized event feed.  
- [ ] Event posts are arranged according to their event dates, with the nearest upcoming event displayed first.  
- [ ] Each post displays the publishing organization, caption, images, date, time, venue, category, and target audience.  
- [ ] Students and organizations can open the publishing organization's profile directly from its event post.  
- [ ] Completed events are excluded from the upcoming event feed but remain on their respective organization profiles.  
- [ ] If there are no upcoming events, the system displays "No upcoming events." (unhappy)

Scenario 1: Browse upcoming events

```gherkin
Given two organizations have published events scheduled for December 3 and December 7
When a student opens the event feed
Then the December 3 event appears before the December 7 event
```

&nbsp;

Scenario 2: No upcoming events

```gherkin
Given there are no upcoming published events
When a student opens the event feed
Then the system displays "No upcoming events"
```

&nbsp;

### US-07: Filter Upcoming Events

Acceptance criteria:

- [ ] Students can filter event posts by college or predefined event category.  
- [ ] Selecting a filter displays only event posts that match the selected option.  
- [ ] Students can select "All MSU-IIT" to view upcoming events campus-wide across every college.  
- [ ] Students can clear their selected filters to return to the default event feed.  
- [ ] If no event posts match the selected filters, the system displays "No matching events found." (unhappy)

Scenario 1: Filter events by college

```gherkin
Given the event feed contains upcoming events from CCS and COE
When a student selects CCS from the college filter
Then only events associated with CCS are displayed
```

&nbsp;

Scenario 2: No matching events

```gherkin
Given there are no upcoming events associated with CCS
When a student selects CCS from the college filter
Then the system displays "No matching events found"
```

&nbsp;

### US-08: View Event Countdown

Acceptance criteria:

- [ ] Upcoming events within 24 hours of the event's scheduled start time display a "Happening Soon" countdown banner.  
- [ ] The countdown displays the remaining time before the event starts.  
- [ ] The remaining time updates as the event approaches.  
- [ ] Students can view countdown banners for upcoming events in their college.  
- [ ] Selecting a countdown banner opens the corresponding event post.  
- [ ] If an event's scheduled start time has passed, its countdown banner is no longer displayed. (unhappy)

Scenario 1: View an event countdown

```gherkin
Given an event in the student's college is scheduled to start in two hours
When the student opens the event feed
Then the system displays a countdown showing the remaining time before the event starts
```

&nbsp;

Scenario 2: Event has already started

```gherkin
Given an event previously displayed in the Happening Soon section has reached its start time
When the countdown reaches zero
Then the system removes the countdown banner for that event
```

&nbsp;

### US-09: Browse and Search Organizations

Acceptance criteria:

- [ ] Students can browse a list of verified campus organizations.  
- [ ] Each organization in the list displays its name and profile picture.  
- [ ] Students can search for organizations by entering their full or partial names.  
- [ ] Selecting an organization opens its profile, where students can view its information and published posts.  
- [ ] If no organization matches the search, the system displays "No organizations found." (unhappy)

Scenario 1: Search for an organization

```gherkin
Given Tesseract has an existing organization profile
When a student searches for "Tesseract"
Then the organization appears in the search results
```

&nbsp;

Scenario 2: No search results

```gherkin
Given no organization matches the entered search term
When a student performs a search
Then the system displays "No organizations found"
```

&nbsp;

### US-10: Indicate Event Attendance (Going / Not Going)

Acceptance criteria:

- [ ] Students can select "Going" or "Not Going" directly on an upcoming event post.  
- [ ] Each student can have only one attendance response per event.  
- [ ] Students can change their selected response.  
- [ ] The total Going count is displayed on the event post.  
- [ ] The Going count updates whenever a student submits or changes their response.  
- [ ] Repeatedly selecting "Going" does not increase the count more than once for the same student. (unhappy)  
- [ ] If a response fails to save, the system retains the student's previous response and displays an error message. (unhappy)

Scenario 1: Indicate attendance

```gherkin
Given an event post has 10 students marked as Going
And the student has not submitted a response
When the student selects Going
Then the Going count increases to 11
```

&nbsp;

Scenario 2: Change attendance response

```gherkin
Given an event post has 11 students marked as Going
And the student is one of them
When the student changes their response to Not Going
Then the Going count decreases to 10
```

&nbsp;

Scenario 3: Repeated attendance response

```gherkin
Given an event post has 11 students marked as Going
And the student has already selected Going
When the student selects Going again
Then the Going count remains at 11
```

&nbsp;

### US-11: Share an Event

Acceptance criteria:

- [ ] Each published event post has a unique shareable link.  
- [ ] Organization officers can copy the link directly from the event post with one click.  
- [ ] The system displays a confirmation message when the link is successfully copied.  
- [ ] Opening the shared link directs the user to the corresponding event post, subject to its access rules.  
- [ ] If copying the link fails, the system displays an error message and allows the officer to try again. (unhappy)  
- [ ] If the shared link points to an unavailable event post, the system displays "Event unavailable." (unhappy)

Scenario 1: Copy an event link

```gherkin
Given an organization officer has a published event post
When the officer selects Copy Link
Then the event post's link is copied to the clipboard
And the system displays a confirmation message
```

&nbsp;

Scenario 2: Unsuccessful link copying

```gherkin
Given an officer is viewing a published event post
When the system fails to copy the event link
Then the system displays an error message
And allows the officer to try again
```

&nbsp;

### US-12: Submit Post-Event Feedback

Acceptance criteria:

- [ ] Students can access the feedback form directly from a completed event post.  
- [ ] The feedback form allows students to provide a rating and a written comment.  
- [ ] Submitted feedback is saved under the corresponding event.  
- [ ] The system displays a confirmation message after feedback is successfully submitted.  
- [ ] If a required feedback field is left blank, the system identifies the missing field and prevents submission. (unhappy)  
- [ ] If the feedback fails to submit, the system retains the student's input and allows them to try again. (unhappy)

Scenario 1: Submit event feedback

```gherkin
Given a student is viewing a completed event post
When the student submits a valid rating and comment through the feedback form
Then the feedback is saved under the corresponding event
And the system displays a confirmation message
```

&nbsp;

Scenario 2: Unsuccessful feedback submission

```gherkin
Given a student has completed the event feedback form
When the system fails to save the feedback
Then the system displays an error message
And retains the entered feedback
And allows the student to try again
```

&nbsp;

### US-13: View Post-Event Feedback

Acceptance criteria:

- [ ] Assigned student officers can access feedback submitted for their council's completed events.  
- [ ] Officers can select which completed event's feedback to view.  
- [ ] The system displays the ratings and comments submitted for the selected event.  
- [ ] The system displays the total number of feedback responses received for the event.  
- [ ] If no feedback has been submitted for the selected event, the system displays "No feedback submitted." (unhappy)

Scenario 1: View submitted feedback

```gherkin
Given a completed event has five submitted feedback responses
When the officer opens the event's feedback section
Then the system displays the five submitted feedback responses
```

&nbsp;

Scenario 2: No submitted feedback

```gherkin
Given a completed event has no submitted feedback
When the officer opens the event's feedback section
Then the system displays "No feedback submitted"
```

&nbsp;

### US-14: Customize Personal Profile (Won't-have)

*These acceptance criteria are for future development and are not included in the current project scope.*&nbsp;

Acceptance criteria:

- [ ] Students can change their personal profile picture, username, and bio.  
- [ ] Students can save changes to their personal profiles.  
- [ ] Saved changes are reflected on the student's profile.  
- [ ] If an unsupported image file format is uploaded, the system displays an error message and retains the existing profile picture. (unhappy)

### US-15: Direct Messaging (Won't-have)

*These acceptance criteria are for future development and are not included in the current project scope.*&nbsp;

Acceptance criteria:

- [ ] Students can send direct messages to organization accounts.  
- [ ] Organization officers can view and reply to received messages.  
- [ ] Students and organization officers can view their conversation history.  
- [ ] If the message field is empty, the system prevents the message from being sent. (unhappy)  
- [ ] If a message fails to send, the system displays an error and allows the user to retry. (unhappy)

&nbsp;

## 5\. Quality Requirements and Constraints (EARS)

\[Write at least 3, using at least two different EARS patterns. Record who agreed to any number. See Week 4, slides 7 and 13.\]

| ID | Requirement | EARS pattern | Type | Source | Number agreed with |
| :---- | :---- | :---- | :---- | :---- | :---- |
| NFR-01 | The system shall be accessible through mobile and desktop web browsers without requiring an application installation. | Ubiquitous | Quality&nbsp; | F13 | N/A&nbsp; |
| NFR-02 | The system shall display the event list, organization directory, and main forms on mobile and desktop screens without horizontal page scrolling.&nbsp; | Ubiquitous | Quality | F13 | N/A&nbsp; |
| NFR-03 | When an officer creates an event, the system shall allow the event details and existing pubmat image to be submitted through a single form. | Event-driven&nbsp; | Quality | F6 | N/A&nbsp; |
| NFR-04&nbsp; | If a user attempts to register with an email outside the `g.msuiit.edu.ph` domain, then the system shall reject the registration.&nbsp; | Unwanted behavior&nbsp; | Constraint | F12 | N/A&nbsp; |
| NFR-05&nbsp; | While an officer account is unverified, the system shall prevent the account from publishing events or managing an organization profile.&nbsp; | State-driven&nbsp; | Constraint | F12 | N/A&nbsp; |
| NFR-06&nbsp; | The system shall operate independently of official My.IIT and OSDS databases and permit systems.&nbsp; | Ubiquitous&nbsp; | Constraint | F12 | N/A&nbsp; |
| NFR-07&nbsp; | The system shall use only free-tier or local infrastructure for application hosting and data storage without requiring paid subscriptions from students or organizations.&nbsp; | Ubiquitous&nbsp; | Constraint | F14 | N/A&nbsp; |
| NFR-08&nbsp; | The system shall use preset display names and shall not require sensitive personal records during registration.&nbsp; | Ubiquitous&nbsp; | Constraint | F12 | N/A&nbsp; |

## 6\. Use Case

### Use-case diagram

\[Show the system boundary, the actors, and the main use cases. See Week 4, slide 23.\]

![Use-case diagram](backlog-images/use-case-diagram.png)

&nbsp;

### UC-01: Publish Campus Event

\[Choose the workflow with the most steps or error paths. See Week 4, slide 24.\]

| Field | Description |
| :---- | :---- |
| Primary actor | Accredited Student Organization Officer (or Student Council Officer) |
| Precondition | The officer is logged in with a manually verified @g.msuiit.edu.ph officer account and an assigned organization name (full profile editing follows in US-02). |
| Main success scenario | 1\. The officer opens the **Create Event** form from their organization dashboard.<br>2\. The officer enters the event title, date, start/end time, venue text, category tags, target audience eligibility (Open to All MSU-IIT or specific college/org), optional participant slot cap, and organizing committees.<br>3\. The officer attaches an existing pubmat image (JPG/PNG upload or valid image URL).<br>4\. If logged in as a Student Council Officer, the officer optionally marks the event as **Featured** and enters a flagship theme tag and teaser.<br>5\. The system checks whether any other published events already exist on the selected date and displays the event details for review.<br>6\. The officer clicks **Publish Event**.<br>7\. The system validates all required inputs, saves the event record, and displays the published event on the main date-sorted event list and the organization's profile page. |
| Extensions | **3a. Unsupported image format or oversized file:** The officer uploads a non-image file (e.g., PDF) or an image larger than 5 MB. The system rejects the file, displays `"Upload a JPG or PNG image under 5 MB"`, and keeps the rest of the form inputs intact.<br>**5a. Same-date event overlap detected:** One or more campus events are already scheduled on the chosen date. The system displays a non-blocking warning listing the existing events on that date so the officer can either change the date or confirm publishing anyway.<br>**7a. Missing required fields:** The officer submits the form without a title, date/time, venue, or target audience. The system blocks submission, highlights the missing fields, and displays `"Please complete all required event details."`<br>**7b. Past event date entered:** The officer selects a date earlier than the current date. The system rejects the submission and displays `"Event date cannot be in the past."` |
| Postcondition | The new event is stored in the database and immediately visible to MSU-IIT students on the public events feed and the organization's profile page.&nbsp; |
| Stories covered | US-03, US-04, US-05&nbsp; |

7\. Story Map

\[Write the user's journey steps across the top and place story IDs under each step, highest priority first. Release 1 must have a story under every step. See Week 4, slide 19\. You may embed an image instead.\]

|  | 1\. Onboard & Manage Account | 2\. Publish & Coordinate Events | 3\. Discover Events & Orgs | 4\. Engage & Evaluate |
| :---- | :---- | :---- | :---- | :---- |
| **Release 1 (MVP)** | US-01: Sign up and log in (student and officer) | US-03: Publish event (officer) | US-06: View upcoming events (student and officer) | US-10: Going / Not Going count (student)&nbsp; |
| **Release 2** | US-02: Create and edit org/council profile (officer) | US-05: Same-date warning (officer) | US-07: Filter events (student), US-09: Browse organizations (student), US-08: Happening soon banner (student) | US-11: Copy share link (officer) |
| **Later** | US-13: View feedback (officer), US-12: Submit Post-Event Feedback (student) | US-04: Mark event as “featured” (student council officer) | US-15: Direct messages (student) (out-of-scope) | US-14: Customize profile (student) (out-of-scope) |

&nbsp;

&nbsp;

## 8\. The Ordered Backlog

\[List every story in one order, highest priority first, with no ties. See Week 4, slides 26–28.\]

| Rank | Story | MoSCoW | Size (S/M/L) | Value / effort quadrant | Sprint |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | US-01 Sign up and log in (student and officer) | Must | M | Big bet | Sprint 1 |
| 2 | US-03 Publish event (officer) | Must | M | Big bet | Sprint 1 |
| 3 | US-06 View upcoming events (student and officer) | Must | S | Quick win | Sprint 1 |
| 4 | US-10 Going / Not Going count (student) | Must | S | Quick win | Sprint 2 |
| 5 | US-07 Filter events (student) | Should | S | Quick win | Sprint 2 |
| 6 | US-05 Same-date warning (officer) | Should | S | Quick win | Sprint 2 |
| 7 | US-02 Create and edit org/council profile (officer) | Should | M | Big bet | Sprint 2 |
| 8 | US-09 Browse organizations (student) | Should | M | Big bet | Sprint 2 |
| 9 | US-08 Happening Soon banner (student) | Should | S | Quick win | Sprint 2 |
| 10 | US-11 Copy share link (officer) | Should | S | Filler | Sprint 2 |
| 11 | US-04 Mark event as "Featured" (student council officer) | Could | S | Filler | Later |
| 12 | US-12 Post-event rating and comment (student) | Could | M | Big bet | Later |
| 13 | US-13 View feedback (officer) | Could | M | Big bet | Later |
| 14 | US-14 Customize profile (student) (out-of-scope) | Won't | S | Filler | Not this time |
| 15 | US-15 Direct messages (student) (out-of-scope) | Won't | L | Time sink | Not this time |

How we ordered it

US-01 and US-03 come first because nothing else works without accounts and events: students can't browse or RSVP until officers can publish.&nbsp;

US-06 and US-10 follow because they cover the main needs we heard (F1 and F4), which are seeing events without them getting buried and seeing how many people are going.&nbsp;

The Should stories (filtering events, creating and editing organization profiles, same-date warning, link sharing) improve the experience but depend on the core flow.&nbsp;

We placed US-02 after US-03 to reduce risk, since officers can be verified manually in Sprint 1 while the full profile page can be built later.&nbsp;

US-14 and US-15 are Won't because they are not tied to a core finding. US-15 is also large (L): in-app messaging would take a lot of development time that we need for the core event workflow, and officers can already be reached through Messenger (F6, F10).

### Capacity check

| Question | Answer |
| :---- | :---- |
| How many Must-have stories, and their total size? | 4 Must-have stories: US-01 (M), US-03(M), US-06 (S), US-10 (S). Totalling to two M and two S sizes respectively |
| Do the Must-haves fit in about 60% of our time for two sprints? | Yes. Our 4 Must-have stories (2 M \+ 2 S) take roughly 50–60% of our combined two-sprint capacity. Because we are starting implementation late in Sprint 1, Sprint 1 focuses on the core create-and-view event skeleton (US-01, US-03, US-06), while US-10 and our top Should-have features carry into Sprint 2 before the Dec 9 feature freeze. |
| Do the Release 1 stories form one complete path through the core workflow? | Yes |
| Are all L-sized Must-have stories split? | We do not have any L-sized must-haves as we have determined the stories to be able to  fit within a sprint hence all of them being S or M sizes (except for US-15 which is out-of-scope) |

## 9\. Definition of Done

\[List the conditions every story must meet before it counts as done, starting in Sprint 1\. See Week 4, slide 22.\]

- [ ] The story passes all acceptance criteria, including each unhappy path and Given–When–Then scenario.  
- [ ] The feature works on both a mobile and a desktop browser with no horizontal scrolling (NFR-01, NFR-02).  
- [ ] At least one other team member has reviewed the code, and it is merged into the main branch with no known blocking bugs.  
- [ ] The feature is deployed to our free-tier hosting and works there, not only on a local machine (NFR-07).  
- [ ] The feature collects no personal data beyond the @g.msuiit.edu.ph email and preset display name (NFR-04, NFR-08).  
- [ ] The team has demoed the story to the group and confirmed it satisfies the "so that" part of the user story.

&nbsp;

## 10\. Traceability Table

\[One row per Must-have story. See Week 4, slide 30\. You will add test case IDs in Week 9.\]

| Story | Problem or goal it addresses | Source finding(s) | Test cases (Week 9\) |
| :---- | :---- | :---- | :---- |
| US-01 | Students and officers can access the platform with minimal personal data and no outside accounts&nbsp; | F12&nbsp; |  |
| US-03 | Officers can publish events quickly by reusing their existing pubmats, so listings exist at all&nbsp; | F6, F10, F11&nbsp; |  |
| US-06 | Events stop getting buried in group chats and feeds, because students see them in one date-sorted list&nbsp; | F1, F7&nbsp; |  |
| US-10 | Students can see how many people are going and use it to decide whether to attend&nbsp; | F4&nbsp; |  |

Gaps found: None. Every Must-have story addresses a core goal from our problem statement and traces to verified stakeholder findings (F1, F4, F6, F7, F10, F11, F12), while out-of-scope stories (US-14, US-15) are retained in the backlog as Won't.

## 11\. Validation

### Team review

\[Record at least two problems the team found using INVEST, the quality checklist on Week 4, slide 11, and the common mistakes on slide 32.\]

| Problem found | Story or requirement | How we fixed it |
| :---- | :---- | :---- |
| **Copy-paste error.** The acceptance-criteria heading for US-10 reads "Browse and Search Organizations", which is US-09's title. A tester could not tell which story the criteria belong to.&nbsp; | US-10&nbsp; | Renamed the heading to "US-10: Indicate Event Attendance (Going / Not Going)".&nbsp; |
| **Weak word and missing definition (Testable).** US-08 uses "within the reminder period" but never defines it, so two testers could pass or fail the same banner.&nbsp; | US-08 | Defined the period: events starting within 24 hours show the banner. Changed the criteria and Scenario 1 to "starts within 24 hours".&nbsp; |
| **Not Independent.** UC-01 requires a created organization profile (US-02, Sprint 2), and US-03 says posts appear on the organization's profile. But US-03 is a Sprint 1 story, so Sprint 1 cannot be completed as written.&nbsp; | UC-01, US-03&nbsp; | Changed the Sprint 1 precondition to "officer account manually verified; a basic profile (organization name only) is created at verification". The full profile (mission, adviser, logo, past events) stays in US-02. US-03 criteria say the post shows the organization name in Sprint 1\.&nbsp; |
| **Vague "so that" and too large (Small, Testable).** US-03 ends with "with minimal effort", which has no measure, and the story packs about nine fields into one form.&nbsp; | US-03&nbsp; | Rewrote the ending as "...so that I can publish an event in under 3 minutes using our existing pubmat", which matches assumption A2. Kept it as one M-sized story because the single short form is the requirement (F6, NFR-03).&nbsp; |
| **Role mismatch (Valuable, Negotiable).** US-06 is written for "an MSU-IIT student", but its criteria say "Students and organizations" and the backlog says "(student and officer)".&nbsp; | US-06&nbsp; | Rewrote the story as "As an MSU-IIT student or officer...", so the role matches the criteria and the backlog.&nbsp; |
| **Story map gap.** US-12 (post-event rating) is ranked 12 in the backlog but does not appear in the story map.&nbsp; | US-12 (Section 7\)&nbsp; | Added US-12 to the "Later" row under the feedback step.&nbsp; |
| **Contradictory capacity answer.** The capacity check says the Must-haves do not fit in 60% of the time, but its own reason shows they use less than 50%.&nbsp; | Section 8, capacity check&nbsp; | Changed the answer to "Yes" and clarified that our four Must-have stories (2 M \+ 2 S) take roughly 50–60% of our combined two-sprint capacity, with US-01, US-03, and US-06 in Sprint 1 and US-10 in Sprint 2\.&nbsp; |

&nbsp;

Stakeholder walk-through

\[Show the story map and the top of the backlog to at least one stakeholder you interviewed. See Week 4, slide 31.\]

| Stakeholder | Date | What they said | What we changed |
| :---- | :---- | :---- | :---- |
| S1, MSU-IIT Student&nbsp; | 2026-11-29 | The Release 1 list is enough for the app to do its intended job, and they would use every part of it, especially the Going count, since it helps them decide whether to join. They would open CATS App even if announcements stay on Messenger, because Messenger posts get buried. At first they would still check Messenger more often, but they would use CATS App more as more events are posted. They asked to move **Happening Soon** and **post-event feedback** earlier. The in-app Happening Soon banner is enough for them, with no email needed. Leaving out profile editing and direct messages doesn't bother them. They wanted to see **who** is going, not just the count, mainly to see which friends are attending.&nbsp; | Promoted US-08 ("Happening Soon" countdown banner) from Could (Later) to Should (Sprint 2 / Release 2\) since it requires minimal date-check logic and satisfies S1's top reminder request without adding email notifications. Kept US-12 / US-13 (post-event feedback) in Could (Later) to protect our Dec 9 feature freeze, and deferred displaying individual attendee names (US-10 stays count-only) to respect our 15-story backlog cap and student privacy minimization (F12, NFR-08). |

## 12\. Open Questions for Sprint 1

1. **Officer verification:** US-02 assumes officers log in with their organization's official @g.msuiit.edu.ph account. Do all organizations have one? If not, can an officer's personal account be manually flagged as an officer account instead? Who on the team approves each officer? (US-02, A3)&nbsp;  
2. **Reminders:** Is an in-app "Happening Soon" banner enough for students, or do we need email notifications to meet the reminder need in F3? (US-08)  
3. **Free hosting and uploads:** Can the free tier handle pubmat image uploads and concurrent browsing on campus Wi-Fi and mobile data, or should officers paste image URLs instead? (A4, F14)  
4. **Same-date warning:** The warning does not block publishing, as decided in US-05 and UC-01. Should it compare only the date, or also the venue and time? We have no venue booking data, so what counts as a conflict? (US-05, F7)  
5. **Data privacy:** Which data do we store, and for how long (emails, "Going" records, feedback), given that OSDS requires a privacy plan and we are not going through formal OSDS review this semester? (F12)  
6. **Editing and cancelling events:** No story lets an officer correct or cancel a published event. Should this be added in Sprint 2 or Later? (US-03)  
7. **"Completed" event:** Is an event completed once its end time passes? US-06 (completed events leave the upcoming feed) and US-12 (feedback opens on completed events) both depend on this. (US-06, US-12)

## 13\. Member Contribution Record

\[Record actual contributions, including interviews, analysis, writing stories and criteria, and reviewing.\]

Stories: US-01 to US-015

Use case: UC-01

Acceptance criteria: Acceptance criteria in US-01 to US-15

Interviews

| Member | Interviews or analysis | Stories, criteria, or use case | Review or validation |
| :---- | :---- | :---- | :---- |
| Gustilo, Emman Kristian L. | Conducted interviews (O1, C1, C2) and analyzed organization/council scheduling needs | US-09, US-07, US-08, US-11, US-12, | Reviewed user stories’ order of importance from least urgent to highest priority for the story map and  ordered backlog |
| Montilla, Eliezer L. | Conducted interviews (S1, C1, A1) and mapped findings to core goals | Traceability Table in US-01, US-03, US-06, US-10, US-13, US-14 | Conducted Team Review audit (Sec. 11\) and S1 stakeholder walk-through |
| Nuruddin, Nadzgen S. | Conducted interview (C1) and classified functional/quality/constraint needs | Acceptance criteria in US-01 to US-15 | Reviewed user stories and refined acceptance criteria to ensure clarity, consistency, and testability.&nbsp; |
| Smith, Yaseen P. | Conducted interviews (C1, A1), structured Interview Summary & Evidence Table (F1–F14, Sec. 1–2), and wrote Assumption Log (A1–A5) | US-01, US-02, US-03, US-04, US-05 | Reviewed full backlog against Week 4 guidelines and consolidated final document |

&nbsp;

## 14\. References

* Montemayor, J. J. M. (2026). CSC181 Week 3: Problem Definition, Stakeholders, and Scope \[Lecture slides\]. Mindanao State University – Iligan Institute of Technology. https\://jjmmontemayor.github.io/csc181-1s-2026/lecture/CSC181-Week3-Stakeholders-Problem-Scope-Feasibility.html  
* Montemayor, J. J. M. (2026). CSC181 Week 4: Requirements, User Stories, Use Cases, and Acceptance Criteria \[Lecture slides\]. https\://jjmmontemayor.github.io/csc181-1s-2026/lecture/CSC181-Week4-Requirements-User-Stories-Use-Cases.html  
* Team Retakers. (2026). Stakeholder Interview Log (activities/interview-log.md) and Preliminary Project Proposal (activities/project-proposal.md).

## 15\. Team AI Use Declaration

Select one option:

- [ ] No generative AI tools were used by any member in preparing this submission.  
- [x] One or more members used generative AI tools. Details are provided below.

\[If AI was used, complete the table. If not, write Not applicable.\]

| Member who used AI | Tool | Purpose and sections assisted | How output was checked or revised |
| :---- | :---- | :---- | :---- |
| Smith, Yaseen P. | Gemini | Checked formatting, clarity, and Week 4 rubric alignment (INVEST format and Markdown table structure) for Sections 1–3 | Verified every finding directly against `interview-log.md`, removed unverified scope items, and edited wording with the team |
| Nuruddin, Nadzgen S. | ChatGPT | Assisted in refining acceptance criteria, Gherkin scenarios, and use case descriptions.&nbsp; | Reviewed and revised the AI-generated suggestions based on the agreed system requirements and project scope.&nbsp; |
| Montilla, Eliezer L. | Claude | Helped draft and refine Sections 10 to 12, structured S1's walk-through responses into the table, and flagged contradictions between sections for the team to fix.&nbsp; | Compared the suggestions against the actual backlog, rewrote the walk-through from S1's real answers, and revised the wording with the team.&nbsp; |
| Gustilo, Emman Kristian L. | Claude | Synthesized information from the interviews to determine user-stories. Assisted with sorting user-stories’ importance and individual weight to ensure that the ordered backlog is planned thoroughly with each sprint.&nbsp; | Cross-checked the suggested user-story importance and weights against the interview findings, project requirements, and team's agreed priorities. Revised the backlog ordering and weighting based on the team's evaluation.&nbsp; |

&nbsp;

Main prompts or interaction summary

| Member | Main prompts or interaction Summary |
| :---- | :---- |
| Nuruddin, Nadzgen S. | Asked ChatGPT to review and refine acceptance criteria and Gherkin scenarios, identify missing or redundant criteria, and improve wording while maintaining consistency with the system requirements.&nbsp; |
| Gustilo, Emman Kristian L. | “Based on our interview findings and agreed system requirements, help us determine the importance and individual weights of each user story. Consider the users' needs, the project's scope, dependencies, and sprint planning. Explain the reasoning behind the suggested priorities and weights so the team can review and decide on the final backlog order. “ |
| Montilla, Eliezer L.&nbsp;&nbsp; | “can you summarize (What interviewee said) for Stakeholder walk-through” |
| Smith, Yaseen P. | Prompted Gemini to check our drafted Interview Summary, Evidence Table (F1–F14), and User Stories (US-01–US-15) in Sections 1–3 against the Week 4 lecture rules (INVEST criteria, requirement type sorting, and Markdown table formatting), and to verify that our scope stayed consistent with our project proposal and interview notes. |

&nbsp;

&nbsp;

We acknowledge that AI-generated suggestions are not evidence of actual stakeholder interviews, feedback, or verified user needs. Every finding in Section 2 and every walk-through in Section 11 comes from a real person we spoke to or observed. We remain responsible for the accuracy and explainability of this submission.

## 16\. Team Confirmation

We confirm that this document reflects our team's agreed-upon product backlog. All members listed below reviewed the final version, and each member will upload the same Markdown file to their personal CSC181 repository.

| Member | Reviewed final version |
| :---- | :---- |
| Gustilo, Emman Kristian L. | Yes |
| Montilla, Eliezer L. | Yes |
| Nuruddin, Nadzgen S. | Yes |
| Smith, Yaseen P. | Yes |

&nbsp;

Submission Checklist

- [x] Interviews cover at least two stakeholder groups, with sources coded and no personal information.  
- [x] The needs table has at least 8 findings, each labelled F, Q, or C.  
- [x] Assumptions are recorded separately from evidence.  
- [x] There are 10 to 15 user stories, each with a real role, a "so that", and at least one finding.  
- [x] Epics are split, and at least two rewrites are recorded.  
- [x] Every story has at least 3 acceptance criteria, including an unhappy path, with no weak words.  
- [x] Every Must-have story has at least 2 Given–When–Then scenarios.  
- [x] At least 3 quality requirements or constraints use EARS patterns.  
- [x] One use case has a diagram, a main success scenario, and at least 2 extensions.  
- [x] The story map has a Release 1 line that crosses every journey step.  
- [x] Every story has a MoSCoW label and a size, and the backlog is in one order with no ties.  
- [x] Must-haves fit in about 60% of capacity. Won't-have stories are kept, not deleted.  
- [x] A Definition of Done is included.  
- [x] The traceability table covers every Must-have story.  
- [x] The team review and the stakeholder walk-through are recorded.  
- [x] Contributions, references, and AI use are declared.  
- [x] All members reviewed the same final document.  
- [x] Each member saved the file as `activities/product-backlog.md`, with images in `activities/backlog-images/`.  
- [x] Each member committed and pushed their copy to their personal repository.  
- [ ] Each member submitted their own GitHub file link through MOLE before November 9, 2026 23:59:59.