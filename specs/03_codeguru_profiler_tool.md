# Eco-Coder Spec: Performance Profiling Tool

## 1. Overview

This document specifies the `PerformanceProfiling` tool. This tool is responsible for executing the new code in a controlled environment and capturing its runtime performance metrics using Amazon CodeGuru Profiler. This is a critical step for estimating the energy consumption.

## 2. Tool Definition (for Bedrock Agent)

-   **Tool Name**: `PerformanceProfiling`
-   **Description**: "Runs the application code from a specific commit and profiles its performance using Amazon CodeGuru Profiler. Returns key performance metrics like CPU time and memory usage."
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
        "status": { "type": "string", "enum": ["succeeded", "failed"] },
        "cpu_time_seconds": { "type": "number" },
        "memory_usage_mb": { "type": "number" },
        "profiling_group_name": { "type": "string" },
        "error": { "type": "string" }
      }
    }
    ```

## 3. Implementation Strategy

This is the most complex tool to implement due to the need for a runtime environment.

### 3.1. Sandboxed Execution Environment

A separate, isolated environment is required to run the code. This could be:
-   **AWS Fargate**: A container-based approach. The Lambda function would start a Fargate task.
-   **AWS CodeBuild**: A build environment that can be programmatically started.
-   **EC2 Instance**: A dedicated instance (less ideal for a serverless design).

For the hackathon, **AWS CodeBuild** is likely the most straightforward approach.

### 3.2. Lambda Function Logic (using CodeBuild)

1.  **Receive Input**: The Lambda receives the repository and commit information.
2.  **Define Buildspec**: The Lambda function will programmatically define or reference a `buildspec.yml` file. This `buildspec` will contain the commands to:
    a. Check out the specific `commit_sha` from the repository.
    b. Install the CodeGuru Profiler agent and any application dependencies.
    c. Run the application's test suite or a specific performance benchmark script. The application must be started with the CodeGuru Profiler agent enabled.
    d. The benchmark script should run for a fixed duration (e.g., 60 seconds) to gather enough profiling data.
3.  **Start Build**: The Lambda uses the AWS SDK to call `start_build` on a pre-configured CodeBuild project. The `sourceVersion` will be set to the `commit_sha`.
4.  **Poll for Completion**: The Lambda polls the `batch_get_builds` endpoint until the build is complete.
5.  **Retrieve Profiling Data**: Once the build is complete, the profiling data will be in the associated CodeGuru Profiling Group. The Lambda will then:
    a. Call `get_profile` or `get_recommendations` from the CodeGuru Profiler API.
    b. Extract the relevant metrics. The primary metric is the total CPU time consumed during the profiling period. Memory usage can also be extracted.
6.  **Return Response**: The Lambda formats the extracted metrics and returns them to the Bedrock Agent.

### IAM Permissions:

-   **Lambda Role**:
    -   `codebuild:StartBuild`
    -   `codebuild:BatchGetBuilds`
    -   `codeguru-profiler:GetProfile`
    -   `codeguru-profiler:DescribeProfilingGroup`
    -   `iam:PassRole` (to pass a role to CodeBuild)
-   **CodeBuild Role**:
    -   `codeguru-profiler:ConfigureAgent`, `codeguru-profiler:PostAgentProfile`
    -   Access to clone the GitHub repository.
    -   Permissions to install dependencies (e.g., access to package managers).
    -   S3 permissions for artifacts.
    -   CloudWatch Logs permissions.
