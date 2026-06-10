# ZIAD HOST - Railway Deployment Guide

## Steps to Deploy on Railway

### 1. Connect GitHub Repository
- Go to https://railway.app
- Click "New Project"
- Select "Deploy from GitHub"
- Connect your GitHub account
- Select the repository: zmhmdalhmaqy-wq/server_hub

### 2. Environment Variables
Add these variables in Railway dashboard:

```
PORT=5000
SECRET_KEY=your_secret_key_here
ADMIN_EMAIL=admin@ziadhost.com
ADMIN_PASSWORD=admin123
```

### 3. Deploy
Railway will automatically:
- Detect the Dockerfile
- Build the Docker image
- Deploy the application
- Provide you with a public URL

### 4. Access Your Site
Once deployed, you'll get a URL like:
`https://your-project.railway.app`

## Default Credentials
- Email: admin@ziadhost.com
- Password: admin123

## Troubleshooting

If you get errors:
1. Check Railway logs in the dashboard
2. Ensure PORT environment variable is set to 5000
3. Make sure requirements.txt has all dependencies

## Support
For issues, check the Railway documentation: https://docs.railway.app
