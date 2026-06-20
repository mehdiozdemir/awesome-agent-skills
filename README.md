# 🧠 Awesome Agent Skills

> A curated collection of high-quality, production-ready skills for AI coding agents.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-11-green.svg)](#-skills-catalog)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Empower your AI coding assistant with a comprehensive set of skills that cover every aspect of software development — from code review to API design, from security scanning to performance optimization.


## 🚀 Quick Start

### Installation

Clone the repository into your AI agent's skills directory:

```bash
git clone https://github.com/yourusername/awesome-agent-skills.git ~/.gemini/antigravity/skills/
```

Or copy individual skills:

```bash
cp -r skills/code-review ~/.gemini/antigravity/skills/
cp -r skills/security-scanner ~/.gemini/antigravity/skills/
```

### Basic Usage

Once installed, your AI agent will automatically recognize and use these skills based on context. You can also explicitly request them:

```
Review this code for security vulnerabilities using the security-scanner skill.
```

```
Generate unit tests for this user service using the test-generator skill.
```

## 📚 Skills Catalog

| Skill | Description | Use Cases |
|-------|-------------|-----------|
| [**Code Reviewer**](skills/code-review/SKILL.md) | Comprehensive code review for bugs, security, performance, and best practices | Pull request reviews, code audits, quality checks |
| [**API Designer**](skills/api-designer/SKILL.md) | Design REST, GraphQL, and gRPC APIs following industry standards | API creation, OpenAPI specs, endpoint review |
| [**Security Scanner**](skills/security-scanner/SKILL.md) | Identify OWASP Top 10 vulnerabilities and security misconfigurations | Security audits, penetration testing, compliance |
| [**Test Generator**](skills/test-generator/SKILL.md) | Create comprehensive unit, integration, and E2E test suites | Test coverage, TDD, regression testing |
| [**Documentation Generator**](skills/documentation-generator/SKILL.md) | Generate README files, API docs, and code documentation | Project docs, API references, onboarding guides |
| [**Git Commit Helper**](skills/git-commit-helper/SKILL.md) | Professional commit messages following Conventional Commits | Git workflows, changelog generation, versioning |
| [**Refactoring Assistant**](skills/refactoring-assistant/SKILL.md) | Apply SOLID principles and eliminate code smells | Legacy code cleanup, technical debt reduction |
| [**Database Helper**](skills/database-helper/SKILL.md) | Schema design, query optimization, and migrations | Database design, performance tuning, ORMs |
| [**Performance Optimizer**](skills/performance-optimizer/SKILL.md) | Identify and resolve performance bottlenecks | Profiling, caching strategies, algorithm optimization |
| [**Prompt Enhancer**](skills/prompt-enhancer/SKILL.md) | Transform vague prompts into effective AI instructions | Better AI interactions, prompt engineering |
| [**Ax Workflow Reconstructor**](skills/ax-workflow-reconstructor/SKILL.md) | Reconstruct how shipped coding-agent work happened from local ax sessions, commits, tool calls, skills, and subagent activity | Post-merge retrospectives, incident writeups, workflow audits |


## ⚙️ Configuration

Skills follow a standard YAML frontmatter format:

```yaml
---
name: skill-name
description: Brief description of what the skill does and when to use it.
---

# Skill Title

Detailed skill instructions, templates, and examples...
```

### Skill File Structure

Each `SKILL.md` file contains:
1. **YAML Frontmatter**: Name and description for auto-detection
2. **Core Principles**: Foundational guidelines and standards
3. **Process Steps**: Systematic approach to follow
4. **Templates**: Ready-to-use formats and patterns
5. **Examples**: Real-world code samples
6. **Checklists**: Quality validation items

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository** and create your feature branch
2. **Follow the skill format**: Use YAML frontmatter and structured markdown
3. **Include examples**: Provide real-world, tested code samples
4. **Add checklists**: Help users validate their work
5. **Test thoroughly**: Ensure examples work as documented

```bash
git checkout -b feature/new-skill
git commit -m 'feat(skills): add new-skill for specific-purpose'
git push origin feature/new-skill
```

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
