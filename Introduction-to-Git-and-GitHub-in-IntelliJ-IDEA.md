## Introduction to Git and GitHub in IntelliJ IDEA

Git is a powerful version control system that tracks changes to your code and makes collaboration easier. GitHub, a cloud-based Git repository hosting service, enhances Git by allowing you to store code online, collaborate with others, and access tools for managing projects. IntelliJ IDEA provides seamless Git integration through its user-friendly GUI.

---

### Prerequisites
- IntelliJ IDEA installed on your machine.
- Git installed on your computer ([Download Git here](https://git-scm.com/downloads)).
- A GitHub account ([Sign up here](https://github.com/)).

---

### 1. **Understanding Git and GitHub**

#### **Git**
- Tracks changes in your files.
- Allows you to revert to previous versions or collaborate with others.
- Works locally and can push changes to remote repositories.

#### **GitHub**
- Cloud storage for Git repositories.
- Provides tools for collaboration (issues, pull requests, code reviews).

---

### 2. **Setting Up Git in IntelliJ IDEA**

1. **Install Git on Your Computer**:
   - Ensure Git is installed. Run `git --version` in your terminal to verify.

---

### 3. **Basic Git Workflow in IntelliJ IDEA**

#### **3.1. Publish on GitHub**
1. Open your project in IntelliJ IDEA.
2. On the title bar, click `Version Control > Share Project On > GitHub`.
<img width="1361" alt="image" src="https://github.com/user-attachments/assets/26e1cdc1-e639-4cf2-8537-2155aae74ae6" />
3. Uncheck `Private`. For first-time connecting to GitHub, click `Add account > Login via GitHub...`. <br>
![image](https://github.com/user-attachments/assets/b2f1d9ca-6dd7-428e-b2b5-1bda334bf0ea) <br>
4. A browser window or tab will open. Click `Authorize in GitHub`. Sign in your GitHub account and grant permission to connect account in IntelliJ. <br>
5. Go back to IntelliJ IDEA window then click `Share`.
   - IntelliJ IDEA initializes a Git repository in your project directory.

#### **3.2. Track Changes**
- Modified files are highlighted in the Project view.
- Untracked files (not yet added to Git) appear in red.

#### **3.3. Stage Changes**
1. Go to `Git > Commit`.
2. Select files to include in the commit.
3. Add a descriptive commit message.
4. Click **Commit** or **Commit and Push**.

#### **3.4. Push Changes to Remote Repository**
1. Set up a remote repository (explained in the next section).
2. Go to `Git > Push`.
3. Select the branch and click **Push**.

---

### 4. **Connecting IntelliJ IDEA to GitHub**

#### **4.1. Add Your GitHub Account**
1. Go to `File > Settings > Version Control > GitHub`.
2. Click the **+** icon to add your GitHub account.
3. Log in via browser or token (preferred method).

#### **4.2. Create a Repository on GitHub**
1. Log in to your GitHub account.
2. Click the **+** icon (top-right) > **New repository**.
3. Fill in the repository name and other details.
4. Click **Create repository**.

#### **4.3. Add Remote Repository in IntelliJ IDEA**
1. Go to `VCS > Git > Remotes`.
2. Click **+** to add a new remote.
3. Paste the GitHub repository URL and name it `origin`.
4. Click **OK**.

---

### 5. **Performing Git Operations via IntelliJ IDEA GUI**

#### **5.1. Pull Changes**
- Go to `Git > Pull`.
- Fetch and integrate changes from the remote repository.

#### **5.2. Push Changes**
- Commit your changes.
- Go to `Git > Push` to upload your commits to the remote repository.

#### **5.3. View File History**
- Right-click a file > `Git > Show History`.

#### **5.4. Resolve Conflicts**
1. Go to `Git > Merge`.
2. Use the built-in conflict resolver to merge changes.

---
