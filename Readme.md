# Snyk Security Scanning Integration for .NET Applications

## Overview
This project extends the organization's existing Snyk security scanning infrastructure (originally implemented for Node.js projects) to support .NET applications. It integrates automated Snyk security scanning into GitLab CI/CD pipelines, providing comprehensive vulnerability detection through dependency scanning and static code analysis, with threshold-based validation and automated Slack notifications.

## Key Features
- **Custom Docker Image**: Preconfigured with .NET SDK, Node.js, Python, NuGet, and Snyk CLI for seamless integration
- **Automated Security Scanning**: Integrated Snyk dependency and static code analysis into CI/CD pipelines
- **Centralized Management**: Secure authentication and organization-level settings for vulnerability management
- **Accurate Analysis**: Scans solution and manifest files using NuGet with dynamic project paths
- **Automated Notifications**: Delivers scan outcomes via Slack for improved visibility of security risks
- **Consistent Security Checks**: Repeatable security validation within the CI pipeline

## Prerequisites
- GitLab CI/CD pipeline
- Docker registry access
- Snyk account and API token
- NuGet repository URLs configured
- Slack webhook (optional, for notifications)

## Docker Image
The custom Docker image includes:
- .NET SDK
- Node.js
- Python
- NuGet CLI
- Snyk CLI

Build and push the image to your registry:
```bash
docker build -t your-registry/snyk:dotnet_v.0 .
docker push your-registry/snyk:dotnet_v.0
```

## GitLab CI/CD Integration

Add the following job to your `.gitlab-ci.yml`:

```yaml
Snyk-Check-for-.net:
  stage: snyk-check
  allow_failure: true
  image: path/to/library/snyk:dotnet_v.0 
  script:
    - cd $CI_PROJECT_DIR/Plans
    - nuget restore Plans.sln -Source $NUGET_REPOSITORY_URL1 -Source $NUGET_REPOSITORY_URL2 -Source $NUGET_REPOSITORY_URL3
    - dotnet restore --packages $CI_PROJECT_DIR/.nuget --source $NUGET_REPOSITORY_URL1
    - snyk test --file=Plans.sln --package-manager=nuget --json-file-output="snykresults/test.json" || echo "snyk dependency test completed"
    - snyk code test --file=$PROJECT_FILE --json-file-output="snykresults/sca/result.json" || echo "snyk code test completed"
    - python3 /app/snyk.py $CI_PROJECT_PATH ${HEIMDALL_SLACKTOKEN}
```

> **Note**: This implementation leverages the organization's existing Python-based result processing script (`snyk_result_processor.py`) that was originally developed for Node.js scanning, ensuring consistency across technology stacks.

## Configuration

### Environment Variables
Set the following variables in your GitLab CI/CD settings:
- `SNYK_TOKEN`: Your Snyk API token
- `NUGET_REPOSITORY_URL1`, `NUGET_REPOSITORY_URL2`, `NUGET_REPOSITORY_URL3`: NuGet repository sources
- `PROJECT_FILE`: Path to your .NET project file
- `SLACK_OAUTH_TOKEN`: Slack OAuth token for posting messages
- `CI_PROJECT_NAME`: GitLab project name (automatically available)
- `CI_COMMIT_BRANCH`: Git branch name (automatically available)
- `CI_PIPELINE_ID`: Pipeline ID (automatically available)

### Threshold Configuration
Repository-specific security thresholds are managed in `heimdall_thresholds.csv`:
```csv
repo_name,critical,high,medium,low,slack_channel,blocking
your-dotnet-repo,0,5,10,20,#your-team-channel,TRUE
```

- **Threshold Values**: Maximum allowed vulnerabilities per severity level (-1 = unlimited)
- **Slack Channel**: Team-specific channel for notifications
- **Blocking**: Set to `TRUE` to fail pipeline when thresholds are exceeded

### Snyk Configuration
Configure Snyk organization settings to:
- Set severity thresholds
- Define ignore policies
- Configure JIRA integration (if applicable)
- Set up notification preferences

## Scanning Process

### 1. Dependency Scanning
Scans NuGet dependencies for known vulnerabilities using:
```bash
snyk test --file=Plans.sln --package-manager=nuget
```

### 2. Static Code Analysis
Analyzes source code for security issues:
```bash
snyk code test --file=$PROJECT_FILE
```

### 3. Results Processing
The organization's existing Python script processes scan results:
- Parses JSON output from both dependency and static code analysis scans
- Aggregates vulnerabilities by severity (Critical, High, Medium, Low)
- Compares findings against repository-specific thresholds defined in `heimdall_thresholds.csv`
- Sends formatted Slack notifications to team channels when thresholds are exceeded
- Optionally blocks pipeline execution for critical security violations
- Alerts production security team channel for visibility across organization

## Benefits
- **Enhanced Security Posture**: Proactive identification of vulnerabilities before deployment
- **Improved Visibility**: Real-time security risk awareness through automated notifications
- **Consistent Checks**: Standardized security validation across all builds
- **Early Detection**: Identifies issues during the build process, reducing remediation costs
- **Compliance**: Maintains audit trail of security scans

## Python Result Processor

### Overview
The integration uses the organization's existing Python script (`snyk_result_processor.py`) that was originally developed for Node.js scanning. This script provides:

### Key Functionality
1. **Result Aggregation**: Parses JSON outputs from `snykresults/` directory
   - Dependency scan results (`test.json`)
   - Static code analysis results (`sca/result.json`)

2. **Severity Classification**: Maps vulnerabilities to severity levels
   - Critical, High, Medium, Low for dependency issues
   - Error → High, Warning → Medium, Note/Info → Low for code analysis

3. **Threshold Validation**: Compares findings against repository-specific limits from `heimdall_thresholds.csv`

4. **Slack Notification**: Sends formatted messages with:
   - Repository name, branch, and pipeline ID
   - Vulnerability counts by severity
   - Configured threshold values
   - Color-coded alerts for threshold violations

5. **Pipeline Control**: Optionally fails the build when thresholds are exceeded (configurable per repository)

### Script Integration
The script is pre-installed in the Docker image at `/app/scripts/snyk_result_processor.py` and automatically processes results after Snyk scans complete.

## Implementation Highlights

### What Was Done
- **Extended Existing Infrastructure**: Adapted the organization's Node.js Snyk scanning setup for .NET projects
- **Docker Image Customization**: Built a custom image with .NET SDK, NuGet, and Snyk CLI
- **CI/CD Pipeline Integration**: Created GitLab CI job with proper NuGet restore and Snyk test commands
- **Threshold Configuration**: Added .NET repository entries to existing `heimdall_thresholds.csv`
- **Solution File Scanning**: Configured scanning for `.sln` files with NuGet package manager
- **Static Code Analysis**: Integrated Snyk Code for analyzing .NET source code
- **Result Compatibility**: Ensured Snyk JSON output format matches existing Python processor expectations

### Key Challenges Addressed
- NuGet package restoration with multiple repository sources
- Dynamic project path resolution for various .NET project structures
- Integration with centralized threshold management system
- Consistent reporting format across Node.js and .NET scanning

## Troubleshooting

### Common Issues
- **Authentication Errors**: Verify `SNYK_TOKEN` is correctly set
- **NuGet Restore Failures**: Check NuGet repository URLs and credentials
- **Missing Dependencies**: Ensure all required SDKs are present in Docker image
- **Threshold CSV Not Found**: Verify `heimdall_thresholds.csv` exists in `/app/scripts/`
- **Slack Notification Failures**: Check `SLACK_OAUTH_TOKEN` validity and channel permissions
- **Python Script Errors**: Review script output for JSON parsing issues or missing result files


