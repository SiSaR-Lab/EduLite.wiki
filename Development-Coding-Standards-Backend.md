# 🏛️ Backend Coding Standards

> **Clear, consistent code that works everywhere - from high-speed servers to 2G connections**

## 🎯 Why These Standards Matter

In a project serving students from Palestine to Nigeria, from Sudan to Canada, our backend code must be:

- **Reliable**: Works during power outages and network failures
- **Efficient**: Optimized for slow connections and old devices
- **Maintainable**: Easy for global contributors to understand
- **Scalable**: Ready for millions of students

**Our Goal**: Write backend code so clean that a new contributor can understand it in minutes and a student on 2G can use it without frustration.

---

## 📋 Table of Contents

- [General Guidelines](#general-guidelines)
- [Django App Structure](#django-app-structure)
- [Views](#views)
- [Models](#models)
- [Serializers](#serializers)
- [Business Logic](#business-logic)
- [Testing](#testing)
- [API Design](#api-design)
- [Performance](#performance)
- [Security](#security)
- [Documentation](#documentation)

---

## 🌟 General Guidelines

### Code Organization

**Use clear separators to organize code into logical sections:**

```python
# --- User API Views ---


class UserListView(AppBaseAPIView):
    """List all users with pagination."""
    pass


class UserCreateView(AppBaseAPIView):
    """Create a new user."""
    pass


# -- User Profile Views --


class UserProfileView(AppBaseAPIView):
    """Handle user profile operations."""
    pass


# --- Group API Views ---


class GroupListView(AppBaseAPIView):
    """List all groups."""
    pass
```

**Spacing Rules**:
- 2-3 blank lines between major sections
- 2 blank lines between classes
- 1 blank line between methods
- 1 blank line after class docstring

### Type Annotations

**Always include type hints** - they help everyone understand your code:

```python
❌ BAD: No type hints
def process_data(user_id, data):
    # What types are these?
    return {"status": "success"}

✅ GOOD: Clear type hints
from typing import Dict, Optional, Any

def process_data(user_id: int, data: Dict[str, Any]) -> Optional[Dict[str, str]]:
    """Process user data and return result."""
    return {"status": "success"}
```

### File Headers

**Every file starts with a purpose comment**:

```python
# users/views.py - User management API views for EduLite
# Handles user CRUD operations, profiles, and friend requests
# Optimized for low-bandwidth environments

from django.contrib.auth.models import User
from rest_framework.views import APIView
# ... other imports
```

---

## 🏗️ Django App Structure

### Standard App Layout

```
users/                          # App directory
├── __init__.py
├── models.py                   # Data models
├── views.py                    # API views
├── serializers.py              # Data serialization
├── permissions.py              # Custom permissions
├── urls.py                     # URL routing
├── admin.py                    # Admin interface
├── logic/                      # Business logic
│   ├── __init__.py
│   ├── user_registration.py
│   ├── friend_requests.py
│   └── profile_management.py
├── tests/                      # Test files
│   ├── __init__.py
│   ├── test_UserListView.py
│   ├── functions/
│   ├── serializers/
│   └── models/
├── migrations/                 # Database migrations
└── management/                 # Custom commands
    └── commands/
        └── create_dummy_users.py
```

### App Naming Conventions

- **App names**: Lowercase, plural (users, courses, chat)
- **Model names**: Singular, PascalCase (User, Course, Message)
- **View names**: Descriptive + View suffix (UserListView)
- **URL names**: Lowercase with hyphens (user-list, friend-request-send)

---

## 🎯 Views

### Base View Pattern

**Each app has its own base view** for consistency:

```python
# users/views.py

class UsersAppBaseAPIView(APIView):
    """
    Base API view for the users app.
    
    Provides:
    - Default authentication
    - Consistent error handling
    - Performance optimizations
    - Audit logging
    """
    
    permission_classes = [IsAuthenticated]
    
    def get_serializer_context(self) -> Dict[str, Any]:
        """Add request context for hyperlinked serializers."""
        return {"request": self.request}
    
    def handle_exception(self, exc: Exception) -> Response:
        """Consistent error responses for students."""
        if isinstance(exc, ValidationError):
            return Response(
                {"error": "Please check your input", 
                 "details": exc.message_dict},
                status=400
            )
        return super().handle_exception(exc)
```

### View Organization

**Group views by functionality**:

```python
# --- User CRUD Operations ---

class UserListView(UsersAppBaseAPIView):
    """
    List users with pagination.
    
    Optimized for:
    - Large user lists (pagination)
    - Slow networks (minimal data)
    - Mobile devices (compact format)
    """
    
    def get(self, request: HttpRequest) -> Response:
        users = User.objects.select_related('profile')
        # Pagination for bandwidth efficiency
        paginator = StandardResultsSetPagination()
        page = paginator.paginate_queryset(users, request)
        
        serializer = UserListSerializer(page, many=True)
        return paginator.get_paginated_response(serializer.data)


# --- Friend Request Management ---

class SendFriendRequestView(UsersAppBaseAPIView):
    """
    Send friend request to another user.
    
    Handles:
    - Duplicate request prevention
    - Notification creation
    - Offline queue for poor connectivity
    """
    
    def post(self, request: HttpRequest) -> Response:
        receiver_username = request.data.get('receiver_username')
        
        if not receiver_username:
            return Response(
                {"error": "Please provide receiver username"},
                status=400
            )
        
        # Use extracted business logic
        success, message = send_friend_request(
            request.user, 
            receiver_username
        )
        
        status_code = 201 if success else 400
        return Response({"message": message}, status=status_code)
```

### View Best Practices

1. **Keep views thin** - Extract logic to separate files
2. **Use descriptive names** - UserProfileUpdateView not UpdateView
3. **Document API behavior** - Include examples in docstrings
4. **Handle errors gracefully** - Student-friendly messages
5. **Optimize queries** - Use select_related/prefetch_related

---

## 📊 Models

### Model Structure

```python
# users/models.py - User data models for EduLite

from django.db import models
from django.contrib.auth.models import User
from django.core.validators import MinLengthValidator
from .models_choices import COUNTRY_CHOICES, LANGUAGE_CHOICES


class UserProfile(models.Model):
    """
    Extended user profile for EduLite platform.
    
    Stores additional user information beyond Django's User model.
    Optimized for global education platform needs.
    """
    
    # Relationships
    user = models.OneToOneField(
        User, 
        on_delete=models.CASCADE,
        related_name='profile',
        help_text="Django user account"
    )
    
    # Profile Information
    bio = models.TextField(
        max_length=500, 
        blank=True,
        help_text="User biography (500 chars max for bandwidth)"
    )
    
    # Location & Language
    country = models.CharField(
        max_length=2,
        choices=COUNTRY_CHOICES,
        blank=True,
        db_index=True,  # Index for country-based queries
        help_text="ISO country code"
    )
    
    preferred_language = models.CharField(
        max_length=5,
        choices=LANGUAGE_CHOICES,
        default='en',
        help_text="User's preferred language"
    )
    
    # Study Information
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
    
    # Timestamps
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        verbose_name = "User Profile"
        verbose_name_plural = "User Profiles"
        indexes = [
            models.Index(fields=['country', 'preferred_language']),
            models.Index(fields=['study_status', 'updated_at']),
        ]
    
    def __str__(self) -> str:
        return f"{self.user.username}'s Profile"
    
    def clean(self) -> None:
        """Validate model data."""
        super().clean()
        
        # Custom validation
        if self.bio and len(self.bio.encode('utf-8')) > 1500:
            raise ValidationError({
                'bio': 'Biography too long for users on slow connections'
            })
    
    def save(self, *args, **kwargs) -> None:
        """Override save for custom logic."""
        self.full_clean()  # Always validate
        super().save(*args, **kwargs)
```

### Dynamic Choices System

**Never hardcode choices** - Use JSON files for easy updates:

```python
# users/models_choices.py

import json
from pathlib import Path
from django.conf import settings
from typing import List, Tuple


CHOICES_DATA_DIR = Path(settings.BASE_DIR).parent / "project_choices_data"


def load_choices_from_json(filename: str) -> List[Tuple[str, str]]:
    """
    Load choices from JSON file.
    
    Allows non-developers to add countries, languages, etc.
    by editing simple JSON files.
    """
    file_path = CHOICES_DATA_DIR / filename
    
    try:
        with open(file_path, "r", encoding="utf-8") as f:
            data = json.load(f)
            return [(item["value"], item["label"]) for item in data]
    except Exception as e:
        print(f"Warning: Could not load {filename}: {e}")
        return []


# Load choices at startup
COUNTRY_CHOICES = load_choices_from_json("countries.json")
LANGUAGE_CHOICES = load_choices_from_json("languages.json")
OCCUPATION_CHOICES = load_choices_from_json("occupations.json")
```

**JSON Format**:
```json
// project_choices_data/countries.json
[
    {"value": "PS", "label": "Palestine"},
    {"value": "SD", "label": "Sudan"},
    {"value": "NG", "label": "Nigeria"},
    {"value": "EG", "label": "Egypt"},
    {"value": "BR", "label": "Brazil"}
]
```

### Model Best Practices

1. **Always add help_text** - Explains field purpose
2. **Use db_index wisely** - Only for filtered/sorted fields
3. **Validate in clean()** - Custom business rules
4. **Override save() carefully** - Call full_clean()
5. **Add Meta indexes** - For common query patterns

---

## 🔄 Serializers

### Serializer Patterns

```python
# users/serializers.py - API data serialization

from rest_framework import serializers
from django.conf import settings
from .models import UserProfile


# --- List Serializers (Minimal Data) ---

class UserListSerializer(serializers.ModelSerializer):
    """
    Lightweight serializer for user lists.
    
    Optimized for:
    - Bandwidth efficiency (minimal fields)
    - Fast rendering (no nested data)
    - Mobile devices (essential info only)
    """
    
    full_name = serializers.SerializerMethodField()
    
    class Meta:
        model = User
        fields = ['id', 'username', 'full_name', 'profile_pic_thumb']
    
    def get_full_name(self, obj: User) -> str:
        """Return full name or username."""
        if obj.first_name or obj.last_name:
            return f"{obj.first_name} {obj.last_name}".strip()
        return obj.username


# --- Detail Serializers (Full Data) ---

class UserDetailSerializer(serializers.ModelSerializer):
    """
    Detailed serializer for single user.
    
    Includes all profile information for detailed views.
    Hyperlinks only in development for API exploration.
    """
    
    profile = ProfileSerializer(source='profile', read_only=True)
    profile_url = serializers.SerializerMethodField()
    
    class Meta:
        model = User
        fields = [
            'id', 'username', 'email', 'first_name', 'last_name',
            'profile', 'profile_url', 'date_joined', 'last_login'
        ]
        read_only_fields = ['date_joined', 'last_login']
    
    def get_profile_url(self, obj: User) -> Optional[str]:
        """Include profile URL only in development."""
        if not settings.DEBUG:
            return None
        
        request = self.context.get('request')
        if request and hasattr(obj, 'profile'):
            return request.build_absolute_uri(
                f'/api/profiles/{obj.profile.id}/'
            )
        return None
    
    def to_representation(self, instance):
        """Remove development-only fields in production."""
        data = super().to_representation(instance)
        
        if not settings.DEBUG:
            # Remove hyperlinks in production
            data.pop('profile_url', None)
        
        return data
```

### Serializer Optimization

```python
# --- Write Serializers (Input Validation) ---

class UserRegistrationSerializer(serializers.ModelSerializer):
    """
    Handle user registration with validation.
    
    Ensures:
    - Strong passwords for security
    - Valid email formats
    - Username uniqueness
    - Appropriate for all ages
    """
    
    password = serializers.CharField(
        write_only=True,
        min_length=8,
        help_text="Minimum 8 characters"
    )
    password_confirm = serializers.CharField(write_only=True)
    
    class Meta:
        model = User
        fields = ['username', 'email', 'password', 'password_confirm']
    
    def validate_username(self, value: str) -> str:
        """Ensure username is appropriate."""
        if len(value) < 3:
            raise serializers.ValidationError(
                "Username must be at least 3 characters"
            )
        
        # Check for inappropriate content
        inappropriate_words = load_inappropriate_words()
        if any(word in value.lower() for word in inappropriate_words):
            raise serializers.ValidationError(
                "Please choose a different username"
            )
        
        return value
    
    def validate(self, data: Dict[str, Any]) -> Dict[str, Any]:
        """Cross-field validation."""
        if data['password'] != data['password_confirm']:
            raise serializers.ValidationError({
                'password_confirm': "Passwords don't match"
            })
        
        return data
    
    def create(self, validated_data: Dict[str, Any]) -> User:
        """Create user with profile."""
        validated_data.pop('password_confirm')
        
        with transaction.atomic():
            user = User.objects.create_user(**validated_data)
            UserProfile.objects.create(user=user)
        
        return user
```

---

## 💡 Business Logic

### Logic Extraction Pattern

**Keep views thin** by extracting complex logic:

```python
# users/logic/friend_request_logic.py

from typing import Tuple, Optional
from django.contrib.auth.models import User
from django.db import transaction
from ..models import FriendRequest


def send_friend_request(
    sender: User, 
    receiver_username: str
) -> Tuple[bool, str]:
    """
    Send friend request with validation.
    
    Args:
        sender: User sending the request
        receiver_username: Username to send request to
    
    Returns:
        (success, message) tuple
    
    Example:
        success, msg = send_friend_request(user, "ahmed_student")
        if success:
            print(f"Success: {msg}")
        else:
            print(f"Error: {msg}")
    """
    
    # Validate receiver exists
    try:
        receiver = User.objects.get(username=receiver_username)
    except User.DoesNotExist:
        return False, "User not found"
    
    # Validate not self
    if sender == receiver:
        return False, "You cannot send a friend request to yourself"
    
    # Check existing friendship
    if are_already_friends(sender, receiver):
        return False, "You are already friends"
    
    # Check pending request
    if FriendRequest.objects.filter(
        sender=sender,
        receiver=receiver,
        status='pending'
    ).exists():
        return False, "Friend request already sent"
    
    # Create request
    try:
        with transaction.atomic():
            request = FriendRequest.objects.create(
                sender=sender,
                receiver=receiver,
                status='pending'
            )
            
            # Create notification
            create_friend_request_notification(request)
            
            # Queue for offline users
            if receiver.profile.study_status == 'offline':
                queue_for_offline_delivery(request)
        
        return True, "Friend request sent successfully"
        
    except Exception as e:
        logger.error(f"Friend request error: {e}")
        return False, "Could not send friend request. Please try again."


def are_already_friends(user1: User, user2: User) -> bool:
    """Check if two users are friends."""
    return user1.profile.friends.filter(id=user2.id).exists()
```

### When to Extract Logic

**Extract when**:
- Method exceeds 20-30 lines
- Logic is reusable
- Complex business rules exist
- Testing in isolation is needed
- Database operations are complex

---

## 🧪 Testing

### Test Organization

```
users/tests/
├── __init__.py
├── test_UserListView.py          # One file per view
├── test_UserProfile.py           # Model tests
├── functions/                    # Logic tests
│   ├── test_friend_request_logic.py
│   └── test_notification_logic.py
├── serializers/                  # Serializer tests
│   └── test_UserSerializer.py
└── integration/                  # End-to-end tests
    └── test_registration_flow.py
```

### Test Patterns

```python
# users/tests/test_SendFriendRequestView.py

from django.test import TestCase
from django.contrib.auth.models import User
from rest_framework.test import APIClient
from rest_framework import status


class SendFriendRequestViewTest(TestCase):
    """
    Test friend request sending endpoint.
    
    Covers:
    - Success cases
    - Error handling
    - Edge cases
    - Performance
    """
    
    def setUp(self) -> None:
        """Set up test data."""
        self.client = APIClient()
        
        # Create test users
        self.sender = User.objects.create_user(
            username='student1',
            password='testpass123'
        )
        self.receiver = User.objects.create_user(
            username='student2'
        )
        
        # Authenticate
        self.client.force_authenticate(user=self.sender)
    
    def test_send_request_success(self) -> None:
        """Test successful friend request."""
        response = self.client.post('/api/friend-requests/send/', {
            'receiver_username': 'student2'
        })
        
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(
            response.data['message'],
            'Friend request sent successfully'
        )
    
    def test_send_request_to_self(self) -> None:
        """Test cannot send request to self."""
        response = self.client.post('/api/friend-requests/send/', {
            'receiver_username': 'student1'
        })
        
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        self.assertIn('yourself', response.data['message'])
    
    def test_send_duplicate_request(self) -> None:
        """Test duplicate request prevention."""
        # First request
        self.client.post('/api/friend-requests/send/', {
            'receiver_username': 'student2'
        })
        
        # Duplicate request
        response = self.client.post('/api/friend-requests/send/', {
            'receiver_username': 'student2'
        })
        
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        self.assertIn('already sent', response.data['message'])
    
    def test_performance_with_many_users(self) -> None:
        """Test performance with realistic data."""
        # Create 1000 users
        User.objects.bulk_create([
            User(username=f'user{i}')
            for i in range(1000)
        ])
        
        # Time the request
        import time
        start = time.time()
        
        response = self.client.post('/api/friend-requests/send/', {
            'receiver_username': 'user500'
        })
        
        duration = time.time() - start
        
        # Should complete within 100ms even with many users
        self.assertLess(duration, 0.1)
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
```

### Test Best Practices

1. **Test one thing** - Each test method has single purpose
2. **Use descriptive names** - test_what_when_expected_result
3. **Set up clean data** - Fresh test data for each test
4. **Test edge cases** - Empty data, invalid input, limits
5. **Mock external services** - Don't rely on network in tests

---

## 🌐 API Design

### RESTful Patterns

```python
# URL patterns that make sense

/api/users/                    # GET list, POST create
/api/users/{id}/              # GET detail, PUT update, DELETE
/api/users/{id}/profile/      # GET user's profile
/api/friend-requests/         # GET list of requests
/api/friend-requests/send/    # POST send new request
/api/friend-requests/{id}/accept/   # POST accept
/api/friend-requests/{id}/decline/  # POST decline
```

### API Response Format

```python
# Consistent response structure

# Success responses
{
    "status": "success",
    "data": {
        "user": {
            "id": 123,
            "username": "student1"
        }
    },
    "message": "User created successfully"
}

# Error responses
{
    "status": "error",
    "error": "Validation failed",
    "details": {
        "username": ["This username is already taken"],
        "email": ["Enter a valid email address"]
    }
}

# List responses with pagination
{
    "count": 150,
    "next": "http://api.edulite.org/users/?page=2",
    "previous": null,
    "results": [
        {"id": 1, "username": "student1"},
        {"id": 2, "username": "teacher1"}
    ]
}
```

### Bandwidth Optimization

```python
class OptimizedUserSerializer(serializers.ModelSerializer):
    """
    Bandwidth-optimized serializer.
    
    Strategies:
    - Minimal fields in lists
    - Conditional field inclusion
    - Compressed field names in production
    """
    
    def to_representation(self, instance):
        data = super().to_representation(instance)
        
        # In production, use shorter field names
        if not settings.DEBUG:
            return {
                'i': data['id'],
                'u': data['username'],
                'n': data.get('full_name', ''),
                's': data.get('status', 'offline')
            }
        
        return data
```

---

## ⚡ Performance

### Database Optimization

```python
# Always use select_related and prefetch_related

# ❌ BAD: N+1 queries
users = User.objects.all()
for user in users:
    print(user.profile.country)  # Query for each user!

# ✅ GOOD: 1 query
users = User.objects.select_related('profile').all()
for user in users:
    print(user.profile.country)  # No extra queries

# ✅ BETTER: Only get needed fields
users = User.objects.select_related('profile').only(
    'username', 'profile__country'
)
```

### Caching Strategy

```python
from django.core.cache import cache
from django.views.decorators.cache import cache_page


class PopularCoursesView(APIView):
    """
    Cached view for popular courses.
    
    Cache strategy:
    - Cache for 1 hour (popular doesn't change often)
    - Invalidate on new enrollment
    - Separate cache by language
    """
    
    def get(self, request: HttpRequest) -> Response:
        # Cache key includes language for proper localization
        cache_key = f"popular_courses_{request.LANGUAGE_CODE}"
        
        # Try cache first
        cached_data = cache.get(cache_key)
        if cached_data:
            return Response(cached_data)
        
        # Calculate popular courses
        courses = (
            Course.objects
            .annotate(student_count=Count('enrollments'))
            .order_by('-student_count')
            .select_related('instructor')
            .prefetch_related('categories')[:10]
        )
        
        serializer = CourseListSerializer(courses, many=True)
        data = serializer.data
        
        # Cache for 1 hour
        cache.set(cache_key, data, 3600)
        
        return Response(data)
```

### Query Optimization

```python
# Use database functions instead of Python

# ❌ BAD: Filter in Python
active_users = []
for user in User.objects.all():
    if user.last_login and user.last_login > timezone.now() - timedelta(days=30):
        active_users.append(user)

# ✅ GOOD: Filter in database
active_users = User.objects.filter(
    last_login__gte=timezone.now() - timedelta(days=30)
)

# ✅ BETTER: Use aggregation
stats = User.objects.aggregate(
    total=Count('id'),
    active=Count('id', filter=Q(
        last_login__gte=timezone.now() - timedelta(days=30)
    )),
    by_country=Count('profile__country', distinct=True)
)
```

---

## 🔒 Security

### Authentication & Permissions

```python
from rest_framework.permissions import BasePermission


class IsOwnerOrReadOnly(BasePermission):
    """
    Custom permission for owner-only editing.
    
    - Anyone can read
    - Only owner can update/delete
    - Admins can do anything
    """
    
    def has_object_permission(self, request, view, obj):
        # Read permissions for everyone
        if request.method in ['GET', 'HEAD', 'OPTIONS']:
            return True
        
        # Write permissions only for owner
        return obj.user == request.user or request.user.is_staff


class IsFriendOrSelf(BasePermission):
    """
    Permission for friend-only content.
    
    Used for:
    - Private profiles
    - Study statistics
    - Personal messages
    """
    
    def has_object_permission(self, request, view, obj):
        user = request.user
        
        # Self always has access
        if obj.user == user:
            return True
        
        # Check friendship
        return user.profile.friends.filter(id=obj.user.id).exists()
```

### Input Validation

```python
# Always validate and sanitize input

from django.core.validators import RegexValidator
from django.utils.html import escape


class MessageSerializer(serializers.ModelSerializer):
    """
    Secure message serializer.
    
    Prevents:
    - XSS attacks
    - SQL injection
    - Spam
    """
    
    content = serializers.CharField(
        max_length=1000,
        validators=[
            RegexValidator(
                regex=r'^[\w\s.,!?\-\'\"؀-ۿ]+$',
                message='Message contains invalid characters'
            )
        ]
    )
    
    def validate_content(self, value: str) -> str:
        """Sanitize message content."""
        # Remove any HTML
        value = escape(value)
        
        # Check for spam patterns
        if is_spam(value):
            raise serializers.ValidationError(
                "Message appears to be spam"
            )
        
        return value
```

### Rate Limiting

```python
from django.core.cache import cache
from rest_framework.exceptions import Throttled


def rate_limit(max_requests: int, window: int):
    """
    Simple rate limiting decorator.
    
    Args:
        max_requests: Maximum requests allowed
        window: Time window in seconds
    """
    def decorator(func):
        def wrapper(self, request, *args, **kwargs):
            # Create key based on user and endpoint
            key = f"rate_limit:{request.user.id}:{request.path}"
            
            # Get current count
            count = cache.get(key, 0)
            
            if count >= max_requests:
                raise Throttled(
                    detail=f"Please wait {window} seconds before trying again"
                )
            
            # Increment counter
            cache.set(key, count + 1, window)
            
            return func(self, request, *args, **kwargs)
        return wrapper
    return decorator


class SendMessageView(APIView):
    @rate_limit(max_requests=10, window=60)  # 10 messages per minute
    def post(self, request):
        # Message sending logic
        pass
```

---

## 📝 Documentation

### Docstring Standards

**Use Google-style docstrings**:

```python
def calculate_study_streak(user: User, timezone: str = 'UTC') -> int:
    """
    Calculate user's consecutive study days.
    
    Counts consecutive days where user had active study sessions.
    Resets if user misses a day.
    
    Args:
        user: User object to calculate streak for
        timezone: User's timezone (default: UTC)
    
    Returns:
        Number of consecutive study days
    
    Example:
        >>> user = User.objects.get(username='student1')
        >>> streak = calculate_study_streak(user, 'Asia/Gaza')
        >>> print(f"You've studied {streak} days in a row!")
        You've studied 15 days in a row!
    
    Note:
        Timezone-aware to handle global users correctly.
        A 'study day' requires at least 30 minutes of activity.
    """
    # Implementation here
    pass
```

### API Documentation

```python
from drf_spectacular.utils import extend_schema, OpenApiParameter


class UserSearchView(APIView):
    """
    Search for users by username or name.
    
    Useful for finding friends or study partners.
    Results are paginated and filtered by privacy settings.
    """
    
    @extend_schema(
        parameters=[
            OpenApiParameter(
                name='q',
                description='Search query (min 2 characters)',
                required=True,
                type=str
            ),
            OpenApiParameter(
                name='country',
                description='Filter by country code',
                required=False,
                type=str
            ),
        ],
        responses={
            200: UserListSerializer(many=True),
            400: {"description": "Invalid search query"},
        },
        description="Search users with privacy filtering",
        tags=["Users"]
    )
    def get(self, request):
        # Search implementation
        pass
```

### Code Comments

```python
# Good comments explain WHY, not WHAT

# ❌ BAD: Explains what (obvious from code)
# Increment counter by 1
counter += 1

# ✅ GOOD: Explains why (not obvious)
# Increment retry counter - Gaza often has 3-5 second network hiccups
# so we retry up to 5 times before considering it a failure
counter += 1

# ✅ GOOD: Explains business logic
# Students in conflict zones might lose internet for days.
# We keep their session active for 30 days instead of the 
# default 2 weeks to avoid forcing re-login after outages.
SESSION_COOKIE_AGE = 30 * 24 * 60 * 60  # 30 days
```

---

## 🎯 Summary

Following these standards ensures:

1. **Reliability** - Code works in challenging conditions
2. **Performance** - Optimized for slow networks
3. **Maintainability** - Easy for global team to understand
4. **Security** - Student data stays safe
5. **Scalability** - Ready for millions of users

### Remember

- **Extract complex logic** to separate files
- **Test everything** - Students depend on us
- **Document clearly** - Think global contributors
- **Optimize queries** - Every millisecond counts
- **Handle errors gracefully** - Student-friendly messages

---

*These standards evolve with our community. Suggest improvements via pull request!*

> 💚 **Code written with students in mind serves students well. When we optimize for 2G networks and old devices, we optimize for inclusion.**