# Portfolio Website

This is the portfolio website for Sree Praveen Challa.

## Deployment

### Vercel

This project is a static site and can be deployed easily on Vercel.

1.  Push this repository to GitHub.
2.  Log in to Vercel and click "Add New..." -> "Project".
3.  Import the repository.
4.  Vercel should automatically detect that this is a static site.
    *   **Framework Preset:** Other (or None)
    *   **Build Command:** (Leave empty)
    *   **Output Directory:** (Leave empty)
5.  Click "Deploy".

If you encounter issues, ensure that the `vercel.json` file is present in the root directory.

### GitHub Pages

1.  Go to the repository settings on GitHub.
2.  Navigate to the "Pages" section.
3.  Under "Source", select "Deploy from a branch".
4.  Select the `main` (or `master`) branch and the `/ (root)` folder.
5.  Click "Save".

Your site will be live at `https://<username>.github.io/<repository-name>/`.

## Files

*   `index.html`: The main entry point of the website.
*   `praveen_resume.pdf`: A placeholder for the resume file. **Please replace this with your actual resume PDF.**
*   `vercel.json`: Configuration file for Vercel deployment.
