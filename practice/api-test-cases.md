# 🌐 API Test Cases - Practice Exercise

> Complete API testing practice using REST APIs

---

## API Testing Overview

### What We'll Test
- JSONPlaceholder API (free fake REST API)
- Base URL: https://jsonplaceholder.typicode.com

### HTTP Methods Covered
| Method | Purpose | CRUD Operation |
|--------|---------|----------------|
| GET | Retrieve data | Read |
| POST | Create new data | Create |
| PUT | Update entire resource | Update |
| PATCH | Partial update | Update |
| DELETE | Remove data | Delete |

---

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| /posts | 100 posts |
| /comments | 500 comments |
| /users | 10 users |
| /todos | 200 todos |

---

## GET Request Test Cases

### TC_API_001: Get All Posts

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_001 |
| **Title** | Verify GET request returns all posts |
| **Method** | GET |
| **Endpoint** | /posts |
| **Priority** | High |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts
Headers:
  Content-Type: application/json
```

**Expected Response:**
```json
Status Code: 200 OK
Content-Type: application/json

Body: Array of 100 post objects
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere...",
    "body": "quia et suscipit..."
  },
  ...
]
```

**Validations:**
- [ ] Status code is 200
- [ ] Response is JSON array
- [ ] Array contains 100 items
- [ ] Each post has: userId, id, title, body
- [ ] Response time < 2000ms

---

### TC_API_002: Get Single Post by ID

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_002 |
| **Title** | Verify GET request returns specific post |
| **Method** | GET |
| **Endpoint** | /posts/1 |
| **Priority** | High |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts/1
```

**Expected Response:**
```json
Status Code: 200 OK

{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae..."
}
```

**Validations:**
- [ ] Status code is 200
- [ ] Response is single object (not array)
- [ ] id equals 1
- [ ] All required fields present

---

### TC_API_003: Get Non-existent Post (404)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_003 |
| **Title** | Verify 404 response for invalid post ID |
| **Method** | GET |
| **Endpoint** | /posts/999999 |
| **Priority** | High |
| **Type** | Negative |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts/999999
```

**Expected Response:**
```json
Status Code: 404 Not Found

{}
```

**Validations:**
- [ ] Status code is 404
- [ ] Response body is empty object

---

### TC_API_004: Get Posts with Query Parameter (Filter)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_004 |
| **Title** | Verify filtering posts by userId |
| **Method** | GET |
| **Endpoint** | /posts?userId=1 |
| **Priority** | Medium |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts?userId=1
```

**Expected Response:**
```json
Status Code: 200 OK

[
  {
    "userId": 1,
    "id": 1,
    "title": "...",
    "body": "..."
  },
  // Only posts where userId = 1
]
```

**Validations:**
- [ ] Status code is 200
- [ ] All returned posts have userId = 1
- [ ] Array contains 10 posts (user 1 has 10 posts)

---

### TC_API_005: Get Nested Resource (Comments of a Post)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_005 |
| **Title** | Verify getting comments for a specific post |
| **Method** | GET |
| **Endpoint** | /posts/1/comments |
| **Priority** | Medium |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts/1/comments
```

**Expected Response:**
```json
Status Code: 200 OK

[
  {
    "postId": 1,
    "id": 1,
    "name": "id labore ex et quam laborum",
    "email": "Eliseo@gardner.biz",
    "body": "laudantium enim quasi..."
  },
  // 5 comments for post 1
]
```

**Validations:**
- [ ] Status code is 200
- [ ] All comments have postId = 1
- [ ] Array contains 5 comments
- [ ] Each comment has: postId, id, name, email, body

---

## POST Request Test Cases

### TC_API_006: Create New Post

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_006 |
| **Title** | Verify creating a new post |
| **Method** | POST |
| **Endpoint** | /posts |
| **Priority** | High |

**Request:**
```
POST https://jsonplaceholder.typicode.com/posts
Headers:
  Content-Type: application/json

Body:
{
  "title": "Test Post Title",
  "body": "This is the test post body content",
  "userId": 1
}
```

**Expected Response:**
```json
Status Code: 201 Created

{
  "title": "Test Post Title",
  "body": "This is the test post body content",
  "userId": 1,
  "id": 101
}
```

**Validations:**
- [ ] Status code is 201 (Created)
- [ ] Response contains submitted data
- [ ] New id is assigned (101)
- [ ] userId matches submitted value

---

### TC_API_007: Create Post with Missing Required Field

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_007 |
| **Title** | Verify error when creating post without title |
| **Method** | POST |
| **Endpoint** | /posts |
| **Priority** | High |
| **Type** | Negative |

**Request:**
```
POST https://jsonplaceholder.typicode.com/posts
Headers:
  Content-Type: application/json

Body:
{
  "body": "Post without title",
  "userId": 1
}
```

**Note:** JSONPlaceholder is a fake API and may not validate. Real APIs should return 400.

**Expected for Real API:**
```json
Status Code: 400 Bad Request

{
  "error": "Title is required"
}
```

---

### TC_API_008: Create Post with Empty Body

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_008 |
| **Title** | Verify error when sending empty request body |
| **Method** | POST |
| **Endpoint** | /posts |
| **Priority** | Medium |
| **Type** | Negative |

**Request:**
```
POST https://jsonplaceholder.typicode.com/posts
Headers:
  Content-Type: application/json

Body: {}
```

**Expected for Real API:**
```json
Status Code: 400 Bad Request

{
  "error": "Request body cannot be empty"
}
```

---

## PUT Request Test Cases

### TC_API_009: Update Entire Post (PUT)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_009 |
| **Title** | Verify updating entire post resource |
| **Method** | PUT |
| **Endpoint** | /posts/1 |
| **Priority** | High |

**Request:**
```
PUT https://jsonplaceholder.typicode.com/posts/1
Headers:
  Content-Type: application/json

Body:
{
  "id": 1,
  "title": "Updated Title",
  "body": "Updated body content",
  "userId": 1
}
```

**Expected Response:**
```json
Status Code: 200 OK

{
  "id": 1,
  "title": "Updated Title",
  "body": "Updated body content",
  "userId": 1
}
```

**Validations:**
- [ ] Status code is 200
- [ ] Response contains updated values
- [ ] id remains unchanged

---

### TC_API_010: Update Non-existent Resource (PUT)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_010 |
| **Title** | Verify PUT on non-existent resource |
| **Method** | PUT |
| **Endpoint** | /posts/999999 |
| **Priority** | Medium |
| **Type** | Negative |

**Expected Response:**
```json
Status Code: 404 Not Found
OR
Status Code: 500 Internal Server Error (depending on API)
```

---

## PATCH Request Test Cases

### TC_API_011: Partial Update (PATCH)

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_011 |
| **Title** | Verify partial update of post title only |
| **Method** | PATCH |
| **Endpoint** | /posts/1 |
| **Priority** | High |

**Request:**
```
PATCH https://jsonplaceholder.typicode.com/posts/1
Headers:
  Content-Type: application/json

Body:
{
  "title": "Only Title Updated"
}
```

**Expected Response:**
```json
Status Code: 200 OK

{
  "userId": 1,
  "id": 1,
  "title": "Only Title Updated",
  "body": "quia et suscipit..." // Original body unchanged
}
```

**Validations:**
- [ ] Status code is 200
- [ ] Only title is updated
- [ ] Other fields remain unchanged

---

## DELETE Request Test Cases

### TC_API_012: Delete Existing Post

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_012 |
| **Title** | Verify deleting an existing post |
| **Method** | DELETE |
| **Endpoint** | /posts/1 |
| **Priority** | High |

**Request:**
```
DELETE https://jsonplaceholder.typicode.com/posts/1
```

**Expected Response:**
```json
Status Code: 200 OK
OR
Status Code: 204 No Content

Body: {} or empty
```

**Validations:**
- [ ] Status code is 200 or 204
- [ ] Subsequent GET /posts/1 returns 404 (in real API)

---

### TC_API_013: Delete Non-existent Post

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_013 |
| **Title** | Verify deleting non-existent post |
| **Method** | DELETE |
| **Endpoint** | /posts/999999 |
| **Priority** | Medium |
| **Type** | Negative |

**Expected Response:**
```json
Status Code: 404 Not Found
OR
Status Code: 200 (some APIs return success for idempotency)
```

---

## Authentication Test Cases

### TC_API_014: Request Without Authentication

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_014 |
| **Title** | Verify protected endpoint returns 401 without auth |
| **Priority** | High |
| **Type** | Security |

**Note:** Use https://reqres.in for auth testing

**Request:**
```
GET https://reqres.in/api/users
Headers:
  (No Authorization header)
```

**For Protected Endpoints, Expected:**
```json
Status Code: 401 Unauthorized

{
  "error": "Missing authentication token"
}
```

---

### TC_API_015: Request with Invalid Token

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_015 |
| **Title** | Verify error for invalid authentication token |
| **Priority** | High |
| **Type** | Security |

**Request:**
```
GET https://api.example.com/protected-resource
Headers:
  Authorization: Bearer invalid_token_here
```

**Expected Response:**
```json
Status Code: 401 Unauthorized

{
  "error": "Invalid or expired token"
}
```

---

## Header Validation Test Cases

### TC_API_016: Request with Invalid Content-Type

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_016 |
| **Title** | Verify error for unsupported content type |
| **Priority** | Medium |
| **Type** | Negative |

**Request:**
```
POST https://jsonplaceholder.typicode.com/posts
Headers:
  Content-Type: text/plain

Body: title=Test&body=Content
```

**Expected for Real API:**
```json
Status Code: 415 Unsupported Media Type
OR
Status Code: 400 Bad Request
```

---

### TC_API_017: Request with Missing Content-Type

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_017 |
| **Title** | Verify behavior when Content-Type header missing |
| **Priority** | Low |
| **Type** | Negative |

**Request:**
```
POST https://jsonplaceholder.typicode.com/posts
(No Content-Type header)

Body:
{
  "title": "Test",
  "body": "Content"
}
```

---

## Response Validation Test Cases

### TC_API_018: Validate Response Schema

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_018 |
| **Title** | Verify response matches expected JSON schema |
| **Priority** | High |

**Request:**
```
GET https://jsonplaceholder.typicode.com/users/1
```

**Expected Schema:**
```json
{
  "id": "number (required)",
  "name": "string (required)",
  "username": "string (required)",
  "email": "string (required)",
  "address": {
    "street": "string",
    "suite": "string",
    "city": "string",
    "zipcode": "string",
    "geo": {
      "lat": "string",
      "lng": "string"
    }
  },
  "phone": "string",
  "website": "string",
  "company": {
    "name": "string",
    "catchPhrase": "string",
    "bs": "string"
  }
}
```

**Postman Schema Validation:**
```javascript
// In Tests tab
const schema = {
  type: "object",
  required: ["id", "name", "username", "email"],
  properties: {
    id: { type: "number" },
    name: { type: "string" },
    username: { type: "string" },
    email: { type: "string" }
  }
};

pm.test("Schema is valid", function() {
  pm.response.to.have.jsonSchema(schema);
});
```

---

### TC_API_019: Validate Response Time

| Field | Value |
|-------|-------|
| **Test Case ID** | TC_API_019 |
| **Title** | Verify response time is within acceptable limit |
| **Priority** | Medium |
| **Type** | Performance |

**Request:**
```
GET https://jsonplaceholder.typicode.com/posts
```

**Postman Test:**
```javascript
pm.test("Response time is less than 500ms", function() {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

**Expected:**
- Response time < 500ms for simple GET
- Response time < 1000ms for complex queries

---

## Postman Test Scripts

### Common Assertions

```javascript
// Status code checks
pm.test("Status code is 200", function() {
    pm.response.to.have.status(200);
});

pm.test("Status code is 201 Created", function() {
    pm.response.to.have.status(201);
});

// Response body checks
pm.test("Response has correct id", function() {
    const jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(1);
});

// Array checks
pm.test("Response is an array", function() {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

pm.test("Array has 100 items", function() {
    const jsonData = pm.response.json();
    pm.expect(jsonData.length).to.eql(100);
});

// Property checks
pm.test("Response has required properties", function() {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('id');
    pm.expect(jsonData).to.have.property('title');
    pm.expect(jsonData).to.have.property('body');
});

// Content-Type check
pm.test("Content-Type is JSON", function() {
    pm.response.to.have.header("Content-Type", "application/json; charset=utf-8");
});

// Response time check
pm.test("Response time < 500ms", function() {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

## Test Case Summary

| Category | Count | Test Case IDs |
|----------|-------|---------------|
| GET Requests | 5 | TC_API_001 - 005 |
| POST Requests | 3 | TC_API_006 - 008 |
| PUT Requests | 2 | TC_API_009 - 010 |
| PATCH Requests | 1 | TC_API_011 |
| DELETE Requests | 2 | TC_API_012 - 013 |
| Authentication | 2 | TC_API_014 - 015 |
| Headers | 2 | TC_API_016 - 017 |
| Validation | 2 | TC_API_018 - 019 |
| **TOTAL** | **19** | |

---

## Practice Exercise

### Task 1: Create Postman Collection
1. Open Postman
2. Create new Collection: "API Practice"
3. Add all 19 test cases as requests
4. Add test scripts to each request
5. Run collection and verify all pass

### Task 2: Export and Save
1. Export collection as JSON
2. Save to your portfolio folder
3. Upload to GitHub

### Free APIs for Practice

| API | URL | Features |
|-----|-----|----------|
| JSONPlaceholder | https://jsonplaceholder.typicode.com | Fake REST API |
| ReqRes | https://reqres.in | Auth, pagination |
| PokéAPI | https://pokeapi.co | Large dataset |
| REST Countries | https://restcountries.com | Real data |
| OpenWeather | https://openweathermap.org | Real-world API |

---

## Interview Questions

**Q: "How do you test an API?"**
> "I start by understanding the API documentation - endpoints, methods, request/response formats. Then I test:
> 1. Positive cases - valid requests return expected data
> 2. Negative cases - invalid inputs return proper errors
> 3. Authentication/Authorization - protected endpoints are secured
> 4. Response validation - schema, status codes, headers
> 5. Performance - response times are acceptable"

**Q: "What do you check in an API response?"**
> "I verify:
> - Status code (200, 201, 400, 401, 404, 500)
> - Response body matches expected schema
> - Required fields are present with correct data types
> - Error messages are meaningful
> - Headers (Content-Type, Cache-Control)
> - Response time"

**Q: "Difference between PUT and PATCH?"**
> "PUT replaces the entire resource - you must send all fields. PATCH does partial update - you send only fields to change. If I want to update just a user's email, PATCH is more efficient."

---

*Practice File Version: 1.0 | Ready for Portfolio*