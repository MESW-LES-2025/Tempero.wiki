# Iteration #2
## Sprint review
### Video/screencast/demo
The demo video presents the functionalities implemented during Sprint #2, including viewing other users profiles, follow other users, view users public lists, search users, search recipes and finally see, upload, edit and delete recipes. We also finished the profile page that was initialized in the iteration #1.<br>

**Description of the video:**<br>


### Textual description
The **goal for this sprint** was to deliver the basic social media functionalities: Following users, seeing their profiles, posting(recipes, lists, comments) and reviewing user posts (which can be recipes.<br>
During this sprint, the team built and integrated the full authentication and onboarding flow:
* Supabase authentication (sign-up, login, logout, reset password, confirmation email).
* Persistent session handling in the frontend.
* User profile page displaying real-time data from profiles table.
* Edit profile allowing users to update their own information.
* Navigation bar that reacts to auth state (logged in vs logged out).
* New User Quiz that determines the initial level of cooking of a user.<br>

UX improvements include form validation, success/error messages, loading feedback and consistent Tailwind styling.

### Planned vs effective
In the beginning of this iteration, we planned to implement the features in the sprint backlog and finish the ones in progress:<br>

![Board-Sprint 2 (Start)](https://github.com/user-attachments/assets/b56222f6-1847-4923-a2b4-e3992110863b)


We ended up implementing almost every one of them. The only one that was not started is the list of favorite recipes and we plan to do it next iteration. In total we completed 64 story points and 10 user stories.<br>

<img width="938" height="795" alt="Captura de ecrã 2025-11-21, às 16 32 44" src="https://github.com/user-attachments/assets/40d8bc76-b1c6-4dd7-ac4e-5ad95402e7b0" />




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