# Data Models & Database Architecture

## Overview

This document provides comprehensive documentation of the data architecture for the Project Management via MCP system. It includes entity relationship diagrams, detailed entity specifications, database schema information, and data management strategies.

## Entity Relationship Diagram

The following ERD shows the core data structure and relationships for the project management system:

```mermaid
erDiagram
    %% 🎨 Colorized ERD for Project Management System
    %% Core entities with proper Mermaid syntax

    PROJECT {
        int id PK
        string name
        text description
        datetime created_at
        datetime updated_at
        int owner_id FK
    }

    ISSUE {
        int id PK
        string title
        text description
        string status
        string priority
        int project_id FK
        int assignee_id FK
        datetime created_at
        datetime updated_at
    }

    USER {
        int id PK
        string username
        string email
        string full_name
        datetime created_at
    }

    LABEL {
        int id PK
        string name
        string color
        text description
    }

    COMMENT {
        int id PK
        text content
        int issue_id FK
        int author_id FK
        datetime created_at
        datetime updated_at
    }

    PROJECT_MEMBER {
        int id PK
        int project_id FK
        int user_id FK
        string role
        datetime joined_at
    }

    %% 🔗 Relationships with colorful descriptive labels
    PROJECT ||--o{ ISSUE : "📦 contains"
    PROJECT ||--o{ PROJECT_MEMBER : "👥 has members"
    USER ||--o{ PROJECT : "👑 owns"
    USER ||--o{ ISSUE : "🎯 assigned to"
    USER ||--o{ COMMENT : "✍️ authors"
    USER ||--o{ PROJECT_MEMBER : "🤝 participates in"
    ISSUE ||--o{ COMMENT : "💭 has comments"
    ISSUE }o--o{ LABEL : "🏷️ tagged with"

    %% 🎨 Entity styling with distinct colors
    classDef projectClass fill:#E3F2FD,stroke:#1976D2,stroke-width:3px,color:#1976D2
    classDef issueClass fill:#FFEBEE,stroke:#C62828,stroke-width:3px,color:#C62828
    classDef userClass fill:#E8F5E8,stroke:#388E3C,stroke-width:3px,color:#388E3C
    classDef labelClass fill:#FFF3E0,stroke:#F57C00,stroke-width:3px,color:#F57C00
    classDef commentClass fill:#F3E5F5,stroke:#7B1FA2,stroke-width:3px,color:#7B1FA2
    classDef memberClass fill:#ECEFF1,stroke:#455A64,stroke-width:3px,color:#455A64

    %% 🎯 Apply styling to entities
    class PROJECT projectClass
    class ISSUE issueClass
    class USER userClass
    class LABEL labelClass
    class COMMENT commentClass
    class PROJECT_MEMBER memberClass
```

---

## Core Entities

### Project

**Purpose**: Represents a project or repository being managed through the system.

**Attributes**:

- `id` (Primary Key): Unique identifier for the project
- `name`: Human-readable project name
- `description`: Detailed project description
- `created_at`: Timestamp when project was created
- `updated_at`: Timestamp of last project modification
- `owner_id` (Foreign Key): References the user who owns this project

**Key Relationships**:

- **Owned by Users**: Each project has exactly one owner (User)
- **Contains Issues**: A project can have zero or many issues
- **Has Members**: A project can have multiple members with different roles

**GitHub Integration**:

- Syncs with GitHub repositories via MCP
- Repository metadata is synchronized bidirectionally
- Project creation can trigger GitHub repository creation

**Business Rules**:

- Project names must be unique within an organization
- Only project owners can delete projects
- Archived projects become read-only

---

### Issue

**Purpose**: Represents tasks, bugs, feature requests, or any work items within a project.

**Attributes**:

- `id` (Primary Key): Unique identifier for the issue
- `title`: Short, descriptive issue title
- `description`: Detailed issue description (supports Markdown)
- `status`: Current issue status (open, in_progress, closed, etc.)
- `priority`: Issue priority level (low, medium, high, urgent)
- `project_id` (Foreign Key): References the parent project
- `assignee_id` (Foreign Key): References the assigned user (nullable)
- `created_at`: Timestamp when issue was created
- `updated_at`: Timestamp of last issue modification

**Key Relationships**:

- **Belongs to Project**: Each issue belongs to exactly one project
- **Assigned to User**: An issue can be assigned to zero or one user
- **Has Comments**: An issue can have zero or many comments
- **Tagged with Labels**: An issue can have zero or many labels

**GitHub Integration**:

- Syncs with GitHub Issues via MCP
- Status changes are synchronized bidirectionally
- GitHub issue numbers are preserved

**Business Rules**:

- Issue titles are required and must be non-empty
- Status transitions follow defined workflows
- Only project members can modify issues
- Closed issues can be reopened

---

### User

**Purpose**: Represents system users who can own projects, be assigned issues, and participate in project activities.

**Attributes**:

- `id` (Primary Key): Unique identifier for the user
- `username`: Unique username for the system
- `email`: User's email address (unique)
- `full_name`: User's display name
- `created_at`: Timestamp when user account was created

**Key Relationships**:

- **Owns Projects**: A user can own zero or many projects
- **Assigned Issues**: A user can be assigned to zero or many issues
- **Authors Comments**: A user can author zero or many comments
- **Project Member**: A user can be a member of zero or many projects

**GitHub Integration**:

- Linked to GitHub user accounts
- Profile information synchronized with GitHub
- Authentication via GitHub OAuth

**Business Rules**:

- Usernames and emails must be unique system-wide
- Users cannot be deleted if they own active projects
- User profiles sync with GitHub when available

---

### Label

**Purpose**: Provides categorization and tagging system for issues to enable organization and filtering.

**Attributes**:

- `id` (Primary Key): Unique identifier for the label
- `name`: Label name (e.g., "bug", "feature", "urgent")
- `color`: Hex color code for visual representation
- `description`: Optional detailed description of the label's purpose

**Key Relationships**:

- **Applied to Issues**: A label can be applied to zero or many issues
- **Used in Projects**: Labels can be project-specific or global

**GitHub Integration**:

- Syncs with GitHub Labels via MCP
- Color schemes are synchronized
- Label creation/deletion is bidirectional

**Business Rules**:

- Label names must be unique within their scope
- Default system labels cannot be deleted
- Color codes must be valid hex values

---

### Comment

**Purpose**: Enables user comments and discussions on issues for collaboration and communication.

**Attributes**:

- `id` (Primary Key): Unique identifier for the comment
- `content`: Comment text content (supports Markdown)
- `issue_id` (Foreign Key): References the parent issue
- `author_id` (Foreign Key): References the comment author
- `created_at`: Timestamp when comment was created
- `updated_at`: Timestamp of last comment modification

**Key Relationships**:

- **Belongs to Issue**: Each comment belongs to exactly one issue
- **Authored by User**: Each comment has exactly one author

**GitHub Integration**:

- Syncs with GitHub Issue comments via MCP
- Markdown formatting is preserved
- Edit history is maintained when possible

**Business Rules**:

- Comments cannot be empty
- Only comment authors and project admins can edit comments
- Deleted comments are soft-deleted and preserved for audit

---

### Project Member

**Purpose**: Manages user roles and permissions within projects, defining what actions users can perform.

**Attributes**:

- `id` (Primary Key): Unique identifier for the membership
- `project_id` (Foreign Key): References the project
- `user_id` (Foreign Key): References the user
- `role`: User's role in the project (owner, admin, developer, viewer)
- `joined_at`: Timestamp when user joined the project

**Key Relationships**:

- **Links Users to Projects**: Many-to-many relationship between users and projects
- **Defines Permissions**: Role determines user capabilities within the project

**GitHub Integration**:

- Syncs with GitHub repository collaborators
- Permission levels mapped to GitHub access levels
- Invitation system integrated with GitHub

**Available Roles**:

- **Owner**: Full project control, can delete project
- **Admin**: Administrative access, can manage members
- **Developer**: Development access, can create/modify issues
- **Viewer**: Read-only access to project content

**Business Rules**:

- Each project must have at least one owner
- Users cannot have duplicate memberships in the same project
- Role changes require appropriate permissions

---

## Database Schema Details

### Indexes

**Performance-Critical Indexes**:

```sql
-- Project lookups
CREATE INDEX idx_projects_owner_id ON projects(owner_id);
CREATE INDEX idx_projects_created_at ON projects(created_at DESC);

-- Issue queries
CREATE INDEX idx_issues_project_id ON issues(project_id);
CREATE INDEX idx_issues_assignee_id ON issues(assignee_id);
CREATE INDEX idx_issues_status ON issues(status);
CREATE INDEX idx_issues_priority ON issues(priority);
CREATE COMPOSITE INDEX idx_issues_project_status ON issues(project_id, status);

-- Comment threading
CREATE INDEX idx_comments_issue_id ON comments(issue_id);
CREATE INDEX idx_comments_author_id ON comments(author_id);

-- User lookups
CREATE UNIQUE INDEX idx_users_username ON users(username);
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- Project membership
CREATE INDEX idx_project_members_project_id ON project_members(project_id);
CREATE INDEX idx_project_members_user_id ON project_members(user_id);
CREATE UNIQUE INDEX idx_project_members_unique ON project_members(project_id, user_id);
```

### Constraints

**Foreign Key Constraints**:

```sql
-- Project relationships
ALTER TABLE projects ADD CONSTRAINT fk_projects_owner
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE RESTRICT;

-- Issue relationships
ALTER TABLE issues ADD CONSTRAINT fk_issues_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
ALTER TABLE issues ADD CONSTRAINT fk_issues_assignee
    FOREIGN KEY (assignee_id) REFERENCES users(id) ON DELETE SET NULL;

-- Comment relationships
ALTER TABLE comments ADD CONSTRAINT fk_comments_issue
    FOREIGN KEY (issue_id) REFERENCES issues(id) ON DELETE CASCADE;
ALTER TABLE comments ADD CONSTRAINT fk_comments_author
    FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE RESTRICT;

-- Project member relationships
ALTER TABLE project_members ADD CONSTRAINT fk_project_members_project
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
ALTER TABLE project_members ADD CONSTRAINT fk_project_members_user
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
```

**Check Constraints**:

```sql
-- Validate issue status values
ALTER TABLE issues ADD CONSTRAINT chk_issues_status
    CHECK (status IN ('open', 'in_progress', 'closed', 'on_hold'));

-- Validate issue priority values
ALTER TABLE issues ADD CONSTRAINT chk_issues_priority
    CHECK (priority IN ('low', 'medium', 'high', 'urgent'));

-- Validate project member roles
ALTER TABLE project_members ADD CONSTRAINT chk_project_members_role
    CHECK (role IN ('owner', 'admin', 'developer', 'viewer'));

-- Validate label colors (hex format)
ALTER TABLE labels ADD CONSTRAINT chk_labels_color
    CHECK (color ~ '^#[0-9A-Fa-f]{6}$');
```

---

## Data Migration Strategy

### Version Control

**Schema Versioning**:

- All schema changes are versioned and tracked
- Migration scripts are idempotent and reversible
- Database version is stored in metadata table

**Migration Process**:

1. Create migration script with up/down operations
2. Test migration on development environment
3. Backup production database
4. Apply migration with rollback capability
5. Verify data integrity post-migration

### GitHub Synchronization

**Initial Sync Strategy**:

- Bulk import existing GitHub data
- Establish baseline for incremental updates
- Handle conflicts with local modifications

**Ongoing Sync Process**:

- Webhook-driven real-time updates
- Periodic full reconciliation jobs
- Conflict resolution with user preferences

---

## Data Integrity & Validation

### Business Logic Validation

**Project-Level Rules**:

- Project names must be unique within organization
- Archived projects become read-only
- Project deletion requires owner permissions

**Issue-Level Rules**:

- Issue status transitions follow defined workflows
- Priority changes are logged for audit
- Assignees must be project members

**User-Level Rules**:

- Email addresses must be valid and unique
- Username format follows system conventions
- User deletion is soft-delete with anonymization

### Data Quality Measures

**Automated Checks**:

- Orphaned record detection and cleanup
- Referential integrity validation
- Data format consistency verification

**Monitoring & Alerts**:

- Database performance metrics
- Data synchronization status
- Integrity constraint violations

---

## Performance Considerations

### Query Optimization

**Common Query Patterns**:

- Project dashboard: Issues by status and priority
- User workload: Assigned issues across projects
- Activity feeds: Recent comments and updates
- Search functionality: Full-text search across entities

**Caching Strategy**:

- Redis for frequently accessed project data
- Application-level caching for user sessions
- CDN caching for static content

### Scaling Considerations

**Horizontal Scaling**:

- Read replicas for query distribution
- Sharding strategy for large datasets
- Connection pooling and load balancing

**Data Archival**:

- Automated archival of old projects
- Soft-delete with cleanup policies
- Historical data preservation strategies

---

## Integration Points

### GitHub MCP Integration

**Data Synchronization**:

- Bidirectional sync with GitHub repositories
- Real-time webhook processing
- Conflict resolution strategies

**Mapping Strategy**:

- GitHub repositories ↔ Projects
- GitHub issues ↔ Issues
- GitHub labels ↔ Labels
- GitHub users ↔ Users

### API Data Models

For detailed API request/response formats, see [API Specification](05-api-specification).

**Serialization Patterns**:

- JSON API format for REST endpoints
- GraphQL schema for flexible queries
- Pagination for large result sets

---

## Security & Privacy

### Data Protection

**Sensitive Data Handling**:

- User email encryption at rest
- PII anonymization for deleted users
- Audit logging for data access

**Access Control**:

- Role-based permissions (RBAC)
- Project-level access controls
- API rate limiting by user/role

### Compliance

**Data Retention**:

- Configurable retention policies
- GDPR compliance for user data
- Right to be forgotten implementation

**Audit Requirements**:

- Change tracking for all entities
- User action logging
- Data export capabilities

---

## Troubleshooting & Maintenance

### Common Issues

**Data Consistency**:

- GitHub sync conflicts and resolution
- Orphaned records cleanup procedures
- Referential integrity repair scripts

**Performance Issues**:

- Slow query identification and optimization
- Index maintenance and statistics updates
- Connection pool tuning

### Monitoring & Diagnostics

**Key Metrics**:

- Database connection pool usage
- Query performance statistics
- GitHub sync success rates
- Data integrity check results

**Alerting Thresholds**:

- Failed sync operations
- Database performance degradation
- Constraint violation errors
- Unusual data access patterns

---

## Related Documentation

- [Technical Architecture](03-architecture-technical-documentation) - System architecture overview
- [API Specification](05-api-specification) - Detailed API documentation
- [Backend Services](05-backend-services) - Implementation details
