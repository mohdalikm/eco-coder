# Eco-Coder Spec: GitHub Reporter Tool

## 1. Overview

This document specifies the `RepositoryInteraction` tool. This tool is the final step in the agent's workflow, responsible for posting the synthesized "Green Code Report" back to the originating GitHub pull request.

## 2. Tool Definition (for Bedrock Agent)

-   **Tool Name**: `RepositoryInteraction`
-   **Description**: "Posts a comment to a specific pull request in a GitHub repository. Use this to deliver the final Green Code Report to the developer."
-   **Input Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "repository_owner": { "type": "string" },
        "repository_name": { "type": "string" },
        "pull_request_number": { "type": "number" },
        "report_markdown": { "type": "string" }
      },
      "required": ["repository_owner", "repository_name", "pull_request_number", "report_markdown"]
    }
    ```
-   **Output Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "status": { "type": "string", "enum": ["succeeded", "failed"] },
        "comment_url": { "type": "string" },
        "error": { "type": "string" }
      }
    }
    ```

## 3. Lambda Function Implementation

-   **Runtime**: Python 3.11
-   **Handler**: `main.handler`
-   **Dependencies**: `requests` or a Python GitHub client library (`PyGithub`).

### Logic:

1.  **Receive Input**: The Lambda function receives the repository details, PR number, and the full Markdown content of the report from the Bedrock Agent.
2.  **Authenticate with GitHub**: The function must authenticate to the GitHub API. This will be done using a GitHub App or a Personal Access Token (PAT). For the hackathon, a PAT stored in AWS Secrets Manager is sufficient.
    -   The function will retrieve the `GITHUB_TOKEN` from Secrets Manager.
3.  **Check for Existing Comment**: To avoid spamming the pull request on every commit, the function should first check if a comment from the Eco-Coder bot already exists.
    -   It will list comments on the pull request and look for a comment with a specific marker, e.g., `<!-- ECO_CODER_REPORT -->`.
4.  **Create or Update Comment**:
    -   **If an existing comment is found**: The function will update the existing comment with the new report content. This provides a clean, single source of truth that updates as the developer pushes new code.
    -   **If no comment is found**: The function will create a new comment on the pull request.
5.  **Construct API Request**:
    -   **Endpoint (Create)**: `POST /repos/{owner}/{repo}/issues/{issue_number}/comments`
    -   **Endpoint (Update)**: `PATCH /repos/{owner}/{repo}/issues/comments/{comment_id}`
    -   **Headers**: `Authorization: token <GITHUB_TOKEN>`, `Accept: application/vnd.github.v3+json`
    -   **Body**: `{"body": report_markdown}`
6.  **Execute Request**: The function makes the API call to GitHub.
7.  **Return Response**: It returns the status of the operation and the URL of the created/updated comment to the Bedrock Agent.

### IAM Permissions:

-   `secretsmanager:GetSecretValue`: To retrieve the `GITHUB_TOKEN`.
-   `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`: For logging.

### GitHub Token/App Permissions:

The GitHub token or app will need the following permissions for the target repository:
-   `pull_requests: write`: To read PRs and write comments.
