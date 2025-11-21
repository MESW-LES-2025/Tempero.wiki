# Iteration #2
## Sprint review
### Video/screencast/demo
The demo video presents the functionalities implemented during Sprint #2, including viewing other users profiles, follow other users, view users public lists, search users, search recipes and finally see, upload, edit and delete recipes. We also finished the profile page that was initialized in the iteration #1.<br>

**Description of the video:**<br>


### Textual description
The **goal for this sprint** was to deliver user authentication and initial profile features so a user can register, login and manage their profile for the first time.<br>
During this sprint, the team built and integrated the full authentication and onboarding flow:
* Supabase authentication (sign-up, login, logout, reset password, confirmation email).
* Persistent session handling in the frontend.
* User profile page displaying real-time data from profiles table.
* Edit profile allowing users to update their own information.
* Navigation bar that reacts to auth state (logged in vs logged out).
* New User Quiz that determines the initial level of cooking of a user.<br>

UX improvements include form validation, success/error messages, loading feedback and consistent Tailwind styling.

### Planned vs effective
In the beginning of this iteration, we planned to implement the features described by the following user stories:<br>

<img width="853.33" height="457.33" alt="image" src="https://github.com/user-attachments/assets/a77c3ec0-b369-4852-9998-4c5605f8a398" />

We ended up implementing almost every one of them. The only one that is not finished yet is the profile page because the recipes and reviews are still hard coded and the page needs to show the number of followers and following. In total we completed 23 story points and 5 user stories.<br>

<img width="710" height="538.66" alt="image" src="https://github.com/user-attachments/assets/1845521a-0d2f-4f93-a1f5-cb48c80b7973" />



## Sprint retrospective
### What went well?
* The tasks were well assigned and the team had efficient collaboration. 
* UI and UX consistency using Tailwind and reusable components.
* Supabase integration was successful and stable.
* The communication was efficient between all team members.

### What should we do better next sprint?
* Improve documentation flow.

### What is still puzzling us 
During this sprint, we realized there are still some uncertainties regarding our deployment and media strategy.
We’re not yet sure how we’ll store and serve images efficiently, whether to rely fully on Supabase Storage or integrate an external CDN.  And we also haven’t decided how to publish the website, since Supabase doesn’t host frontends directly. We’re considering options like Vercel or Netlify for deployment.