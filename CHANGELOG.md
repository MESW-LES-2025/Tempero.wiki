# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to a sprint based versioning.

## [Unreleased] - yyyy-mm-dd


## [Sprint 4] - 2025-12-19

**Added**
* Admins can now access a dashboard to view platform statistics (total users, recipes, reviews, pending reports): [Admin Dashboard](link-to-ticket);
* Admins can manage user reports with filtering by content type (All, Review, Recipe, Comment, User): [Admin Dashboard](https://github.com/MESW-LES-2025/Tempero/issues/122);
* Admins can resolve reports with options to delete content or mark as resolved: [Admin Dashboard](https://github.com/MESW-LES-2025/Tempero/issues/122);
* Admins can view and manage all platform users: [Admin Dashboard](https://github.com/MESW-LES-2025/Tempero/issues/122);
* Users can report inappropriate content (reviews, comments, recipes) and users: [Content Reporting](https://github.com/MESW-LES-2025/Tempero/issues/123);
* Report submission modal with context-specific reasons for each content type: [Content Reporting](https://github.com/MESW-LES-2025/Tempero/issues/123);
* XP progress card component now displayed on profile and home pages: [XP Display](https://github.com/MESW-LES-2025/Tempero/issues/6);
* Database schema for reports table with RLS policies for content moderation;
* is_admin column added to profiles table for admin access control;
* Recover Password page and recovery email sends correct recovery link;

**Changed**
* XP progress bar removed from navbar and moved to dedicated card component;
* Navbar now stacks vertically on mobile devices for better responsive design;
* Admins are now restricted from creating content (recipes, reviews, comments) to focus on moderation;
* Password restrictions increased (at least, one capital, one non-capital and at least one symbol or number) for increased security; 

**Fixed**
* Navbar layout now properly responsive on mobile devices;
* Removed unused state variables from navbar component;
* Fixed navigation into listing page; 
* Remove likes/favorites redundancy by removing it from two possible places to like; 

## [Sprint 3] - 2025-12-5
Here we write upgrading notes for brands. It's a team effort to make them as straightforward as possible.

**Added**
* Users can now receive suggestions of recipes to cook based on their experience level in the home page:[Recipe suggestions](https://github.com/MESW-LES-2025/Tempero/issues/10); 
* Users can see the most recent upload and recipe reviews in a section in the home page: [Recent Activity](https://github.com/MESW-LES-2025/Tempero/issues/13); 
* Popular recipes (based on overall recipe interaction: likes, recipe reviews) are now displayed in a section in the home page: [See popular recipes](https://github.com/MESW-LES-2025/Tempero/issues/13);
* Users can now search for lists in the search page: [Search list](https://github.com/MESW-LES-2025/Tempero/issues/73); 
* Static pages are now available (about us, FAQ): [Static pages](https://github.com/MESW-LES-2025/Tempero/issues/75); 
* The website footer is now displayed: [Static pages](https://github.com/MESW-LES-2025/Tempero/issues/75); 
* Users can now review a recipe, based on the accuracy of the time it took in reality in comparison to what the uploader said, based on taste and based on how accurate the difficulty described was. They can also leave a textual description to their review: [Review a recipe](https://github.com/MESW-LES-2025/Tempero/issues/23); 
* If a recipe has a review, users can comment on them:[Comment on a recipe](https://github.com/MESW-LES-2025/Tempero/issues/11); 
* Users can now visualize the reviews left on a recipe:[See reviews](https://github.com/MESW-LES-2025/Tempero/issues/81); 
* Users can now see the rating of the recipe in a card, containing quality, time and taste rating, and the average as well; 
* When a user completes a review the xp points are increased, and a toast is shown showing how many points were raised: [Progression](https://github.com/MESW-LES-2025/Tempero/issues/21); 
* The user can now see a visualization of how far its left to reach the next level in the navbar: [Visualization](https://github.com/MESW-LES-2025/Tempero/issues/6);
* When a user transitions to another level, a card showing congratulations, and the new level title is shown; 
* Users can like a recipe, therefore adding it to their favorites list: [Like a recipe](https://github.com/MESW-LES-2025/Tempero/issues/74); 
* Users can now see their favorites list: [See favorites list](https://github.com/MESW-LES-2025/Tempero/issues/9); 


**Changed**
* Users can now edit their profile picture, not hardcoded anymore; 

**Fixed**
* Routes are now protected, requiring the user to be logged in in order to access them, with the exception of the landing page; 
* Fixed the default user level, since it wasn't properly loading and updating level and gamification elements automatically; 
* Recipe cards are now consistent between home page, search page and profile page; 

## [Sprint 2] - 2025-11-21

**Added**
* Profile page displays recipes fetched from the DB:[See a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=140482462&issue=MESW-LES-2025%7CTempero%7C62);
* Profile page displays reviews fetched from the DB [See a review](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=140759471&issue=MESW-LES-2025%7CTempero%7C68); 
* Profile page displays users's public recipe lists: [See a list](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=138972658&issue=MESW-LES-2025%7CTempero%7C40);
* Users can follow other users: [Follow a user](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133180772&issue=MESW-LES-2025%7CTempero%7C1);
* Users can search for other users: [Search for a user](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133258616&issue=MESW-LES-2025%7CTempero%7C16); 
* Users can search for recipes: [Search for a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133258616&issue=MESW-LES-2025%7CTempero%7C16);
* Users can see the recipe page: [See a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=140482462&issue=MESW-LES-2025%7CTempero%7C62);
* Users can upload a recipe: [Upload a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133184065&issue=MESW-LES-2025%7CTempero%7C7); 
* Users can delete a recipe: [Delete a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133182626&issue=MESW-LES-2025%7CTempero%7C3); 
* Users can edit a recipe: [Edit a recipe](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133182330&issue=MESW-LES-2025%7CTempero%7C2); 
* **Automated acceptance tests** covering login and all profile page functionalities;
* **Unit tests** for core features across the codebase;
* New CI pipeline to run tests and build artifacts on pull requests targeting staging and main;
* Deployment pipeline that automatically deploys all commits pushed to main.

**Changed**
* Profile page user card layout;

**Fixed**
* Profile page now displays level correctly: [Profile Page](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133257483&issue=MESW-LES-2025%7CTempero%7C14);
* Recipes and reviews in profile page are not hard coded anymore;
* Profile picture display according to mockup; 

## [Sprint 1] - 2025-11-7

**Added**
* Users can register using email and password: [Register feature](https://github.com/orgs/MESW-LES-2025/projects/2?pane=issue&itemId=133259280&issue=MESW-LES-2025%7CTempero%7C19);
* Users can login using credentials used when registering: [Login feature](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133259331&issue=MESW-LES-2025%7CTempero%7C20);
* A nav bar is visible to facilitate navigation: [Navbar](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=136240869&issue=MESW-LES-2025%7CTempero%7C29); 
* Users can change their name and bio: [Edit Profile](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133408733&issue=MESW-LES-2025%7CTempero%7C22);
* Users can answer to quiz to get their cooking level assessment, which will be used for other features: [New User Quiz](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133255643&issue=MESW-LES-2025%7CTempero%7C12);
* Profile page initial but reviews and recipes are hard coded: [Profile Page](https://github.com/orgs/MESW-LES-2025/projects/2/views/1?pane=issue&itemId=133257483&issue=MESW-LES-2025%7CTempero%7C14);

**Changed**

**Fixed**
