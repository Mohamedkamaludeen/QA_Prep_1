# 6️⃣ API Testing Basics

API testing is increasingly important. Many companies ask about it in interviews.

---

## What is an API?

### Definition

**API (Application Programming Interface)**: A set of rules and protocols that allows different software applications to communicate with each other.

### Simple Analogy

**Restaurant Analogy**:
- You (Frontend/User) sit at a table
- You want food (data) from the kitchen (Backend/Server)
- You can't go into the kitchen directly
- The waiter (API) takes your order, communicates with kitchen, and brings your food

**The API is the waiter**—it handles communication between systems.

### Visual Representation

```
┌──────────────┐         ┌──────────┐         ┌──────────────┐
│   Frontend   │         │   API    │         │   Backend    │
│  (Website)   │◄───────►│ (Waiter) │◄───────►│  (Database)  │
│              │ Request │          │ Query   │              │
│   Browser    │ Response│          │ Result  │   Server     │
└──────────────┘         └──────────┘         └──────────────┘
```

### Why API Testing Matters

1. **Most bugs are in business logic** (backend), not UI
2. **Faster than UI testing** (no browser rendering)
3. **More stable** (UI changes more often)
4. **Catches issues earlier** (test backend before UI is ready)
5. **Tests integrations** (how systems communicate)

---

## REST API Basics

### What is REST?

**REST (Representational State Transfer)**: An architectural style for designing APIs. Most web APIs are RESTful.

### REST Principles

1. **Client-Server**: Separation between frontend and backend
2. **Stateless**: Each request contains all info needed; server doesn't remember previous requests
3. **Uniform Interface**: Consistent URL structure and methods
4. **Resource-Based**: Everything is a resource with a unique URL

### Resource URLs

Resources are identified by URLs (endpoints).

```
Base URL: https://api.example.com

Resources:
/users           → Collection of users
/users/123       → Specific user with ID 123
/users/123/orders → Orders belonging to user 123
/products        → Collection of products
/products/456    → Specific product with ID 456
```

### HTTP Methods (CRUD Operations)

| Method | CRUD Operation | Description | Example |
|--------|---------------|-------------|---------|
| **GET** | Read | Retrieve data | Get user details |
| **POST** | Create | Create new resource | Create new user |
| **PUT** | Update (full) | Replace entire resource | Update all user fields |
| **PATCH** | Update (partial) | Update specific fields | Update just email |
| **DELETE** | Delete | Remove resource | Delete a user |

### Real Examples

```
GET    /users          → Get all users
GET    /users/123      → Get user with ID 123
POST   /users          → Create a new user
PUT    /users/123      → Replace user 123 completely
PATCH  /users/123      → Update parts of user 123
DELETE /users/123      → Delete user 123
```

---

## HTTP Status Codes

### What Are Status Codes?

Numbers returned by the server indicating the result of a request.

### Status Code Categories

| Range | Category | Meaning |
|-------|----------|---------|
| 1xx | Informational | Request received, continuing |
| 2xx | Success | Request successful |
| 3xx | Redirection | Further action needed |
| 4xx | Client Error | Problem with request |
| 5xx | Server Error | Problem on server |

### Important Status Codes (Memorize These!)

#### Success Codes (2xx)
| Code | Name | Meaning | When Used |
|------|------|---------|-----------|
| 200 | OK | Request successful | GET, PUT, PATCH success |
| 201 | Created | Resource created | POST success |
| 204 | No Content | Success, no body | DELETE success |

#### Client Error Codes (4xx)
| Code | Name | Meaning | When Used |
|------|------|---------|-----------|
| 400 | Bad Request | Invalid request syntax | Malformed JSON, missing field |
| 401 | Unauthorized | Authentication required | Missing/invalid token |
| 403 | Forbidden | Authenticated but not allowed | No permission for resource |
| 404 | Not Found | Resource doesn't exist | Wrong URL or ID |
| 409 | Conflict | Request conflicts with current state | Duplicate email on signup |
| 422 | Unprocessable Entity | Validation failed | Invalid field values |

#### Server Error Codes (5xx)
| Code | Name | Meaning | When Used |
|------|------|---------|-----------|
| 500 | Internal Server Error | Generic server error | Something broke on server |
| 502 | Bad Gateway | Server got invalid response | Backend service down |
| 503 | Service Unavailable | Server overloaded | Too many requests |

### Quick Memory Trick

```
2xx = Success (Happy! ✓)
4xx = Client's fault (You made a mistake)
5xx = Server's fault (Something broke on their end)
```

---

## Request and Response Structure

### HTTP Request Structure

```
┌─────────────────────────────────────────────────────────────┐
│                       HTTP REQUEST                          │
├─────────────────────────────────────────────────────────────┤
│  Method: POST                                               │
│  URL: https://api.example.com/users                         │
│                                                             │
│  Headers:                                                   │
│    Content-Type: application/json                           │
│    Authorization: Bearer eyJhbGciOiJIUzI1...                │
│    Accept: application/json                                 │
│                                                             │
│  Body:                                                      │
│  {                                                          │
│    "name": "John Doe",                                      │
│    "email": "john@example.com",                             │
│    "password": "securepass123"                              │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
```

### HTTP Response Structure

```
┌─────────────────────────────────────────────────────────────┐
│                       HTTP RESPONSE                         │
├─────────────────────────────────────────────────────────────┤
│  Status: 201 Created                                        │
│                                                             │
│  Headers:                                                   │
│    Content-Type: application/json                           │
│    Location: /users/789                                     │
│                                                             │
│  Body:                                                      │
│  {                                                          │
│    "id": 789,                                               │
│    "name": "John Doe",                                      │
│    "email": "john@example.com",                             │
│    "createdAt": "2024-01-15T10:30:00Z"                      │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
```

### Common Headers

| Header | Purpose | Example |
|--------|---------|---------|
| Content-Type | Format of request body | application/json |
| Accept | Expected response format | application/json |
| Authorization | Authentication token | Bearer eyJhbG... |
| User-Agent | Client identifier | Postman/10.0 |

---

## Postman Usage

### What is Postman?

**Postman** is a popular tool for testing APIs. It provides a GUI to send requests, view responses, and create test collections.

### Getting Started

1. **Download**: https://www.postman.com/downloads/
2. **Create Account** (optional but useful for syncing)
3. **Create Workspace**

### Basic Usage

#### Sending a GET Request

1. Open Postman
2. Select **GET** method
3. Enter URL: `https://jsonplaceholder.typicode.com/users/1`
4. Click **Send**
5. View response in body tab

#### Sending a POST Request

1. Select **POST** method
2. Enter URL: `https://jsonplaceholder.typicode.com/posts`
3. Go to **Body** tab
4. Select **raw** and **JSON**
5. Enter:
```json
{
  "title": "Test Post",
  "body": "This is a test post",
  "userId": 1
}
```
6. Click **Send**
7. Verify 201 response

### Postman Collections

**Collection**: A group of related API requests organized together.

**Benefits**:
- Organize tests by feature
- Run all tests at once
- Share with team
- Version control

**Structure Example**:
```
📁 E-commerce API Tests
   📁 Authentication
      📝 Login - Valid credentials
      📝 Login - Invalid password
      📝 Logout
   📁 Users
      📝 Get user profile
      📝 Update user
   📁 Products
      📝 List all products
      📝 Get product by ID
      📝 Search products
```

### Postman Environments

**Environment**: A set of variables for different contexts (dev, staging, production).

**Example Variables**:
```
Dev Environment:
  base_url = https://dev-api.example.com
  token = dev_token_123

Staging Environment:
  base_url = https://staging-api.example.com
  token = staging_token_456
```

**Usage in Requests**:
```
URL: {{base_url}}/users
Header: Authorization: Bearer {{token}}
```

### Postman Tests (Assertions)

Add JavaScript tests in the **Tests** tab to validate responses.

```javascript
// Test status code
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Test response time
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// Test response body contains expected data
pm.test("Response has user name", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.name).to.exist;
    pm.expect(jsonData.name).to.be.a('string');
});

// Test specific value
pm.test("User email is correct", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.email).to.eql("test@example.com");
});

// Test array length
pm.test("Returns 10 users", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.length).to.eql(10);
});

// Save value for use in later requests
pm.test("Save user ID", function () {
    var jsonData = pm.response.json();
    pm.environment.set("userId", jsonData.id);
});
```

### Collection Runner

Run entire collection automatically:

1. Click **Runner** button
2. Select collection
3. Select environment
4. Set iterations (for data-driven tests)
5. Click **Run**
6. View results summary

---

## API Test Cases

### Categories of API Tests

1. **Positive Tests**: Valid requests should succeed
2. **Negative Tests**: Invalid requests should fail gracefully
3. **Boundary Tests**: Edge values and limits
4. **Security Tests**: Authentication, authorization
5. **Performance Tests**: Response time, load

### Sample API Test Cases: User Service

#### POST /users (Create User)

| ID | Test Case | Request | Expected Status | Expected Response |
|----|-----------|---------|-----------------|-------------------|
| TC01 | Create user with valid data | Valid name, email, password | 201 Created | User object with ID |
| TC02 | Create user with missing email | Name, password only | 400 Bad Request | Error: email required |
| TC03 | Create user with invalid email format | email: "notanemail" | 422 Unprocessable | Error: invalid email format |
| TC04 | Create user with duplicate email | Existing email | 409 Conflict | Error: email already exists |
| TC05 | Create user with short password | Password: "abc" | 422 Unprocessable | Error: password min 8 chars |
| TC06 | Create user without auth token | No Authorization header | 401 Unauthorized | Error: authentication required |

#### GET /users/{id}

| ID | Test Case | Request | Expected Status | Expected Response |
|----|-----------|---------|-----------------|-------------------|
| TC07 | Get existing user | GET /users/123 | 200 OK | User object |
| TC08 | Get non-existent user | GET /users/99999 | 404 Not Found | Error: user not found |
| TC09 | Get user with invalid ID format | GET /users/abc | 400 Bad Request | Error: invalid ID |
| TC10 | Get user without auth | No Authorization | 401 Unauthorized | Error: auth required |
| TC11 | Get other user's data | Different user's ID | 403 Forbidden | Error: access denied |

#### PUT /users/{id}

| ID | Test Case | Request | Expected Status | Expected Response |
|----|-----------|---------|-----------------|-------------------|
| TC12 | Update user with valid data | Full user object | 200 OK | Updated user |
| TC13 | Update with partial data | Missing required field | 400 Bad Request | Error: field required |
| TC14 | Update non-existent user | PUT /users/99999 | 404 Not Found | Error: not found |
| TC15 | Update with invalid email | Invalid email format | 422 Unprocessable | Error: invalid email |

#### DELETE /users/{id}

| ID | Test Case | Request | Expected Status | Expected Response |
|----|-----------|---------|-----------------|-------------------|
| TC16 | Delete existing user | DELETE /users/123 | 204 No Content | Empty body |
| TC17 | Delete non-existent user | DELETE /users/99999 | 404 Not Found | Error: not found |
| TC18 | Delete without permission | Other user's ID | 403 Forbidden | Error: access denied |
| TC19 | Verify deleted user gone | GET /users/123 after delete | 404 Not Found | Error: not found |

### Checklist for API Testing

```
✓ Correct status code returned
✓ Response body structure matches schema
✓ Required fields present
✓ Data types correct (string, number, array)
✓ Error messages are clear and helpful
✓ Response time acceptable
✓ Authentication works/fails appropriately
✓ Authorization enforced
✓ Pagination works correctly
✓ Filtering/sorting works
✓ Rate limiting works
✓ Headers correct (Content-Type, etc.)
```

---

## API Testing Interview Q&A

### Basic Questions

**Q: What is an API?**
> A: An API (Application Programming Interface) is a set of rules that allows different software applications to communicate. In web development, APIs let the frontend communicate with the backend. For example, when you log in on a website, the frontend sends your credentials to the backend API, which validates them and returns a result.

**Q: What is REST API?**
> A: REST (Representational State Transfer) is an architectural style for designing APIs. RESTful APIs use standard HTTP methods (GET, POST, PUT, DELETE), are stateless (each request is independent), and are resource-based (each URL represents a resource). They're the most common type of web API.

**Q: Explain HTTP methods.**
> A: HTTP methods define the action on a resource:
> - **GET**: Retrieve data (read)
> - **POST**: Create new resource
> - **PUT**: Replace entire resource (update)
> - **PATCH**: Partially update resource
> - **DELETE**: Remove resource
> 
> They align with CRUD operations: Create (POST), Read (GET), Update (PUT/PATCH), Delete (DELETE).

**Q: What is status code 401 vs 403?**
> A: Both are authorization-related but different:
> - **401 Unauthorized**: Authentication failed or missing. "Who are you? Please log in."
> - **403 Forbidden**: Authenticated but not permitted. "I know who you are, but you can't access this."

**Q: What do you verify in API testing?**
> A: I verify:
> 1. Correct status code
> 2. Response body structure and data
> 3. Response time is acceptable
> 4. Error handling for invalid inputs
> 5. Authentication and authorization work
> 6. Data is correctly persisted/retrieved
> 7. Headers are correct

### Practical Questions

**Q: How would you test a login API?**
> A: I would test:
> 
> **Positive**:
> - Valid email/password returns 200 + auth token
> - Token is valid format and works
> 
> **Negative**:
> - Wrong password → 401 + clear error
> - Non-existent email → 401 (same as wrong password for security)
> - Empty email → 400 + validation error
> - Invalid email format → 422 + format error
> - Missing password → 400 + required field error
> 
> **Security**:
> - SQL injection in email field → handled safely
> - Brute force → rate limiting kicks in
> - Token expiry works
> 
> **Performance**:
> - Response time < 2 seconds

**Q: Difference between API testing and UI testing?**
> A: 
> | Aspect | API Testing | UI Testing |
> |--------|-------------|------------|
> | Tests | Backend logic | Frontend interaction |
> | Speed | Fast (no rendering) | Slower (browser) |
> | Stability | More stable | UI changes often |
> | Access | Direct to business logic | Through interface |
> | Skills | HTTP, JSON knowledge | Element locators |

**Q: What tools do you use for API testing?**
> A: **Postman** is my primary tool—it's great for manual API testing, creating collections, and running tests. For automation, I've used **pytest with requests library** (Python) or **RestAssured** (Java). For performance, **JMeter** can test API load.

---

## Quick Reference Card

```
┌───────────────────────────────────────────────────────────────┐
│                      API TESTING BASICS                       │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  API = Interface for software communication                   │
│  REST = Standard way to design web APIs                       │
│                                                               │
│  HTTP METHODS:                                                │
│  GET    = Read     POST   = Create                            │
│  PUT    = Replace  PATCH  = Partial update                    │
│  DELETE = Remove                                              │
│                                                               │
│  STATUS CODES:                                                │
│  200 OK              201 Created        204 No Content        │
│  400 Bad Request     401 Unauthorized   403 Forbidden         │
│  404 Not Found       409 Conflict       422 Unprocessable     │
│  500 Internal Error                                           │
│                                                               │
│  WHAT TO TEST:                                                │
│  ✓ Status code correct                                        │
│  ✓ Response body structure                                    │
│  ✓ Data types and values                                      │
│  ✓ Error messages clear                                       │
│  ✓ Auth/permissions work                                      │
│  ✓ Response time acceptable                                   │
│                                                               │
│  POSTMAN TIPS:                                                │
│  • Use Collections to organize                                │
│  • Use Environments for variables                             │
│  • Write Tests tab assertions                                 │
│  • Use Collection Runner for batch execution                  │
│                                                               │
│  401 = Not authenticated ("Who are you?")                     │
│  403 = Not authorized ("You can't do this")                   │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```
