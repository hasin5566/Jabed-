# 📦 ZIP to GitHub Auto Uploader

A lightweight, serverless web tool built with **HTML, CSS, JavaScript**, and **JSZip** that extracts `.zip` files directly in the browser, creates a new GitHub repository, and pushes all extracted files in their exact folder structure using the **GitHub REST API & Git Data API**.

## ✨ Features

* **Browser-Based ZIP Extraction:** Extracts `.zip` files client-side via `JSZip` with zero backend server required.
* **Ordered File Preview:** Lists extracted files sequentially before uploading so you can inspect the structure.
* **Smart Root Folder Cleanup:** Automatically strips a single outer wrapper folder when present so project files sit cleanly at the repository root.
* **GitHub Settings & Token Storage:** Saves your GitHub Personal Access Token locally in `localStorage` for quick reuse.
* **Private or Public Repository Creation:** Choose whether the new repository is `Private` or `Public` right before pushing.
* **Fast Batch Commit:** Uses Git Blobs, Trees, and Commits to push files cleanly in a single commit flow.

## 🚀 How to Use

### 1. Create a GitHub Personal Access Token
1. Sign in to your GitHub account.
2. Go to **Settings > Developer settings > Personal access tokens > Tokens (classic)**.
3. Click **Generate new token (classic)**.
4. Enter a token note, select the **`repo`** scope, generate the token, and copy it.

### 2. Run the App
* **Local / Mobile Browser:** Save the main code as `index.html` and open it directly in any modern browser.
* **GitHub Pages:** Upload `index.html`, `README.md`, and `LICENSE` to a repository and enable **GitHub Pages** to use it as a live web app.

### 3. Upload a ZIP Archive
1. Click **⚙️ Settings** in the top-right corner, paste your GitHub token, and save.
2. Select a `.zip` file to preview its extracted files.
3. Click **আপলোড ও রিপোজিটরি তৈরি করুন**, enter a repository name, choose **Private** or **Public**, and push to GitHub.

## 🔒 Security Note

* Your Personal Access Token is stored in your browser's `localStorage`. Avoid saving tokens on shared or public devices.
* Use a token with only the required permissions (`repo`) and revoke it anytime from GitHub settings if no longer needed.

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
