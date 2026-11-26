📦 ZIP to GitHub Auto Uploader

<p align="center">
  <strong>Upload Entire ZIP Projects to GitHub in One Click.</strong>
  <br/>
  A fast, lightweight, and serverless GitHub uploader built with HTML, CSS, JavaScript, and JSZip.
</p><p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/GitHub_API-181717?style=for-the-badge&logo=github&logoColor=white" />
</p><p align="center">
  <img src="https://img.shields.io/badge/Backend-Not%20Required-success?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Platform-Web-orange?style=flat-square" />
</p>---

✨ Overview

ZIP to GitHub Auto Uploader is a browser-based tool that makes uploading entire ZIP projects to GitHub incredibly simple.

Instead of manually extracting files and uploading them one by one, simply select a ZIP archive, preview its contents, configure your repository, and upload everything directly to GitHub.

No backend server. No complicated Git commands. Just a browser and your GitHub account.

🚀 Key Features

Feature| Description
📦 ZIP Extraction| Extract ZIP archives directly in your browser using JSZip.
👀 File Preview| Inspect extracted files and folder structures before uploading.
🧹 Smart Root Cleanup| Automatically removes a single unnecessary outer wrapper folder when applicable.
🔐 GitHub Authentication| Connect using a GitHub Personal Access Token.
🌍 Repository Visibility| Create either Public or Private repositories.
⚡ Batch Upload| Upload files using GitHub's Blob, Tree, and Commit APIs.
📁 Folder Preservation| Maintain the original directory structure.
💾 Local Token Storage| Optionally save your token in browser localStorage.
🌐 Serverless| No backend server or database required.

🛠️ Technology Stack

- HTML5 — Application structure.
- CSS3 — Responsive and modern user interface.
- JavaScript — Application logic and GitHub API integration.
- JSZip — Client-side ZIP extraction.
- GitHub REST API — Repository creation.
- Git Data API — Blob, Tree, and Commit operations.
- LocalStorage — Optional local token persistence.

📸 Application Workflow

        SELECT ZIP FILE
               |
               ▼
       EXTRACT ZIP ARCHIVE
               |
               ▼
       PREVIEW FILE STRUCTURE
               |
               ▼
       CONNECT GITHUB ACCOUNT
               |
               ▼
       CONFIGURE REPOSITORY
               |
               ▼
       CREATE GITHUB REPOSITORY
               |
               ▼
       UPLOAD FILES & COMMIT
               |
               ▼
       SUCCESS! 🎉

⚙️ Getting Started

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

2. Open the Project

Navigate to the project directory:

cd YOUR_REPOSITORY

3. Run the Application

Open "index.html" in any modern web browser.

No build tools, package installation, or backend configuration are required.

🔑 GitHub Personal Access Token

To use the uploader, you need a GitHub Personal Access Token.

1. Open GitHub Settings.
2. Navigate to Developer Settings.
3. Select Personal Access Tokens.
4. Generate a new token (classic).
5. Enable the "repo" scope.
6. Generate and copy your token.
7. Paste it into the application's Settings panel.

Important: Never share your token with anyone.

📤 How to Upload a ZIP Project

1. Open the application.
2. Go to Settings and enter your GitHub token.
3. Select your ZIP archive.
4. Review the extracted file structure.
5. Click আপলোড ও রিপোজিটরি তৈরি করুন.
6. Enter your desired repository name.
7. Select Public or Private visibility.
8. Start uploading.
9. Open your newly created GitHub repository!

🔒 Security & Privacy

Security is important when working with GitHub access tokens.

- ZIP extraction happens locally in your browser.
- No dedicated backend server is required.
- Tokens may be stored in browser "localStorage".
- Avoid saving tokens on shared or public devices.
- Use the minimum permissions required.
- Revoke your token from GitHub settings whenever necessary.

Note: Browser storage is not encrypted and the application must be served from a trusted origin. Never use an untrusted or modified copy of the application with a GitHub token.

🌐 GitHub Pages Deployment

You can host this application for free using GitHub Pages.

1. Push the project files to a GitHub repository.
2. Open repository Settings.
3. Navigate to Pages.
4. Select the deployment branch.
5. Save the configuration.
6. Open your published website.

📋 Requirements

- A modern web browser.
- An active GitHub account.
- A GitHub Personal Access Token.
- A ZIP archive containing your project files.
- Internet connection for GitHub API requests.

🗺️ Future Improvements

- [ ] Upload progress with real-time percentage.
- [ ] File size and file count indicators.
- [ ] Better handling of GitHub API rate limits.
- [ ] Upload retry and error recovery.
- [ ] Support for large ZIP archives.
- [ ] Improved file exclusion options.
- [ ] Repository update and existing repository support.
- [ ] GitHub OAuth authentication.

🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a Pull Request.

📄 License

This project is licensed under the MIT License.

See the "LICENSE" (LICENSE) file for details.

---

<p align="center">
  <strong>📦 ZIP to GitHub Auto Uploader</strong>
  <br/>
  Made for developers who love simplicity.
  <br/><br/>
  ⭐ If you find this project useful, consider giving it a star!
</p>
