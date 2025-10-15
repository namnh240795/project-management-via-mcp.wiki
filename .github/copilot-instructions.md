# GitHub Copilot Instructions

## Project Overview

This is a **GitHub Wiki repository** for documenting a project management system that integrates with GitHub via MCP (Model Context Protocol). The wiki serves as comprehensive technical documentation for the main project repository.

## Wiki Structure & Conventions

### Numbered Section Organization

Documentation is organized in numbered folders representing logical phases:

- `01-introduction/` - Project overview, purpose, scope, and definitions
- `02-srs/` - Software Requirements Specification (SRS) documents
- `03-architecture/` - Technical architecture and MCP integration details
- `04-infrastructure/` - Installation, configuration, and getting started guides
- `05-projects-structure/` - Detailed service documentation (backend, frontend, testing)

### Navigation Files

- `_Sidebar.md` - Wiki navigation menu with emoji icons and categorized links
- `_Footer.md` - Consistent footer with copyright and maintainer information

### Documentation Pattern

Each section follows a consistent structure:

- Section folder contains `README.md` as index
- Individual topic files use lowercase snake_case names (e.g., `system_features.md`)
- Cross-references use relative wiki links: `[Link Text](path/to/Page)` without `.md`

## Key Architecture Concepts

### MCP Integration Focus

The project **documents** a system that integrates with GitHub via Model Context Protocol (MCP):

- GitHub Issues management and automation
- GitHub Labels and Projects synchronization
- GitHub Repositories management through MCP

**Note**: This is a documentation-only wiki. There is no MCP server implementation in this repository.

### Service Architecture

The system follows a service-oriented architecture:

- **Backend Services**: API endpoints, data models, service layer
- **Frontend Services**: UI components, state management, routing
- **E2E Testing**: End-to-end test scenarios covering authentication and core workflows

## Documentation Guidelines

### When Creating/Updating Pages

1. **Maintain numbered section structure** - Don't change folder numbering
2. **Use emoji prefixes** in sidebar links for visual categorization
3. **Keep placeholder sections** (`_Describe...._`) until content is ready
4. **Add entries to `_Sidebar.md`** when creating new pages
5. **Use wiki-style links** without file extensions: `[Page](folder/Page)` not `[Page](folder/Page.md)`

### Content Style

- Use italicized placeholders: `_Describe the feature._` for incomplete sections
- Include code blocks with proper language tags (`bash, `markdown)
- Structure with clear heading hierarchy (##, ###)
- Reference GitHub features explicitly (Issues, Projects, Labels, Repositories)

### Cross-Referencing

Follow the established patterns in `_Sidebar.md`:

```markdown
- [📈 Overall Description](02-srs/overall_description)
- [⚙️ Backend Services](05-projects-structure/backend/backend_services)
```

## Working with This Wiki

### File Naming

- Use lowercase with snake_case: `system_features.md`, `getting_started.md`
- Section READMEs stay as `README.md`
- Special files use underscore prefix: `_Sidebar.md`, `_Footer.md`

### Testing Documentation References

E2E test command pattern: `npm run test:e2e` (see `05-projects-structure/testing/e2e_testing.md`)

### GitHub Workflow Integration

This wiki documents a GitHub-centric workflow. When updating:

- Reference GitHub UI elements and terminology
- Assume familiarity with GitHub Issues, Projects, and repository management
- Consider MCP integration patterns for automation

## Common Tasks

- **Adding a new documentation page**: Create file in appropriate numbered folder, add entry to `_Sidebar.md`, follow existing naming/emoji conventions
- **Updating architecture docs**: Focus on `03-architecture/technical_documentation.md` for MCP integration details
- **Documenting new features**: Add to `02-srs/system_features.md` with GitHub integration context
- **Infrastructure changes**: Update `04-infrastructure/getting_started.md` with installation/configuration steps
