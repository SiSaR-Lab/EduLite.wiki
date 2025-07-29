# 🏛️ Backend Developer Onboarding - Django & APIs

> **Welcome backend developers! Let's get you building the APIs that power education for millions of students.**

## 🎯 What You'll Build

As a backend developer for EduLite, you'll create:
- 🔐 **Secure APIs** that work on 2G networks
- 📱 **Lightweight architecture** for unreliable connections
- 🌍 **Global-ready systems** supporting multiple languages
- 👥 **Real-time features** for student collaboration
- 📦 **Data management** that scales for millions

## 📋 Prerequisites

### Required Knowledge
- **Python basics** (functions, classes, modules)
- **HTTP concepts** (GET, POST, status codes)
- **Database basics** (tables, queries)
- **Git fundamentals** (clone, commit, push)

### Nice to Have
- Django experience (we'll teach you!)
- REST API knowledge
- SQL understanding
- Testing experience

## 🚀 Your First Hour

### Quick Setup Check

Already did the [Quick Start](Quick-Start)? Skip to [Understanding the Architecture](#understanding-the-architecture)!

**Need setup?** Follow these steps:

```bash
# 1. Clone your fork
git clone https://github.com/YOUR_USERNAME/EduLite.git
cd EduLite/backend

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Setup database
cd EduLite
python manage.py migrate

# 5. Create test data
python manage.py create_dummy_users 20

# 6. Run server
python manage.py runserver
```

Visit `http://127.0.0.1:8000/api/` - You should see the API root!

## 🏛️ Understanding the Architecture

### Project Structure

```
backend/
├── EduLite/                    # Main Django project
│   ├── settings.py            # Configuration
│   ├── urls.py                # Main URL routing
│   ├── users/                 # Users app
│   │   ├── models.py          # User data models
│   │   ├── views.py           # API endpoints
│   │   ├── serializers.py     # Data formatting
│   │   ├── logic/             # Business logic
│   │   └── tests/             # Test files
│   ├── chat/                  # Chat system app
│   └── media/                 # User uploads
├── project_choices_data/       # JSON choice files
│   ├── countries.json         # Country list
│   ├── languages.json         # Language options
│   └── occupations.json       # Profession list
├── requirements.txt            # Python packages
└── manage.py                  # Django CLI
```

### Key Concepts

#### 1. Apps = Features
Each Django app handles specific functionality:
- **users**: Authentication, profiles, friends
- **chat**: Messaging system
- **courses**: (Coming soon) Educational content

#### 2. The Flow: Model → View → Serializer

```python
# 1. Model defines data structure
class UserProfile(models.Model):
    bio = models.TextField(max_length=500)
    country = models.CharField(max_length=64)

# 2. View handles HTTP requests
class UserProfileView(APIView):
    def get(self, request, pk):
        profile = UserProfile.objects.get(pk=pk)
        # ...

# 3. Serializer formats data for API
class ProfileSerializer(serializers.ModelSerializer):
    class Meta:
        model = UserProfile
        fields = ['bio', 'country']
```

## 📝 Your First Backend Task

### Task: Add a "Study Status" Feature

Let's add a field so students can show if they're currently studying!

This is not a feature we need in our project right now, but just a hypothetical example for you to read, to give you an idea on the usual workflow of a back-end developer within the EduLite Community.

#### Step 1: Understand the Need

Students want to show their status:
- 📚 "Studying"
- ☕ "On Break"
- 💤 "Offline"
- 🎓 "In Class"

#### Step 2: Add to Model

**File**: `backend/EduLite/users/models.py`

```python
# Find the UserProfile class and add:

class UserProfile(models.Model):
    # ... existing fields ...
    
    # Add this new field
    study_status = models.CharField(
        max_length=20,
        choices=[
            ('studying', 'Studying'),
            ('break', 'On Break'),
            ('offline', 'Offline'),
            ('in_class', 'In Class'),
        ],
        default='offline',
        help_text="Current study status"
    )
```

#### Step 3: Create Migration

```bash
# In backend/EduLite directory
python manage.py makemigrations users
python manage.py migrate
```

#### Step 4: Update Serializer

**File**: `backend/EduLite/users/serializers.py`

```python
# Find ProfileSerializer and add 'study_status' to fields

class ProfileSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = UserProfile
        fields = [
            # ... existing fields ...
            'study_status',  # Add this!
        ]
```

#### Step 5: Test Your Change

1. Restart server: `python manage.py runserver`
2. Visit: `http://127.0.0.1:8000/api/profiles/`
3. You should see `study_status` in the data!

#### Step 6: Write a Test

**File**: `backend/EduLite/users/tests/test_UserProfile.py`

```python
def test_study_status_default(self):
    """Test that study_status defaults to 'offline'."""
    profile = UserProfile.objects.create(user=self.user)
    self.assertEqual(profile.study_status, 'offline')

def test_study_status_choices(self):
    """Test valid study status choices."""
    valid_choices = ['studying', 'break', 'offline', 'in_class']
    profile = UserProfile.objects.create(user=self.user)
    
    for status in valid_choices:
        profile.study_status = status
        profile.full_clean()  # Validates the model
        profile.save()
```

Run tests:
```bash
python manage.py test users.tests.test_UserProfile
```

🎉 **Congratulations! You've made your first backend contribution!**

## 📖 Deep Dive: EduLite Backend Standards

### 1. API Design Philosophy

**Build for the worst conditions:**
- Small payload sizes (works on 2G)
- Paginated responses (saves bandwidth)
- Minimal nested data (faster parsing)
- Clear error messages (helps debugging)

**Example API Response**:
```json
{
    "count": 150,
    "next": "http://api/users/?page=2",
    "results": [
        {
            "id": 1,
            "username": "student123",
            "profile": {
                "country": "PS",
                "study_status": "studying"
            }
        }
    ]
}
```

### 2. Code Organization

#### Views: Keep Them Thin

```python
# ❌ BAD: Logic in view
class SendFriendRequestView(APIView):
    def post(self, request):
        # 50 lines of validation and logic...
        # Hard to test, hard to reuse

# ✅ GOOD: Logic extracted
class SendFriendRequestView(APIView):
    def post(self, request):
        receiver = request.data.get('receiver_username')
        
        # Use extracted logic
        success, message = send_friend_request(
            request.user, 
            receiver
        )
        
        status_code = 201 if success else 400
        return Response({"message": message}, status=status_code)
```

#### Logic Directory Pattern

```python
# users/logic/friend_request_logic.py

def send_friend_request(sender: User, receiver_username: str) -> Tuple[bool, str]:
    """Send friend request with validation."""
    # All business logic here
    # Easy to test
    # Reusable
```

### 3. Testing Standards

#### Test Structure

```
users/tests/
├── test_UserListView.py       # One file per view
├── test_UserProfile.py        # Model tests
├── functions/                 # Logic tests
│   └── test_friend_logic.py
└── serializers/              # Serializer tests
    └── test_UserSerializer.py
```

#### Writing Good Tests

```python
class UserListViewTest(TestCase):
    """Test user list endpoint."""
    
    def setUp(self):
        """Create test data."""
        self.client = APIClient()
        self.user = User.objects.create_user(
            username='testuser',
            password='testpass123'
        )
    
    def test_list_requires_auth(self):
        """Test unauthenticated access is denied."""
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, 401)
    
    def test_list_returns_users(self):
        """Test authenticated user can see list."""
        self.client.force_authenticate(user=self.user)
        response = self.client.get('/api/users/')
        
        self.assertEqual(response.status_code, 200)
        self.assertIn('results', response.data)
```

### 4. Dynamic Choices System

**Never hardcode options!** Use JSON files:

```json
// project_choices_data/study_statuses.json
[
    {"value": "studying", "label": "Studying"},
    {"value": "break", "label": "On Break"},
    {"value": "offline", "label": "Offline"},
    {"value": "in_class", "label": "In Class"}
]
```

```python
# users/models_choices.py
STUDY_STATUS_CHOICES = load_choices_from_json("study_statuses.json")

# users/models.py
study_status = models.CharField(
    choices=STUDY_STATUS_CHOICES,
    # ...
)
```

### 5. Performance Considerations

#### Use select_related/prefetch_related

```python
# ❌ BAD: N+1 queries
profiles = UserProfile.objects.all()
for profile in profiles:
    print(profile.user.username)  # Extra query each time!

# ✅ GOOD: 1 query
profiles = UserProfile.objects.select_related('user').all()
for profile in profiles:
    print(profile.user.username)  # No extra queries
```

#### Pagination is Required

```python
class StandardResultsSetPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100  # Protect against huge requests
```

## 🔧 Common Backend Tasks

### 1. Adding a New API Endpoint

```python
# 1. Create view in views.py
class StudyGroupListView(UsersAppBaseAPIView):
    """List study groups for a user."""
    
    def get(self, request):
        # Implementation
        pass

# 2. Add URL in urls.py
path('study-groups/', StudyGroupListView.as_view(), name='study-groups'),

# 3. Write tests
# 4. Document in API docs
```

### 2. Adding Model Validation

```python
class UserProfile(models.Model):
    age = models.IntegerField(null=True, blank=True)
    
    def clean(self):
        """Custom validation."""
        super().clean()
        
        if self.age and (self.age < 13 or self.age > 120):
            raise ValidationError({
                'age': 'Age must be between 13 and 120'
            })
```

### 3. Creating Management Commands

```python
# users/management/commands/cleanup_inactive.py

class Command(BaseCommand):
    help = 'Clean up inactive users'
    
    def add_arguments(self, parser):
        parser.add_argument(
            '--days',
            type=int,
            default=90,
            help='Days of inactivity'
        )
    
    def handle(self, *args, **options):
        days = options['days']
        # Cleanup logic
```

Run: `python manage.py cleanup_inactive --days=60`

## 📏 Backend Best Practices

### 1. Security First

```python
# Always validate user permissions
class UserProfileView(APIView):
    permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]
    
    def get_object(self, pk):
        profile = get_object_or_404(UserProfile, pk=pk)
        self.check_object_permissions(self.request, profile)
        return profile
```

### 2. Clear Error Messages

```python
# Help students understand what went wrong

if not receiver_username:
    return Response(
        {"error": "Please provide receiver_username"},
        status=400
    )

if sender == receiver:
    return Response(
        {"error": "You cannot send a friend request to yourself"},
        status=400
    )
```

### 3. Use Transactions

```python
# Ensure data consistency
from django.db import transaction

@transaction.atomic
def create_study_group(name, creator, members):
    group = StudyGroup.objects.create(name=name, creator=creator)
    group.members.add(*members)
    
    # Send notifications
    for member in members:
        notify_user(member, f"Added to {name}")
    
    return group
```

### 4. Log Important Actions

```python
import logging

logger = logging.getLogger(__name__)

class DeleteAccountView(APIView):
    def delete(self, request):
        user = request.user
        logger.warning(
            f"User {user.username} (ID: {user.id}) "
            f"deleted their account"
        )
        user.delete()
```

## 🚀 Advanced Topics

### 1. Optimizing for Slow Networks

```python
# Minimal serializer for list views
class UserListSerializer(serializers.ModelSerializer):
    """Lightweight serializer for lists."""
    class Meta:
        model = User
        fields = ['id', 'username', 'profile_pic_thumbnail']

# Detailed serializer for single object
class UserDetailSerializer(serializers.ModelSerializer):
    """Full details for single user."""
    profile = ProfileSerializer(source='userprofile')
    # More fields...
```

### 2. Implementing Real-time Features

```python
# Using Django Channels for WebSocket
class ChatConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.room_name = self.scope['url_route']['kwargs']['room_name']
        await self.channel_layer.group_add(
            self.room_name,
            self.channel_name
        )
```

## 📚 Resources

### EduLite Specific
- [Backend README](https://github.com/ibrahim-sisar/EduLite/blob/main/backend/README.md)
- [Coding Standards](https://github.com/ibrahim-sisar/EduLite/blob/main/backend/CODING_STANDARDS.md)
- [API Documentation](http://localhost:8000/api/docs/) (when running)

### Django Learning
- [Django Tutorial](https://docs.djangoproject.com/en/stable/intro/tutorial01/)
- [DRF Tutorial](https://www.django-rest-framework.org/tutorial/quickstart/)
- [Django for APIs Book](https://djangoforapis.com/)

### Best Practices
- [Two Scoops of Django](https://www.feldroy.com/books/two-scoops-of-django-3-x)
- [Django Anti-Patterns](https://www.django-antipatterns.com/)

## 🆘 Getting Help

### Where to Ask

1. **Code questions**: Comment in your PR
2. **Architecture questions**: GitHub Discussions
3. **Quick help**: Discord #backend channel
4. **Bugs**: Create an issue

### How to Ask

```markdown
**What I'm trying to do:**
Add validation for study group size

**What I tried:**
```python
if len(members) > 50:
    raise ValidationError("Too many members")
```

**Error I'm getting:**
ValidationError not being caught

**What I expected:**
API to return 400 with error message
```

## 🌟 You're Ready!

You now have everything needed to contribute to EduLite's backend:

- ✅ Understanding of architecture
- ✅ Knowledge of standards
- ✅ First task completed
- ✅ Resources for learning

Remember: Every API endpoint you build helps students learn better. Your code literally powers education!

### Your Impact

- **1 endpoint** = Thousands of students served
- **1 optimization** = Faster loading in slow networks  
- **1 bug fix** = Smoother learning experience
- **1 test** = More reliable education platform

---

*Welcome to the backend team! We're excited to see what you'll build.* 🚀

> 💚 **"The best code is not just functional, it's accessible. When we build for 2G networks and old devices, we build for everyone."**