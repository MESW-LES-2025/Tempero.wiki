# Iteration #1
## Sprint review
### Video/screencast/demo
The demo video presents the functionalities implemented during Sprint #1, including account registration, login, profile page, edit profile page, initial quiz, navigation bar and Supabase integration.<br>
[Tempero-Demo.mp4](https://github.com/MESW-LES-2025/Tempero/blob/main/Tempero-Demo.mp4)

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

<img src="https://github.com/user-attachments/assets/a839667c-68a6-4b21-bf1d-47c6f00dfd7e" width="800"><br>

We ended up implementing almost every one of them. The only one that is not finished yet is the profile page because the recipes and reviews are still hard coded and the page needs to show the number of followers and following. In total we completed 23 story points and 5 user stories.<br>

<img width="862.66" height="573.33" alt="image" src="https://github.com/user-attachments/assets/82a6c308-866b-4d02-a27f-ac41a4aa9435" />




## Sprint retrospective
### What went well?
* The tasks were well assigned and the team had efficient collaboration. 
* UI and UX consistency using Tailwind and reusable components.
* Supabase integration was successful and stable.
* The communication was efficient between all team members.

### What should we do better next sprint?
* Improve documentation flow.
