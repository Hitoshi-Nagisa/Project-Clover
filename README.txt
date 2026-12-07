PROJECT CLOVER — FIRST WORKING PROTOTYPE

WHAT THIS VERSION DOES
- Responsive iPhone/iPad-friendly interface.
- Create, edit and delete character profiles.
- Create, edit and delete personas.
- Create individual or group roleplay conversation records.
- Save user messages locally in the browser.
- Import a basic character-card JSON file.
- Export a character and export/restore a full Clover backup.
- Cache the app shell for offline reopening after the first successful visit.

WHAT IT DOES NOT DO YET
- It does NOT generate AI responses. No AI model is connected.
- It does NOT yet implement semantic/long-term memory retrieval.
- It does NOT yet import every variation of Character Card V2.
- It does NOT yet download or run GGUF/MLC models.
- The model picker is a planning placeholder.

IMPORTANT PRIVACY NOTES
- Data is stored in this browser's localStorage on this device.
- It is not uploaded to a chatbot server by this prototype.
- Export backups regularly.
- Clearing Safari website data can erase local data.
- Do not use Private Browsing for your main installation.
- The hosted app source files are separate from your locally stored roleplay data.

HOW TO PUT IT ONLINE FOR INSTALLATION
1. Create a free GitHub account if you do not already have one.
2. In Safari, open github.com and create a NEW PUBLIC repository named project-clover.
3. Upload the files from this folder to the repository root using GitHub's web interface.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS address in Safari on iPhone/iPad.
8. Use Share > Add to Home Screen. Enable Open as Web App if shown.
9. Open Clover once while online, then test airplane mode.

No characters or chats are stored in the GitHub repository. They remain in the browser's local storage.

NEXT DEVELOPMENT MILESTONE
Add a capability test for WebGPU, then connect a small model supported by the chosen local inference runtime. Do not download a multi-gigabyte model until the compatibility test passes.
