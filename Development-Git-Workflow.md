# 🌿 Git Workflow & Collaboration

> **From finding an issue to merging code - how we build EduLite together**

## 🎯 Why This Workflow Matters

Our Git workflow ensures:
- **Clear communication** across global contributors
- **Quality code** through reviews and testing
- **Project stability** with atomic commits
- **Learning opportunities** for all skill levels

---

## 📋 Table of Contents

- [Workflow Overview](#workflow-overview)
- [Finding Work](#finding-work)
- [Claiming Issues](#claiming-issues)
- [Branch Management](#branch-management)
- [Making Changes](#making-changes)
- [Pull Requests](#pull-requests)
- [Code Reviews](#code-reviews)
- [Advanced Workflows](#advanced-workflows)

---

## 🔄 Workflow Overview

### The EduLite Flow

```mermaid
graph LR
    A[Find/Create Issue] --> B[Discuss & Plan]
    B --> C[Claim Issue]
    C --> D[Create Branch]
    D --> E[Make Changes]
    E --> F[Push & Create PR]
    F --> G[Code Review]
    G --> H[Merge]
    G -.-> E
```

### Quick Reference

```bash
# 1. Update your main branch
git checkout main
git pull upstream main

# 2. Create feature branch
git checkout -b issue/123-add-study-timer

# 3. Make changes and commit
git add .
git commit -m "feat: add study timer component"

# 4. Push to your fork
git push origin issue/123-add-study-timer

# 5. Create PR on GitHub
```

---

## 🔍 Finding Work

### Where to Look

#### 1. GitHub Issues

**Browse existing issues**:
- [All Open Issues](https://github.com/ibrahim-sisar/EduLite/issues)
- [Good First Issues](https://github.com/ibrahim-sisar/EduLite/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
- [Help Wanted](https://github.com/ibrahim-sisar/EduLite/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
- [META Issues](https://github.com/ibrahim-sisar/EduLite/issues?q=is%3Aissue+is%3Aopen+label%3AMETA) (for larger features)

**Issue Types**:
- **bug**: Something isn't working
- **enhancement**: New feature or request
- **documentation**: Improvements or additions to documentation
- **MAIN QUEST**: Core features of EduLite
- **META**: Large features broken into sub-tasks

#### 2. GitHub Discussions

**For broader ideas**:
- Feature proposals
- Architecture decisions
- Community feedback
- "What should I work on?" questions

#### 3. Discord Channels

**Real-time coordination**:
- `#help-wanted`: Urgent needs
- `#backend`: Backend-specific tasks
- `#frontend`: UI/UX tasks
- `#ideas`: Brainstorming

### Creating New Issues

**Before creating an issue**:
1. Search existing issues (might already exist)
2. Discuss in Discord/Discussions first
3. Get feedback on approach

**Good Issue Example**:

```markdown
## [FRONTEND-FEATURE] Add Study Timer Component

### Current Situation
Students have no way to track their study sessions within EduLite.

### Proposed Solution
Create a timer component that:
- Tracks study time
- Saves sessions locally
- Shows daily/weekly statistics
- Works offline

### Benefits
- Helps students manage time
- Provides motivation through progress tracking
- Lightweight (works on 2G)

### Technical Approach
- React component with hooks
- LocalStorage for offline data
- Simple, clean UI

### Files to Create/Modify
- `src/components/study/StudyTimer.jsx` (new)
- `src/pages/Dashboard.jsx` (add timer)
- `src/utils/timeHelpers.js` (new)
```

---

## 🎯 Claiming Issues

### The Claiming Process

1. **Check Assignees**: Look at the right sidebar
   - If assigned → Someone's working on it
   - If unassigned → Available to claim

2. **Comment to Claim**:
   ```
   I'd like to work on this! I plan to:
   - [Brief approach]
   - [Estimated timeline]
   ```

3. **Self-Assign**: Click "assign yourself" or wait for maintainer

4. **Start Work**: Only after claiming!

### Claiming Etiquette

**Do**:
- ✅ Claim issues you can complete
- ✅ Ask questions if unclear
- ✅ Update if you can't continue
- ✅ Start with smaller issues first

**Don't**:
- ❌ Claim multiple issues at once
- ❌ Claim and disappear
- ❌ Work on claimed issues
- ❌ Be afraid to ask for help

### Release Policy

If no activity for 7 days:
- Issue may be unassigned
- Others can claim it
- No hard feelings!

---

## 🌿 Branch Management

### Branch Naming Convention

```
type/issue-number-brief-description
```

**Types**:
- `feat/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `style/` - Formatting, missing semi-colons, etc.
- `refactor/` - Code restructuring
- `test/` - Adding tests
- `chore/` - Maintenance tasks

**Examples**:
```bash
feat/123-add-study-timer
fix/456-login-error-handling
docs/789-update-api-guide
refactor/234-extract-auth-logic
```

### Working with Branches

#### Initial Setup (One Time)

```bash
# 1. Fork on GitHub (click Fork button)

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/EduLite.git
cd EduLite

# 3. Add upstream remote
git remote add upstream https://github.com/ibrahim-sisar/EduLite.git

# 4. Verify remotes
git remote -v
# Should show:
# origin    https://github.com/YOUR_USERNAME/EduLite.git (fetch)
# origin    https://github.com/YOUR_USERNAME/EduLite.git (push)
# upstream  https://github.com/ibrahim-sisar/EduLite.git (fetch)
# upstream  https://github.com/ibrahim-sisar/EduLite.git (push)
```

#### For Each Feature

```bash
# 1. Update main branch
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# 2. Create feature branch
git checkout -b feat/123-study-timer

# 3. Work on your feature
# ... make changes ...

# 4. Keep branch updated (periodically)
git fetch upstream
git merge upstream/main
```

### Branch Best Practices

1. **One branch per issue**
2. **Keep branches small and focused**
3. **Update from main regularly**
4. **Delete after merging**
5. **Never commit directly to main**

---

## 💻 Making Changes

### Commit Guidelines

#### Commit Message Format

```
type(scope): brief description

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:

```bash
# Simple commits
git commit -m "feat: add study timer component"
git commit -m "fix: resolve login error on slow connections"
git commit -m "docs: update API authentication guide"
git commit -m "style: fix indentation in UserProfile component"
git commit -m "test: add unit tests for friend request logic"

# Detailed commit
git commit -m "feat(chat): implement real-time message delivery

- Add WebSocket connection for instant messaging
- Implement message queue for offline users
- Add typing indicators
- Optimize for 2G networks

Closes #234"
```

### Atomic Commits

**Each commit should**:
- Have a single, clear purpose
- Be self-contained
- Not break the build
- Be reversible

```bash
# ❌ BAD: Everything in one commit
git add .
git commit -m "add timer, fix bugs, update docs"

# ✅ GOOD: Separate commits
git add src/components/Timer.jsx
git commit -m "feat: create Timer component"

git add src/utils/timeHelpers.js
git commit -m "feat: add time formatting utilities"

git add tests/Timer.test.jsx
git commit -m "test: add Timer component tests"

git add README.md
git commit -m "docs: document Timer usage"
```

### Working with Unstable Internet

**For contributors with connection issues**:

```bash
# 1. Work offline, commit locally
git add .
git commit -m "feat: implement feature"

# 2. When connection available, push all at once
git push origin your-branch-name

# 3. If push fails, try smaller chunks
git push origin HEAD~3:your-branch-name  # Push older commits first
git push origin your-branch-name         # Then push the rest
```

---

## 🚀 Pull Requests

### Creating a Great PR

#### PR Title Format

```
Type: Brief description
```

Examples:
- `feat: add study timer to dashboard`
- `fix: resolve WebSocket reconnection issue`
- `docs: add Arabic translation for setup guide`

#### PR Template

```markdown
## Summary

Brief description of what this PR does.

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Description

Detailed explanation of the changes:
- What problem does this solve?
- How does it work?
- Any design decisions?

## Testing

- [ ] I have tested these changes locally
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] I have tested on slow network (if applicable)

## Screenshots (if applicable)

[Add screenshots for UI changes]

## Related Issues

Closes #123
Relates to #456

## Checklist

- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] Any dependent changes have been merged and published
```

### PR Best Practices

1. **Keep PRs focused**: One feature/fix per PR
2. **Write clear descriptions**: Help reviewers understand
3. **Add screenshots**: For any UI changes
4. **Link issues**: Use "Closes #123" to auto-close
5. **Test thoroughly**: Including edge cases
6. **Self-review first**: Check your own code
7. **Be responsive**: Address feedback quickly

### Real PR Examples

#### Excellent PR: Course Setup (#110)

**What made it great**:
- Clear summary with bullet points
- Technical decisions explained
- Comprehensive testing (97% coverage)
- Organized code structure
- Helpful context for reviewers

```markdown
## Summary

Implemented the foundational Course module including models, 
choices architecture, and comprehensive unit tests.

## Key Features and Technical Decisions

1. **Dedicated Course App Structure**
   - Created new Django app `courses`
   - Registered in INSTALLED_APPS

2. **Modular Choices Architecture**
   - Introduced course_subjects.json
   - Created model_choices.py loader
   - Reused shared choices for consistency

3. **Core Data Models**
   - Course: Core metadata
   - CourseModule: Content linking
   - CourseMembership: User enrollment
   - CourseChatRoom: Course-specific chat

## Tests and Coverage
- ✅ 100% test coverage on new code
- ✅ All models thoroughly tested
- ⚠️ Timezone warnings to address later
```

---

## 👀 Code Reviews

### For Authors

**Preparing for review**:
1. Self-review your changes
2. Ensure CI passes
3. Update PR description
4. Tag relevant reviewers

**During review**:
- Respond to all comments
- Ask for clarification if needed
- Make requested changes promptly
- Mark conversations as resolved

**Example responses**:
```markdown
# Accepting feedback
"Good catch! I've updated the error handling in commit abc123."

# Explaining decisions
"I chose this approach because it works better on slow 
connections. The alternative would require 3x more bandwidth."

# Asking for clarification
"I'm not sure I understand. Could you provide an example 
of what you mean?"
```

### For Reviewers

**What to look for**:
- Code correctness
- Performance implications
- Security concerns
- Code style consistency
- Test coverage
- Documentation

**Review comments should be**:
- Constructive and helpful
- Specific with examples
- Focused on code, not person
- Educational when possible

**Good review examples**:

```markdown
# Suggesting improvement
"This works, but we could optimize for slow networks by using 
`select_related` here:

```python
users = User.objects.select_related('profile').all()
```

This reduces database queries from N+1 to 1."

# Praising good code
"Excellent error handling here! The user-friendly messages 
will really help students understand what went wrong."

# Asking questions
"I'm curious about this approach. What happens if the user 
loses connection during this operation?"
```

### Review Etiquette

**Do**:
- ✅ Be kind and respectful
- ✅ Explain the "why"
- ✅ Suggest alternatives
- ✅ Acknowledge good work
- ✅ Consider contributor's experience level

**Don't**:
- ❌ Be dismissive or rude
- ❌ Nitpick unnecessarily
- ❌ Block on preferences
- ❌ Assume malintent
- ❌ Make it personal

---

## 🚀 Advanced Workflows

### Working with META Issues

**META issues** are large features broken into sub-tasks:

```markdown
## [META] WebSocket Infrastructure #74

### Sub-tasks:
- [ ] Install Django Channels (#75)
- [ ] Setup Redis layer (#76)
- [ ] Implement authentication (#77)
- [ ] Create message routing (#78)
```

**Process**:
1. Read entire META issue first
2. Claim specific sub-task
3. Coordinate with others working on related tasks
4. Update META issue with progress

### Collaborative Features

**When multiple people work on related features**:

```bash
# 1. Communicate in Discord/Issue
"I'm working on the backend API for this"

# 2. Create integration branch
git checkout -b integration/feature-name

# 3. Merge sub-features into integration
git merge feat/api-endpoints
git merge feat/ui-components

# 4. Test together before main PR
```

### Handling Conflicts

```bash
# 1. Update your branch
git fetch upstream
git merge upstream/main

# 2. If conflicts exist
git status  # See conflicted files

# 3. Resolve conflicts
# Edit files to fix conflicts
git add resolved-file.js
git commit -m "fix: resolve merge conflicts with main"

# 4. Push resolved branch
git push origin your-branch
```

### Stacked PRs

**For dependent features**:

```bash
# 1. Create base feature
git checkout -b feat/base-feature
# ... work ...
git push origin feat/base-feature
# Create PR #1

# 2. Create dependent feature
git checkout -b feat/dependent-feature
# ... work ...
git push origin feat/dependent-feature
# Create PR #2 (mention dependency on PR #1)
```

---

## 📚 Resources

### Git Commands Cheat Sheet

```bash
# Daily workflow
git status                    # Check current state
git add .                     # Stage all changes
git commit -m "message"       # Commit changes
git push origin branch-name   # Push to your fork
git pull upstream main        # Update from main repo

# Useful commands
git log --oneline            # View commit history
git diff                     # See unstaged changes
git diff --staged            # See staged changes
git stash                    # Temporarily store changes
git stash pop                # Restore stashed changes
git commit --amend           # Modify last commit
git reset HEAD~1             # Undo last commit (keep changes)
git cherry-pick abc123       # Apply specific commit

# Branch management
git branch                   # List branches
git branch -D branch-name    # Delete local branch
git remote prune origin      # Clean up deleted remote branches
```

### Learning Resources

- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Interactive Git Tutorial](https://learngitbranching.js.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)

### Getting Help

**For Git/GitHub issues**:
1. Check this guide
2. Ask in Discord `#help`
3. Tag @smattymatty or core team
4. Create a Discussion post

---

## 🎯 Summary

Our Git workflow is designed to:
- Be inclusive of all skill levels
- Work with limited internet connectivity
- Maintain high code quality
- Foster learning and growth
- Build features collaboratively

Remember: **Every expert was once a beginner. Don't be afraid to ask questions!**

---

*This guide is maintained by the community. See improvements? Submit a PR!*

> 💚 **Good Git workflow is like good teaching - it makes the complex simple and the impossible possible. When we lower barriers to contribution, we open doors to innovation.**