Our CI process is structured around two key transitions that ensure code quality, stability, and traceability throughout the delivery pipeline.

---

## Transition 1 – Feature Branch → Staging

All new features, changes, and bug fixes are developed in isolated feature branches. Once the implementation is complete, the developer opens a pull request targeting the **staging** branch. This action automatically triggers the CI pipeline, which performs the following steps:

- **End-to-End (E2E) Tests**  

![WhatsAppVideo2025-12-19at16 34 42-ezgif com-video-to-gif-converter (2)](https://github.com/user-attachments/assets/da36d0be-dfb1-4d26-87a8-76429ef94af4)





  Validates the application against the defined acceptance criteria, ensuring correct behavior from a user’s perspective.

  The E2E tests run by using a remote browser option called chromium, and they are written using the cucumber framework. 

  On the pipeline they run on headless mode.

  

- **Build and Test Stage**, composed of:
  - **Unit Tests**  
    Verifies the correctness of individual components in isolation.

    <img width="1438" height="836" alt="Screenshot 2025-12-19 at 16 21 52" src="https://github.com/user-attachments/assets/7f5d186b-04b4-45eb-ac6d-6ed151a379d1" />

    As we develop features we run the tests locally, but the same exact process happens in the Pull Request pipeline as well


  - **Build Script Execution**  
    Ensures the application builds successfully and that no breaking changes were introduced.

<img width="1419" height="490" alt="Screenshot 2025-12-19 at 15 55 58" src="https://github.com/user-attachments/assets/4bc01fb8-1c9f-4443-bb93-00b5b7963d6d" />

Only after all pipeline stages pass successfully is the pull request eligible to be merged into the staging branch.

---

## Transition 2 – Staging → Production

Once the codebase is stable and validated in the staging environment, it is ready to be promoted to production. This transition includes the following steps:

- **Building the Application**
- **Applying Database Migrations (if required)**  
  Ensures the production database schema is aligned with the staging environment.
- **Deploying the Application**  
  Releases the validated version to end users.

<img width="1431" height="661" alt="Screenshot 2025-12-19 at 15 57 25" src="https://github.com/user-attachments/assets/30ea6d5f-0d2d-4f83-a9a4-82cce2a89185" />


---

This two-step CI process provides clear traceability between code changes, automated validations, and deployments, significantly reducing risk and ensuring production stability.