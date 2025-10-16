# GitHub Copilot Custom Instructions for repo-topic-crawler

## Project Overview
This is a GitHub Action that crawls repositories within an organization to find those tagged with a specific topic, then extracts and analyzes YAML data from designated files in matching repositories. The collected data is aggregated into a JSON artifact.

## Technology Stack
- **Runtime**: Node.js 16
- **Key Dependencies**:
  - `@actions/core` - GitHub Actions toolkit for inputs/outputs
  - `@actions/artifact` - Uploading workflow artifacts
  - `@octokit/rest` - GitHub REST API client
  - `@octokit/plugin-retry` & `@octokit/plugin-throttling` - API resilience
  - `js-yaml` - YAML parsing
  - `fs` - File system operations

## Code Style & Conventions
- Use async/await for asynchronous operations
- Prefer const over let; avoid var
- Use ES6+ features (destructuring, arrow functions, template literals)
- Follow existing error handling patterns with try/catch blocks
- Use GitHub Actions core methods for logging: `core.info()`, `core.debug()`, `core.error()`, `core.setFailed()`

## Architecture Patterns
- **Octokit Configuration**: Always configure retry and throttling plugins for API resilience
- **Pagination**: Use `client.paginate()` for fetching all organization repositories
- **Error Handling**: Catch errors during file retrieval but continue processing other repos; track failures
- **Data Structure**: Maintain the existing JSON output format with topic and repos array structure

## GitHub Actions Specifics
- **Inputs**: Use `core.getInput()` with `{required: true, trimWhitespace: true}`
- **Artifacts**: Upload results using `artifactClient.uploadArtifact()` with 90-day retention
- **Main Entry**: The compiled output must be in `dist/index.js` (use `npm run build` after changes)

## Testing & Build
- Build command: `npm run build` - compiles with `@vercel/ncc` to create bundled `dist/index.js`
- Always rebuild after making changes to `index.js`
- Test data structure matches the schema shown in README.md examples

## Common Tasks
- When modifying API calls, ensure retry/throttling configuration is preserved
- When changing data extraction, validate against the expected YAML structure (`.models` array)
- When updating dependencies, test API rate limiting behavior
- When adding features, maintain backwards compatibility with existing action.yml inputs

## Domain Knowledge
- This action is designed for organizations cataloging resources (like ML models) across multiple repositories
- The YAML file structure expects a `models` array at the root level
- Repository topics are used as filtering criteria for discovery
- Base64 decoding is required for GitHub API file content responses
