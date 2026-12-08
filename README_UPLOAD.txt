GITHUB PAGES WEBSITE STARTER

Files:
- index.html: website homepage
- assets/project-poster.webp: poster image
- FINAL-REPORT.pdf: add your final report PDF here before publishing

Before publishing:
1. Replace ADD-FINAL-VIDEO-LINK and ADD-BUILD-VIDEO-LINK with publicly viewable video URLs.
2. Add more photos to assets/ and add matching <img> tags in index.html.
3. Put the final report PDF in this folder and name it FINAL-REPORT.pdf.
4. Update the report abstract with the final GitHub Pages URL. The PDF draft is included; replace it with the approved final PDF after edits.

To publish:
1. Create a new public GitHub repository named ece155-wireless-power (or another name).
2. Upload all files and folders from this package to the repository's root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose the main branch and / (root), then Save.
6. Wait for the Pages deployment. The site URL will be https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
7. Open the URL in a private/incognito browser to verify that it is public and working.

For videos:
- Recommended: upload to YouTube as Unlisted, then use the share URL in the site.
- Or upload a small MP4 to the repository under assets/ and embed it with:
  <video controls><source src="assets/your-video.mp4" type="video/mp4"></video>
- Large videos are better hosted externally; ensure anyone with the link can view them.

For photos:
- Upload JPG, PNG, or WebP files into assets/.
- Reference them from index.html with a relative path, e.g.:
  <img src="assets/coil-closeup.jpg" alt="Close-up of the receiver coil">
