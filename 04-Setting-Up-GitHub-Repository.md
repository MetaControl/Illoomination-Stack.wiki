# Step-by-Step Guide to Setting Up GitHub Repository and Adding It as a Project

## Introduction
In this guide, we'll set up a **GitHub repository** to manage all the code for our e-commerce project and add it as a **GitHub Project** to track the development process. This will help us maintain an organized workflow and document progress effectively.

### Prerequisites
- **GitHub Account**: You must have a GitHub account and access to create repositories.
- **GitHub Pro Account**: Since you have a GitHub Pro account, we'll leverage some of the Pro features, like advanced project management.

---

## Step 1: Create the GitHub Repository

1. **Log in to GitHub**
   - Go to [github.com](https://github.com) and log in to your GitHub account.

2. **Create a New Repository**
   - In the top-right corner, click on the **+** icon and select **New repository**.

3. **Repository Settings**
   - **Repository Name**: Choose a descriptive PROJECT_NAME, like `ecommerce-k8s-nuxt-medusa`.
   - **Description**: Add a brief description, e.g., "E-commerce store using Medusa, Nuxt.js, Kubernetes, and Vercel."
   - **Public or Private**: Set the repository to **public** if you want others to be able to easily fork and contribute. Otherwise, you can keep it **private** initially and make it public later.
   - **Initialize the Repository**: Check the box for **Add a README file** to provide an overview.

4. **Create the Repository**
   - Click **Create repository**.

---

## Step 2: Add Essential Files

1. **README.md**
   - **Edit README.md** to provide a comprehensive overview of the project, its goals, technologies, and setup instructions.

2. **.gitignore**
   - Click **Add file** > **Create new file** and name it `.gitignore`. Use the following content to exclude common files and folders:
   ```
   node_modules
   .DS_Store
   .env
   dist
   coverage
   ```

3. **LICENSE (Optional)**
   - If this project will be open source, add a **LICENSE** file (e.g., MIT license) to define how others can use the code.

---

## Step 3: Forking and Cloning the Repository

### **For External Users or Yourself Who Want to Use the Project**
If you, or others want to work off from your (or this/my) project, they should follow these instructions:

1. **Fork the Repository**
   - Go to the repository page on GitHub.
   - Click the **Fork** button at the top-right corner to create their own copy of the repository under their GitHub account.

2. **Clone the Forked Repository**
   - Open their terminal and run:
   ```bash
   git clone https://github.com/THEIR/YOUR_USERNAME/PROJECT_NAME.git
   ```
   - Replace `THEIR/YOUR_USERNAME` with their or your GitHub username.

3. **Navigate to the Project Folder**
   ```bash
   cd ecommerce-k8s-nuxt-medusa
   ```

4. **Sync Updates from the Original Repository** (Optional)
   - Set the original repository as the upstream to sync future updates:
   ```bash
   git remote add upstream https://github.com/YOUR/MY_USERNAME/PROJECT_NAME.git
   ```
   - Pull updates from the upstream repository to keep the forked repository up to date:
   ```bash
   git pull upstream main
   ```

### **For You or Collaborators with Direct Access**

1. **Clone the Repository Locally**
   - Open your terminal and run:
   ```bash
   git clone https://github.com/YOUR_USERNAME/PROJECT_NAME.git
   ```
   - Replace `YOUR_USERNAME` with your GitHub username.

2. **Navigate to the Project Folder**
   ```bash
   cd ecommerce-k8s-nuxt-medusa
   ```

3. **Create Branches for Development**
   - Create a branch for working on different sections of the project:
   ```bash
   git checkout -b setup-frontend
   git checkout -b setup-backend
   ```

---

## Step 4: Set Up GitHub Project Board

1. **Navigate to the Repository**
   - Go to the newly created repository on GitHub.

2. **Go to the Projects Tab**
   - Click on the **Projects** tab near the top of the repository page.

3. **Create a New Project**
   - Click **Create a project**.
   - **Project Name**: Use something like `E-commerce Development Board`.
   - **Template**: Choose **Basic Kanban** to keep track of tasks (To do, In Progress, Done).

4. **Add Columns and Cards**
   - Add columns such as **Backlog**, **In Progress**, **Review**, **Completed**.
   - Create cards to define tasks, like **Set Up Nuxt.js Frontend**, **Deploy Backend on Kubernetes**, **Add Payment Gateway**, etc.

---

## Step 5: Link Issues to the Project Board

1. **Create Issues**
   - Go to the **Issues** tab in your repository and click on **New issue**.
   - Create issues for tasks that need to be completed, e.g., **Configure Kubernetes Cluster**.

2. **Add Issues to Project Board**
   - While creating an issue, use the **Projects** dropdown to add it to the **E-commerce Development Board**.
   - Alternatively, drag and drop the issues from the **Issues** page onto the project board.

---

## Step 6: Add Wiki for Documentation

1. **Enable Wiki**
   - Go to the **Wiki** tab in your repository.
   - Click **Create the first page**.

2. **Create an Overview Page**
   - Add an overview page that provides essential information about the project.
   - Add pages like **Development Setup**, **Deployment Guide**, **API Documentation**, etc., to provide comprehensive documentation throughout the project.

---

## Step 7: Set Up Repository Permissions

1. **Manage Access**
   - In your repository, click on **Settings** > **Manage access**.
   - Add collaborators or teams who will contribute to the project.

2. **Assign Permissions**
   - Assign permissions such as **Read**, **Write**, or **Admin**, based on their roles in the project.

---

## Step 8: Forking and Collaborating Without Local Cloning

### **For External Users Who Want to Use the Project**
If you or others want to work off from your/my project, they should follow these instructions:

1. **Fork the Repository**
   - Go to the repository page on GitHub.
   - Click the **Fork** button at the top-right corner to create their/your own copy of the repository under their/your GitHub account.

2. **Make Changes Directly on GitHub**
   - Navigate to the file you want to edit and click the **pencil icon** to make edits directly in the GitHub web interface.
   - Once edits are made, click **Commit changes**. You can commit to the current branch or create a new branch for these changes.

3. **Create Pull Requests**
   - After making changes, create a **pull request** from your forked repository back to the original repository. This will allow you to propose your changes.

### **For You or Collaborators with Direct Access**

1. **Work Directly on GitHub**
   - Instead of cloning, you can make changes to files directly on the GitHub web interface.
   - **Branch Management**: Navigate to the branch dropdown menu to create and switch between branches as needed.
   - **Edit Files**: Click on files to edit them directly on GitHub and save changes by committing.

2. **Create Branches for Development**
   - Create a branch for working on different sections of the project by selecting **Branch: main** dropdown and clicking **New branch**.
   - Name the branch appropriately, like `setup-frontend` or `setup-backend`.

3. **Pull Requests for Merging Changes**
   - Once the changes are complete, use **pull requests** to merge the branches into the main branch. This ensures changes are reviewed and tested before integration.

---


## Summary
By following these steps, you'll have a **GitHub repository** fully set up with essential files, a **project board** to manage the tasks, and a **Wiki** to document all processes. This setup will allow for organized development, comprehensive documentation, and clear visibility of the project’s progress.

### Next Steps
- Start working on the **frontend setup** using Nuxt.js and deploy it on Vercel.
- Document the process in the Wiki as you go, and update the project board to track progress.
