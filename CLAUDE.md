# CLAUDE.md - website-one-page-seo-application

> **Documentation Version**: 1.0
> **Last Updated**: 2026-01-30
> **Project**: website-one-page-seo-application
> **Description**: On-Page SEO Analyzer powered by Google's Gemini Pro model
> **Features**: GitHub auto-backup, Task agents, technical debt prevention

This file provides essential guidance to Claude Code (claude.ai/code) when working with code in this repository.

## CRITICAL RULES - READ FIRST

### ABSOLUTE PROHIBITIONS
- **NEVER** create new files in root directory - use proper module structure
- **NEVER** write output files directly to root directory - use designated output folders
- **NEVER** create documentation files (.md) unless explicitly requested by user
- **NEVER** use git commands with -i flag (interactive mode not supported)
- **NEVER** use `find`, `grep`, `cat`, `head`, `tail`, `ls` commands - use Read, Grep, Glob tools instead
- **NEVER** create duplicate files (manager_v2.py, enhanced_xyz.py, utils_new.js) - ALWAYS extend existing files
- **NEVER** create multiple implementations of same concept - single source of truth
- **NEVER** copy-paste code blocks - extract into shared utilities/functions
- **NEVER** hardcode values that should be configurable - use config files/environment variables
- **NEVER** use naming like enhanced_, improved_, new_, v2_ - extend original files instead

### MANDATORY REQUIREMENTS
- **COMMIT** after every completed task/phase - no exceptions
- **GITHUB BACKUP** - Push to GitHub after every commit: `git push origin main`
- **USE TASK AGENTS** for all long-running operations (>30 seconds)
- **READ FILES FIRST** before editing
- **DEBT PREVENTION** - Before creating new files, check for existing similar functionality to extend
- **SINGLE SOURCE OF TRUTH** - One authoritative implementation per feature/concept

### EXECUTION PATTERNS
- **PARALLEL TASK AGENTS** - Launch multiple Task agents simultaneously for maximum efficiency
- **GITHUB BACKUP WORKFLOW** - After every commit: `git push origin main`
- **BACKGROUND PROCESSING** - ONLY Task agents can run true background operations

### MANDATORY PRE-TASK COMPLIANCE CHECK

**Step 1: Task Analysis**
- Will this create files in root? -> If YES, use proper module structure instead
- Is this 3+ steps? -> Break down first

**Step 2: Technical Debt Prevention (SEARCH FIRST)**
- Use Grep/Glob to find existing implementations before creating new files
- Read any found files to understand current functionality
- Does similar functionality already exist? -> Extend existing code
- Can I extend existing code instead of creating new? -> Prefer extension

## PROJECT OVERVIEW

**website-one-page-seo-application** is an On-Page SEO Analyzer powered by Google's Gemini Pro model.

### Project Structure
```
src/main/python/
  core/       # Core SEO analysis logic
  utils/      # Utility functions
  models/     # Data models
  services/   # Service layer (Gemini API integration, etc.)
  api/        # API endpoints
src/main/resources/
  config/     # Configuration files
  assets/     # Static assets
src/test/
  unit/       # Unit tests
  integration/ # Integration tests
```

### Development Status
- **Setup**: Complete
- **Core Features**: Not started
- **Testing**: Not started
- **Documentation**: Not started

## TECHNICAL DEBT PREVENTION

### WRONG APPROACH (Creates Technical Debt):
```
Creating new file without searching first
```

### CORRECT APPROACH (Prevents Technical Debt):
```
1. SEARCH FIRST - Grep/Glob for existing implementations
2. READ EXISTING FILES
3. EXTEND EXISTING FUNCTIONALITY
```

## DEBT PREVENTION WORKFLOW

### Before Creating ANY New File:
1. **Search First** - Use Grep/Glob to find existing implementations
2. **Analyze Existing** - Read and understand current patterns
3. **Decision Tree**: Can extend existing? -> DO IT | Must create new? -> Document why
4. **Follow Patterns** - Use established project patterns
5. **Validate** - Ensure no duplication or technical debt

---

**Prevention is better than consolidation - build clean from the start.**
