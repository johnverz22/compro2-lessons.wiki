### Introduction to Git and GitHub in IntelliJ IDEA (GUI Guide)

This guide provides a beginner-friendly introduction to using Git and GitHub with IntelliJ IDEA. You'll learn how to initialize a Git repository, connect to GitHub, publish your project, configure Git locally, clone a GitHub repository, and manage GitHub accounts securely on a shared computer.

---

### Lesson Objectives

By the end of this lesson, you will be able to:
1. Understand Git and GitHub basics.
2. Publish your IntelliJ IDEA project to GitHub as a public repository.
3. Commit and push changes while setting up Git configuration locally.
4. Clone an existing repository from GitHub into IntelliJ IDEA.
5. Log out of GitHub in IntelliJ IDEA for security on shared computers.

---

### Prerequisites

- IntelliJ IDEA installed on your machine.
- Git installed on your computer ([Download Git here](https://git-scm.com/downloads)).
- A GitHub account ([Sign up here](https://github.com/)).

---

### 1. **Understanding Git and GitHub**

#### **Git**
- Tracks changes in your files.
- Lets you revert to previous versions or collaborate with others.
- Operates locally and integrates with remote repositories.

#### **GitHub**
- A cloud platform for hosting Git repositories.
- Enables online collaboration, issue tracking, and project management.

![git_github](https://github.com/user-attachments/assets/c3ca25a6-a72a-4930-a096-7d452481b964)

---

### 2. **Publishing a Project to GitHub in IntelliJ IDEA**

#### **2.1. Initialize Version Control and Publish to GitHub**
1. Open your project in IntelliJ IDEA.
2. Click **Version Control** on the title bar, then select **Publish Project on GitHub**.
3. Log in to your GitHub account:
   - A browser window will open.
   - Log in to GitHub and authorize IntelliJ IDEA.
4. In the "Publish to GitHub" dialog:
   - Set the **repository name** (default: project folder name).
   - Choose **public** for visibility (accessible to everyone).
   - Add a description (optional).
5. Click **Share**. IntelliJ IDEA will:
   - Initialize a Git repository locally.
   - Push the project to GitHub.

---

### 3. **Committing and Pushing Changes**

#### **3.1. Configure Git Locally**
1. Open the terminal in IntelliJ IDEA (`Alt + F12` or `View > Tool Windows > Terminal`).
2. Set your local Git configuration:
   ```bash
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```
   > **Note:** These settings only apply to the current project.

#### **3.2. Stage and Commit Changes**
1. Make changes to your files.
2. Click **Version Control** on the bottom toolbar.
3. Review modified files.
4. Add a commit message and click **Commit**.

#### **3.3. Push Changes to GitHub**
1. After committing, click **Version Control > Push**.
2. Select the branch and click **Push** to upload changes to GitHub.

#### **3.4. Pull Updates from GitHub**
1. To fetch updates from remote repository (GitHub), click **Version Control > Update Project...**.

![git_workflow](https://github.com/user-attachments/assets/def5ed47-c006-43b3-9016-b47d43034685)


---

### 4. **Cloning an Existing GitHub Repository**

1. Copy the repository URL from GitHub:
   - Go to the repository on GitHub.
   - Click the **Code** button and copy the HTTPS URL.
2. Open IntelliJ IDEA and go to **File > New > Project from Version Control**.
3. Paste the repository URL and specify a local directory for cloning.
4. Click **Clone**. IntelliJ IDEA will:
   - Download the repository files.
   - Set up Git for the project.

---

### 5. **Logging Out of GitHub in IntelliJ IDEA**

If you are on a shared computer, it's essential to log out of your GitHub account after using IntelliJ IDEA:

1. Go to `File > Settings > Version Control > GitHub`.
2. Select your account and click the **Remove** (trash can) icon.
3. Confirm removal to ensure your credentials are not accessible by others.
