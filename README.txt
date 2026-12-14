DEALERTRACK LAUNCH PAGE

This is a small, separate launch page for your existing Google Apps Script app.
It does not modify Code.gs, Index.html, your spreadsheet, or your PIN.

PUBLISH WITH GITHUB PAGES
1. Sign in to GitHub and create a NEW public repository named dealertrack-launch.
2. Upload these three files to the repository root:
   - index.html
   - apple-touch-icon.png
   - favicon-32.png
   - site.webmanifest
3. Open the repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish and copy the published https://...github.io/dealertrack-launch/ address.
7. Open that published address in Safari on the iPhone.
8. Tap Share > Add to Home Screen. Name it DealerTrack and enable Open as Web App if shown.
9. Remove the old DealerTrack shortcut first, if it is still present.
10. Tap the new Home Screen icon. The launch page opens; tap Open DealerTrack to enter the existing app and use the same PIN.

IMPORTANT
- Do not change or redeploy your Google Apps Script project for this launch page.
- Keep the GitHub repository public so the page and icon are accessible.
- Do not share your Google account credentials or PIN.
