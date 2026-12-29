# DevOps Lecture 08 Assignment — SE-241033

## Files
- `app.js`: small Node.js HTTP application
- `package.json`: project metadata and syntax-check script
- `Dockerfile`: container image instructions
- `.github/workflows/main.yml`: GitHub Actions CI/CD workflow

## Before pushing
1. Create a public Docker Hub repository named `se-241033`.
2. In GitHub repository Settings → Secrets and variables → Actions, add:
   - `DOCKER_USERNAME`: your Docker Hub username
   - `DOCKER_PASSWORD`: a Docker Hub access token (not your account password)
3. Ensure your GitHub repository is named `SE-241033` and its default branch is `main`.

## Important workflow behavior
- Pushes to `main`: syntax check, Docker Hub login, extra check, build and push.
- Pull requests targeting `main`: syntax check and extra check. Docker publishing is skipped for pull requests.

## Suggested first push
```bash
git init
git add .
git commit -m "Initial DevOps project"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/SE-241033.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username.
