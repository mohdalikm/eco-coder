# Eco-Coder Spec: CI/CD Integration (GitHub Actions)

## 1. Overview

This document specifies the CI/CD integration required to trigger the Eco-Coder agent. The primary integration point is a GitHub Actions workflow that listens for pull request events.

## 2. Workflow Definition

-   **File Location**: `.github/workflows/eco_coder_agent.yml`
-   **Name**: `Eco-Coder AI Agent Analysis`
-   **Trigger**: The workflow will be triggered on `pull_request` events, specifically when a pull request is `opened` or `synchronize` (a new commit is pushed to the PR branch).

```yaml
name: Eco-Coder AI Agent Analysis

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  trigger-eco-coder:
    runs-on: ubuntu-latest
    permissions:
      id-token: write # Required for authenticating to AWS
      contents: read
    steps:
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Trigger Eco-Coder Agent
        uses: actions/github-script@v6
        with:
          script: |
            const { BedrockAgentRuntimeClient, InvokeAgentCommand } = require("@aws-sdk/client-bedrock-agent-runtime");

            const agentId = process.env.BEDROCK_AGENT_ID;
            const agentAliasId = process.env.BEDROCK_AGENT_ALIAS_ID;

            if (!agentId || !agentAliasId) {
              core.setFailed('BEDROCK_AGENT_ID or BEDROCK_AGENT_ALIAS_ID is not set.');
              return;
            }

            const client = new BedrockAgentRuntimeClient({ region: process.env.AWS_REGION });
            const sessionId = context.payload.pull_request.head.sha; // Use commit SHA for session ID

            const payload = {
              repository: {
                owner: context.repo.owner,
                name: context.repo.repo,
              },
              pull_request: {
                number: context.issue.number,
                head_sha: context.payload.pull_request.head.sha,
                base_sha: context.payload.pull_request.base.sha
              }
            };

            const command = new InvokeAgentCommand({
              agentId: agentId,
              agentAliasId: agentAliasId,
              sessionId: sessionId,
              inputText: JSON.stringify(payload),
            });

            try {
              const response = await client.send(command);
              // The invocation is async. The agent will post the result to GitHub itself.
              console.log('Agent invoked successfully.');
            } catch (error) {
              core.setFailed(`Failed to invoke Bedrock agent: ${error}`);
            }
        env:
          AWS_REGION: ${{ secrets.AWS_REGION }}
          BEDROCK_AGENT_ID: ${{ secrets.BEDROCK_AGENT_ID }}
          BEDROCK_AGENT_ALIAS_ID: ${{ secrets.BEDROCK_AGENT_ALIAS_ID }}
```

## 3. Configuration

### 3.1. Secrets

The workflow requires the following secrets to be configured in the GitHub repository settings:

-   `AWS_ROLE_ARN`: The ARN of the IAM role that the GitHub Action will assume. This role must have permission to invoke the Bedrock Agent.
-   `AWS_REGION`: The AWS region where the Bedrock Agent is deployed (e.g., `us-east-1`).
-   `BEDROCK_AGENT_ID`: The ID of the Eco-Coder Bedrock Agent.
-   `BEDROCK_AGENT_ALIAS_ID`: The ID of the agent's alias to be invoked (e.g., the `prod` alias).

### 3.2. Permissions

The GitHub Action authenticates with AWS using OpenID Connect (OIDC), which is more secure than using long-lived access keys. The IAM role specified in `AWS_ROLE_ARN` must have a trust relationship with the GitHub OIDC provider.

The role must have the `bedrock:InvokeAgent` permission for the specific agent's ARN.

## 4. Payload Specification

The `inputText` of the `InvokeAgent` command will be a JSON string containing the context. The agent's Lambda tools will receive this JSON as their input `event`.

### Example Payload:

```json
{
  "repository": {
    "owner": "mohdalikm",
    "name": "eco-coder-sample-app"
  },
  "pull_request": {
    "number": 42,
    "head_sha": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0",
    "base_sha": "f0e9d8c7b6a5f4e3d2c1b0a9f8e7d6c5b4a3f2e1"
  }
}
```

This payload provides the agent with:
- The repository owner and name, to identify the project.
- The pull request number, to know where to post the report.
- The specific `head_sha` to be analyzed.
- The `base_sha` to compare against for differential analysis.
