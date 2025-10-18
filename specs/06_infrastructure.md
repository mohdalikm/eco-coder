# Eco-Coder Spec: Infrastructure

## 1. Overview

This document outlines the AWS infrastructure required to deploy and run the Eco-Coder AI Agent. The infrastructure should be defined using an Infrastructure as Code (IaC) framework, such as AWS CloudFormation or Terraform.

## 2. Core Components

### 2.1. AWS Lambda Functions

A set of Lambda functions will be created, one for each tool the agent uses.

-   **`CodeAnalysisTool`**: Implements the CodeGuru Reviewer logic.
-   **`PerformanceProfilingTool`**: Implements the CodeGuru Profiler/CodeBuild logic.
-   **`CarbonEstimationTool`**: Implements the CodeCarbon calculation logic.
-   **`RepositoryInteractionTool`**: Implements the GitHub commenting logic.

Each Lambda function will require a corresponding IAM Role with the specific permissions outlined in its respective specification document.

### 2.2. Amazon Bedrock Agent

-   **Agent Name**: `Eco-Coder`
-   **Foundation Model**: **Anthropic Claude 3 Sonnet**. This model is chosen for its strong reasoning capabilities and context window.
-   **Implementation Framework**: The agent's core logic, tool integration, and orchestration will be implemented using the **Strands Agents SDK**.
-   **Instructions**: The detailed instructions defining the agent's goal and process.
-   **Action Groups**: An action group will be created via the Strands SDK to contain the definitions of all the tools (Lambda functions) the agent can invoke.
-   **Agent Alias**: A `prod` alias will be created for the agent to provide a stable endpoint. The ARN of this alias will be used by the GitHub Action's IAM role.

### 2.3. IAM Roles and Policies

-   **Lambda Execution Roles**: Each Lambda function will have its own execution role with least-privilege permissions.
-   **Bedrock Agent Role**: An IAM role that allows the Bedrock service to invoke the associated Lambda functions (the tools).
-   **GitHub OIDC Role**: An IAM role that can be assumed by the GitHub Actions runner. It must have a trust policy with the GitHub OIDC provider and include the `bedrock:InvokeAgent` permission.
-   **CodeBuild Role**: A role for the CodeBuild project to execute builds, access source code, and send data to CodeGuru Profiler.

### 2.4. AWS CodeBuild

-   **Project Name**: `eco-coder-profiler-project`
-   **Source Provider**: GitHub. The project will be configured to connect to the target application's repository.
-   **Environment**: A standard AWS-managed image (e.g., `aws/codebuild/standard:5.0`) with the necessary runtime (Python/Node.js).
-   **Buildspec**: The buildspec will be provided dynamically by the `PerformanceProfilingTool` Lambda.

### 2.5. AWS Secrets Manager

-   **Secret Name**: `github/eco-coder-token`
-   **Content**: Stores the GitHub Personal Access Token or GitHub App private key required by the `RepositoryInteractionTool`.

## 3. Deployment Strategy

The entire stack should be deployable via a single CloudFormation template (`template.yml`) or a set of Terraform configuration files. The deployment process would be:

1.  Package the Lambda function code.
2.  Upload the code to an S3 bucket.
3.  Deploy the CloudFormation/Terraform stack, which will create all the resources (Lambda functions, IAM Roles, Bedrock Agent, etc.).
4.  The outputs of the stack deployment should be the Bedrock Agent ID, Agent Alias ID, and the IAM Role ARN for the GitHub Action. These are then configured as secrets in the GitHub repository.
