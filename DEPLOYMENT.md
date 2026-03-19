# Ironcore Gym - Deployment Guide

This project is built using React and Vite. It is extremely fast and easy to deploy as a static site to any modern hosting platform. 

Here are the step-by-step guides for the top three most popular free hosting platforms.

---

## 1. Deploying to Vercel (Recommended)
Vercel is the easiest and fastest way to deploy a Vite application.

1. **Push your code to GitHub.** Create a new repository on GitHub and push the `ironcore-gym` folder there.
2. Go to [Vercel](https://vercel.com/) and sign up or log in using your GitHub account.
3. Click **Add New** > **Project** from your dashboard.
4. Import your newly created `ironcore-gym` GitHub repository.
5. Vercel will automatically detect that you are using Vite. Leave all build settings as their defaults:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
6. Click **Deploy**. Your premium site will be live on a secure HTTPS URL in less than a minute!

---

## 2. Deploying to Netlify
Netlify is another phenomenal and completely free global CDN for static websites.

1. **Push your code to GitHub.**
2. Log into [Netlify](https://www.netlify.com/).
3. Click **Add new site** > **Import an existing project**.
4. Authorize GitHub and select your repository.
5. Configure the build settings:
   - **Base directory**: (leave blank)
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Click **Deploy site**.

---

## 3. Deploying to GitHub Pages
If you want to host it entirely on GitHub for free:

1. In your `package.json`, add a `"homepage"` field at the top:
   ```json
   "homepage": "https://yourusername.github.io/ironcore-gym",
   ```
2. Update your `vite.config.js` to set the base path:
   ```javascript
   export default defineConfig({
     plugins: [react()],
     base: '/ironcore-gym/', // This should exactly match your github repo name
   })
   ```
3. Run `npm install gh-pages --save-dev` in your terminal.
4. Add these deploy scripts to your `package.json`:
   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist",
     ...
   }
   ```
5. In your terminal, run `npm run deploy`. Your site will be published to the `gh-pages` branch and instantly accessible!

---

### Verifying a Production Build Locally
If you want to test exactly how the site will run in a production environment before deploying it to the internet, run these commands in your project folder:

```bash
npm run build
npm run preview
```
This will compile the optimized code into the `dist` folder and serve it locally just like Vercel or Netlify would.
