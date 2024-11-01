# Step-by-Step Guide to Deploying the Frontend on Vercel

## Introduction
In this guide, we'll deploy the **frontend** of our e-commerce project to **Vercel** using the repository we created on GitHub. Vercel offers an easy way to deploy modern frontends, especially for frameworks like **Nuxt.js**, making the process very efficient.

### Prerequisites
- **GitHub Repository**: Set up and linked as per our previous guide.
- **Vercel Account**: You should have a Vercel account linked to GitHub.
- **Nuxt.js Project**: The frontend code should be ready to deploy.

---

## Step 1: Add Nuxt.js to Your GitHub Repository

1. **Set Up Nuxt.js Locally or Via Vercel CLI**
   - You will need the Nuxt.js project files in your repository. You can either set up Nuxt.js locally and push it to GitHub or use Vercel's CLI to initialize the setup directly.

2. **Initialize Nuxt.js Project**
   - You can initialize a Nuxt.js project by running:
     ```bash
     npx create-nuxt-app ecommerce-k8s-nuxt-medusa
     ```
     - You will be prompted to provide information such as the project name, server-side rendering (SSR) or static site generation (SSG), CSS framework, etc.
     - Select your preferred settings, but SSR is usually the best for an e-commerce site.

3. **Push Nuxt.js Project to GitHub**
   - After setting up the Nuxt.js project, navigate into the project directory:
     ```bash
     cd ecommerce-k8s-nuxt-medusa
     ```
   - Initialize a new Git repository:
     ```bash
     git init
     git add .
     git commit -m "Initial Nuxt.js setup"
     ```
   - Add your remote repository and push:
     ```bash
     git remote add origin https://github.com/YOUR_USERNAME/ecommerce-k8s-nuxt-medusa.git
     git branch -M main
     git push -u origin main
     ```

4. **Verify Repository Contents**
   - Ensure that your GitHub repository now has all the Nuxt.js files, including `nuxt.config.js`, `pages/`, `components/`, and `package.json`.

---

## Step 2: Create a Vercel Account

1. **Sign Up or Log In to Vercel**
   - Go to [vercel.com](https://vercel.com) and **sign up** or **log in**.
   - Use your **GitHub** credentials to create a Vercel account. This will make it easy to import repositories directly from GitHub.

2. **Authorize GitHub Access**
   - If this is your first time logging in, Vercel will ask to **authorize** GitHub access. Allow it to do so.
   - This authorization will enable Vercel to import your repositories and automate deployments.

---

## Step 3: Import Your GitHub Repository

1. **Click "New Project"**
   - Once logged in to Vercel, click the **New Project** button.

2. **Import Git Repository**
   - Under the **Import Git Repository** section, click **Continue with GitHub**.
   - Locate your repository, e.g., `ecommerce-k8s-nuxt-medusa`, and click on it to import it into Vercel.

3. **Project Setup**
   - Vercel will prompt you to **configure the project**.
   - Choose a **team** if you are working within a group or select **Personal Account**.

---

## Step 4: Configure the Nuxt.js Project

1. **Framework Detection**
   - Vercel will automatically detect that you are using **Nuxt.js** and will apply the appropriate settings.

2. **Environment Variables**
   - If your Nuxt.js frontend needs environment variables (e.g., API endpoints for Medusa), add them during the setup:
     - Navigate to **Environment Variables** within the Vercel settings.
     - Click **Add New**, enter the **variable name** and **value**, and choose the environment (production or development).

3. **Build and Output Settings**
   - Vercel will usually detect these settings based on the framework, but you can adjust if necessary:
     - **Build Command**: Should be `nuxt build` for a Nuxt project.
     - **Output Directory**: Should be `.nuxt/dist` or just `dist` depending on your configuration.

---

## Step 5: Deploy the Project

1. **Click Deploy**
   - Once everything is configured, click **Deploy**.
   - Vercel will start building the project. It will pull the latest code from GitHub, install dependencies, and build the Nuxt application.

2. **Monitor Build Status**
   - The deployment process will be displayed live on the screen.
   - Any errors will also be shown, allowing you to troubleshoot if needed.

3. **Deployment Completion**
   - Once the deployment is successful, you will receive a unique **Vercel URL**, e.g., `https://yourproject.vercel.app`, which you can use to view your live frontend.

---

## Step 6: Link a Custom Domain (Optional)

1. **Go to Domains Tab**
   - In your Vercel project dashboard, click on the **Domains** tab.

2. **Add Your Custom Domain**
   - Click **Add Domain** and enter your custom domain name.
   - You will need to update your **DNS settings** with your domain registrar to point to Vercel.
   - Vercel will provide specific DNS records (e.g., CNAME or A records) that need to be added.

3. **Verify Domain Setup**
   - Once DNS settings are updated, click **Verify** in Vercel to confirm the domain setup.
   - After verification, your frontend will be accessible via your custom domain.

---

## Step 7: Testing the Deployment

1. **Access the Live URL**
   - Use the URL provided by Vercel to access the live version of your Nuxt.js frontend.

2. **Check Key Features**
   - Ensure all components are rendering correctly.
   - Test **basic navigation** to ensure links are working.
   - Verify that the connection to the backend (Medusa) works correctly (e.g., product listings, checkout, etc.).

3. **Resolve Issues**
   - If you encounter issues, Vercel will show **logs** from the deployment.
   - You can debug by going to the **Deployments** tab and clicking on the deployment instance to view logs.

---

## Step 8: Redeploy After Code Updates

1. **Push Changes to GitHub**
   - Any changes you make to the frontend (e.g., updates to Nuxt components) should be committed and pushed to GitHub.

2. **Automatic Redeploy**
   - Vercel will automatically detect changes in the linked GitHub repository and trigger a redeployment.

3. **Manual Redeploy** (Optional)
   - You can also trigger a manual redeployment from the **Deployments** tab in Vercel if needed.

---

## Summary
By following these steps, you will have successfully deployed the **Nuxt.js frontend** of your e-commerce store to **Vercel**. This setup allows for continuous integration and deployment, ensuring your frontend stays updated automatically with every change.

### Next Steps
- Connect the **Nuxt.js frontend** to the **Medusa backend** once it's set up on Kubernetes.
- Document this process in your GitHub Wiki and update your project board to reflect the latest progress.

Let me know if you need help connecting the frontend with the backend or if you have questions about Vercel or other aspects of deployment!
