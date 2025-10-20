# GitHub Copilot Custom Instructions

## Project Overview
This is a Node.js GitHub Action that crawls repositories within an organization based on topics and collects data from specific files. The project uses the Octokit REST API, GitHub Actions toolkit, and YAML parsing.

---

## Coding Standards

### JavaScript/Node.js Style Conventions

#### General Style
- Use `const` for variables that won't be reassigned; use `let` for variables that will change
- Use camelCase for variable and function names (e.g., `adminToken`, `newClient`)
- Use descriptive names that clearly indicate purpose (e.g., `collectedRepos`, `crawledObj`)
- Prefer arrow functions for callbacks and inline functions
- Use async/await for asynchronous operations; avoid callback-style or raw promises

#### Code Formatting
- Use 4 spaces for indentation (not tabs)
- Place opening braces on the same line as the statement
- Use single quotes for strings unless interpolation or special characters require double quotes
- No semicolons required (ASI - Automatic Semicolon Insertion is acceptable in this codebase)
- Keep line length reasonable (prefer under 120 characters)

#### Example:
```javascript
const client = await newClient(adminToken)
const repos = _repos.filter(repo => repo.topics.includes(repoTopic))
```

### File Organization

#### Module Structure
- Place all requires at the top of the file
- Group requires by type: external dependencies first, then internal modules
- Export functions that need to be tested or reused
- Keep the main execution logic in a `main()` function
- Use `.catch()` on the main function to handle top-level errors

#### Example:
```javascript
// External dependencies
const core = require('@actions/core')
const artifact = require('@actions/artifact')
const fs = require('fs')

// Internal modules (if any)
const { helper } = require('./lib/helper')

// Function definitions
async function newClient(token) { ... }
async function main() { ... }

// Execution
main().catch(e => {
    core.setFailed(e.message)
})
```

### Naming Conventions

#### Functions
- Use descriptive verb-based names (e.g., `newClient`, `crawlRepositories`, `uploadArtifact`)
- Prefix async functions with verbs that indicate async behavior when helpful (e.g., `fetchData`, `processRepos`)
- Keep function names concise but clear

#### Variables
- Use descriptive nouns or noun phrases
- Use plural names for arrays/collections (e.g., `repos`, `collectedRepos`)
- Use singular names for objects/primitives (e.g., `repo`, `repoFile`)
- Prefix boolean variables with `is`, `has`, `should` when it improves clarity
- Use `_` prefix for intermediate/temporary values (e.g., `_repos` before filtering)

#### Constants
- Use descriptive camelCase names for input constants
- Use SCREAMING_SNAKE_CASE for true global constants (e.g., `MAX_RETRIES`, `DEFAULT_TIMEOUT`)

### Error Handling

#### Best Practices
- Use try/catch blocks for operations that may fail
- Always provide context in error messages
- Use GitHub Actions core methods for logging:
  - `core.info()` for informational messages
  - `core.debug()` for debug messages
  - `core.error()` for error messages
  - `core.warning()` for warnings
  - `core.setFailed()` to mark the action as failed
- Continue processing when possible; accumulate failures and report at the end
- Include relevant identifiers in error messages (repo name, file path, etc.)

#### Example:
```javascript
try {
    const {data: response} = await client.request('GET /repos/{owner}/{repo}/contents/{path}', {
        owner: repo.owner.login,
        repo: repo.name,
        path: repoFile
    })
    core.info(`Found ${repoFile} in repository ${repo.name}`)
} catch (e) {
    failed = true
    core.error(`Failed to fetch ${repoFile} from ${repo.name}: ${e.message}`)
}
```

### Async/Await Best Practices

- Always use `async/await` for asynchronous operations
- Use `await` with `Promise.all()` for parallel operations when possible
- Avoid blocking loops; consider batching or parallelization for multiple async calls
- Handle errors with try/catch at appropriate levels
- Always await async functions; don't let promises float

#### Example:
```javascript
// Good: Parallel processing
const results = await Promise.all(
    repos.map(async repo => await processRepo(repo))
)

// Avoid: Sequential when parallel is possible
for (const repo of repos) {
    await processRepo(repo) // This is fine when order matters or rate limiting is needed
}
```

### Documentation and Comments

#### When to Comment
- Add comments for complex business logic or non-obvious implementations
- Document function purpose, parameters, and return values for exported functions
- Explain "why" not "what" - the code should be self-documenting for what it does
- Add TODO/FIXME comments for known issues or future improvements

#### JSDoc for Exported Functions
```javascript
/**
 * Creates a new Octokit client with retry and throttling plugins
 * @param {string} token - GitHub personal access token
 * @returns {Promise<Octokit>} Configured Octokit client instance
 */
async function newClient(token) {
    return new _Octokit({
        auth: token,
        retries: 10,
        // ... configuration
    })
}
```

#### Inline Comments
```javascript
// Filter repositories that have the specified topic
const repos = _repos.filter(repo => repo.topics.includes(repoTopic))

// Parse YAML content from base64-encoded response
const models = yaml.load(Buffer.from(response.content, 'base64').toString()).models
```

---

## Testing Framework

### Framework: Jest

This project uses **Jest** as the testing framework.

#### Installation
```bash
npm install --save-dev jest
```

#### Configuration (package.json)
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "testEnvironment": "node",
    "coverageDirectory": "coverage",
    "collectCoverageFrom": [
      "*.js",
      "!dist/**",
      "!node_modules/**",
      "!coverage/**"
    ],
    "coverageThreshold": {
      "global": {
        "branches": 70,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

### Test File Organization

#### File Naming
- Test files should be named `<source-file>.test.js`
- Place test files in the `tests/` directory
- Mirror the source structure: `index.js` → `tests/index.test.js`

#### Directory Structure
```
repo-topic-crawler/
├── index.js
├── lib/
│   └── helper.js
├── tests/
│   ├── index.test.js
│   ├── lib/
│   │   └── helper.test.js
│   └── fixtures/
│       ├── mock-repo-data.json
│       └── sample-config.yml
```

### Test Structure and Patterns

#### Test Organization
Use `describe` blocks to group related tests:
- One `describe` block per function or feature
- Nest `describe` blocks for different scenarios
- Use clear, descriptive test names

#### AAA Pattern (Arrange, Act, Assert)
All tests should follow the Arrange-Act-Assert pattern:

```javascript
describe('newClient', () => {
    test('should create Octokit client with auth token', async () => {
        // Arrange
        const token = 'ghp_test_token_123'
        
        // Act
        const client = await newClient(token)
        
        // Assert
        expect(client).toBeDefined()
        expect(client.auth).toBe(token)
    })
})
```

### Mocking Strategies

#### Mock External Dependencies
Use Jest's mocking capabilities for external libraries:

```javascript
// Mock @actions/core
jest.mock('@actions/core')
const core = require('@actions/core')

// Mock @octokit/rest
jest.mock('@octokit/rest')
const { Octokit } = require('@octokit/rest')

describe('main', () => {
    beforeEach(() => {
        // Clear all mocks before each test
        jest.clearAllMocks()
        
        // Setup common mocks
        core.getInput.mockImplementation((name) => {
            const inputs = {
                'admin_token': 'test-token',
                'org': 'test-org',
                'repo_topic': 'test-topic',
                'repo_file': 'config.yml'
            }
            return inputs[name]
        })
    })
    
    test('should process repositories with specified topic', async () => {
        // Test implementation
    })
})
```

#### Mock File System Operations
```javascript
jest.mock('fs')
const fs = require('fs')

fs.writeFileSync.mockImplementation(() => {})
fs.readFileSync.mockReturnValue('mock file content')
```

#### Mock API Responses
```javascript
const mockPaginate = jest.fn().mockResolvedValue([
    {
        name: 'test-repo',
        owner: { login: 'test-org' },
        topics: ['test-topic']
    }
])

const mockRequest = jest.fn().mockResolvedValue({
    data: {
        content: Buffer.from('models:\n  - name: test').toString('base64')
    }
})

const mockClient = {
    paginate: mockPaginate,
    request: mockRequest
}
```

### Test Writing Guidelines

#### Test Naming Conventions
- Use `describe` for grouping: `describe('functionName', () => {})`
- Use `test` or `it` for individual tests: `test('should do something specific', () => {})`
- Write test names in plain English that describe the expected behavior
- Use "should" in test descriptions: "should return filtered repositories"
- Include the condition being tested: "should throw error when token is invalid"

#### Example:
```javascript
describe('Repository Crawler', () => {
    describe('when processing repositories', () => {
        test('should filter repositories by topic', async () => {
            // Test implementation
        })
        
        test('should handle repositories without the specified file', async () => {
            // Test implementation
        })
        
        test('should collect data from valid repository files', async () => {
            // Test implementation
        })
    })
    
    describe('when API errors occur', () => {
        test('should continue processing remaining repositories after an error', async () => {
            // Test implementation
        })
        
        test('should mark action as failed when any repository fails', async () => {
            // Test implementation
        })
    })
})
```

### Edge Cases and Error Scenarios

Always test edge cases and error conditions:

```javascript
describe('Error Handling', () => {
    test('should handle empty repository list', async () => {
        // Arrange
        mockPaginate.mockResolvedValue([])
        
        // Act
        await main()
        
        // Assert
        expect(core.info).toHaveBeenCalledWith(expect.stringContaining('0 repositories'))
    })
    
    test('should handle network timeout', async () => {
        // Arrange
        mockRequest.mockRejectedValue(new Error('Request timeout'))
        
        // Act
        await main()
        
        // Assert
        expect(core.error).toHaveBeenCalled()
        expect(core.setFailed).toHaveBeenCalled()
    })
    
    test('should handle malformed YAML content', async () => {
        // Arrange
        mockRequest.mockResolvedValue({
            data: { content: Buffer.from('invalid: yaml: content:').toString('base64') }
        })
        
        // Act & Assert
        await expect(main()).rejects.toThrow()
    })
})
```

### Test Data Management

#### Use Fixtures for Complex Data
Store test data in the `tests/fixtures/` directory:

```javascript
const mockRepoData = require('./fixtures/mock-repo-data.json')
const sampleYaml = fs.readFileSync('./tests/fixtures/sample-config.yml', 'utf8')
```

#### Example Fixture (tests/fixtures/mock-repo-data.json):
```json
{
  "repos": [
    {
      "name": "test-repo-1",
      "owner": { "login": "test-org" },
      "topics": ["test-topic", "nodejs"]
    },
    {
      "name": "test-repo-2",
      "owner": { "login": "test-org" },
      "topics": ["test-topic"]
    }
  ]
}
```

### Assertions Best Practices

#### Use Specific Matchers
```javascript
// Preferred: Specific matchers
expect(repos).toHaveLength(5)
expect(repo.name).toBe('test-repo')
expect(collectedRepos).toContainEqual({ name: 'test-repo', models: expect.any(Array) })

// Avoid: Generic matchers when specific ones exist
expect(repos.length).toBe(5) // Less expressive
```

#### Common Jest Matchers for This Project
```javascript
// Equality
expect(value).toBe(expected)           // Strict equality
expect(value).toEqual(expected)        // Deep equality

// Truthiness
expect(value).toBeDefined()
expect(value).toBeNull()
expect(value).toBeTruthy()

// Numbers
expect(count).toBeGreaterThan(0)
expect(retries).toBeLessThanOrEqual(10)

// Strings
expect(message).toContain('repository')
expect(path).toMatch(/\.yml$/)

// Arrays
expect(repos).toHaveLength(3)
expect(topics).toContain('test-topic')
expect(array).toContainEqual(object)

// Objects
expect(repo).toHaveProperty('name')
expect(response).toMatchObject({ data: expect.any(Object) })

// Functions/Mocks
expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledWith('expected-arg')
expect(mockFn).toHaveBeenCalledTimes(1)

// Async
await expect(asyncFn()).resolves.toBe(value)
await expect(asyncFn()).rejects.toThrow(Error)
```

### Code Coverage Requirements

#### Minimum Coverage Targets
- **Statements**: 80%
- **Branches**: 70%
- **Functions**: 80%
- **Lines**: 80%

#### Running Coverage
```bash
npm run test:coverage
```

#### Coverage Exceptions
Exclude from coverage:
- Generated files (`dist/`)
- Configuration files
- Test files themselves
- External dependencies (`node_modules/`)

---

## Integration Testing

### Testing GitHub Actions
When testing GitHub Actions functionality:

```javascript
describe('GitHub Action Integration', () => {
    test('should read inputs from GitHub Actions context', async () => {
        // Arrange
        process.env.INPUT_ADMIN_TOKEN = 'test-token'
        process.env.INPUT_ORG = 'test-org'
        
        // Act
        const token = core.getInput('admin_token')
        
        // Assert
        expect(token).toBe('test-token')
    })
    
    test('should upload artifact successfully', async () => {
        // Mock artifact upload
        const mockUpload = jest.fn().mockResolvedValue({
            artifactName: 'test-topic',
            artifactItems: ['data.json'],
            size: 1024,
            failedItems: []
        })
        
        artifactClient.uploadArtifact = mockUpload
        
        await main()
        
        expect(mockUpload).toHaveBeenCalledWith(
            expect.any(String),
            ['data.json'],
            '.',
            expect.any(Object)
        )
    })
})
```

---

## Example Test Suite

### Complete Example: tests/index.test.js

```javascript
const core = require('@actions/core')
const artifact = require('@actions/artifact')
const fs = require('fs')
const yaml = require('js-yaml')

// Mock all external dependencies
jest.mock('@actions/core')
jest.mock('@actions/artifact')
jest.mock('fs')
jest.mock('js-yaml')

// Import module under test
const { newClient, main } = require('../index')

describe('Repository Topic Crawler', () => {
    let mockClient
    let mockArtifactClient
    
    beforeEach(() => {
        jest.clearAllMocks()
        
        // Setup core input mocks
        core.getInput.mockImplementation((name) => {
            const inputs = {
                'admin_token': 'ghp_test_token',
                'org': 'test-org',
                'repo_topic': 'ai-model',
                'repo_file': 'models.yml'
            }
            return inputs[name]
        })
        
        // Setup artifact client mock
        mockArtifactClient = {
            uploadArtifact: jest.fn().mockResolvedValue({
                artifactName: 'test-artifact',
                size: 1024
            })
        }
        artifact.create.mockReturnValue(mockArtifactClient)
        
        // Setup file system mock
        fs.writeFileSync.mockImplementation(() => {})
        
        // Setup YAML parser mock
        yaml.load.mockReturnValue({
            models: [{ name: 'test-model' }]
        })
    })
    
    describe('newClient', () => {
        test('should create Octokit client with retry and throttling', async () => {
            // Arrange
            const token = 'ghp_test_token'
            
            // Act
            const client = await newClient(token)
            
            // Assert
            expect(client).toBeDefined()
            expect(client.auth).toBe(token)
        })
    })
    
    describe('main', () => {
        describe('when repositories with topic exist', () => {
            beforeEach(() => {
                mockClient = {
                    paginate: jest.fn().mockResolvedValue([
                        {
                            name: 'repo-with-topic',
                            owner: { login: 'test-org' },
                            topics: ['ai-model']
                        },
                        {
                            name: 'repo-without-topic',
                            owner: { login: 'test-org' },
                            topics: ['other-topic']
                        }
                    ]),
                    request: jest.fn().mockResolvedValue({
                        data: {
                            content: Buffer.from('models:\n  - name: test-model').toString('base64')
                        }
                    })
                }
            })
            
            test('should filter repositories by topic', async () => {
                // Act
                await main()
                
                // Assert
                expect(mockClient.paginate).toHaveBeenCalledWith(
                    'GET /orgs/{org}/repos',
                    expect.objectContaining({ org: 'test-org' })
                )
            })
            
            test('should collect data from repositories with target file', async () => {
                // Act
                await main()
                
                // Assert
                expect(core.info).toHaveBeenCalledWith(
                    expect.stringContaining('Found models.yml in repository')
                )
                expect(fs.writeFileSync).toHaveBeenCalledWith(
                    'data.json',
                    expect.any(String)
                )
            })
            
            test('should upload artifact with collected data', async () => {
                // Act
                await main()
                
                // Assert
                expect(mockArtifactClient.uploadArtifact).toHaveBeenCalledWith(
                    'ai-model',
                    ['data.json'],
                    '.',
                    expect.objectContaining({ retentionDays: 90 })
                )
            })
        })
        
        describe('when errors occur', () => {
            test('should handle missing file in repository', async () => {
                // Arrange
                mockClient.request.mockRejectedValue(new Error('Not Found'))
                
                // Act
                await main()
                
                // Assert
                expect(core.error).toHaveBeenCalled()
                expect(core.setFailed).toHaveBeenCalledWith(
                    'Some repositories failed to be collected'
                )
            })
            
            test('should log debug message when file not found', async () => {
                // Arrange
                mockClient.request.mockRejectedValue(new Error('Not Found'))
                
                // Act
                await main()
                
                // Assert
                expect(core.debug).toHaveBeenCalledWith(
                    expect.stringContaining('Did NOT find')
                )
            })
        })
    })
})
```

---

## Additional Guidelines

### Performance Considerations
- Use pagination for large result sets
- Implement rate limiting and retry logic for API calls
- Consider batching operations when processing many items
- Use streaming for large file operations when possible

### Security Best Practices
- Never log tokens or sensitive credentials
- Use GitHub Actions secrets for sensitive values
- Validate and sanitize input parameters
- Use the principle of least privilege for tokens

### GitHub Actions Specific
- Use `core.getInput()` for all action inputs
- Set appropriate `required` and `trimWhitespace` options
- Use `core.setOutput()` for outputs that other actions may use
- Always call `core.setFailed()` to indicate action failure

---

## Running Tests

### Commands
```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test tests/index.test.js
```

### Before Committing
1. Run all tests: `npm test`
2. Check coverage: `npm run test:coverage`
3. Ensure coverage thresholds are met
4. Fix any failing tests

---

## Summary Checklist

When writing code with GitHub Copilot, ensure:

- ✅ Use `const` and `let` appropriately; avoid `var`
- ✅ Use camelCase naming conventions
- ✅ Use async/await for asynchronous operations
- ✅ Include try/catch for error handling
- ✅ Use GitHub Actions core logging methods
- ✅ Write tests following AAA pattern
- ✅ Mock external dependencies
- ✅ Test edge cases and error scenarios
- ✅ Maintain 80% code coverage
- ✅ Use descriptive test names with "should"
- ✅ Document complex logic with comments
- ✅ Use JSDoc for exported functions
- ✅ Follow 4-space indentation
- ✅ Keep functions focused and single-purpose
- ✅ Validate inputs and handle errors gracefully
