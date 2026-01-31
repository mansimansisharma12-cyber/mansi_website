# Deployment Guide for VS Global Accounting Website

This is a static website built with HTML, CSS, and JavaScript. You can deploy it for free on many modern hosting platforms.

## Option 1: Netlify (Recommended - Easiest)
Netlify is perfect for static sites. It's free, fast, and supports drag-and-drop deployment.

### Steps:
1.  Go to [Netlify Drop](https://app.netlify.com/drop).
2.  Open your project folder `d:\mansi_website` in File Explorer.
3.  **Drag and drop** the entire folder into the Netlify area saying "Drag and drop your site folder here".
4.  Wait a few seconds. Netlify will deploy it and give you a live URL (e.g., `random-name.netlify.app`).
5.  **To use a custom domain** (like `vsglobalaccounting.com`):
    *   Sign up/Log in to Netlify to claim the site.
    *   Go to "Domain Settings" > "Add custom domain".

---

## Option 2: Vercel (Fast & Professional)
Vercel is another excellent choice for static sites.

### Steps:
1.  Install the Vercel CLI (Command Line Interface):
    ```powershell
    npm install -g vercel
    ```
2.  Run the deploy command in your project folder:
    ```powershell
    cd d:\mansi_website
    vercel
    ```
3.  Follow the prompts (Log in with Email/GitHub, answer 'Y' to setup questions).
4.  It will provide a production URL immediately.

---

## Option 3: GitHub Pages (Best if you use Git)
If you want to keep your code in a repository.

### Steps:
1.  Initialize Git in your folder:
    ```powershell
    git init
    git add .
    git commit -m "Initial commit"
    ```
2.  Create a new repository on GitHub.
3.  Push your code to GitHub.
4.  Go to Repository **Settings** > **Pages**.
5.  Under "Source", select `main` branch and `/ (root)` folder.
6.  Click **Save**. Your site will be live at `yourusername.github.io/repository-name`.

---

## Option 4: Traditional Hosting (cPanel/FTP)
If you have purchased hosting (like GoDaddy, HostGator, Bluehost).

### Steps:
1.  Log in to your hosting Control Panel (cPanel).
2.  Open **File Manager**.
3.  Navigate to `public_html`.
4.  **Upload** your files.
    *   You might need to zip your `mansi_website` folder contents first, upload the zip, and then **Extract** it in `public_html`.
5.  Ensure `index.html` is directly inside `public_html` (not inside a subfolder).
