# Iteration #2
## Sprint review
### [Demo video](https://youtu.be/l030beMCfkw)
The demo video presents the functionalities implemented during Sprint #2, including viewing other users profiles, follow other users, view users public lists, search users, search recipes and finally see, upload, edit and delete recipes. We also finished the profile page that was initialized in the iteration #1.<br>

**Description of the video:**<br>
In this demo, we showcase the full workflow of the Tempero platform, covering user search, profile interactions, recipe creation, list management, and advanced filtering. The video begins with a demonstration of the user search system, including searching by name (“Gordon”), username (“masterchef”), and applying the user level filter to refine results. Each search correctly navigates to the corresponding profile, where follow and unfollow actions are shown updating live.

The demo then explores user lists, opening the public list “Classics Lisboa” and viewing the recipes inside it. We also access globally available public lists through the navbar. The logged-in user proceeds to create a new private recipe list titled “Recipes to learn this weekend.”

Next, the video demonstrates recipe search using both direct name queries and advanced filters such as difficulty level and cooking time. A new recipe for Carbonara is uploaded, followed by a full view of the created recipe page. The recipe is then edited to update its description and cooking time, and added to the previously created private list. Finally, the recipe is deleted from the platform.

This video provides a complete overview of Tempero’s user search with level filtering, recipe management, list features, and interaction flows across the application.


### Textual description
The goal for this sprint was to expand the social and content-creation features of the platform, enabling users not only to interact with recipes but also with each other. Building on the authentication and onboarding foundation from Sprint 1, the team delivered a complete set of recipe-related features and the first iteration of social interactions between users.

During this sprint, the team implemented and integrated multiple core components:

* **Recipe interactions:** Users can now upload, edit, and delete their own recipes. Individual recipe pages are fully functional and display real data from the database.
* **User content on profiles:** Profile pages now show recipes and reviews fetched dynamically from the backend (no more hardcoding).
* **Social features:** Users can search for other users and follow them. This lays the groundwork for a future social feed.
* **Search functionality:** Global search now allows users to look up recipes and other users.
* **UI/UX enhancements:** Profile page layout has been reworked for clarity, and profile pictures now follow the mockups. Cooking level now displays correctly.
* **Automated acceptance tests** covering login and all profile page functionalities;
* **Unit tests** for core features across the codebase;
* **New CI pipeline** to run tests and build artifacts on pull requests targeting staging and main;
* **Deployment pipeline** that automatically deploys all commits pushed to main.

Overall, this sprint focused on transforming the platform into an interactive, content-driven environment, bridging the gap between user identity (Sprint 1) and user activity (Sprint 2).

### Planned vs effective
In the beginning of this iteration, we planned to implement the features in the sprint backlog and finish the ones in progress:<br>

![Board-Sprint 2 (Start)](https://github.com/user-attachments/assets/b56222f6-1847-4923-a2b4-e3992110863b)


We ended up implementing almost every one of them. The only one that was not started is the list of favorite recipes and we plan to do it next iteration. In total we completed 64 story points and 10 user stories.<br>

<img width="938" height="795" alt="Captura de ecrã 2025-11-21, às 16 32 44" src="https://github.com/user-attachments/assets/40d8bc76-b1c6-4dd7-ac4e-5ad95402e7b0" />


## Sprint retrospective
### What went well?
* The team collaborated very well, with members consistently going above and beyond—even taking initiative on tasks not originally specified.
* Strong process improvements were made: the team now has a proper staging environment (development branch), and only release-ready versions are merged into main.
* The main branch is now protected and can only receive changes from staging, improving safety and version control discipline.
* CI/CD was successfully implemented, bringing automated testing, building, and deployment into the workflow.
* Project traceability improved significantly, with acceptance criteria now linked directly inside user story specifications, making navigation through the repository much easier.
* Team communication was open and healthy—everyone felt comfortable asking questions, raising doubts, and discussing issues.

### What should we do better next sprint?
* While going above and beyond is positive, it sometimes caused gaps in project documentation — we need to ensure all unexpected work is properly recorded.
* We must be more rigorous with branch usage and strictly follow the branching strategy (staging → main).
* Since the CI pipeline is new, team members need to adopt the habit of running npm run build locally to catch TypeScript and build-time errors before pushing.
* Taking initiative outside the planned scope occasionally introduced conflicts or unstable code, requiring reversions — we should coordinate better before adding unplanned features.
* We should continue performing code reviews before merging to main, keeping quality and stability consistent.
* Use the change log unreleased section, to document any new changes finished developing mid sprint, and assign it to the correct sprint section of the change log when done; 

### What is still puzzling us 
* Although we now have automated tests and a functional CI pipeline, we still haven’t fully defined when each type of test should run (unit tests, acceptance tests, full pipeline stages). Our current setup is a mid-development version, and the final strategy is still unclear.
* The gamification aspect of the application remains uncertain. We need deeper discussions on how user evolution, progression, and engagement mechanics should work so we can design a coherent system.