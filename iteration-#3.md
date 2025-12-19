# Iteration #3
## Sprint review
### [Demo video](https://youtu.be/IP28uzLj2gw)

The demo video presents the features implemented during Sprint #3, focusing on authentication flow improvements, dynamic layout integration, profile-driven navigation, and new UI components supporting user progression and engagement. It showcases the newly protected routes, updated navbar with real-time user data, introduction of an application-wide layout structure, and expanded recipe/review content components.

**Description of the video:**<br>

In this video, we start logged out and begin by showing the landing page, including the About Us section. We then navigate to the FAQ page to display the available static content.

After logging in, we show the home page, which is composed of three main sections: the recent activity feed with the most recent recipes and reviews, the recipe suggestion section with recommendations based on the user’s level (showing recipes from the same level and one level above), and the popular recipes section displaying recipes with high engagement.

Next, we demonstrate that users can search for lists in the search page.

We then open a recipe, show an existing review made by another user, and leave a comment on that review. After this, we add the recipe to our favorites and show that it appears in the favorites list through the navbar.

We continue by leaving a full review on the recipe. Since XP increases with every review a user submits (as if they cooked the recipe), the experience points rise, and we level up. When this happens, the system displays a level-up celebration card. We also highlight the XP bar in the navbar, which shows the user’s progress toward the next level.

Then we go to the profile page and show that it is now possible to edit the profile picture by uploading a new image.

Finally, we log out and demonstrate that accessing a profile page no longer works when logged out, since the routes are protected and require authentication.

### Textual description

The focus for Sprint 3 was to reinforce application structure and user experience by introducing authentication-aware routing, a unified layout system, profile-connected navigation, and the first UI elements supporting user progression (XP and leveling). This sprint built on the social and content features delivered in Sprint 2 and prepared the app for future gamification and engagement mechanics.

During this sprint, the team delivered and integrated the following:

- **Protected routing and layout standardization:** A new RequireAuth component now ensures that unauthenticated users are redirected to /login. Authenticated users are served through a dedicated MainLayout including navbar and footer, bringing structure and consistency across the app.

- **User profile integration in the navbar:** User XP, level, and chef type are now displayed directly in the navbar. This data updates dynamically through Supabase’s real-time channels and automatic refetching on navigation, reinforcing user progression as a core part of the experience.

- **New UI components:**

1. LikedRecipes allows users to view the recipes they liked, sourced directly from the backend.

2. ReviewCard offers an improved presentation of user reviews, with recipe previews and reviewer info.

- **Recipe component enhancements:** The RecipeCard now supports themed backgrounds and improved spacing. The recipe grid has been updated for better responsiveness and visual clarity.

- **Tooling and dependency updates:** New libraries such as react-markdown and updated Supabase client enhance frontend capabilities. The e2e workflow now uses secure secrets for credentials.

Overall, this sprint strengthened the application’s architecture, making the user experience more cohesive and paving the way for future gamification and advanced profile features.


### Planned vs effective

<img width="1929" height="1323" alt="Board-Sprint 3 (Start)" src="https://github.com/user-attachments/assets/04023020-3a10-41ab-9135-ebc69f7e4280" />

At the start of this iteration, the goal was to strengthen the app’s infrastructure and UI by implementing protected routing, creating a unified layout, enhancing the navbar with real user progression data, and improving recipe-related components.

<img width="1929" height="1323" alt="Board-Sprint 3 (End)" src="https://github.com/user-attachments/assets/6b4b7ab2-b47a-4abc-bb5c-130a3464d447" />

We successfully completed all but one feature, delivering the full routing overhaul, layout system, profile integration, and new components (LikedRecipes and ReviewCard). 

The feature we didn't complete was the integration of a search by name when adding recipes to a list, this should be completed by next sprint, to improve overall user experience. 

## Sprint retrospective
### What went well?

- The introduction of protected routes and a structured MainLayout significantly clarified the application architecture.

- Navbar updates created a more engaging and informative interface, integrating profile information seamlessly.

- The team successfully implemented real-time data updates using Supabase channels, improving responsiveness and reducing manual refresh needs.

- The new UI components, especially LikedRecipes and ReviewCard, expanded the visual and functional consistency across the app.

- Workflow improvements (e2e secrets, dependencies, and build tooling) increased reliability and security.

- Team coordination and communication remained strong throughout the sprint.


### What should we do better next sprint?

- We can try to improve the test coverage even more, although it is much higher than before; 
- We should start populating the production environment, to give a more realistic experience, although we count this is a task for the next sprint; 
- We should follow branch naming conventions more consistently to allow overall developers comprehension of developing flow; 


### What is still puzzling us 

- We are thinking of how realistic it would be to integrate the ingredients shopping into the application, and if we could do it in time;
