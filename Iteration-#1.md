# Iteration #1
## Sprint review
### Video/screencast/demo
The demo video presents the functionalities implemented during Sprint #1, including account registration, login, profile page, edit profile page, initial quiz, navigation bar and Supabase integration.<br>
https://youtu.be/SiJTcTMNd-4

**Description of the video:**<br>

The video begins on the Tempero application’s login screen. The user types an email and a password and attempts to log in, but the system informs them that the email must be confirmed. They request a new confirmation email and then navigate to the registration page instead. On the registration screen, the user enters an email, chooses a username while the interface checks its availability in real time and sets a password. After submitting the form and successfully creating the account, they return to the login page and log in again using the new credentials.

Once authenticated, the application automatically redirects them to the New User Quiz. A series of questions are presented one at a time and the user selects their answers and proceeds through the quiz by clicking “Next”. When the quiz is completed, they are taken to their Profile Page, which shows the username and a placeholder profile image. The page also includes an “Edit Profile” button, which the user clicks to access the profile editing screen.

In the Edit Profile page, the user updates their first name, last name and a short bio. After saving the changes, they are redirected back to the Profile Page, which now displays the updated personal information.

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

### What is still puzzling us 
During this sprint, we realized there are still some uncertainties regarding our deployment and media strategy.
We’re not yet sure how we’ll store and serve images efficiently, whether to rely fully on Supabase Storage or integrate an external CDN.  And we also haven’t decided how to publish the website, since Supabase doesn’t host frontends directly. We’re considering options like Vercel or Netlify for deployment.