# Backend Developer Onboarding

Welcome to EduLite's backend team! This guide will get you contributing in 15 minutes.

## Quick Setup (5 minutes)

If you already did the [Quick Start](Getting-Started-Quick-Start), skip to "Your First API".

```bash
# 1. Clone and enter backend
git clone https://github.com/YOUR_USERNAME/EduLite.git
cd EduLite/backend

# 2. Setup Python environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. Install and run
pip install -r requirements.txt
cd EduLite
python manage.py migrate
python manage.py runserver
```

Visit `http://127.0.0.1:8000/swagger/` - You should see our API documentation!

## Code Quality Setup (2 minutes)

We use automated tools to maintain code quality. Set them up once and forget about them:
```bash
# Install pre-commit hooks (required)
pip install pre-commit
pre-commit install
```

That's it! Black will auto-format your Python code on commit

## Your First API (10 minutes)

Let's understand how our APIs work by looking at a simple example.

### The Pattern: Model → Serializer → View

Here's a real example from our codebase - listing friend requests:

```python
# 1. Model (defines data structure) - users/models.py
class ProfileFriendRequest(models.Model):
    sender = models.ForeignKey(
        UserProfile, related_name="sent_friend_requests"
    )
    receiver = models.ForeignKey(
        UserProfile, related_name="received_friend_requests"
    )
    message = models.TextField(max_length=500, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

# 2. Serializer (formats for API) - users/serializers.py
class ProfileFriendRequestSerializer(serializers.ModelSerializer):
    sender = serializers.SerializerMethodField()
    receiver = serializers.SerializerMethodField()

    class Meta:
        model = ProfileFriendRequest
        fields = ['id', 'sender', 'receiver', 'message', 'created_at']

    def get_sender(self, obj):
        return obj.sender.user.username

    def get_receiver(self, obj):
        return obj.receiver.user.username

# 3. View (handles requests) - users/views.py
class PendingFriendRequestListView(UsersAppBaseAPIView):
    # UsersAppBaseAPIView extends APIView with auth & monitoring

    def get(self, request):
        # Get friend requests for this user
        friend_requests = ProfileFriendRequest.objects.filter(
            receiver=request.user.profile
        )

        # Use serializer to format the data
        serializer = ProfileFriendRequestSerializer(
            friend_requests, many=True
        )

        # Return formatted JSON response
        return Response(serializer.data)
```

That's the flow! Model defines the data, Serializer formats it for the API, View uses both to handle requests.

## Project Structure

```
backend/EduLite/
├── users/          # User management
├── chat/           # Messaging
├── courses/        # Learning content
└── settings.py     # Configuration
```

Each folder is a Django "app" handling one feature area.

## Key Things to Know

### 1. We Build for Slow Networks
- Use pagination (never return 1000 items)
- Minimize data (use `select_related()` to avoid extra queries)
- Small responses (no unnecessary fields)

### 2. Test Your APIs in Swagger
Visit `/swagger/` to:
- See all endpoints
- Test them directly in browser
- Understand request/response formats

### 3. Add Documentation
```python
@extend_schema(
    summary="Get user profile",
    description="Returns profile data for a user",
    tags=['Users']
)
def get(self, request, pk):
    # Your code
```

### 4. Write Simple Tests
```python
def test_profile_requires_auth(self):
    response = self.client.get('/api/profiles/1/')
    self.assertEqual(response.status_code, 401)
```

### 5. Extract Complex Logic
Keep views simple. Move business logic to separate functions:
```python
# views.py - Simple
def post(self, request):
    success, message = send_friend_request(request.user, request.data)
    return Response({"message": message})

# logic/friends.py - Complex logic here
def send_friend_request(sender, data):
    # All validation and logic
```

## Common Tasks

### Adding a New Endpoint
1. Create view in `views.py`
2. Add URL in `urls.py`
3. Test in `/swagger/`
4. Write a test

### Making Database Changes
```bash
python manage.py makemigrations
python manage.py migrate
```

### Running Tests
```bash
python manage.py test users  # Test one app
python manage.py test        # Test everything
```

## Getting Help

- **Quick questions**: Discord #backend channel
- **Code review**: Comment in your PR
- **Bugs**: Open a GitHub issue
- **Stuck?**: Tag @backend-team in Discord

## Ready to Contribute?

1. **Find an issue**: Look for "good first issue" label
2. **Comment**: "I'll work on this"
3. **Code**: Follow the patterns above
4. **Test**: Make sure `/swagger/` works
5. **PR**: We'll help you improve it

## Want to Learn More?

- [Backend Standards](Backend-Standards) - Detailed guidelines
- [API Documentation](https://localhost:8000/redoc/) - Beautiful API docs
- [Django Tutorial](https://docs.djangoproject.com/en/stable/intro/tutorial01/) - Official Django guide

---

**Remember**: Every endpoint you build helps students learn. Start small, ask questions, and welcome to the team! 🚀