# GitHub Copilot Instructions

## Project Overview

This is a **GitHub Wiki repository** for documenting a project management system that integrates with GitHub via MCP (Model Context Protocol). The wiki serves as comprehensive technical documentation for the main project repository.

## Wiki Structure & Conventions

### Flattened File Organization

Documentation uses a flattened structure with numbered prefixes for logical organization:

- `01-introduction.md` - Project overview, purpose, scope, and definitions
- `02-srs-*.md` - Software Requirements Specification (SRS) documents
- `03-architecture-*.md` - Technical architecture and MCP integration details
- `04-infrastructure-*.md` - Installation, configuration, and getting started guides
- `05-*-services.md` - Detailed service documentation (backend, frontend, testing)

### Navigation Files

- `_Sidebar.md` - Wiki navigation menu with emoji icons and categorized links
- `_Footer.md` - Consistent footer with copyright and maintainer information

### Documentation Pattern

Each file follows a consistent naming structure:

- Files use numbered prefixes with descriptive names (e.g., `02-srs-system-features.md`)
- Cross-references use wiki links without `.md` extension: `[Link Text](filename-without-extension)`
- All files are in the root directory for GitHub Wiki compatibility

## Key Architecture Concepts

### MCP Integration Focus

The project **documents** a system that integrates with GitHub via Model Context Protocol (MCP):

- GitHub Issues management and automation
- GitHub Labels and Projects synchronization
- GitHub Repositories management through MCP

**Note**: This is a documentation-only wiki. There is no MCP server implementation in this repository.

### Development State

Many documentation files are in early stages with placeholder content marked by `_Describe..._` sections. This indicates areas where content is planned but not yet implemented.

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
- [📈 Overall Description](02-srs-overall-description)
- [⚙️ Backend Services](05-backend-services)
```

## Working with This Wiki

### File Naming

- Use kebab-case with numbered prefixes: `02-srs-system-features.md`, `04-infrastructure-getting-started.md`
- Root-level files for GitHub Wiki compatibility
- Special files use underscore prefix: `_Sidebar.md`, `_Footer.md`
- **Important**: Use kebab-case consistently (Home.md incorrectly mentions snake_case)

### Content Patterns

- **Placeholder sections**: Use `_Describe..._` format for incomplete content (e.g., `_Describe the purpose of the project._`)
- **Mermaid diagrams**: Complex diagrams use journey maps and flowcharts (see `Home.md` for examples)
- **Badge integration**: Use GitHub shields for repository links and status indicators
- **Centered content**: Use `<div align="center">` for headers and badges
- **Cross-references**: Link to related sections within documents using anchor-style links (e.g., `[Data Architecture](03-architecture-technical-documentation#data-architecture)`)

### Testing Documentation References

E2E test command pattern: `npm run test:e2e` (see `05-testing-e2e.md`)

### GitHub Workflow Integration

This wiki documents a GitHub-centric workflow. When updating:

- Reference GitHub UI elements and terminology
- Assume familiarity with GitHub Issues, Projects, and repository management
- Consider MCP integration patterns for automation

## Development Workflow

### Documentation Status

Most files are in early development with placeholder content (`_Describe..._` sections). This indicates planned structure without implementation details yet.

### Key Development Files

- `_Sidebar.md` - Central navigation with emoji categorization and GitHub repository links
- `_Footer.md` - Consistent footer with copyright and maintainer information
- `Home.md` - Landing page with comprehensive badges, Mermaid journey diagrams, and quick navigation
- `03-architecture-technical-documentation.md` - Core technical architecture (currently mostly placeholders)

### Testing References

E2E testing documented with `npm run test:e2e` command pattern in `05-testing-e2e.md`.

## Common Tasks

- **Adding a new documentation page**: Create file with appropriate numbered prefix, add entry to `_Sidebar.md`, follow existing naming/emoji conventions
- **Updating architecture docs**: Focus on `03-architecture-technical-documentation.md` for MCP integration details
- **Documenting new features**: Add to `02-srs-system-features.md` with GitHub integration context
- **Infrastructure changes**: Update `04-infrastructure-getting-started.md` with installation/configuration steps
- **Updating Home.md**: Main landing page with comprehensive structure including badges, Mermaid diagrams, and quick navigation
- **Managing placeholders**: Replace `_Describe..._` sections with actual content as it becomes available
