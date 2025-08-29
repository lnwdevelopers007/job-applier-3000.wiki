# Use cases:

## Registration and Login

### R1: Student registers

1. Guest: visit main page.
2. Guest: click on "Register/Login" button.
3. Guest: select "I am a student/alumni" button.
4. Guest: use google OAuth to create account.
5. Guest: fill sign-up form.
6. Guest: wait for admin to verify (use case A1).
7. System: send email to user telling them whether they are verified or not.

**Alternative case**: Guest use the same e-mail as one of the verified email to register.

Show pop-up with link to login page.

### R2: Company registers

1. Guest: visit main page.
2. Guest: click on "Register/Login" button.
3. Guest: select "I want to hire talents" button.
4. Guest: use google OAuth to create account.
5. Guest: fill sign-up form.
6. Guest: wait for admin to verify (use case A1).
7. System: send email to user telling them whether they are verified or not.

**Alternative case**: Guest use the same e-mail as one of the verified email to register;
Show pop-up with link to login page.


### R3: Faculty registers

1. Guest: visit main page.
2. Guest: click on "I am a Student/Alumni" button.
3. Guest: select "I want to hire talents" button.
4. Guest: use google OAuth to create account.
5. Guest: fill sign-up form.
6. Guest: wait for admin to verify (use case A1).
7. System: send email to user telling them whether they are verified or not.

**Alternative case**: Guest use the same e-mail as one of the verified email to register.

Show pop-up with link to login page.

### L1: User login

1. User: visit main page.
1. User: click on "Login" button.
1. Student/Faculty: use OAuth to login.
1. System: redirect user to the job listing/dashboard page depending on the user's role.

**Alternative case 1**: user got banned

show pop up.

**Alternative case 2**: User login before admin verify their account.

4a. Show pop-up that the user is still in verification process.

## Recruiter (Company)

### C1: Company edit profile

1. Recruiter: navigate to dashboard.
1. Recruiter: click "edit profile".
1. Recruiter: click "save".

### C2: Company create job

1. Recruiter: navigate to "Post new job" page.
2. Recrutier: fill in the form and follow the steps on screen.
3. Recruiter: press publish job.
4. System:  list/delist the job based on job posting timeline.

### C3: Company edit job

1. Recruiter: navigate to dashboard.
2. Recruiter: click "edit" on the job that they want to edit.
3. Recruiter: fill in the form and follow the steps on the screen.
4. Recruiter: press "save".
5. System: list/delist the job based on job posting timeline.

**Alternative case**: Job seeker apply based on the old timeline.

Accepts the job seeker and flags them in Company dashboard as "Applied before the timeline was edited" or equivalent.

### C4: Company delete/delist job

1. Recruiter: navigate to dashboard.
2. Recruiter: click "delete" on the job they want to delete.
3. Recrutier: tell reson why.
4. System: send emial to any applicants who apply before it got deleted.

### C5: Company reviews candidate

1. Recruiter: navigate to "applicants" tab.
1. Recruiter: contact the applicant via their contact information to arrange an interview.
1. Recruiter: click either accept or reject.
1. System: the recruiter's decision will be sent to the applicant.

### C6: Company view analytics

1. Recruiter: navigates to the dashboard.
1. Recruiter: can see the analytics on the dashboard.

### C7: Company created note

1. Recruiter: navigate to "applicants" tab.
1. Recruiter: click on the applicant.
1. Recruiter: click on the "Note" button.
1. Recruiter: enter the note.
1. Recruiter: click add note.
The note will only be visible to the recruiter.

### C8: Company see notes

1. Recruiter: navigate to "applicants" tab.
1. Recruiter: click on the applicant.
1. Recruiter: click on the "Note" button.
1. Recruiter: can see all notes and their timestamps.

### C9: Company update note

1. Recruiter: navigate to "applicants" tab.
1. Recruiter: click on the applicant.
1. Recruiter: click on the "Note" button.
1. Recruiter: select one of the note and click "update".
1. Recruiter: edit the note.
1. Recruiter: save the note.

### C10: Company delete note

1. Recruiter: navigate to "applicants" tab.
1. Recruiter: click on the applicant.
1. Recruiter: click on the "Note" button.
1. Recruiter: select one of the note and click "delete".

## Faculty

### F1: Faculty view jobs

1. Faculty: login (use case L1).
1. Faculty: can see jobs.

### F2: Faculty view analytics (MAY)

TBA

# Job Seeker

### S1: Job Seeker edit profile

1. Job Seeker: go to dashboard.
1. Job Seeker: click "Settings" tab.
1. Job Seeker: click "edit profile".
1. Job Seeker: edits their profile (including their documents).
1. Job Seeker: click "save".

### S2: Job Seeker edit documents

1. Job Seeker: go to dashboard.
1. Job Seeker: click "Settings" tab.
1. Job Seeker: click "edit profile".
1. Job Seeker: scrolls down to "documents" tab.
1. Job Seeker: add or remove documents.
1. Job Seeker: click "save".

**Alternative case**: File size too big.

Display a pop-up warning the user that the file size is too big.

**Alternative case**: wrong file format.

Display a pop-up warning the user that the file format is wrong.

### S3: Job Seeker view jobs

1. Job Seeker: login (use case L1).
1. Job Seeker: can see jobs.

### S4: Job Seeker apply jobs

1. Job Seeker: login (use case L1).
1. Job Seeker: select the job they wished to apply.
1. Job Seeker: click "apply".
1. System: sends electronic mail to the recruiter and save the application to the database.

### S5: Job Seeker see their application status

1. Job Seeker: navigate to "My Appication" tab.
1. Job Seeker: can see all the jobs they applied and their status.

## Administrator

A1: Admin verify user
A2: Admin delete post
A3: Admin delete user
A4: Admin view analytics
A5: Admin edit user permissions + ban
