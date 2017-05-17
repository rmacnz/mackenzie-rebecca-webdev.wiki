# Project Description:
I will be creating a web page to help manage the staff for CS2500 (Fundamentals of Computer Science I). There will be several roles: student, tutor, and TA which will have different capabilities. As an anonymous user you can view the office hours of the tutors and TAs for the current semester as well as viewing the staff profiles and the reviews for the staff members. You can also leave a review for a staff member. As a student you can additionally sign up to interview for a tutor position for the next semester.  As a tutor you can additionally schedule your office hours, select the labs you are available for, volunteer to assist when another tutor/TA is absent, and give notice when you will be absent for your office hours/lab/staff meeting. As a TA your role is very similar to that of a tutor but you will schedule office hours differently and you will have a role in the lab (either head TA or shoulders). You can also request that a student apply for a tutoring position. As an administrator I will be able to create and modify the users as well as approving one-time or permanent requests to swap office hours/lab and acknowledging when a staff member will be absent for staff meeting. There will be multiple semesters and you should be able to go back and view the staff from previous semesters but you cannot change the office hours/labs for those semesters. There may also be a future semester, for which you can schedule an interview, or for which you can schedule your office hours/labs but you cannot give notice of an absence unless the schedule has been approved (which will happen just before the semester begins). Right now there is no software that allows me to accomplish all of these goals so building this web application would really help me to better manage my staff and schedule all of the necessary events for a semester. I will make use of the Google Calendar API to help with the scheduling and to fulfill the API requirement for this project.


## Describe 3 potential domain objects:
a semester, an event (either office hours, lab, or an interview), and a review


## Describe 3 potential human users:
me, my staff members, students in the course


## Describe at least 3 goals each type of user could accomplish:
- Me: manage scheduling of office hours and labs, view feedback on my staff to allow for better hiring next semester, schedule interviews that don't interfere with my calendar events

- My staff: notify me when they can't make office hours/lab/staff meeting, view anonymous feedback to improve themselves, apply again for another semester

- Students in the course: leave feedback on a staff member, see when staff members have office hours, apply for a position as a tutor for next semester


## Describe at least 2 relations with other users for each type of user:
- Me: I can approve one-time or permanent requests to swap office hours or change labs

- Staff members: a staff member can leave a review of another staff member (since users are heirarchical), a TA can request that a student interview to become a tutor

- Students in the course: a student can leave a review of a staff member (it will be shown anonymously to the staff member), a student can set up an interview with me

## Describe at least 2 relations with domain objects for each type of user:
- Me: my relationship with these objects is based on my approval of them basically (I can approve a request to schedule office hours, I can add staff to a semester, etc).

- Staff members: a staff member has a set of labs they are assigned to (usually the same lab every week) and a set of office hours they are assigned to. They also have a set of reviews attached given to them.

- Students in the course: students can have reviews attached to their name (they show up anonymously to the staff though), a student can have exactly one interview scheduled per semester

## Describe at least 2 relations with domain objects for each type of domain object:
- Semester: a semester has many labs, a semester has many office hours

- Event: a lab belongs to a semester, office hours belong to a semester, an interview belongs to a semester

- Review: a review will have a semester attached but should be available to view in other semesters