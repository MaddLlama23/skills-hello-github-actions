# Copilot Instructions for Hello GitHub Actions

## Repository Overview

This is a **GitHub Skills learning exercise** that teaches GitHub Actions through progressive, hands-on steps. The repository uses an automated exercise framework from `skills/exercise-toolkit` to guide learners through creating their first GitHub Actions workflow.

## Architecture & Workflow System

### Step-Based Learning Flow
- **Entry Point**: `0-start-exercise.yml` creates an issue and enables the first step
- **Progressive Steps**: Workflows `1-step.yml` through `5-step.yml` check student work and unlock next steps
- **Validation**: Each step validates specific YAML content using `skills/action-keyphrase-checker`
- **Auto-progression**: Successful steps disable themselves and enable the next workflow

### Key Integration Points
- **Exercise Toolkit**: All workflows use `skills/exercise-toolkit/.github/workflows/` reusable workflows
- **Issue Management**: Progress tracked through GitHub issues with automated comments
- **Branch Strategy**: Students work on `welcome-workflow` branch, merge to `main` to complete

## Critical Workflow Patterns

### Validation Pattern (seen in all step workflows)
```yaml
- name: Check for specific content
  id: check-something
  continue-on-error: true
  uses: skills/action-keyphrase-checker@v1
  with:
    text-file: .github/workflows/welcome.yml
    keyphrase: "expected-content"
```

### Step Management Pattern
```yaml
- name: Disable current workflow and enable next one
  run: |
    gh workflow disable "${{github.workflow}}"
    gh workflow enable "Step X"
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Required Permissions
All step workflows need:
```yaml
permissions:
  contents: write    # For checkout and file access
  actions: write     # For workflow enable/disable
  issues: write      # For commenting on exercise issue
```

## Development Conventions

### File Structure Standards
- **Step Content**: `.github/steps/X-step.md` contains instructions for each step
- **Workflow Naming**: Follow pattern `X-step.yml` where X is the step number
- **Environment Variables**: Use `STEP_X_FILE` to reference instruction files

### Validation Requirements
When adding new validation steps:
1. Use `continue-on-error: true` for all validation steps
2. Check `steps.*.outcome` for overall pass/fail status
3. Build results table using `skills/action-text-variables@v2`
4. Update issue comments with validation results

### Student Workflow Expectations
The student creates `welcome.yml` with these progressive requirements:
- **Step 1**: Basic structure (name, on, permissions)
- **Step 2**: Jobs section with ubuntu-latest runner
- **Step 3**: Steps with actions (checkout, comment creation)
- **Step 4**: Complete workflow functionality
- **Step 5**: Pull request completion

## External Dependencies

### Skills Organization Actions
- `skills/exercise-toolkit`: Core exercise management workflows
- `skills/action-keyphrase-checker`: Content validation
- `skills/action-text-variables`: Template processing

### GitHub CLI Usage
Extensively uses `gh` CLI for:
- Issue comment management
- Workflow enable/disable operations
- Requires `GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}`

## Debugging Tips

### Common Issues
- **Workflow not triggering**: Check branch names and path filters match exactly
- **Validation failing**: Ensure YAML indentation and content match expected keyphrases
- **Permission errors**: Verify all three permission types are granted

### Monitoring Progress
- Check workflow run logs for validation step outcomes
- Review issue comments for student-facing feedback
- Monitor workflow enable/disable operations in Actions tab