# API Specification

## Overview

This document provides comprehensive API documentation for the Project Management via MCP system. All APIs follow RESTful conventions and integrate with GitHub via Model Context Protocol (MCP).

### Base Information

- **Base URL**: `https://api.example.com/v1`
- **API Version**: `v1`
- **Content Type**: `application/json`
- **Rate Limiting**: _Describe rate limits_

### Authentication

_Describe authentication mechanism (JWT, OAuth, API Keys, etc.)_

```bash
# Example authentication header
Authorization: Bearer {your-jwt-token}
```

### Common Response Format

```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully",
  "timestamp": "2025-10-15T10:30:00Z"
}
```

### Error Handling

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": []
  },
  "timestamp": "2025-10-15T10:30:00Z"
}
```

#### Common HTTP Status Codes

| Status Code | Description                              |
| ----------- | ---------------------------------------- |
| 200         | OK - Request successful                  |
| 201         | Created - Resource created successfully  |
| 400         | Bad Request - Invalid request data       |
| 401         | Unauthorized - Authentication required   |
| 403         | Forbidden - Insufficient permissions     |
| 404         | Not Found - Resource not found           |
| 422         | Unprocessable Entity - Validation errors |
| 500         | Internal Server Error - Server error     |

---

## 📦 Project APIs

### Get All Projects

```http
GET /api/v1/projects
```

**Description**: _Retrieve all projects accessible to the authenticated user_

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | integer | No | Page number (default: 1) |
| `limit` | integer | No | Items per page (default: 20) |
| `search` | string | No | Search term for project name |
| `status` | string | No | Filter by status (active, archived) |

**Example Request**:

```bash
curl -X GET "https://api.example.com/v1/projects?page=1&limit=10" \
  -H "Authorization: Bearer {token}"
```

**Example Response**:

```json
{
  "success": true,
  "data": {
    "projects": [
      {
        "id": 1,
        "name": "My Project",
        "description": "Project description",
        "status": "active",
        "owner_id": 123,
        "created_at": "2025-10-15T10:30:00Z",
        "updated_at": "2025-10-15T10:30:00Z"
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "total_items": 45,
      "per_page": 10
    }
  }
}
```

### Get Project by ID

```http
GET /api/v1/projects/{id}
```

**Description**: _Retrieve a specific project by ID_

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Project ID |

**Example Request**:

```bash
curl -X GET "https://api.example.com/v1/projects/123" \
  -H "Authorization: Bearer {token}"
```

**Example Response**:

```json
{
  "success": true,
  "data": {
    "id": 123,
    "name": "My Project",
    "description": "Detailed project description",
    "status": "active",
    "owner_id": 456,
    "github_repo_url": "https://github.com/user/repo",
    "created_at": "2025-10-15T10:30:00Z",
    "updated_at": "2025-10-15T10:30:00Z"
  }
}
```

### Create Project

```http
POST /api/v1/projects
```

**Description**: _Create a new project_

**Request Body**:

```json
{
  "name": "New Project",
  "description": "Project description",
  "github_repo_url": "https://github.com/user/new-repo"
}
```

**Example Request**:

```bash
curl -X POST "https://api.example.com/v1/projects" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "New Project",
    "description": "My new project",
    "github_repo_url": "https://github.com/user/new-repo"
  }'
```

### Update Project

```http
PUT /api/v1/projects/{id}
```

**Description**: _Update an existing project_

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Project ID |

**Request Body**: _Similar to create project_

### Delete Project

```http
DELETE /api/v1/projects/{id}
```

**Description**: _Delete a project (soft delete)_

---

## 🎯 Issue APIs

### Get All Issues

```http
GET /api/v1/issues
```

**Description**: _Retrieve all issues with optional filtering_

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project_id` | integer | No | Filter by project ID |
| `status` | string | No | Filter by status (open, closed, in-progress) |
| `priority` | string | No | Filter by priority (low, medium, high, urgent) |
| `assignee_id` | integer | No | Filter by assigned user ID |
| `label` | string | No | Filter by label name |
| `page` | integer | No | Page number (default: 1) |
| `limit` | integer | No | Items per page (default: 20) |

**Example Request**:

```bash
curl -X GET "https://api.example.com/v1/issues?project_id=123&status=open" \
  -H "Authorization: Bearer {token}"
```

### Get Issue by ID

```http
GET /api/v1/issues/{id}
```

**Description**: _Retrieve a specific issue with full details_

### Create Issue

```http
POST /api/v1/issues
```

**Description**: _Create a new issue_

**Request Body**:

```json
{
  "title": "Issue title",
  "description": "Detailed issue description",
  "project_id": 123,
  "priority": "medium",
  "assignee_id": 456,
  "labels": ["bug", "frontend"]
}
```

### Update Issue

```http
PUT /api/v1/issues/{id}
```

**Description**: _Update an existing issue_

### Delete Issue

```http
DELETE /api/v1/issues/{id}
```

**Description**: _Delete an issue_

---

## 👤 User APIs

### Get All Users

```http
GET /api/v1/users
```

**Description**: _Retrieve all users (admin only)_

### Get Current User

```http
GET /api/v1/users/me
```

**Description**: _Retrieve current authenticated user profile_

### Get User by ID

```http
GET /api/v1/users/{id}
```

**Description**: _Retrieve a specific user profile_

### Update User Profile

```http
PUT /api/v1/users/{id}
```

**Description**: _Update user profile information_

### User Authentication

#### Login

```http
POST /api/v1/auth/login
```

**Request Body**:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Register

```http
POST /api/v1/auth/register
```

**Request Body**:

```json
{
  "username": "newuser",
  "email": "user@example.com",
  "password": "password123",
  "full_name": "John Doe"
}
```

#### Refresh Token

```http
POST /api/v1/auth/refresh
```

---

## 🏷️ Label APIs

### Get All Labels

```http
GET /api/v1/labels
```

**Description**: _Retrieve all available labels_

### Create Label

```http
POST /api/v1/labels
```

**Request Body**:

```json
{
  "name": "bug",
  "color": "#ff0000",
  "description": "Something isn't working"
}
```

### Update Label

```http
PUT /api/v1/labels/{id}
```

### Delete Label

```http
DELETE /api/v1/labels/{id}
```

---

## 💬 Comment APIs

### Get Issue Comments

```http
GET /api/v1/issues/{issue_id}/comments
```

**Description**: _Retrieve all comments for a specific issue_

### Create Comment

```http
POST /api/v1/issues/{issue_id}/comments
```

**Request Body**:

```json
{
  "content": "This is a comment on the issue"
}
```

### Update Comment

```http
PUT /api/v1/comments/{id}
```

### Delete Comment

```http
DELETE /api/v1/comments/{id}
```

---

## 👥 Project Member APIs

### Get Project Members

```http
GET /api/v1/projects/{project_id}/members
```

**Description**: _Retrieve all members of a specific project_

### Add Project Member

```http
POST /api/v1/projects/{project_id}/members
```

**Request Body**:

```json
{
  "user_id": 123,
  "role": "developer"
}
```

**Available Roles**:

- `owner` - Full project control
- `admin` - Administrative access
- `developer` - Development access
- `viewer` - Read-only access

### Update Member Role

```http
PUT /api/v1/projects/{project_id}/members/{user_id}
```

### Remove Project Member

```http
DELETE /api/v1/projects/{project_id}/members/{user_id}
```

---

## 🔗 GitHub Integration APIs

### Sync Project with GitHub

```http
POST /api/v1/projects/{project_id}/sync
```

**Description**: _Synchronize project with GitHub repository via MCP_

### Sync Issues with GitHub

```http
POST /api/v1/projects/{project_id}/sync/issues
```

**Description**: _Synchronize project issues with GitHub Issues_

### Get GitHub Integration Status

```http
GET /api/v1/projects/{project_id}/github/status
```

**Description**: _Check GitHub integration and sync status_

---

## 📊 Analytics & Reporting APIs

### Get Project Statistics

```http
GET /api/v1/projects/{project_id}/stats
```

**Description**: _Retrieve project analytics and statistics_

### Get Issue Metrics

```http
GET /api/v1/issues/metrics
```

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project_id` | integer | No | Filter by project |
| `date_from` | string | No | Start date (YYYY-MM-DD) |
| `date_to` | string | No | End date (YYYY-MM-DD) |

---

## 🔧 Utility APIs

### Health Check

```http
GET /api/v1/health
```

**Description**: _Check API health status_

### API Version

```http
GET /api/v1/version
```

**Description**: _Get current API version information_

---

## 📝 Webhooks

### GitHub Webhook Handler

```http
POST /api/v1/webhooks/github
```

**Description**: _Handle GitHub webhook events for real-time synchronization_

**Supported Events**:

- `issues` - Issue created, updated, closed
- `issue_comment` - Comments added to issues
- `repository` - Repository changes
- `label` - Label changes

---

## 🧪 Testing

### Postman Collection

_Link to Postman collection or provide import instructions_

### Sample cURL Commands

```bash
# Complete workflow example
# 1. Login
curl -X POST "https://api.example.com/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password"}'

# 2. Create project
curl -X POST "https://api.example.com/v1/projects" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Project","description":"API test project"}'

# 3. Create issue
curl -X POST "https://api.example.com/v1/issues" \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Issue","project_id":1,"priority":"medium"}'
```

---

## 📚 Additional Resources

- [OpenAPI/Swagger Specification](link-to-swagger-docs)
- [Postman Collection](link-to-postman)
- [API Client Libraries](link-to-sdks)
- [GitHub MCP Integration Guide](03-architecture-technical-documentation)
- [Rate Limiting Policy](rate-limiting-policy)
- [API Changelog](api-changelog)

---

## 🤝 Support

For API support and questions:

- **Documentation Issues**: [GitHub Issues](https://github.com/namnh240795/project-management-via-mcp/issues)
- **API Support**: _Contact information_
- **Developer Community**: _Discord/Slack link_
