# Eco-Coder Spec: Code Analysis Tool

## 1. Overview

This document specifies the `CodeAnalysis` tool, which is responsible for performing static analysis on the submitted code using Amazon CodeGuru Reviewer. This tool will be implemented as an AWS Lambda function and integrated into the Bedrock Agent.

## 2. Tool Definition (for Bedrock Agent)

-   **Tool Name**: `CodeAnalysis`
-   **Description**: "Analyzes the quality and security of the code in a given repository and commit. Returns a summary of findings from Amazon CodeGuru Reviewer."
-   **Input Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "repository_owner": { "type": "string" },
        "repository_name": { "type": "string" },
        "commit_sha": { "type": "string" }
      },
      "required": ["repository_owner", "repository_name", "commit_sha"]
    }
    ```
-   **Output Schema**:
    ```json
    {
      "type": "object",
      "properties": {
        "status": { "type": "string", "enum": ["succeeded", "failed", "in_progress"] },
        "findings_summary": { "type": "string" },
        "error": { "type": "string" }
      }
    }
    ```

## 3. Lambda Function Implementation

-   **Runtime**: Python 3.11
-   **Handler**: `main.handler`

### Logic:

1.  **Receive Input**: The Lambda function receives the `repository_owner`, `repository_name`, and `commit_sha` from the Bedrock Agent invocation.
2.  **Associate Repository**: The function will first need to ensure the target repository is associated with CodeGuru Reviewer. This might be a one-time setup step or a check-and-associate logic.
3.  **Create Code Review**: Use the AWS SDK (Boto3) to call `create_code_review`.
    -   The `Name` of the review should be unique, e.g., `ecocoder-review-{repo_name}-{pr_number}-{sha}`.
    -   The `RepositoryAssociationArn` must be retrieved based on the repository name.
    -   The `Type` will be `RepositoryAnalysis`, and it will be configured to analyze the specific `commit_sha`.
4.  **Poll for Completion**: The `create_code_review` call is asynchronous. The function needs to handle this. A simple approach for the hackathon is to poll the `describe_code_review` endpoint until the `State` is `Completed`. A more robust solution would use Step Functions or EventBridge.
5.  **List Recommendations**: Once the review is complete, call `list_recommendations` with the `CodeReviewArn`.
6.  **Format Output**: Process the list of recommendations into a concise summary string.
    -   Example: "CodeGuru Reviewer found 3 issues: 1 High severity (Security), 2 Medium severity (Code Quality). Key issues include: 'Unused import', 'Potential resource leak'."
7.  **Return Response**: Return the summary to the Bedrock Agent.

### IAM Permissions:

The Lambda function's execution role will need the following permissions:
-   `codeguru-reviewer:CreateCodeReview`
-   `codeguru-reviewer:DescribeCodeReview`
-   `codeguru-reviewer:ListRecommendations`
-   `codeguru-reviewer:DescribeRepositoryAssociation`
-   `codeguru-reviewer:ListRepositoryAssociations`
-   `s3:GetObject` (CodeGuru needs S3 access for its analysis)
-   `kms:Decrypt` (if using KMS encryption)
-   `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` (for logging)
