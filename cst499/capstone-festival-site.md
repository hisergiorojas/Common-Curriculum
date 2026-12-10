# Capstone Festival Guide (prototype v2, 2026-11-23)

Companion to capstone-festival-site.html. Edit this file; Alan carries changes into the HTML.
Live page: https://profsathya.github.io/Common-Curriculum/cst499/capstone-festival-site.html
Replaced the 11 Nov version on 2026-11-23; the earlier version is in the repo history.
All students and projects are made up (the same fifteen as before).

## Decisions behind it
- 11 Nov: the audience is festival visitors, and the site gives each visitor a personal route. AI drafts each student's page ahead of time from their Interactive Poster and the student approves it. One static page, no backend; a visitor's answers stay on their device. Prototype first; Sergio gets the fine-tuning and the engineering parts.
- 20 Nov (Slack with Sergio and Utsab): a professional look with a small number of colors, the CSUMB colors. Another audience is Sathya's LinkedIn network.
- 23 Nov: one design. Sathya tried two merged pages per student, then five screens with one thing on each, then asked what the research says and chose three screens per student, each fitting the phone. The visitor collects a stamp for each student, and the stamp is the Otter logo.
- 1 Dec: menus for employers and faculty are built from tags on each student, drafted by Alan from the posters (cowork/fall-2026-courses/capstone-festival-tags-draft.md); students can ask for changes to their tags with the rest of their page by Fri 11 Dec.
- 8 Dec: the "Here as a student · Change who I am" box is gone from the last screen of each student, where it took space from the stamp and the note. On the Tour tab it is now a small button at the top, to the right of "Your tour", that reads for example "Student · Change". The screen that asks what the visitor wants to see still carries the box.
- 9 Dec: on the student screens, Back and Next moved from the wide buttons at the bottom to two small round arrow buttons at the top right, beside the word Draft (outlined arrow for Back, filled arrow for Next). On the stamp screen Next opens the next student, as before. The bottom of the screen now holds only the tab bar. Earlier lines here that say "Buttons: Back · Next" describe the old place.
- 9 Dec: swipe works on the student screens. Swiping left goes on (from the stamp screen, to the next student) and swiping right goes back. A swipe that starts inside the note box is left alone so the visitor can move the cursor.
- 9 Dec: on each student's first screen the white Cal State Monterey Bay logo moved from its own line at the top right of the blue band to just above the photo, at the photo's width (96px, 80px on short phones). The band is about 30px shorter. This replaces the 23 Nov placement described under "Who and what".
- 9 Dec: the Room and Table labels in the blue band are smaller (12.5px) and never wrap, so "Room 110" and "Table 12" sit on one line under the name. Still the placeholder Room X / Table Y until the data file carries the room plan.
- 10 Dec: every student now has a real room and table in capstone-festival-data.js, taken from the Google Doc "Capstone Festival Planning", tab "Poster - Room Plan" (draft of 9 Dec): rooms 110, 111 and 112 with 16, 10 and 16 students, two students to a table. The Room X / Table Y placeholder no longer shows. Seat numbers from the doc are not on the site. If the doc changes, the data file has to be updated again.
- 30 Nov: a tab bar (Route · Students · Passport) at the bottom of every screen, picked from four mobile design options on a design canvas. It replaces the text links that each screen used to carry at its foot (My passport · All students · Start over) and the × on the student sheet. The Passport tab shows the stamp count. The front door gains a "36 stamps to collect" panel; the student sheet's top bar reads "Your route · 1 of 4" with Draft at the right; the Next button named the next screen ("Next: what it shows", "Next: stamp your visit") until later that day, when every Next button went back to plain "Next". "Start over" now lives on the passport (Clear my answers and start over) and on the question screen (Change who I am). The passport cover keeps its original full design (otter mark above PASSPORT, "Capstone Festival · December 2026", the role), with "2 of 36 stamps. Tap a circle to open that student." under it; a slimmer side-by-side cover was tried the same day and put back. Also 30 Nov, picked from nine options on a second canvas: a who-I-am card at the end of each stop (on the stamp page it sits just above Back and Next, outside the part that scrolls, after a short phone hid it under the Visit next list) and at the end of the question screen: "Here as a faculty member" with the lens or field and the stamp count, and a "Change who I am" button. Changing goes back to the front door and clears only the role and route; stamps stay. A visitor who opened a student from the Students tab without choosing a role sees the same card as "Here as a visitor · 1 stamp · Say who you are to get a tour" with a "Choose who I am" button (added after the card seemed to be missing on a phone that had no role chosen). The question screen's old "Change who I am" text link (which cleared stamps too) is gone; clearing everything is still the link at the foot of the passport. Late on 30 Nov the first tab was renamed from Route to Tour, and the student sheet's top bar now reads "Your tour · 1 of 4"; the hash in the address bar is still #route.

## Front door (fits one phone screen)
- The Cal State Monterey Bay logo at the top left (the copy in cowork/fall-2026-courses/csumb-logo.jpg)
- Eyebrow: B.S. Computer Science
- Title: Capstone Festival
- Line: December 2026 · 15 students. Collect a stamp for each student you visit.
- Heading: I am a
  - Family member or friend
  - Hiring manager or industry guest
  - Faculty member
  - University administrator
  - Student
- Link: See all 15 students

## Second question, by visitor
- Family or friend: "Who are you here for?" Type a name, pick the student.
- Employer: "What kind of work do you hire for?" The "what the work is" tags that three or more students carry, most-used first, or "Any of these". (1 Dec: Game development, Cybersecurity and networking, Machine learning and AI, Data pipelines and dashboards, Web apps and APIs, Cloud, Mobile apps.)
- Faculty: "What would you like to see today?" The "how the work was done" tags that three or more students carry, most-used first, or "Show me a mix". (1 Dec: Worked on a team or a shared codebase, Gathered evidence before deciding, Directed AI and checked its work, Changed direction when the plan broke, Brought in another field, Built for a real partner or project.) These replaced the three fixed lenses on 1 Dec.
- Administrator: no question.
- Student: "What are you curious about?" The same "what the work is" menu as employers, or "Show me a mix".

## Who comes first
- Family: their own student, with the eyebrow "You are here for". Then one student in the same room and one in another room.
- Hiring manager and Student: students in the chosen area first, then one from another area.
- Faculty: students carrying the chosen "how" tag, spread across rooms. The question they get: the AI question for "Directed AI and checked its work", the across-domains question for "Brought in another field", the decision question for the rest.
- University administrator: one table per area, with a short program story above the first card (draft wording below).
- When the planned students run out, the next two are the nearest tables the visitor has not opened.

## The Tour tab (added 1 Dec)
- Opens "Your tour": the students the site picked for this visitor, in order, as rows like the Students list (name, project, room and table). It says how many were picked, for what (for example "Machine learning and AI"), and how many are stamped. A stamped student is marked Stamped; the student the visitor is on now is outlined and marked "You are here". Tapping a row opens that student. The who-I-am card sits under the list.
- Before the visitor says who they are: "Say who you are, and the site picks a few students for you to visit." with a "Choose who I am" button.
- If the visitor chose a role but has not answered the second question yet, Tour opens that question.

## One student, three screens
Three bars at the top fill in. Next and Back are at the bottom. A tap on the screen also moves on; a tap on the left third goes back.
1. Who and what: a Monterey Bay Blue band with the white (reversed) Cal State Monterey Bay logo at its top right, then photo space (initials until a photo is added), name, Room and Table (until the data file gives a student a room, this shows the placeholder "Room X" and "Table Y", added 24 Nov). Family see "You are here for"; everyone else sees the area of work. Below it: "What [first name] did" in plain words for family; "The project" (title and description) for everyone else. Under the description: any further "what the work is" tags as small filled labels; the first one is already the area shown above the name, so it is not repeated (1 Dec). Foot line: "Drafted by AI from [first name]'s course submissions. [First name] has not approved this page yet" while it is Draft. Source wording was broadened on 5 Dec because temporary poster drafts also draw on midterm and later work.
2. What it shows and what to ask: "What this shows about [first name]" for family, "[First name]'s claim" for everyone else. Under the claim: the student's "how the work was done" tags as small outlined labels in smaller type (1 Dec). Then "Questions you can ask [first name]": two specific questions and one that is the same on every student: "What was the hardest decision you made, and what did you give up by making it?" Everyone else gets "A question to ask [first name]" (faculty get the question for their lens).
3. "Stamp your visit": a dashed circle that says "Tap to stamp your visit". Beside it: Room and Table, and "Stamp your passport when you have visited [first name]." Tapping stamps it; tapping the stamp undoes it. Once stamped, the stamp gets smaller and a box sits beside it: "A sentence or two about [first name] (optional)", up to 300 characters, saved on the phone as the visitor types. Under it: "Stamped Dec 18. Tap the stamp to undo. Your note stays on this phone until you share your visit from Passport." (added 8 Dec, so that visitors, and students visiting each other in their room, leave a short note with each stamp). Then two buttons, "Interactive Poster" and "LinkedIn" (sample links in the prototype). Then "Visit next" with two students, one line each. Buttons: Back · Next (it opens the next student on the route), with the tab bar under them.
- University administrators get one screen before the first student: "About this capstone" (draft wording below).
- A student the visitor has stamped is not offered again: not under "Visit next", not on the Next button, and not at the start of a new route after "Start over". If everyone in the chosen area is stamped, the route starts with students from other areas.
- When the visitor opens a student they have already stamped, the stamp shows at the bottom right of that student's first screen, behind the text.
- When no one is left to suggest, the third screen says "You have seen every student."

## The data file (added 23 Nov)
- The page holds the design and the wording. The students and the areas of work are in capstone-festival-data.js, next to the page. capstone-festival-data-sample.js holds the fifteen made-up students and shows the format; it is not edited.
- Alan (Claude) edits the page and never opens capstone-festival-data.js once it holds real students. Codex writes that file and the posters folder.
- Top of the file: sample (true only for made-up students), allApproved (set to true on Sat 12 Dec, which removes every "Draft" line), areas (key and label for each area of work; since 1 Dec the same as the "what the work is" tags), tags (work and how: key and label for each tag), students (one entry each).
- Each student: id ("student-" plus the name in lowercase with hyphens), name, project, cat (an area key; since 1 Dec the first work tag), work (up to three "what the work is" tag keys), how (up to two "how the work was done" tag keys), room and table (null until rooms are assigned), plain (family wording), desc (professional wording), claim, fam (two questions), pro (one question), lens (d, x, a questions, each optional), poster (posters/<name>.html), linkedin, photo, approved. Students without a Poster Version 1 submission have `placeholder: true`; their first screen identifies the AI-generated, unreviewed page, their claim is labeled as proposed from earlier coursework, and their button says "Temporary Poster".
- What the page does with missing things: no room, the first screen shows the placeholder "Room X" and "Table Y" (the third screen and the lists show no room), and My passport groups students by area of work; no poster or no LinkedIn, that button is left out; no claim, the claim box is left out.
- Until a student is approved, their first screen starts with "Draft. [First name] has not approved this page yet." and the foot line ends "[First name] has not approved this page yet." Students have until Fri 11 Dec to ask for changes.
- The front page foot line for real students: "Each student's pages were drafted by AI from their Interactive Poster. A page marked Draft has not been approved by the student yet."

## Word limits (so each screen fits a phone without scrolling)
Measured on 23 Nov on the smallest common phone screen, 360 by 640 visible, with the real fonts. Each limit leaves some room for long words.
- What [first name] did (family, plain words): up to 45 words. Longest sample now: 36.
- Project title (everyone else): up to 10 words. Longest sample now: 11, which still fits.
- Project description (everyone else): up to 28 words. Longest sample now: 25.
- The claim: up to 22 words. Longest sample now: 24, which still fits.
- Each of the two family questions: up to 14 words. Longest sample now: 15, which still fits.
- The one question for other visitors: up to 25 words. Longest sample now: 19.
- A name longer than 18 characters is set in smaller type, so it does not take more room than a short one.
- Checked: all 15 samples, for every kind of visitor, fit without scrolling at 360x640, 390x664 (current iPhones in Safari), 412x760 and 430x752. On an iPhone SE-size screen (375x553) screens 2 and 3 scroll by up to 17 pixels.
- Why three screens: scrolling pages lose attention toward the bottom (Nielsen Norman Group eyetracking, 2018) and tap-through sequences lose people after three or four screens (Nielsen Norman Group, mobile carousels). Three screens that each fit the phone avoids both.

## Administrator story (draft wording)
Each student in this capstone built an Interactive Poster. It opens with one claim about a skill the student can show, then the work behind it, a decision they made, and an obstacle they met.
Students present at their own laptops. Each table below shows a different area of work.

## My passport
- "This is kept on your phone only. Nothing is shared unless you press the button below."
- A cover with the otter mark, the count ("2 of 42 stamps"), and one stamp per student the visitor has stamped, in the order they stamped them. With no stamps yet it says "When you stamp a student, the stamp shows here." (8 Dec: before, it listed every student grouped by room, stamped or not; Sathya asked for only the stamped ones, since the Students tab already has the full list.)
- The count only includes students who are on the page now. When the page opens, saved stamps and routes that match no current student are dropped (added 24 Nov: stamps saved for the made-up students were still being counted after the real students went in).
- Share my visit with the organizers. "Tick what to send. The two boxes at the end go only if you write in them." · [x] My 2 stamps, with the names under it (None yet when there are none) · [x] My 2 notes about students, with the names under it ("None yet. After you stamp a student, you can write a sentence or two about them." when there are none; added 8 Dec) · [x] Who I am here as, with a select under it: the five roles, preset to the one chosen on the front door, "Choose one" when none · My name (optional), placeholder "Leave blank to stay anonymous" · One thing you will remember from today (optional) · Share with the organizers.
- Rebuilt 30 Nov from four options on a design canvas (the "checkboxes that name the data" option, with the plain name field from the three-questions option). Before, one checkbox read "What I did: who I am here as, and which students I visited" and the name field was hidden behind a second checkbox, so a visitor could not see what would go until after pressing the button. Also that day: the role select, because with the tab bar a visitor can stamp students and reach the passport without choosing a role on the front door, and the share then said "Visitor: not given". The share text now reads "Here as: Faculty member"; the sheet column is still called Visitor. Choosing a role here only changes what is shared; it does not build a route.
- In the preview copy (no address set) the button only shows what would be shared.

## Share my visit: where it goes (built and tested 23 Nov)
- The button sends the visitor's checked items to a Google Sheet in Sathya's Drive, "Capstone Festival: Share my visit (Fall 2026)", tab Visits. One visitor is one row: Received, Visitor, Students visited, Number visited, Name, One thing I will remember, Page. From 8 Dec the page also sends the notes about students, and the script in cowork writes each one as a row on a second tab, Notes: Received, Visitor, Name, Student, Note, Page. The script deployed on the sheet on 23 Nov does not do this yet: until it is replaced with the 8 Dec code and redeployed as a new version, the Visits row still arrives and the notes are dropped.
- A small script attached to the sheet receives each submission (the code is in cowork/fall-2026-courses/capstone-festival-share.gs). Sathya deployed it as a web app on 23 Nov, and its address is in SHARE_URL near the top of the script in the live .html. The address is meant to be public: it can only add a row to that one tab, and it cannot read the sheet or reach anything else in the Drive.
- On the live page the button says "Share with the organizers", and the visitor sees "Sent to the festival organizers. Thank you." or "This did not go through. Check your connection and try again."

## The stamp
- The Classic Otter Spirit Mark, alone inside a ring, in Monterey Bay Blue. Ring words: CAPSTONE FESTIVAL · DECEMBER 2026.
- Source: the blue version on the university's Logo Guidelines page (csumb.edu/communications/brand-guidelines/logo-guidelines/).
- The ring of words around the mark has not been reviewed by University Communications.

## Colors (csumb.edu/communications/brand-identity/color-palette)
- Monterey Bay Blue #31456b and Ocean Blue #6b92b6, with white and light tints of the blue.
- Valley Green #689466 only as a small dot on "Stamped" marks.
- The three looks to compare (Design A B C, 12 Nov) are gone; there is one look.

## Foot of the front door
- Prototype. The students and projects on this page are made up, and the links on each page are samples.

## Finding the room (decided 11 Nov, not built yet)
- A "Directions to the BIT building" button that opens Google Maps on the visitor's phone.
- On each student card: a floor plan of the building with that student's room highlighted and a line from the entrance.
- A QR code on a sign at each entrance and each room door opens the site with "you are here" already set, so the path starts from that spot. No location permission is asked.
- No 3D model and no moving dot indoors.
- Needed first: the BIT floor plans and the final list of festival rooms.

## Not built yet (for Sergio or a later round)
- Real students: Codex writes the data file from the first-version posters (prompt in cowork/fall-2026-courses/codex-prompt-capstone-festival-real-students.md); students read their pages and ask for changes by Fri 11 Dec
- Student opt-in for name and photo on the site
- Typed-sentence matching for employers ("I hire for...")
- Hosting and the QR code
- Open question: Spanish version of the family path
- What stamps the passport on the day. In the prototype it is a tap.
