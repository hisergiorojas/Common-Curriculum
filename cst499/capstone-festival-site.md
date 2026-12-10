# Capstone Festival Guide (prototype v2, 2026-11-23)

Companion to capstone-festival-site.html. Edit this file; Alan carries changes into the HTML.
Live page: https://profsathya.github.io/Common-Curriculum/cst499/capstone-festival-site.html
Replaced the 11 Nov version on 2026-11-23; the earlier version is in the repo history.
All students and projects are made up (the same fifteen as before).

## Decisions behind it
- 11 Nov: the audience is festival visitors, and the site gives each visitor a personal route. AI drafts each student's page ahead of time from their Interactive Poster and the student approves it. One static page, no backend; a visitor's answers stay on their device. Prototype first; Sergio gets the fine-tuning and the engineering parts.
- 20 Nov (Slack with Sergio and Utsab): a professional look with a small number of colors, the CSUMB colors. Another audience is Sathya's LinkedIn network.
- 23 Nov: one design. Sathya tried two merged pages per student, then five screens with one thing on each, then asked what the research says and chose three screens per student, each fitting the phone. The visitor collects a stamp for each student, and the stamp is the Otter logo.
- 30 Nov: a tab bar (Route · Students · Passport) at the bottom of every screen, picked from four mobile design options on a design canvas. It replaces the text links that each screen used to carry at its foot (My passport · All students · Start over) and the × on the student sheet. The Passport tab shows the stamp count. The front door gains a "36 stamps to collect" panel; the student sheet's top bar reads "Your route · 1 of 4" with Draft at the right; the Next button named the next screen ("Next: what it shows", "Next: stamp your visit") until later that day, when every Next button went back to plain "Next". "Start over" now lives on the passport (Clear my answers and start over) and on the question screen (Change who I am). The passport cover keeps its original full design (otter mark above PASSPORT, "Capstone Festival · December 2026", the role), with "2 of 36 stamps. Tap a circle to open that student." under it; a slimmer side-by-side cover was tried the same day and put back. Also 30 Nov, picked from nine options on a second canvas: a who-I-am card at the end of each stop (on the stamp page it sits just above Back and Next, outside the part that scrolls, after a short phone hid it under the Visit next list) and at the end of the question screen: "Here as a faculty member" with the lens or field and the stamp count, and a "Change who I am" button. Changing goes back to the front door and clears only the role and route; stamps stay. A visitor who opened a student from the Students tab without choosing a role sees the same card as "Here as a visitor · 1 stamp · Say who you are to get a tour" with a "Choose who I am" button (added after the card seemed to be missing on a phone that had no role chosen). The question screen's old "Change who I am" text link (which cleared stamps too) is gone; clearing everything is still the link at the foot of the passport. Late on 30 Nov the first tab was renamed from Route to Tour, and the student sheet's top bar now reads "Your tour · 1 of 4"; the hash in the address bar is still #route.
- 1 Dec: the page after a visitor picks who they are was redrawn, picked as option C from a canvas of three options per role (B rows with counts, C tiles with icons, D a card with a tour preview). Hiring managers and students now see two columns of tiles, one per area, each with a line icon and the number of students in that area, and a full-width "Any of these" / "Show me a mix" tile with "One table from each area" under it; the pills are gone. Faculty see the same three lenses as full-width tiles with an icon each (a forking path, two rings, a spark) and a line under them: "Each tour is four tables, one per room, chosen for what you want to see." Family and friends get a row of first letters under the search box (only letters that start a student's name); tap one to show just those students, tap it again to show everyone; the list is now alphabetical with a letter heading above each group, and typing a name clears the letter. The administrator's flow was left alone on purpose: still no question page, straight to the first table.
- 2 Dec: the family tour now recommends by likeness, the way a video site queues the next video. Each student record in the data file carries three or four topic tags (drafted by Claude from the descriptions; "ai", "homelab", "disce-rna", "aws", "mobile" and so on; Fernando Alvarado has none because his record is empty). A score between two students counts the same area most, then each shared tag, then each lens question both have, then the same room. A family's tour is the student they came for, then the two students most like them; before, stops two and three were one random student from the same room and one from elsewhere. The Visit next list on a family's stamp pages ranks the rest of the festival by likeness to the student on screen. Checked: Joshua Lum's homelab leads to Abdalla's homelab, Justin's DisceRNA game to Neil's DisceRNA feature, Liam's iPhone app to the Influ and Campus Compass apps. Other roles' tours are unchanged. The tags are for Sathya's check and are cheap to edit in the data file.
- 7 Dec: a student who picks "Show me a mix" now gets a coverage walk instead of one table per room (rooms are still empty in the data, so that rule was doing nothing). The seed picks the first table; after that each stop is the student who adds the most the visitor has not seen yet: a new area counts most, then a lens question they have not seen, then new topic tags. Anyone within one lens of the best score can be chosen, in seed order, so two students on the mix tour are not sent to the same tables. Checked for all seven seeds: every tour of five covers all five areas and all three lenses, with seven different first stops. Visit next on a mix tour uses the same rule against everything stamped or seen so far. Chosen from five options written up for the student role (area-first as it was, similarity chain, profile plus a diversity pair, coverage walk, and critique buttons); the tour for a student who picks one area is unchanged.
- 7 Dec, later: a student who picks one area now gets one safe pick and one stretch in Visit next, with a one-line reason under each. The area they tapped is the first signal. Every table they open adds its topic tags to an interest picture; the table on screen counts double and a stamped one counts extra. The safe pick is the unseen student in the same area closest to that picture ("Same area · also disce-rna, education"). The stretch is the unseen student in another area who shares a topic ("Web and mobile apps · also disce-rna"); with no shared topic it says "something different". The area's own word is left out of the reason. The fourth stop of the tour is now the outside student sharing the most topics with the three in-area stops, not a random one. Once the area is used up both slots come from other areas, still by the picture. Checked: Justin (DisceRNA game) → Neil, then Daniel's DisceRNA web levels; Joshua (homelab) → Abdalla, then Lucas in software who shares networking. Chosen as option 3 from the five-option page (claude.ai/artifact/QCKZ4m42EUM8aKSUZq6PTL). Employer tours and Visit next are unchanged.
- 7 Dec, evening: hiring managers get a shortlist (design B from the canvas at claude.ai/artifact/VEoNVZWMJ8QPdZybaDfzLh; options page at claude.ai/artifact/3iiRuNZH6U77BzFa5aVa6m). On a student's stamp screen, under the stamp circle, a full-width "Worth a follow-up" button with a star; a tap flips it to "On my shortlist". The list is kept on the phone with the stamps (key `list` in the saved state) and stale ids are dropped. Once anyone is starred, Visit next becomes "Visit next · like your shortlist": the unseen students ranked by likeness to the starred ones (sum of the family likeness score over every star), same area first on ties, each with a reason such as "Like Joshua · homelab, networking". Starred students are not offered again. With no stars, Visit next is as before. The Passport shows "My shortlist · n" above the stamps for a manager, each row opening the student, with a "Copy my list" button that puts names, projects and LinkedIn links on the clipboard, or shows the text under the button when the browser refuses. The share-with-organizers text adds a "Shortlist:" line. Checked: Joshua starred → Abdalla and Aliyah; Joshua and Tanner starred and security used up → Yadhira and Ruben through Tanner's AWS work.

7 Dec, night: faculty Visit next now follows a curated tour instead of a computed one. The data file has `tours`, one ordered list per lens, each entry a student id and a one-line reason drafted from the student's own lens question (`capstone-festival-faculty-tours.md` is the draft, ready for Sathya's check). The route is the whole list; Visit next shows the next two unseen with the reason under the name and a count of how many with a written answer are left. Entries marked `ask` come after the written answers, with "ask in person" reasons, and once every written answer is seen the page offers the other two questions as tiles, which open the first unstamped table of that tour. The Students tab lists the tour in order with every reason above the full list. Three computed designs were drawn first (https://claude.ai/artifact/AbiwPt2X7kSpruT7fNTfpn) and set aside; the built one is https://claude.ai/artifact/DPC6sm6Sv9NAMgqMUjQk6f. Change the tour by editing the draft and re-running the insert, or by editing `tours` in the data file directly.

8 Dec: the bottom tab bar now marks the selected tab with a short blue bar on its top edge, under the bar's border, as well as the blue bold label it had before. Six options were drawn on https://claude.ai/artifact/WnyQJ1xuCf1szpx1dX5Qnt (top mark, icon pill, underline, filled icon, tinted cell, dot); the top mark was chosen, with the underline as the runner-up. It is the `.tabs a[aria-current]::before` rule in the site file.

8 Dec, later: changing who you are no longer needs the card on the question page. The eyebrow there is now a chip with the role name and a chevron; tapping it, or "Change who I am" on a student's last screen, opens a sheet that says "You are here as a Student" and offers the other four roles under "Switch to", each with an icon, with the line "Your stamps stay. Only the tour changes." A pick closes the sheet, keeps the stamps, clears the tour and shows the new role's question. The sheet also closes on a tap outside, Escape, or any page change. Five placements were drawn on https://claude.ai/artifact/FkYZPbjrTmq53Ry92NYjj2 and six sheet layouts on https://claude.ai/artifact/VGrYEidV9QivejuJy4ttck; the built one is the chip with the "you are, then switch to" sheet. Code: `roleChip`, `openRoles`, `closeRoles`, `ROLE_ICON`, and the `data-roles` handler.

8 Dec, night: a fourth tab, Me, with a person icon. Its page shows "You are here as a Student" with Change (opens the switch-to sheet), the question the visitor chose ("Curious about · Data and AI", "Hiring for", "Looking at", "Here for" by role) with Change (opens the question page), the stamp count, and a Start over button that asks before clearing stamps and role. With that, the "Here as a student · Change who I am" card left the student's last screen, and "Clear my answers and start over" left the Passport. The role chip stays on the question page. Five placements were drawn on https://claude.ai/artifact/5VNwhHtNavGvZ9fuA9EnH8; the fourth tab was chosen. Code: `me()`, the `#me` route, `ICONS.me`, and the `.mecard` styles.

9 Dec: on the question page the role chip became a plain eyebrow on the left and a round button with the role's icon on the right, which opens the switch-to sheet. Six tops were drawn on https://claude.ai/artifact/VFUxeRxDLZ8fq4x4LA1VKP; the round button was chosen. Code: `roleHead`, `.rolehead`, `.rolebtn`.

9 Dec, later: the role now shows on top of the whole tour. A pill with the role's icon and a one-word name (Student, Family, Hiring, Faculty, Admin) sits at the right of each page's top bar: beside the eyebrow on the question page, in the student page's bar where Draft was (Draft moved under the student's name), and beside the heading on Students and Passport. The Me page keeps its role card instead. The pill opens the switch-to sheet. Six placements were drawn on https://claude.ai/artifact/HJGXSABwPaZLmTKS4yBKqh and six ways to state the role on https://claude.ai/artifact/YYvn6432ucyEweVbBbWw7h; the icon-and-word pill in each page's own bar was chosen. Code: `rolePill`, `ROLE_SHORT`, `.rolepill`, `.hrow`.

9 Dec, night: the role pill's sheet keeps its original shape, with a second card added. Two cards sit on top: who you are, and what you asked for (Curious about, Hiring for, Looking at, Here for). The card you tapped is tinted, and the list under them is its list: the other roles under Switch to, or the other areas and the mix under the role's question (the three questions for faculty). No back arrow; tapping the other card swaps the list. An area rebuilds the tour and closes the sheet; a role goes to that role's question page. Family's second card opens the name search page; admin has no second card. Drawn on https://claude.ai/artifact/SpRw1Kn8s9MSmt9G9K31Ca (six sheets), https://claude.ai/artifact/L7uR6XauYEQKkFM3RnB46N (every screen of each) and https://claude.ai/artifact/WXEpdCQaCjw6Uhs1pCpMdg (what Change opens); Sathya asked for both cards to work alike, in one screen, with no back arrow. Code: `openRoles(view)`, `subOptions`, `subQuestion`, `data-sheet`, `.rolesheet .cards`.

9 Dec, late: on the Me page each card's Change opens its own single-card sheet, the shape the original role sheet had: the role card over the other roles, or the question card over the other options. The pill keeps the two-card sheet. Family's question button still opens the name search page. Code: `data-sheet="role-solo"` and `"sub-solo"`, the `solo` flag in `openRoles`.

10 Dec: the university administrator now gets a curated tour, the way faculty do: five stops, one from each area, in an order chosen to show the range of the program, each with a one-line reason. Picked as option D from the canvas at claude.ai/artifact/2Hm97pwsnAEeKKbCRejTwL (A one stop per area, B a program-at-a-glance screen first, C a question like the other roles). The reason shows on the stop's first screen under "Why this stop" and again in Visit next; the hero eyebrow reads "Stop 2 · Web and mobile apps"; the About text sits on the first stop under the reason, no longer a screen of its own, and now says five stops, one per area. Once all five are seen, Visit next says so and picks from the rest of the program. The list is `tours.admin` in the data file, drafted in capstone-festival-admin-tour.md, ready for Sathya's check. Before this, the administrator got five students in a row with no spread, because the one-per-room rule had no rooms to work with.

10 Dec, later: for a hiring manager with a shortlist, Visit next now gives one pick in the chosen area and one from another area, each the closest to the starred students, the way the student tour gives a safe pick and a stretch. Before, both picks were ranked together and the same-area bonus kept them in the chosen area, so starring was barely visible. The outside pick's reason starts with its area, as in "Open source and software · Like Joshua · networking". With "Any of these" there is no area, so the two closest are shown as before. The tour itself is still built from the area.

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
- Employer: "What kind of work do you hire for?" The five areas of work, or "Any of these".
- Faculty: "What would you like to see today?"
  - How students made decisions / What they chose, what else they considered, and what the choice cost.
  - How students worked across domains / Where a second field of knowledge changed the work.
  - How students used AI in their work / Where AI helped, and where the student had to direct or correct it.
- Administrator: no question.
- Student: "What are you curious about?" The five areas, or "Show me a mix".

## Who comes first
- Family: their own student, with the eyebrow "You are here for". Then one student in the same room and one in another room.
- Hiring manager and Student: students in the chosen area first, then one from another area.
- Faculty: students whose posters show the chosen lens, spread across rooms.
- University administrator: five curated stops, one per area, each with a reason (capstone-festival-admin-tour.md), with a short program story on the first stop (draft wording below).
- When the planned students run out, the next two are the nearest tables the visitor has not opened.

## One student, three screens
Three bars at the top fill in. Next and Back are at the bottom. A tap on the screen also moves on; a tap on the left third goes back.
1. Who and what: a Monterey Bay Blue band with the white (reversed) Cal State Monterey Bay logo at its top right, then photo space (initials until a photo is added), name, Room and Table (until the data file gives a student a room, this shows the placeholder "Room X" and "Table Y", added 24 Nov). Family see "You are here for"; everyone else sees the area of work. Below it: "What [first name] did" in plain words for family; "The project" (title and description) for everyone else. Foot line: "Drafted by AI from [first name]'s Interactive Poster. Read and approved by [first name] before it was published."
2. What it shows and what to ask: "What this shows about [first name]" for family, "[First name]'s claim" for everyone else. Then "Questions you can ask [first name]": two specific questions and one that is the same on every student: "What was the hardest decision you made, and what did you give up by making it?" Everyone else gets "A question to ask [first name]" (faculty get the question for their lens).
3. "Stamp your visit": a dashed circle that says "Tap to stamp your visit". Beside it: Room and Table, and "Stamp your passport when you have visited [first name]." Tapping stamps it; tapping the stamp undoes it. Then two buttons, "Interactive Poster" and "LinkedIn" (sample links in the prototype). Then "Visit next" with two students, one line each. Buttons: Back · Next (it opens the next student on the route), with the tab bar under them.
- University administrators get one screen before the first student: "About this capstone" (draft wording below).
- A student the visitor has stamped is not offered again: not under "Visit next", not on the Next button, and not at the start of a new route after "Start over". If everyone in the chosen area is stamped, the route starts with students from other areas.
- When the visitor opens a student they have already stamped, the stamp shows at the bottom right of that student's first screen, behind the text.
- When no one is left to suggest, the third screen says "You have seen every student."

## The data file (added 23 Nov)
- The page holds the design and the wording. The students and the areas of work are in capstone-festival-data.js, next to the page. capstone-festival-data-sample.js holds the fifteen made-up students and shows the format; it is not edited.
- Alan (Claude) edits the page and never opens capstone-festival-data.js once it holds real students. Codex writes that file and the posters folder.
- Top of the file: sample (true only for made-up students), allApproved (set to true on Sat 12 Dec, which removes every "Draft" line), areas (key and label for each area of work), students (one entry each).
- Each student: id ("student-" plus the name in lowercase with hyphens), name, project, cat (an area key), room and table (null until rooms are assigned), plain (family wording), desc (professional wording), claim, fam (two questions), pro (one question), lens (d, x, a questions, each optional), poster (posters/<name>.html), linkedin, photo, approved.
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
Students present at their own laptops. Your tour has five stops, one from each area of work, chosen to show the range of the program.

## My passport
- "This is kept on your phone only. Nothing is shared unless you press the button below."
- A cover with the otter mark, the count ("2 of 15 stamps"), and one circle per student grouped by room. A stamped circle shows the otter.
- The count only includes students who are on the page now. When the page opens, saved stamps and routes that match no current student are dropped (added 24 Nov: stamps saved for the made-up students were still being counted after the real students went in).
- Share my visit with the organizers. "Tick what to send. The two boxes at the end go only if you write in them." · [x] My 2 stamps, with the names under it (None yet when there are none) · [x] Who I am here as, with a select under it: the five roles, preset to the one chosen on the front door, "Choose one" when none · My name (optional), placeholder "Leave blank to stay anonymous" · One thing you will remember from today (optional) · Share with the organizers.
- Rebuilt 30 Nov from four options on a design canvas (the "checkboxes that name the data" option, with the plain name field from the three-questions option). Before, one checkbox read "What I did: who I am here as, and which students I visited" and the name field was hidden behind a second checkbox, so a visitor could not see what would go until after pressing the button. Also that day: the role select, because with the tab bar a visitor can stamp students and reach the passport without choosing a role on the front door, and the share then said "Visitor: not given". The share text now reads "Here as: Faculty member"; the sheet column is still called Visitor. Choosing a role here only changes what is shared; it does not build a route.
- In the preview copy (no address set) the button only shows what would be shared.

## Share my visit: where it goes (built and tested 23 Nov)
- The button sends the visitor's checked items to a Google Sheet in Sathya's Drive, "Capstone Festival: Share my visit (Fall 2026)", tab Visits. One visitor is one row: Received, Visitor, Students visited, Number visited, Name, One thing I will remember, Page.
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
