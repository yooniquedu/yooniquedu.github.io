# Yoonki Doo — Personal Homepage

A simple English personal homepage prepared for SWE2021 Project Step 1.
Content is adapted from `Week12_CV.tex`. Contact information is limited to
[GitHub](https://github.com/yooniquedu).

## Files

- `index.html`: About, Education, Projects, Contact, and section navigation.
- `style.css`: typography, divider lines, responsive layout, and keyboard focus styles.
- `README.md`: preview, editing, and deployment instructions.

No build tools, JavaScript, external fonts, or package installation are required.

## Preview locally

Open `index.html` in a browser, or run this command from the folder containing it:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit <http://127.0.0.1:8000>. Press Ctrl+C in the terminal to stop the server.

## Edit

Update the text in `index.html` and the appearance in `style.css`. Keep the
section IDs in sync with navigation links. The layout switches to stacked skill
labels and values on screens up to 560px wide. No project repository links are
included because the CV does not supply any.

## Deploy to GitHub Pages

The site is deployed on GitHub Pages.

- Live site: https://yooniquedu.github.io/
- Repository: https://github.com/yooniquedu/yooniquedu.github.io
- Publishing source: main branch, / (root)
- Issues are enabled for peer contributions.

The steps below describe how to configure the deployment.

1. In the `yooniquedu` account, create a **public** repository named
   `yooniquedu.github.io` (or use that repository if it already exists).
2. Put **only `index.html`, `style.css`, and `README.md`** in the repository root
   on the `main` branch. The source CV and assignment PDFs are not deployment files.
3. In **Settings → General → Features**, enable **Issues** for peer contributions.
4. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**,
   select **main** and **/ (root)**, and save. A custom workflow is not required.
5. Wait for the latest Pages deployment in **Actions** to show a green check.
6. Open <https://yooniquedu.github.io/> and repeat the checks below on the live site.
7. Submit <https://github.com/yooniquedu/yooniquedu.github.io> on iCampus by
   **December 2, 2026, 23:59 KST**, as specified in Step 1.

See the official [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
and [publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Verification checklist

Local verification completed on November 30, 2026:

- Inspected the desktop layout and Chrome responsive previews at 320px and 390px.
  Text and long project titles wrapped within the viewport; skills stacked on mobile.
- Confirmed About and Contact navigation in Chrome and checked all five internal
  anchor targets (including the skip link) against unique HTML IDs.
- Confirmed HTTP 200 responses for the homepage, stylesheet, and GitHub profile.
- Confirmed the four required sections and GitHub-only contact information.

Repeat these checks after editing or publishing:

- Check desktop and mobile widths, including 320px and 390px: readable text,
  wrapping navigation, stacked skills, and no clipped content or horizontal overflow.
- Click About, Education, Projects, and Contact; each should reach its section.
- Tab through links to check visible focus and the “Skip to content” link.
- Open the GitHub contact link and confirm it reaches `yooniquedu`.
- Confirm `style.css` loads successfully.
- After deployment, confirm the public repository, enabled Issues, green Pages
  workflow, and live homepage. Local checks do not establish deployment success.

## Credits

Original HTML/CSS layout; no third-party template used. Personal content is based
on the owner's Week 12 CV. Created with assistance from OpenAI Codex. Disclose AI
assistance in the course report as required by the assignment and course policy.
