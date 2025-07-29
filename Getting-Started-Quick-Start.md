# 🚀 Quick Start - Your First 30 Minutes with EduLite

> **Get EduLite running on your computer in 30 minutes or less. We'll guide you through every step!**

## 🎯 What You'll Achieve

In the next 30 minutes, you'll:
- ✅ Get the EduLite code on your computer
- ✅ Set up the backend (Django) server
- ✅ Set up the frontend (React) application
- ✅ See EduLite running in your browser
- ✅ Be ready to make your first contribution!

## 📋 Before You Start

### Required Software

You need these programs installed:

| Software | Version | Check if installed | Download |
|----------|---------|-------------------|----------|
| **Git** | Any recent | `git --version` | [Download](https://git-scm.com/downloads) |
| **Python** | 3.8 or newer | `python --version` | [Download](https://python.org/downloads/) |
| **Node.js** | LTS version | `node --version` | [Download](https://nodejs.org/) |
| **pip** | Usually with Python | `pip --version` | Comes with Python |
| **npm** | Comes with Node.js | `npm --version` | Comes with Node.js |

### Quick Check

Open your terminal and run:
```bash
git --version && python --version && node --version
```

If all three show version numbers, you're ready! If not, install the missing software.

## 🏃 Let's Get Started!

### Step 1: Get the Code (2 minutes)

1. **Fork the repository** (creates your own copy)
   - Go to [github.com/ibrahim-sisar/EduLite](https://github.com/ibrahim-sisar/EduLite)
   - Click the "Fork" button (top right)
   - Wait for GitHub to create your copy

2. **Clone to your computer**
   ```bash
   git clone https://github.com/YOUR_USERNAME/EduLite.git
   cd EduLite
   ```
   Replace `YOUR_USERNAME` with your GitHub username!

3. **Check you're in the right place**
   ```bash
   ls
   ```
   You should see folders like `backend/`, `Frontend/`, and files like `README.md`

### Step 2: Set Up Backend (10 minutes)

#### 2.1 Navigate to Backend
```bash
cd backend
```

#### 2.2 Create Virtual Environment

**What's this?** A virtual environment keeps EduLite's Python packages separate from your other projects.

**Windows:**
```bash
python -m venv venv
.\venv\Scripts\activate
```

**Mac/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

**How to know it worked:** Your terminal prompt should now start with `(venv)`

#### 2.3 Install Backend Dependencies
```bash
pip install -r requirements.txt
```

This installs all Python packages EduLite needs. It might take 2-5 minutes.

#### 2.4 Navigate to Django Project
```bash
cd EduLite
```

#### 2.5 Set Up Database
```bash
python manage.py migrate
```

This creates the database tables EduLite needs to store data.

#### 2.6 Create Admin User (Optional)
```bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account. You can skip this for now!

#### 2.7 Start Backend Server
```bash
python manage.py runserver
```

**Success!** You should see:
```
Starting development server at http://127.0.0.1:8000/
```

**Keep this terminal open!** The backend needs to keep running.

### Step 3: Set Up Frontend (10 minutes)

**Open a new terminal window/tab** (keep backend running!)

#### 3.1 Navigate to Frontend
```bash
cd EduLite  # Start from project root
cd Frontend/EduLiteFrontend
```

#### 3.2 Install Frontend Dependencies
```bash
npm install
```

This downloads all JavaScript packages. Might take 3-5 minutes.

#### 3.3 Start Frontend Server
```bash
npm run dev
```

**Success!** You should see something like:
```
LOCAL: http://localhost:5173/
```

### Step 4: See EduLite in Action! (1 minute)

1. **Open your browser**
2. **Go to** `http://localhost:5173/`
3. **You should see** the EduLite homepage!

🎉 **Congratulations! EduLite is running on your computer!**

## 🔍 Quick Checks

### Both Servers Running?

You should have two terminal windows:
- **Terminal 1**: Backend (Django) - Shows `Starting development server...`
- **Terminal 2**: Frontend (React) - Shows `Local: http://localhost:5173/`

### Can You See?

- **Frontend**: Beautiful EduLite interface at `http://localhost:5173/`
- **Backend API**: Raw API at `http://127.0.0.1:8000/api/`
- **Admin Panel**: Django admin at `http://127.0.0.1:8000/admin/` (if you created superuser)

## 🚦 Common Issues & Quick Fixes

### "Command not found" Errors

| Error | Solution |
|-------|----------|
| `python: command not found` | Try `python3` instead of `python` |
| `pip: command not found` | Try `pip3` or `python -m pip` |
| `npm: command not found` | Reinstall Node.js from nodejs.org |

### Port Already in Use

**Backend (port 8000):**
```bash
python manage.py runserver 8001
```
Then backend runs at `http://127.0.0.1:8001/`

**Frontend (port 5173):**
Vite automatically finds next available port!

### Installation Errors

**Python packages fail:**
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**npm packages fail:**
```bash
npm cache clean --force
npm install
```

### Virtual Environment Not Activating

**Windows:** Make sure you're in Command Prompt or PowerShell (not Git Bash)

**Mac/Linux:** Make sure you use `source` not just `./`

## 🎯 What's Next?

### Now that EduLite is running:

1. **Make your first contribution!**
   - See [First-Contribution.md](First-Contribution) - Fix a typo in 15 minutes!

2. **Explore the codebase:**
   - Frontend code: `Frontend/EduLiteFrontend/src/`
   - Backend code: `backend/EduLite/`

3. **Join the community:**
   - [Discord](https://discord.gg/phXnxX2dD4) - Get help in real-time
   - [GitHub Discussions](https://github.com/ibrahim-sisar/EduLite/discussions) - Share ideas

4. **Choose your path:**
   - [Frontend Developer Guide](Frontend) - React, UI/UX
   - [Backend Developer Guide](Backend) - Django, APIs
   - [Designer Guide](Design) - Wireframes, user experience

## 📝 Quick Reference

### Daily Development Commands

**Start Backend:**
```bash
cd backend/EduLite
source venv/bin/activate  # or .\venv\Scripts\activate on Windows
python manage.py runserver
```

**Start Frontend:**
```bash
cd Frontend/EduLiteFrontend
npm run dev
```

**Stop Servers:**
Press `Ctrl+C` in each terminal

### Project Structure
```
EduLite/
├── backend/           # Django backend
│   ├── EduLite/      # Main Django project
│   ├── users/        # User management
│   └── requirements.txt
├── Frontend/         # React frontend
│   └── EduLiteFrontend/
│       ├── src/      # React components
│       └── package.json
└── README.md         # Project overview
```

## 💡 Pro Tips

1. **Use two terminal windows** - One for backend, one for frontend
2. **Keep both servers running** while developing
3. **Frontend auto-refreshes** when you save changes
4. **Backend needs restart** for Python code changes (Ctrl+C, then run again)
5. **Check Discord** if stuck - Someone's always happy to help!

## 🆘 Still Stuck?

**Don't worry! We've all been there.**

1. **Take a screenshot** of your error
2. **Join our [Discord](https://discord.gg/phXnxX2dD4)**
3. **Post in #help channel**
4. **Someone will help within minutes!**

Remember: Every expert was once a beginner. Your questions help us improve documentation for the next person!

---

*Congratulations on taking your first step with EduLite! You're now part of a global community building education for everyone. Welcome aboard! 🎓*

> 💚 **The journey of a thousand miles begins with a single step. You just took yours!**