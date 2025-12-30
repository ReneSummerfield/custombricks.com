# Setting Up GitHub Repository

Follow these steps to upload your CustomBricks.com project to GitHub:

## Step 1: Initialize Git Repository (if not already done)

```bash
cd /Users/Guest/Downloads/custombricks.com
git init
git branch -M main
```

## Step 2: Add All Files

```bash
git add .
```

## Step 3: Make Initial Commit

```bash
git commit -m "Initial commit: CustomBricks.com website with AI design studio, cart, checkout, and user accounts"
```

## Step 4: Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it: `custombricks.com` (or any name you prefer)
5. Choose Public or Private
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

## Step 5: Connect and Push to GitHub

After creating the repository, GitHub will show you commands. Use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/custombricks.com.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Alternative: Using GitHub CLI (if installed)

If you have GitHub CLI installed:

```bash
gh repo create custombricks.com --public --source=. --remote=origin --push
```

## Troubleshooting

If you get authentication errors:
- Use a Personal Access Token instead of password
- Or set up SSH keys for GitHub
- Or use GitHub Desktop application

## Files Included

- All HTML pages (index, design, cart, checkout, login, account, etc.)
- styles.css (complete styling)
- README.md (project documentation)
- .gitignore (excludes system files)

Your repository is now ready!

