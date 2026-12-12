---
title: "API Checkpoint: Roles and Permissions"
---

# API Checkpoint: Roles and Permissions

You've already learned how to build role-based APIs in the Django course. This lesson is not a re-teach. It is a **checklist and a list of gotchas**: the places where capstone projects most often leak data or break, and a test pattern that catches them.

If any section feels unfamiliar, revisit the lesson linked in it before continuing.

| Topic | Where you learned it |
|---|---|
| Custom user model and roles | Django course 2.4, *Understanding RBAC* and *RBAC Model* |
| DRF viewsets, serializers, routers | Django course 3.1, *Creating APIs with DRF* |
| Permission classes | Django course 3.1, *RBAC* |
| API security | Django course 3.4, *API Security* |
| Testing | Django course 4.1 and 4.2 |

The running example is still the ticketing app. Translate it to your domain as you go.

## 1. A custom user model, from the start

Set `AUTH_USER_MODEL` **before your first migration**. Changing it later is painful.

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    class Role(models.TextChoices):
        CUSTOMER = "customer"
        AGENT = "agent"
        ADMIN = "admin"

    role = models.CharField(max_length=20, choices=Role.choices, default=Role.CUSTOMER)

    @property
    def is_staff_role(self):
        return self.role in (self.Role.AGENT, self.Role.ADMIN)
```

```python
# settings.py
AUTH_USER_MODEL = "accounts.User"
```

Use your own roles. Keep role names in one place (a `TextChoices` class), not scattered as strings.

## 2. Secure defaults in settings

Make "secure" the default so a forgotten permission class doesn't leave an endpoint open:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
    "DEFAULT_THROTTLE_CLASSES": ["rest_framework.throttling.AnonRateThrottle"],
    "DEFAULT_THROTTLE_RATES": {"anon": "30/min"},
}
```

Add `rest_framework` and `rest_framework.authtoken` to `INSTALLED_APPS`, then run `migrate`. Public endpoints (login, register, health) opt **out** with `permission_classes = [AllowAny]`.

> **Token or session?** Your choice, and you will justify it in decision record #1. Lesson 3 explains the trade-offs on the React side. This lesson uses token auth.

## 3. The four auth endpoints

```python
# accounts/serializers.py
from django.contrib.auth.password_validation import validate_password
from rest_framework import serializers
from .models import User


class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, validators=[validate_password])

    class Meta:
        model = User
        fields = ("username", "email", "password")   # NOTE: no "role"

    def create(self, validated_data):
        return User.objects.create_user(**validated_data)   # role defaults to customer


class MeSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ("id", "username", "email", "role")
        read_only_fields = fields
```

```python
# accounts/views.py
from rest_framework import generics, permissions
from rest_framework.authtoken.models import Token
from rest_framework.response import Response
from rest_framework.views import APIView
from .serializers import MeSerializer, RegisterSerializer


class RegisterView(generics.CreateAPIView):
    serializer_class = RegisterSerializer
    permission_classes = [permissions.AllowAny]


class MeView(APIView):
    def get(self, request):
        return Response(MeSerializer(request.user).data)


class LogoutView(APIView):
    def post(self, request):
        Token.objects.filter(user=request.user).delete()   # invalidate server-side
        return Response(status=204)
```

```python
# config/urls.py
from rest_framework.authtoken.views import obtain_auth_token

urlpatterns = [
    path("api/auth/register/", RegisterView.as_view()),
    path("api/auth/login/", obtain_auth_token),
    path("api/auth/logout/", LogoutView.as_view()),
    path("api/auth/me/", MeView.as_view()),
    # ...
]
```

**Gotcha: mass assignment.** `RegisterSerializer` doesn't list `role`, so a client can't send `{"role": "admin"}` and promote themselves. Always list serializer `fields` explicitly. Never use `fields = "__all__"` on anything a user can write to.

**Gotcha: self-promotion in other places.** The same rule applies to any serializer where `role`, `is_staff` or `is_superuser` could appear. Admins change roles through an admin-only endpoint, never through the user's own profile.

## 4. Permission classes

Small, named, reusable:

```python
# accounts/permissions.py
from rest_framework.permissions import BasePermission
from .models import User


class IsStaffRole(BasePermission):
    """Agents and admins."""
    def has_permission(self, request, view):
        user = request.user
        return bool(user and user.is_authenticated and user.is_staff_role)


class IsAdminRole(BasePermission):
    def has_permission(self, request, view):
        user = request.user
        return bool(user and user.is_authenticated and user.role == User.Role.ADMIN)
```

Put the rule in a class once. If you copy `if request.user.role == "agent"` into six views, you will miss one.

## 5. Scope the queryset, don't just check the object

There are two ways to protect a record: check permission **after** fetching it, or make it **impossible to fetch**. Prefer the second.

```python
# tickets/views.py
from rest_framework import viewsets
from accounts.models import User
from accounts.permissions import IsAdminRole, IsStaffRole
from rest_framework.permissions import IsAuthenticated
from .models import Ticket
from .serializers import TicketCreateSerializer, TicketSerializer, TicketStaffUpdateSerializer


class TicketViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        qs = Ticket.objects.select_related("customer", "assignee")
        user = self.request.user
        if user.role == User.Role.CUSTOMER:
            qs = qs.filter(customer=user)                  # customers can't even see others'
        status = self.request.query_params.get("status")
        if status:
            qs = qs.filter(status=status)
        return qs

    def get_permissions(self):
        if self.action in ("update", "partial_update"):
            return [IsStaffRole()]
        if self.action == "destroy":
            return [IsAdminRole()]
        return [IsAuthenticated()]

    def get_serializer_class(self):
        if self.action == "create":
            return TicketCreateSerializer
        if self.action in ("update", "partial_update"):
            return TicketStaffUpdateSerializer
        return TicketSerializer

    def perform_create(self, serializer):
        serializer.save(customer=self.request.user)         # the server decides the owner
```

Why scoping wins: when a customer requests `/api/tickets/42/` and 42 belongs to someone else, the object isn't in the queryset, so they get **404**, the same as a ticket that doesn't exist. They can't even learn that it's there. A 403 leaks the fact that it exists.

**Gotcha: owner from the body.** `perform_create` sets `customer=request.user`. The serializer must not accept `customer` as input (put it in `read_only_fields` or leave it out).

**Gotcha: `select_related` / `prefetch_related`.** Add them now. The N+1 problem will make your list endpoint slow in week 3, and your cached stats won't hide it.

## 6. Decide permissions per action

Notice that `get_permissions` varies by action. In the example, customers create and read but can't edit a ticket after creating it. That's a design decision from the matrix in lesson 1. It is simpler than letting them PATCH and silently ignoring the forbidden fields.

If you do need role-dependent writable fields, use a **different serializer per role** rather than one serializer with a pile of `if` statements:

```python
class TicketStaffUpdateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Ticket
        fields = ("status", "assignee")        # the only fields staff may change

    def validate_status(self, new_status):
        if self.instance and new_status != self.instance.status:
            allowed = Ticket.ALLOWED_TRANSITIONS[self.instance.status]
            if new_status not in allowed:
                raise serializers.ValidationError(
                    f"Cannot move from {self.instance.status} to {new_status}."
                )
        return new_status
```

## 7. Workflows: validate transitions in one place

Your workflow (statuses, stages, steps) needs rules about what can move where, and who can move it. Keep the rules in the model, not in views and not in React:

```python
# tickets/models.py
class Ticket(models.Model):
    class Status(models.TextChoices):
        OPEN = "open"
        IN_PROGRESS = "in_progress"
        RESOLVED = "resolved"
        CLOSED = "closed"

    ALLOWED_TRANSITIONS = {
        "open": {"in_progress", "closed"},
        "in_progress": {"resolved", "open"},
        "resolved": {"closed", "in_progress"},
        "closed": set(),
    }

    status = models.CharField(max_length=20, choices=Status.choices, default=Status.OPEN)
```

A reader should be able to see every legal transition in one glance, and your tests can check each illegal one is rejected.

## 8. File uploads and the storage switch

Capability 4 requires files in object storage in production and local storage in development, switched by configuration only. You will connect S3 or R2 in week 2. **Design the switch now**, so that nothing in your app code needs to change later.

```python
# settings.py (Django 4.2+)
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"

STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
}

if os.environ.get("FILE_STORAGE") == "s3":
    # Week 2: pip install django-storages boto3
    STORAGES["default"] = {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": os.environ["S3_BUCKET"],
            "endpoint_url": os.environ.get("S3_ENDPOINT_URL"),   # set for R2
        },
    }
```

Your model just uses a normal `FileField`. It never knows which storage is behind it.

Validate every upload, and never trust the filename:

```python
# tickets/models.py
import uuid
from pathlib import Path
from django.core.exceptions import ValidationError

ALLOWED_EXTENSIONS = {".png", ".jpg", ".jpeg", ".pdf", ".txt"}
MAX_UPLOAD_BYTES = 5 * 1024 * 1024


def validate_upload(f):
    if f.size > MAX_UPLOAD_BYTES:
        raise ValidationError("File is larger than 5 MB.")
    if Path(f.name).suffix.lower() not in ALLOWED_EXTENSIONS:
        raise ValidationError("This file type is not allowed.")


def upload_path(instance, filename):
    # Random name: no collisions, no user-controlled paths, hard to guess
    return f"attachments/{uuid.uuid4().hex}{Path(filename).suffix.lower()}"


class Attachment(models.Model):
    ticket = models.ForeignKey(Ticket, related_name="attachments", on_delete=models.CASCADE)
    file = models.FileField(upload_to=upload_path, validators=[validate_upload])
    uploaded_by = models.ForeignKey("accounts.User", on_delete=models.PROTECT)
    created_at = models.DateTimeField(auto_now_add=True)
```

**Gotcha: private files.** Anything under `MEDIA_URL` is reachable by anyone who has the URL. Random filenames make URLs hard to guess, but they aren't a permission check. Note this for your storage decision record, and consider presigned URLs once you're on S3 or R2 (the week 2 storage lesson covers this).

**Gotcha: extension isn't content.** Checking `.png` doesn't prove the file is a PNG. For this project, the size and extension check is the minimum, and you should say in your README what you didn't do.

## 9. The permission test matrix

Your matrix from lesson 1 becomes a test. This is the single most valuable test file in your project, and the milestone rubric requires each role against each endpoint, **including the denied cases**.

```python
# tickets/tests/test_permissions.py
from rest_framework.test import APIClient, APITestCase
from accounts.models import User
from tickets.models import Ticket


class TicketPermissionMatrix(APITestCase):
    @classmethod
    def setUpTestData(cls):
        cls.customer = User.objects.create_user("cust", password="pw-12345-x", role="customer")
        cls.other = User.objects.create_user("other", password="pw-12345-x", role="customer")
        cls.agent = User.objects.create_user("agent", password="pw-12345-x", role="agent")
        cls.admin = User.objects.create_user("admin", password="pw-12345-x", role="admin")
        cls.ticket = Ticket.objects.create(
            title="Printer", description="Won't print", customer=cls.customer
        )

    def call(self, user, method, url, data=None):
        client = APIClient()
        if user:
            client.force_authenticate(user=user)
        return getattr(client, method)(url, data, format="json")

    def test_matrix(self):
        detail = f"/api/tickets/{self.ticket.id}/"
        # (who, method, url, payload, expected status)
        cases = [
            (None,          "get",    "/api/tickets/", None, 401),
            (self.customer, "get",    "/api/tickets/", None, 200),
            (self.customer, "get",    detail,          None, 200),
            (self.other,    "get",    detail,          None, 404),   # not theirs
            (self.agent,    "get",    detail,          None, 200),
            (self.customer, "patch",  detail, {"status": "closed"}, 403),
            (self.other,    "patch",  detail, {"status": "closed"}, 403),   # blocked before lookup
            (self.agent,    "patch",  detail, {"status": "in_progress"}, 200),
            (self.agent,    "delete", detail,          None, 403),
            (self.admin,    "delete", detail,          None, 204),
        ]
        for user, method, url, payload, expected in cases:
            with self.subTest(user=getattr(user, "username", "anon"), method=method, url=url):
                self.assertEqual(self.call(user, method, url, payload).status_code, expected)
```

A few details worth knowing:

- **401 or 403 for anonymous?** DRF's `TokenAuthentication` returns **401**. `SessionAuthentication` returns **403**. If you use sessions, your expected value changes. Know which you have.
- **Order of checks.** DRF runs the view's `get_permissions()` *before* it looks up the object. So a customer who PATCHes someone else's ticket gets **403** from `IsStaffRole` and never reaches the 404 from the scoped queryset. Work out the expected code from the order, don't guess.
- **`subTest`** keeps going after a failure and reports every failing row, so you see the whole picture at once.
- **Add the second customer.** The "someone else's record" row is the one that finds real bugs. A test with only one customer proves nothing about ownership.
- **Test the list too.** Create a ticket for each customer and assert that each one sees only their own count.
- **Test the escalation.** Register with `{"role": "admin"}` and assert the new user's role is `customer`.

Run with coverage:

```bash
pip install coverage
coverage run manage.py test
coverage report
```

## Checklist before moving on

Before you start React, check that the following hold for your own API:

- [ ] `AUTH_USER_MODEL` set, roles defined in one place
- [ ] `DEFAULT_PERMISSION_CLASSES` is `IsAuthenticated`
- [ ] Register can't set a role. `/api/auth/me/` returns the role
- [ ] Every writable serializer lists its fields explicitly. Owner fields are server-set
- [ ] Querysets are scoped by role. Others' records return 404
- [ ] Workflow transitions are validated in the model or serializer
- [ ] Uploads are validated, randomly named, and the storage is chosen by configuration
- [ ] `select_related` or `prefetch_related` on list endpoints
- [ ] A permission matrix test covers every role against every endpoint, including denials

## Apply to your project

Turn your lesson 1 permission matrix into a test file like the one above. Don't move on to React until it is green. When you add an endpoint later, add its rows to the matrix in the same commit.

## Key Takeaways

- **Secure by default.** `IsAuthenticated` globally, and open endpoints opt out.
- **Scope the queryset** so forbidden records are unreachable. Others' records return 404.
- **The server decides** owner, role and workflow state. Never read them from the request body.
- **List serializer fields explicitly.** `__all__` on a writable serializer is a vulnerability.
- **Design the storage switch now,** so that moving to S3 or R2 is a configuration change.
- **Your test matrix is your safety net.** Test the denials, with at least two customers.

Next, you'll build the React frontend that talks to this API.
