# Meeting 11 - Mar 23rd (/w TA)
**Approximate Duration:** 2 Hours

** Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [ ] Lawrence (lawrence080)  
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary:**
- Maher's PR for user profile/login changes got merged in
- Some progress was made on refactoring the codebase
- Fixed the generation of Javadocs
- Leaderboard stuff might be finished now(?)
- For the Part 4 demo, we should put together some slides/a video to demonstrate app functionality in the event that something fails during the demo. This won't be necessary to use if everything works as expected.
- Demos are about 4 minutes long, so make sure that we only show off the important stuff

**Questions:**
- Does the TA need to be able to generate Javadocs to get marks for that part of the project?
  - **Answer:** No

**Next Steps:**
- Get leaderboard features merged in
- Meet soon so we can hammer out remaining features: Ayan's work on the user profile, get the "view user profile" stuff, work on the ability to get more info about QR codes from map (and merge in map changes), etc.
---

# Meeting 10 - Mar 16th (Part 3 Demo)
**Approximate Duration:** 2 Hours

** Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)  
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Did a demo of our progress for Part 3 and got feedback from TA
- Discussed our plans and timeline for Part 4 deadline
- Need to update the documentation for how to set up the project, TA cannot run our app (which is bad)
- Reviewed what went well about Part 3 (particularly the fact we've completed all of the most challenging features) as well as what didn't go so well (the pre-deadline crunch in the days prior)
- Discussed some ideas about how to standardize our database schema which is all over the place
- Investigated the possibility of using a Java linter to improve code quality and uniformity
- Looking into weekly task schedules to improve productivity and avoid last-minute crunch

The final schema we've decided on looks like this:
- Collections:
  - Users        (represents an account for the application)
    - Username
    - Email
    - Phone Number
    - Collection of references to QRInstances owned by user
  - QRInstances  (represents a specific instance of a QR code that belongs to a user)
    - Data (or alternatively a reference to the relevant AbstractQR)
    - Owner
    - Timestamp (of when recorded)
    - Photo of where it was captured
    - Reference to map marker it was found at (if geolocation was recorded)
    - **Collection:** Comments
      - User who wrote the comment
      - Timestamp
      - Contents of comment
  - MapMarkers   (represents a geographical marker that represents a real-world QR code that can be scanned)
    - Reference to AbstractQR representing the type
    - *Possibly some fields (name/score) related to the QR code?? (otherwise it just computes it from the AbstractQR reference)*
    - A geolocation of where the map marker actually is
  - AbstractQRs  (represents a type of QR code that can be scanned (ie. all instances of one species of QR code)).
    - Data (the hash from which the name and value can be calculated)
    - First user to capture the QR code

We structured the schema in this way because of the requirements for searching for things in the database. We tried to avoid using subcollections in documents because it complicates the search process and makes it slower overall as more database items need to be iterated over. We need to be able to search by user (for the search tab), search by unique geolocations (hence the MapMarkers collection), search for QR codes owned by a specific user (can query the QRInstances collection) as well as the ability to check if a QR code of a certain type has been created before (hence the AbstractQRs collection).

**Questions**
- How does the photo that the user takes of a QR code play into things? Originally we were under the impression that you cannot store ANY photos in the database due to one of the user stories, but we're not sure how we could share photos of QR codes between people.

**Next Steps**
- Maher is going to work on cleaning up the UI and fixing some bugs with the user profile stuff
- Ayan is working on the edit profile page as well as some structural changes to how we represent QR codes and also saved instance data (the ability to cache information locally to avoid logging in each time and otherwise)
- Gordon and Richard are going to work on leaderboard stuff
- Zach will work on updating the map with some features related to the new database schema
- Lawrence will continue working on search functionality

---

# Meeting 9 - Mar 12th
**Approximate Duration:** 8 Hours

** Attendees**
- [x] Ayann    (AyanB123)     [REMOTE]
- [x] Gordon   (GordonGu1900) [REMOTE]
- [ ] Lawrence (lawrence080)  
- [ ] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)     [REMOTE]
- [x] Zachary  (Zgell)

**Meeting Summary**
- Worked on unit and intent tests
- Worked on user profile features
- Worked on updating user story backlog

---

# Meeting 8 - Mar 11th
**Approximate Duration:** 9 Hours

**Attendees**
- [ ] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900) [REMOTE]
- [x] Lawrence (lawrence080)  
- [ ] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)     [REMOTE]
- [x] Zachary  (Zgell)

**Meeting Summary**
- Worked on map component
- Worked on database integration
- Worked on user profile features
- Worked on user search feature

---

# Meeting 7 - Mar 9th
**Approximate Duration:** 3 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Got a basic map working that uses Google Maps API

**Things Done Since Last Meeting**
- More progress made on the scan page: got geolocation/photos working

---

# Meeting 6 - Mar 4th
**Approximate Duration:** 2.5 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Investigated a minor bug fix related to camera permissions and activity lifecycles for the scanner page
- Researched map elements for Android Studio, nothing conclusive yet though
- Looking into refactoring some of the additions for navbar and scanning
- Progress made on UML/CRC

**Things Done Since Last Meeting**
- Made significant progress on the Scan page: got camera functionality working, got QR scanning working, created placeholders for QR naming and images, geolocation, etc.

---

# Meeting 5 - Mar 2nd (w/ TA)
**Approximate Duration:** 2.5 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Set up the repository with a proper Android Studio project
- Updated .gitignore file to include some extra stuff that Android Studio does not generate automatically
- Working on custom navbar for better navigation
- Worked on updating the CRC cards to fulfill TA feedback from Part 2
- Starting UML diagram based on CRC cards 

**Things Done Since Last Meeting**
- Broke up large stories into subtasks for better task management
- Planned out how to start project

**Questions**
*None*

**TA Notes**
- Goal for Part 3: Have 50% of user stories completed
- Should try to set aside the last 2-3 days before the deadline for merge conflicts

---

# Meeting 4 - Feb 16th (w/ TA)
**Approximate Duration:** 1.5 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Updated the TA on all progress related to Project Part 2
- Got feedback on our work
  - Interface/storyboard looks good
  - Need to add some more stuff to our CRC cards. We have mostly model classes in the cards but no controllers/views.

**Questions**
*None*

---

# Meeting 3 - Feb 11th
**Approximate Duration:** 3 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Worked on UI Mockup in Figma
- design CRC card

**Questions**
*None*

-----
# Meeting 2 - Feb 9th (w/ TA)
**Approximate Duration:** 3 Hours

**Attendees**
- [ ] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [ ] Lawrence (lawrence080)
- [x] Maher    (MAl-l3R)
- [x] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Worked on UI Mockup in Figma

**Questions**
1. For the leaderboard, does it score users off of their cumulative score or their best individual QR code they've scanned?

-----

# Meeting 1 - Feb 8th
**Approximate Duration:** 2 Hours

**Attendees**
- [x] Ayann    (AyanB123)
- [x] Gordon   (GordonGu1900)
- [x] Lawrence (lawrence080)
- [ ] Maher    (MAl-l3R)
- [ ] Richard  (JKHellNo)
- [x] Zachary  (Zgell)

**Meeting Summary**
- Created an analysis document where we collaborated on the story point weight and risk level of each of the CMPUT 301 project requirements.
- Came up with a story point and risk level
- Set up a GitHub project to track requirements, converted analysis document into repo issues
- Discussed strategies for the storyboard of the project

**Questions**

_None_

-----

# Meeting (#?) - (Date)
**Approximate Duration**: ?? Hours

**Attendees**
- [ ] Ayann    (AyanB123)
- [ ] Gordon   (GordonGu1900)
- [ ] Lawrence (lawrence080)
- [ ] Maher    (MAl-l3R)
- [ ] Richard  (JKHellNo)
- [ ] Zachary  (Zgell)

**Meeting Summary**
- Notes 1
- Notes 2
- Notes 3

**Questions**
1. Question 1
2. Question 2
3. Question 3