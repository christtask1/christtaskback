# 🐙 GitHub Setup for Backend Deployment

## Quick Setup Steps

### 1. Create GitHub Repository

1. **Go to GitHub.com** and sign in
2. **Click "New Repository"** (green button)
3. **Repository Settings**:
   - **Name**: `christtask-backend` (or your preferred name)
   - **Description**: `Christian Apologetics RAG Chatbot - Backend API`
   - **Visibility**: Public (for free Render deployment) or Private
   - **Don't initialize** with README, .gitignore, or license (we already have them)

### 2. Connect Local Repository to GitHub

Run these commands in your terminal:

```bash
# Add the GitHub repository as remote origin
git remote add origin https://github.com/YOUR_USERNAME/christtask-backend.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Replace `YOUR_USERNAME`** with your actual GitHub username!

### 3. Verify Upload

- Go to your GitHub repository
- Verify all files are uploaded
- Check that `.env` is NOT uploaded (it should be in .gitignore)

## 🚀 Deploy to Render

Once your repository is on GitHub:

1. **Go to Render Dashboard**: [dashboard.render.com](https://dashboard.render.com)
2. **New Web Service**: Click "New +" → "Web Service"  
3. **Connect Repository**: Select your `christtask-backend` repository
4. **Configure**:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python start.py`
5. **Set Environment Variables**:
   - `OPENAI_API_KEY`
   - `PINECONE_API_KEY`  
   - `PINECONE_ENVIRONMENT`
6. **Deploy**: Click "Create Web Service"

## 📁 Repository Structure

Your GitHub repository will contain:
```
christtask-backend/
├── app/                 # FastAPI application
├── scripts/            # Document embedding scripts
├── documents/          # Sample apologetics content
├── render.yaml         # Render deployment config
├── start.py           # Production startup script
├── requirements.txt   # Python dependencies
├── DEPLOYMENT.md      # Detailed deployment guide
├── DEPLOY_CHECKLIST.md # Step-by-step checklist
└── README.md          # Documentation
```

## 🔒 Security Notes

- ✅ `.env` file is in `.gitignore` (never committed)
- ✅ API keys are set as environment variables in Render
- ✅ No sensitive data in repository

## 🎯 What's Next?

After GitHub setup:
1. Deploy to Render using your new repository
2. Set environment variables in Render dashboard
3. Embed documents using the local script
4. Test your live API!

Your backend will be live at: `https://your-app-name.onrender.com` 🌐

