# Claude PR Review Setup

This repository uses Claude AI to automatically review pull requests and provide feedback.

## Workflows

Two GitHub Actions workflows are configured for PR reviews:

### 1. `pr-review.yml` - General PR Review
- Triggers on PR open, synchronize, and reopen
- Analyzes the entire PR diff
- Posts a single comprehensive review comment
- Provides feedback on code quality, bugs, performance, and best practices

### 2. `pr-review-inline.yml` - Inline Comments
- Triggers on PR open, synchronize, and reopen
- Reviews each changed file individually
- Posts inline comments on specific lines with issues
- Falls back to a summary comment if inline comments fail

## Setup Instructions

### 1. Get an Anthropic API Key

1. Go to [https://console.anthropic.com/](https://console.anthropic.com/)
2. Sign up or log in
3. Navigate to API Keys
4. Create a new API key
5. Copy the key (it starts with `sk-ant-`)

### 2. Add API Key to GitHub Secrets

1. Go to your repository on GitHub
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Name: `ANTHROPIC_API_KEY`
5. Value: Paste your Anthropic API key
6. Click **Add secret**

### 3. Configure Workflow Permissions

The workflows are already configured with the necessary permissions:
```yaml
permissions:
  contents: read
  pull-requests: write
```

If you have repository-level permissions restrictions, ensure that:
1. Go to **Settings** → **Actions** → **General**
2. Under "Workflow permissions", ensure either:
   - "Read and write permissions" is selected, OR
   - "Read repository contents and packages permissions" is selected with "Allow GitHub Actions to create and approve pull requests" checked

## Usage

Once set up, the workflows will automatically run on every pull request. You can:

### Trigger Manually
1. Go to **Actions** tab
2. Select the workflow
3. Click **Run workflow**
4. Select the branch with your PR

### Disable a Workflow
To disable one of the workflows temporarily:
1. Go to **.github/workflows/**
2. Rename the workflow file (e.g., `pr-review.yml.disabled`)
   OR
3. Go to **Actions** → Select workflow → **···** → **Disable workflow**

## Customization

### Change the Claude Model
Edit the workflow file and modify the `model` parameter:
```yaml
"model": "claude-sonnet-4-5-20250929"
```

Available models:
- `claude-sonnet-4-5-20250929` - Most capable (recommended)
- `claude-sonnet-3-5-20241022` - Balanced performance
- `claude-haiku-3-5-20241022` - Faster, more economical

### Adjust Review Focus
Edit the prompt in the workflow file to customize what Claude focuses on:
```yaml
PROMPT="Please review this pull request and provide constructive feedback.

Focus on:
1. Your custom focus area
2. Another area
..."
```

### Change When Workflows Run
Modify the trigger conditions:
```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
    # Add more conditions:
    branches: [main, develop]  # Only for specific branches
    paths:                      # Only for specific files
      - 'app/**'
      - 'src/**'
```

## Cost Considerations

- Each PR review costs approximately $0.015-0.10 USD depending on PR size
- The Sonnet model is recommended for best quality
- Consider using branch filters to only review PRs to main branches
- Monitor your Anthropic usage at [https://console.anthropic.com/](https://console.anthropic.com/)

## Troubleshooting

### Workflow doesn't run
- Check that the workflow file is in `.github/workflows/`
- Verify the ANTHROPIC_API_KEY secret is set correctly
- Check workflow permissions in repository settings

### API errors
- Verify your API key is valid and not expired
- Check you have sufficient credits in your Anthropic account
- Review workflow logs in the Actions tab

### Comments not posting
- Verify the repository has "Read and write permissions" for workflows
- Check that the PR is not from a forked repository (secrets aren't available to fork PRs by default)
- Review the workflow logs for specific error messages

### For forked repositories
For security reasons, GitHub doesn't expose secrets to workflows triggered by forked PRs. To enable reviews on fork PRs:
1. Use `pull_request_target` instead of `pull_request` (be careful - this has security implications)
2. Or manually trigger the workflow after reviewing the fork's code

## Security Notes

- The ANTHROPIC_API_KEY is stored as a GitHub secret and not exposed in logs
- The workflow only has read access to repository contents
- Review comments are posted using the GitHub Actions bot account
- For fork PRs, consider using `pull_request_target` carefully or require maintainer review first
