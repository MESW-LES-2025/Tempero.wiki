# Iteration #3
## Sprint review
### [Demo video](link)

The demo video presents the features implemented during Sprint #4, focusing on authentication flow improvements, dynamic layout integration, profile-driven navigation, and new UI components supporting user progression and engagement. It showcases the newly protected routes, updated navbar with real-time user data, introduction of an application-wide layout structure, and expanded recipe/review content components.

**Description of the video:**<br>

### Textual description

The focus for Sprint 4 was to introduce content moderation capabilities, improve mobile responsiveness, and enhance user experience through better XP visualization. This sprint built on the authentication and profile features from Sprint 3 and introduced the first administrative tools for platform governance.

During this sprint, the team delivered and integrated the following:

- **Admin dashboard and content moderation system:** A comprehensive admin dashboard was implemented with three main sections: Stats (displaying real-time platform metrics including total users, recipes, reviews, and pending reports), Reports (allowing admins to filter and manage user-submitted reports by content type), and Users (providing an overview of all platform users). Admins can now resolve reports with options to either delete flagged content or mark reports as resolved while keeping the content.

- **Content reporting functionality:** Users can now report inappropriate content across the platform. Report buttons were added to reviews, comments, recipes, and user profiles. A modal-based interface allows users to select context-specific reasons for their reports (spam, inappropriate content, harassment, misinformation, etc.). All reports are stored in a new database table with proper RLS policies ensuring only reporters and admins can view them.

- **Admin role restrictions:** To maintain platform integrity and avoid conflicts of interest, admins are now restricted from creating content. The "Upload Recipe" button, "Review Recipe" functionality, and comment input fields are hidden for admin users, allowing them to focus solely on moderation duties.

- **XP progress display improvements:** The XP progress bar was removed from the navbar to improve mobile UX and reduce clutter. A new XpCard component was created to display user level, chef type, and progress bar in a more prominent and user-friendly way. This card is now shown on both the user's profile page and the home page, providing better visibility of progression mechanics.

- **Mobile responsiveness enhancements:** The navbar was redesigned to stack vertically on mobile devices, significantly improving navigation on smaller screens. The layout now uses responsive Tailwind classes (flex-col on mobile, flex-row on desktop) to ensure a consistent experience across all device sizes.

- **Database schema updates:** Added `is_admin` column to the profiles table for role-based access control. Created a new `reports` table with columns for tracking reported content, reporter information, report status, and resolution details. Implemented comprehensive RLS policies allowing admins to view/update all reports and delete any content, while regular users can only create and view their own reports.

Overall, this sprint introduced critical platform governance tools, improved mobile user experience, and established the foundation for community-driven content moderation.


### Planned vs effective

<img width="1929" height="1223" alt="Screenshot 2025-12-15 at 13 23 22" src="https://github.com/user-attachments/assets/62d66b0b-b532-443e-b431-e45b4944fc08" />

Board goals description

[After Sprint Board]

Planned vs Effective -> In text

## Sprint retrospective

### What went well?

- The admin dashboard architecture with tabbed navigation provides a clean and intuitive interface for moderation tasks.

- The modal-based approach for report submission and resolution creates a smooth user experience without page navigation.

- Database migrations were properly structured and documented, making schema changes reproducible across environments.

- The XpCard component successfully decluttered the navbar while improving XP visibility on key pages.

- Responsive navbar implementation significantly improved mobile usability without breaking desktop layouts.

- RLS policies were carefully designed to ensure proper access control for both regular users and admins.

- Team coordination remained strong, with clear separation of concerns between admin features, user features, and UI improvements.

### What could we do better next sprint?

- We should establish a more formal process for testing admin-specific features to ensure proper access control.

- Migration workflow could be streamlined by documenting the CLI setup process for all team members.

- We should consider adding more comprehensive error handling for report submission and resolution actions.

- Mobile testing should be incorporated earlier in the development process rather than as a final step.

### What is still puzzling us

- We need to determine the best approach for notifying users when their reports are resolved.

- We're considering whether admins should have the ability to ban users or if content deletion is sufficient.

- We need to decide on a strategy for handling false reports or report abuse.

- We're evaluating whether to add analytics or metrics tracking for admin actions and platform health monitoring.