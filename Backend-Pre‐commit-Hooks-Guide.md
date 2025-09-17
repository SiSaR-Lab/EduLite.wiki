# Backend Pre-commit Hooks Guide

Automated code quality tools for Python/Django development in EduLite.

## Overview

Pre-commit hooks automatically check and format your code before each commit, ensuring:
- **Consistent code style** across all contributors
- **Early error detection** before code review
- **Clean git history** with properly formatted code

## Quick Setup

```bash
# Install pre-commit
pip install pre-commit

# Install the git hooks
pre-commit install

# Run manually on all files (optional)
pre-commit run --all-files
```

That's it! Hooks will now run automatically when you commit.

## What Happens When You Commit

When you run `git commit`, the following checks occur automatically:

### 1. Basic File Checks
- **Trailing whitespace** - Removes extra spaces at line ends
- **End of file** - Ensures files end with a newline
- **YAML validation** - Checks YAML syntax
- **Large files** - Prevents files >1MB from being committed
- **Merge conflicts** - Prevents committing unresolved conflicts
- **Debug statements** - Catches forgotten `print()` or `pdb` statements

### 2. Python Code Formatting (Black)
Black automatically formats your Python code to a consistent style:

```python
# Before Black
def function(arg1,arg2,arg3='default'):
    x={'key1':'value1','key2':'value2','key3':'value3'}
    return x

# After Black
def function(arg1, arg2, arg3="default"):
    x = {"key1": "value1", "key2": "value2", "key3": "value3"}
    return x
```

**Configuration** (in `pyproject.toml`):
- Line length: 88 characters
- Python versions: 3.8+
- Excludes: migrations, venv directories

### 3. Type Checking (mypy)
mypy checks for type-related issues (non-blocking):

```python
# mypy will catch issues like:
def get_user(user_id: int) -> User:
    return "not a user"  # Type error: returning str instead of User
```

**Configuration** (in `pyproject.toml`):
- Permissive mode (won't block commits)
- Ignores missing imports
- Checks untyped functions
- Shows helpful error messages

## Working with Pre-commit

### Common Scenarios

#### Scenario 1: Pre-commit Made Changes
```bash
$ git commit -m "feat: add new feature"
# Pre-commit runs and modifies files

$ git status
# Shows files modified by pre-commit

$ git add .
$ git commit -m "feat: add new feature"
# Commit succeeds with formatted code
```

#### Scenario 2: Skipping Hooks (Emergency Only)
```bash
# Use sparingly - only for urgent fixes
git commit --no-verify -m "emergency: critical hotfix"
```

#### Scenario 3: Running Specific Hooks
```bash
# Run only Black
pre-commit run black --all-files

# Run on specific files
pre-commit run --files backend/EduLite/users/views.py
```

### Manual Black Usage

You can also run Black directly:

```bash
# Format specific file
black backend/EduLite/users/views.py

# Format entire backend
black backend/

# Check without modifying (dry run)
black --check backend/

# See what would change
black --diff backend/
```

## Configuration Files

### `.pre-commit-config.yaml`
Defines which hooks to run:
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.3.0
    hooks:
      - id: black
        files: ^backend/
        exclude: migrations/
```

### `pyproject.toml`
Configures Black and mypy behavior:
```toml
[tool.black]
line-length = 88
target-version = ['py38', 'py39', 'py310', 'py311', 'py312']
exclude = 'migrations'

[tool.mypy]
ignore_missing_imports = true
check_untyped_defs = true
```

## Benefits for Contributors

1. **No manual formatting** - Focus on logic, not style
2. **Consistent codebase** - Everyone's code looks the same
3. **Faster reviews** - Reviewers focus on functionality, not formatting
4. **Learning tool** - See professional formatting applied automatically
5. **Catch bugs early** - Type checking finds issues before runtime

## Troubleshooting

### Issue: Pre-commit not running
```bash
# Reinstall hooks
pre-commit install

# Verify installation
pre-commit --version
```

### Issue: Black and IDE formatter conflict
Configure your IDE to use Black:
- **VS Code**: Set `"python.formatting.provider": "black"`
- **PyCharm**: Settings → Tools → Black → Enable

### Issue: mypy import errors
These are ignored by default (non-blocking). To fix:
```bash
# Install type stubs
pip install django-stubs djangorestframework-stubs types-requests
```

### Issue: Commits rejected due to formatting
```bash
# Let pre-commit fix issues
pre-commit run --all-files

# Review and commit changes
git add .
git commit -m "your message"
```

## CI Integration

The same checks run in GitHub Actions on every pull request:
- Ensures consistency between local and CI environments
- Prevents unformatted code from being merged
- Shows which checks failed in PR status

## Type Hints (Optional but Encouraged)

While not required, adding type hints improves code clarity:

```python
# Without type hints
def get_user_profile(user_id):
    user = User.objects.get(pk=user_id)
    return user.profile

# With type hints
from typing import Optional

def get_user_profile(user_id: int) -> Optional[UserProfile]:
    """Fetch user profile by user ID."""
    try:
        user = User.objects.get(pk=user_id)
        return user.profile
    except User.DoesNotExist:
        return None
```

Benefits of type hints:
- Better IDE autocomplete
- Catches type-related bugs early
- Self-documenting code
- Helps other contributors understand your code

## Best Practices

1. **Run pre-commit before pushing** - Avoid CI failures
2. **Don't skip hooks frequently** - They're there to help
3. **Update hooks periodically** - `pre-commit autoupdate`
4. **Add type hints gradually** - Start with new code
5. **Read Black's changes** - Learn from the formatting

## FAQ

**Q: Will Black mess up my code?**
A: No, Black only changes formatting, not logic. It's deterministic and reversible.

**Q: Do I have to use type hints?**
A: No, they're optional. mypy won't block your commits.

**Q: Can I customize Black's style?**
A: Black is opinionated by design. We use standard settings for consistency.

**Q: What if pre-commit is too slow?**
A: It only checks changed files. Run `--all-files` separately when needed.

**Q: Can I use pre-commit for frontend code?**
A: This guide covers backend. Frontend hooks can be added separately.

## Summary

Pre-commit hooks are like having an experienced developer review your code instantly:
- **Black** ensures consistent formatting
- **mypy** catches type issues early
- **Basic checks** prevent common mistakes

The setup takes 2 minutes but saves hours of review time and prevents bugs.

---

*Questions? Ask in Discord #backend or check the main [Git Workflow Guide](Development-Git-Workflow).*