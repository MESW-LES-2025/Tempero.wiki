# Acceptance Tests 

## Register

| User Story                                               | Test Scenario                              | Test Case                                             | Pre-Conditions                      | Test Step                                                                                                                                           | Test Data                                              | Expected Result                                                 | Actual Results          | Pass/Fail |
| -------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------- | ----------------------- | --------- |
| [Register](https://github.com/MESW-LES-2025/B/issues/19) | Verify registration with valid inputs      | Check that new users can register and are redirected  | User is not logged in; email is new | 1. Navigate to Register page<br>2. Enter valid email and password<br>3. Click Register<br>4. Observe confirmation message<br>5. Confirm redirection | Email: `newuser@tempero.test`<br>Password: `Test@1234` | Account is created successfully and user is redirected to login | As expected             | Pass      |
|                                                          | Verify registration handles invalid inputs | Check that empty or invalid fields block registration | User is not logged in               | 1. Navigate to Register page<br>2. Leave fields blank or enter invalid data<br>3. Click Register<br>4. Observe error                                | Email: `invalid`<br>Password: `123`                    | Registration is rejected with validation message                | Error message displayed | Fail      |

---

## Login

| User Story                                            | Test Scenario                                 | Test Case                                | Pre-Conditions                        | Test Step                                                                                                    | Test Data                                              | Expected Result                      | Actual Results          | Pass/Fail |
| ----------------------------------------------------- | --------------------------------------------- | ---------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------ | ----------------------- | --------- |
| [Login](https://github.com/MESW-LES-2025/B/issues/20) | Verify login with valid credentials           | Check that registered users can log in   | User account exists and is logged out | 1. Navigate to Login page<br>2. Enter correct email and password<br>3. Click Login<br>4. Observe redirection | Email: `newuser@tempero.test`<br>Password: `Test@1234` | User is authenticated and redirected | Login successful        | Pass      |
|                                                       | Verify login fails with incorrect credentials | Check that wrong credentials block login | User account exists                   | 1. Navigate to Login page<br>2. Enter wrong password<br>3. Click Login<br>4. Observe error message           | Email: `newuser@tempero.test`<br>Password: `WrongPass` | Login rejected with error message    | Error message displayed | Fail      |

---

## Follow Other Users

| User Story                                                        | Test Scenario                        | Test Case                                                    | Pre-Conditions                                             | Test Step                                                                                                              | Test Data                     | Expected Result                                               | Actual Results | Pass/Fail |
| ----------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------- | -------------- | --------- |
| [Follow other users](https://github.com/MESW-LES-2025/B/issues/1) | Verify follow/unfollow functionality | Check that a user can follow another user and button updates | User logged in and viewing another user they do not follow | 1. Log in<br>2. Search for another user<br>3. Open profile<br>4. Click Follow<br>5. Observe button changes to Unfollow | User B profile (not followed) | User B added to following list and button updates to Unfollow | As expected    | Pass      |

---

## Edit a Recipe

| User Story                                                   | Test Scenario                | Test Case                                      | Pre-Conditions                              | Test Step                                                                                            | Test Data       | Expected Result                      | Actual Results             | Pass/Fail |
| ------------------------------------------------------------ | ---------------------------- | ---------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------ | -------------------------- | --------- |
| [Edit a recipe](https://github.com/MESW-LES-2025/B/issues/2) | Verify editing functionality | Check that only recipe owner can edit a recipe | User logged in and owns at least one recipe | 1. Log in<br>2. Go to My Recipes<br>3. Select recipe<br>4. Click Edit<br>5. Modify fields<br>6. Save | Recipe ID: 1024 | Recipe updates and new details saved | Recipe edited successfully | Pass      |

---

## Delete a Recipe

| User Story                                                     | Test Scenario                 | Test Case                                      | Pre-Conditions                              | Test Step                                                                                            | Test Data       | Expected Result                                    | Actual Results       | Pass/Fail |
| -------------------------------------------------------------- | ----------------------------- | ---------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------- | -------------------------------------------------- | -------------------- | --------- |
| [Delete a recipe](https://github.com/MESW-LES-2025/B/issues/3) | Verify deletion functionality | Check that only the recipe owner can delete it | User logged in and owns at least one recipe | 1. Log in<br>2. Navigate to My Recipes<br>3. Select recipe<br>4. Click Delete<br>5. Confirm deletion | Recipe ID: 1058 | Recipe permanently deleted and no longer displayed | Deleted successfully | Pass      |

---

## Create a Thematic List

| User Story                                                            | Test Scenario                 | Test Case                                      | Pre-Conditions | Test Step                                                                                                                      | Test Data               | Expected Result                                 | Actual Results                | Pass/Fail |
| --------------------------------------------------------------------- | ----------------------------- | ---------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------- | ----------------------------------------------- | ----------------------------- | --------- |
| [Create a thematic list](https://github.com/MESW-LES-2025/B/issues/4) | Verify thematic list creation | Check that user can create a named themed list | User logged in | 1. Log in<br>2. Go to My Lists<br>3. Click Create New List<br>4. Enter name and theme<br>5. Add at least one recipe<br>6. Save | “Quick Healthy Dinners” | Themed list created and visible on user profile | Themed list created correctly | Pass      |

---

## Progress Visualization

| User Story                                                            | Test Scenario           | Test Case                                            | Pre-Conditions                            | Test Step                                                                                | Test Data              | Expected Result                | Actual Results               | Pass/Fail |
| --------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------- | ------------------------------ | ---------------------------- | --------- |
| [Progress Visualization](https://github.com/MESW-LES-2025/B/issues/6) | Verify progress display | Check that progress indicator reflects user activity | User logged in with past activity actions | 1. Log in<br>2. Navigate to Profile or Progress page<br>3. Observe progress bar or level | 10 uploads, 5 comments | Progress matches user activity | Progress displayed correctly | Pass      |

---

## Upload a Recipe

| User Story                                                     | Test Scenario        | Test Case                                      | Pre-Conditions | Test Step                                                                                                                | Test Data                          | Expected Result               | Actual Results               | Pass/Fail |
| -------------------------------------------------------------- | -------------------- | ---------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------- | ----------------------------- | ---------------------------- | --------- |
| [Upload a recipe](https://github.com/MESW-LES-2025/B/issues/7) | Verify recipe upload | Check that recipe with all fields uploads fine | User logged in | 1. Log in<br>2. Go to Upload Recipe<br>3. Fill in title, ingredients, photos, steps, difficulty, time<br>4. Click Submit | Chocolate Cake<br>Medium<br>45 min | Recipe visible to other users | Recipe uploaded successfully | Pass      |

---

## View Other Users' Profiles

| User Story                                                                 | Test Scenario             | Test Case                                         | Pre-Conditions                      | Test Step                                                                                                  | Test Data       | Expected Result                                         | Actual Results      | Pass/Fail |
| -------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------- | ------------------- | --------- |
| [View other users's profiles](https://github.com/MESW-LES-2025/B/issues/8) | Verify profile visibility | Check that users can view others’ public profiles | User logged in; others have content | 1. Log in<br>2. Search for another user<br>3. Open their profile<br>4. Review recipes, lists, and activity | User @foodie123 | Profile displays recipes, lists, and activity correctly | Displayed correctly | Pass      |

---

## List of Favorite Recipes

| User Story                                                              | Test Scenario            | Test Case                                    | Pre-Conditions | Test Step                                                                                                  | Test Data       | Expected Result                          | Actual Results         | Pass/Fail |
| ----------------------------------------------------------------------- | ------------------------ | -------------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------- | --------------- | ---------------------------------------- | ---------------------- | --------- |
| [List of favorite recipes](https://github.com/MESW-LES-2025/B/issues/9) | Verify favorites feature | Check that user can add recipes to favorites | User logged in | 1. Log in<br>2. Open a recipe<br>3. Click Add to Favorites<br>4. Navigate to My Favorites and verify entry | Recipe ID: 2109 | Recipe appears in private favorites list | Favorites working fine | Pass      |

---

## Skill-Based Recipe Suggestions

| User Story                                                                                   | Test Scenario               | Test Case                                           | Pre-Conditions                     | Test Step                                                                          | Test Data                 | Expected Result                                 | Actual Results | Pass/Fail |
| -------------------------------------------------------------------------------------------- | --------------------------- | --------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------- | ------------------------- | ----------------------------------------------- | -------------- | --------- |
| [Skill Based recipe suggestions visualization](https://github.com/MESW-LES-2025/B/issues/10) | Verify suggestions accuracy | Check that suggested recipes match user skill level | User logged in with assigned skill | 1. Log in<br>2. Navigate to Suggested Recipes<br>3. Observe suggested recipes list | Skill level: Intermediate | Suggested recipes match or are near skill level | As expected    | Pass      |

---

## Comment on Reviews

| User Story                                                         | Test Scenario                | Test Case                               | Pre-Conditions                  | Test Step                                                                              | Test Data                                            | Expected Result                                | Actual Results | Pass/Fail |
| ------------------------------------------------------------------ | ---------------------------- | --------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------- | -------------- | --------- |
| [Comment on reviews](https://github.com/MESW-LES-2025/B/issues/11) | Verify comment functionality | Check that users can comment on reviews | User logged in; a review exists | 1. Log in<br>2. Open recipe<br>3. Select review<br>4. Write comment<br>5. Post comment | Review ID: 305<br>Comment: “I agree with your tips!” | Comment appears below the corresponding review | Comment posted | Pass      |

---

## New User Quiz

| User Story                                                    | Test Scenario                | Test Case                                   | Pre-Conditions                      | Test Step                                                                    | Test Data                  | Expected Result                                | Actual Results     | Pass/Fail |
| ------------------------------------------------------------- | ---------------------------- | ------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------- | -------------------------- | ---------------------------------------------- | ------------------ | --------- |
| [New user quiz](https://github.com/MESW-LES-2025/B/issues/12) | Verify quiz skill assignment | Check that quiz assigns correct skill level | New account with no skill level set | 1. Register<br>2. Complete quiz<br>3. Submit<br>4. View assigned skill level | Intermediate-level answers | Skill level assigned and saved in user profile | Assigned correctly | Pass      |

---

## User Feed

| User Story                                                | Test Scenario       | Test Case                                           | Pre-Conditions                          | Test Step                                                     | Test Data                   | Expected Result        | Actual Results | Pass/Fail |
| --------------------------------------------------------- | ------------------- | --------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------- | --------------------------- | ---------------------- | -------------- | --------- |
| [User feed](https://github.com/MESW-LES-2025/B/issues/13) | Verify feed updates | Check that followed users' posts appear in the feed | User logged in and follows another user | 1. Log in<br>2. Followed user posts recipe<br>3. Refresh feed | User A posts “Pasta Recipe” | Recipe appears in feed | Displayed      | Pass      |

---

## Profile Page

| User Story                                                   | Test Scenario              | Test Case                                             | Pre-Conditions | Test Step                                                                | Test Data                                             | Expected Result                                  | Actual Results      | Pass/Fail |
| ------------------------------------------------------------ | -------------------------- | ----------------------------------------------------- | -------------- | ------------------------------------------------------------------------ | ----------------------------------------------------- | ------------------------------------------------ | ------------------- | --------- |
| [Profile Page](https://github.com/MESW-LES-2025/B/issues/14) | Verify profile information | Check that profile shows bio, recipes, reviews, level | User logged in | 1. Log in<br>2. Navigate to Profile page<br>3. Verify displayed sections | Bio: “Food lover”; 5 cooked recipes; 3 reviews; lvl 2 | Profile displays all required sections correctly | Displayed correctly | Pass      |

---

## Search Recipes

| User Story                                                     | Test Scenario        | Test Case                                  | Pre-Conditions | Test Step                                                                   | Test Data                                   | Expected Result                               | Actual Results  | Pass/Fail |
| -------------------------------------------------------------- | -------------------- | ------------------------------------------ | -------------- | --------------------------------------------------------------------------- | ------------------------------------------- | --------------------------------------------- | --------------- | --------- |
| [Search recipes](https://github.com/MESW-LES-2025/B/issues/15) | Verify recipe search | Check filtering by title, cook time or level | User logged in | 1. Log in<br>2. Navigate to search<br>3. Enter filters<br>4. Execute search | Title: Pasta<br>Author: John<br>Level: Easy | Results contain only recipes matching filters | Correct results | Pass      |

---

## Search Users

| User Story                                                   | Test Scenario      | Test Case                                      | Pre-Conditions | Test Step                                                                  | Test Data                  | Expected Result                     | Actual Results | Pass/Fail |
| ------------------------------------------------------------ | ------------------ | ---------------------------------------------- | -------------- | -------------------------------------------------------------------------- | -------------------------- | ----------------------------------- | -------------- | --------- |
| [Search users](https://github.com/MESW-LES-2025/B/issues/16) | Verify user search | Check filtering by name, username or skill level | User logged in | 1. Log in<br>2. Go to user search<br>3. Enter filters<br>4. Execute search | Maria<br>Advanced<br>Porto | Results display only matching users | Correct        | Pass      |

---

## Integrated Ingredients Delivery

| User Story                                                                      | Test Scenario              | Test Case                          | Pre-Conditions | Test Step                                                                                  | Test Data       | Expected Result                                       | Actual Results           | Pass/Fail |
| ------------------------------------------------------------------------------- | -------------------------- | ---------------------------------- | -------------- | ------------------------------------------------------------------------------------------ | --------------- | ----------------------------------------------------- | ------------------------ | --------- |
| [Integrated Ingredients Delivery](https://github.com/MESW-LES-2025/B/issues/17) | Verify ingredient ordering | Check ordering missing ingredients | User logged in | 1. Log in<br>2. Open recipe<br>3. Select missing ingredients<br>4. Click Order Ingredients | Tomatoes, Pasta | Redirect to delivery with selected ingredients listed | Delivery opens correctly | Pass      |

---

## Achievement Badges

| User Story                                                         | Test Scenario           | Test Case                                   | Pre-Conditions | Test Step                                        | Test Data           | Expected Result                      | Actual Results  | Pass/Fail |
| ------------------------------------------------------------------ | ----------------------- | ------------------------------------------- | -------------- | ------------------------------------------------ | ------------------- | ------------------------------------ | --------------- | --------- |
| [Achievement badges](https://github.com/MESW-LES-2025/B/issues/18) | Verify badge assignment | Check badge triggers on activity milestones | User logged in | 1. Log in<br>2. Cook a recipe<br>3. View profile | First cooked recipe | Badge awarded and visible on profile | Badge displayed | Pass      |

---

## Progression

| User Story                                                  | Test Scenario            | Test Case                                    | Pre-Conditions                | Test Step                                                            | Test Data              | Expected Result                          | Actual Results | Pass/Fail |
| ----------------------------------------------------------- | ------------------------ | -------------------------------------------- | ----------------------------- | -------------------------------------------------------------------- | ---------------------- | ---------------------------------------- | -------------- | --------- |
| [Progression](https://github.com/MESW-LES-2025/B/issues/21) | Verify level progression | Check that level increases when cooking more | User logged in; recipes exist | 1. Log in<br>2. Cook multiple recipes<br>3. Check updated user level | 3 easy + 2 hard cooked | Level progresses according to difficulty | Updated        | Pass      |

---

## Edit Profile

| User Story                                                   | Test Scenario          | Test Case                           | Pre-Conditions | Test Step                                                                | Test Data                            | Expected Result                       | Actual Results    | Pass/Fail |
| ------------------------------------------------------------ | ---------------------- | ----------------------------------- | -------------- | ------------------------------------------------------------------------ | ------------------------------------ | ------------------------------------- | ----------------- | --------- |
| [Edit profile](https://github.com/MESW-LES-2025/B/issues/22) | Verify profile editing | Check name, bio, and picture update | User logged in | 1. Log in<br>2. Open Edit Profile<br>3. Update fields<br>4. Save changes | Name “Mahmud”<br>Bio “Cooking lover” | Updated information shows immediately | Updated correctly | Pass      |

---

## Review a Recipe

| User Story                                                      | Test Scenario        | Test Case                                     | Pre-Conditions | Test Step                                                            | Test Data                           | Expected Result                    | Actual Results | Pass/Fail |
| --------------------------------------------------------------- | -------------------- | --------------------------------------------- | -------------- | -------------------------------------------------------------------- | ----------------------------------- | ---------------------------------- | -------------- | --------- |
| [Review a recipe](https://github.com/MESW-LES-2025/B/issues/23) | Verify rating system | Check rating of difficulty, time, and quality | User logged in | 1. Log in<br>2. Open recipe<br>3. Select ratings<br>4. Submit review | Difficulty 4<br>Time 3<br>Quality 5 | Ratings saved and averages updated | Correct        | Pass      |
---
## See a Recipe
| User Story                  | Test Scenario                            | Pre-Conditions                                                                 | Test Step                                                                                                                                          | Test Data                                                                                                                                                                                                                                       | Expected Result                                                                                                                                                                                                                                             | Actual Results | Pass/Fail |
|----------------------------|-----------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|----------|
| [See a recipe](https://github.com/MESW-LES-2025/Tempero/issues/62) | View the “Salmão no Forno com Limão e Ervas” recipe with all core details |   1. Application is deployed and accessible. 2. User account exists with valid credentials. 3. Recipe “Salmão no Forno com Limão e Ervas” exists in the database and is visible in search. | 1. Open the Tempero application in a web browser.<br>2. On the login screen, enter the provided email and password and click **Login**.<br>3. Navigate to the **Search** page/section.<br>4. In the search input, type **“Salmão no Forno com Limão e Ervas”** and submit the search.<br>5. In the search results, click on the recipe titled **“Salmão no Forno com Limão e Ervas”**.<br>6. On the recipe page, visually check that the following are displayed:<br>&nbsp;&nbsp;a. Recipe title.<br>&nbsp;&nbsp;b. Recipe author (username) with a clickable link to the profile.<br>&nbsp;&nbsp;c. Main recipe image (if available).<br>&nbsp;&nbsp;d. Recipe description.<br>&nbsp;&nbsp;e. List of ingredients with name, quantity, and unit.<br>&nbsp;&nbsp;f. List of steps/instructions in the correct order.<br>&nbsp;&nbsp;g. Tags associated with the recipe.<br>7. (Responsiveness) Resize the browser window / use dev tools to simulate mobile and tablet and verify that the layout adapts correctly and all the above elements remain visible and usable. | **Login credentials:**<br>- Email: `temperoteam@gmail.com`<br>- Password: `123TastyFood`<br><br>**Search term:**<br>- `Salmão no Forno com Limão e Ervas` | The recipe page displays the title, author, image, description, ingredients, steps, and tags correctly and responsively. | TBD           | TBD      |

---
## See a recipe review

User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail
-- | -- | -- | -- | -- | -- | -- | -- | --
[See a recipe review](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=140759471&issue=MESW-LES-2025%7CTempero%7C68) | Verify review display functionality | Check that recipe reviews show title, rating, and comment | User is on a recipe details page with reviews available | 1. Navigate to Recipe Details page2. Scroll to Reviews section3. Observe displayed review elements | Recipe ID: 2045 | Recipe title, review comment, and star rating are correctly displayed for each review | As expected | Pass

---
## Search lists
User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail
-- | -- | -- | -- | -- | -- | -- | -- | --
Search lists | Verify list search | Check filtering by title and visibility | User logged in | 1. Log in 2. Navigate to list search 3. Enter filters 4. Execute search | Title: Quick Dinners Visibility: Following | Results display only lists matching all given filters | Correct | Pass

---
## Like a recipe
User Story | Test Scenario | Test Case | Pre-Conditions | Test Steps | Test Data | Expected Result | Actual Results | Pass/Fail
-- | -- | -- | -- | -- | -- | -- | -- | --
Favorite recipe | Verify liking a recipe | Check toggling favorite state (like/unlike) | User logged in | 1. Log in 2. Open any recipe page 3. Click the "favorite" button 4. Verify button changes to liked state 5. Click again to unlike | Recipe: Chocolate Cake | Recipe is added then removed from favorites; icon toggles accordingly | Correct | Pass
Favorite recipe | Verify persistence | Check that favorite state persists | User logged in; recipe already liked | 1. Log in 2. Open previously liked recipe 3. Refresh page | Recipe: Chocolate Cake | Favorite icon remains in "liked" state after refresh | Correct | Pass
Favorite recipe | Verify restriction | Check non-logged users cannot like recipes | User NOT logged in | 1. Open recipe page 2. Click the favorite button | Recipe: Chocolate Cake | User is prompted to log in; recipe is NOT favorited | Correct | Pass

---

## Report Inappropriate Content or Users

| User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail |
|-----------|--------------|-----------|---------------|-----------|-----------|-----------------|----------------|-----------|
| [Report content or users](https://github.com/MESW-LES-2025/Tempero/issues/123) | Verify reporting functionality | Check that users can report inappropriate content or users | User logged in; viewing content not owned by them | 1. Log in<br>2. Open a recipe, review, comment, or user profile<br>3. Click **Report** button<br>4. Select a reason in the modal<br>5. Submit report | Reason: Inappropriate content | Report is submitted and stored with reporter and timestamp | Correct | Pass |
|  | Verify report restrictions | Check users cannot report their own content | User logged in; viewing own content | 1. Log in<br>2. Open own recipe, review, comment, or profile | N/A | Report button is not visible on own content | Correct | Pass |
|  | Verify report visibility | Check report visibility is restricted | User logged in; report previously submitted | 1. Log in<br>2. Navigate to **My Reports** | N/A | User can only see their submitted reports; reports are hidden from others | Correct | Pass |


---

## Responsive Navbar Layout

| User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail |
|-----------|--------------|-----------|---------------|-----------|-----------|-----------------|----------------|-----------|
| [Responsive navbar](https://github.com/MESW-LES-2025/Tempero/issues/92) | Verify mobile responsiveness | Check navbar stacks vertically on mobile | Application deployed | 1. Open application<br>2. Resize browser to mobile width or use dev tools | Screen width < 768px | Navbar stacks vertically and all links remain accessible | Correct | Pass |
|  | Verify desktop layout | Check navbar layout on larger screens | Application deployed | 1. Open application on desktop/tablet | Screen width ≥ 768px | Navbar displays horizontally with consistent styling | Correct | Pass |
|  | Verify navigation usability | Check navbar remains functional | Application deployed | 1. Click all navbar links on mobile | N/A | Navigation works correctly without overlap or hidden items | Correct | Pass |


--- 

## Admin Restrictions on Content Creation

| User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail |
|-----------|--------------|-----------|---------------|-----------|-----------|-----------------|----------------|-----------|
| [Admin restrictions](https://github.com/MESW-LES-2025/Tempero/issues/124) | Verify admin content restrictions | Check admin cannot create content | User logged in as admin | 1. Log in as admin<br>2. Navigate to recipe pages<br>3. Navigate to review and comment sections | Admin account | Upload Recipe, Review, and Comment inputs are hidden | Correct | Pass |
|  | Verify admin view access | Check admin can view all content | User logged in as admin | 1. Log in as admin<br>2. Open recipes, reviews, comments, and profiles | N/A | Admin can view all content normally | Correct | Pass |
|  | Verify consistency | Check restrictions apply across the app | User logged in as admin | 1. Navigate through all pages with content creation | N/A | Content creation UI is hidden everywhere | Correct | Pass |

---

## Admin Dashboard

| User Story | Test Scenario | Test Case | Pre-Conditions | Test Step | Test Data | Expected Result | Actual Results | Pass/Fail |
|-----------|--------------|-----------|---------------|-----------|-----------|-----------------|----------------|-----------|
| [Admin dashboard](https://github.com/MESW-LES-2025/Tempero/issues/122) | Verify dashboard access | Check admin can access dashboard | User logged in as admin | 1. Log in as admin<br>2. Navigate to Admin Dashboard | Admin account | Admin Dashboard loads successfully | Correct | Pass |
|  | Verify access control | Check non-admin users are blocked | User logged in as non-admin | 1. Log in as regular user<br>2. Attempt to access Admin Dashboard | Regular user | Access denied or redirected | Correct | Pass |
|  | Verify statistics display | Check platform statistics visibility | User logged in as admin | 1. Open Admin Dashboard<br>2. View Stats section | Users, recipes, reviews, reports | Correct statistics displayed | Correct | Pass |
|  | Verify report moderation | Check admin can manage reports | User logged in as admin; reports exist | 1. Open Reports section<br>2. Filter by content type<br>3. Resolve or delete content | Report ID: 4012 | Report resolved and content action applied | Correct | Pass |
|  | Verify user management | Check admin can view users | User logged in as admin | 1. Open Users section | N/A | All users displayed correctly | Correct | Pass |

