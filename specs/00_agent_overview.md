# Eco-Coder Agent: High-Level Specification

## 1. Overview

This document provides a high-level overview of the Eco-Coder AI Agent's architecture and workflow. The agent is designed to be an autonomous system that analyzes code for environmental impact and reports its findings back to developers within their existing workflow.

## 2. Core Architecture

The Eco-Coder agent is built on a serverless, event-driven architecture using AWS services. The core of the agent is an **Amazon Bedrock Agent**, which orchestrates a series of tools to perform its analysis.

### Key Components:

- **Event Source (GitHub)**: A pull request event in a GitHub repository triggers the agent.
- **CI/CD Pipeline (GitHub Actions)**: A workflow that captures the pull request event and invokes the agent.
- **Agent Entrypoint (Amazon Bedrock Agent Runtime)**: The agent is invoked directly via its secure runtime endpoint. This removes the need for a separate API Gateway or invoker Lambda function.
- **Orchestrator (Amazon Bedrock Agent)**: The central intelligence of the system, built using the **Strands Agents SDK**. It uses an **Anthropic Claude 3** model to reason about the task, break it down into steps, and invoke the necessary tools in sequence.
- **Tools (AWS Lambda Functions)**: A set of specialized Lambda functions that perform specific tasks, such as running a code analysis, profiling performance, or posting a comment to GitHub.

## 3. Workflow

The agent's workflow is initiated by a developer creating a pull request.

1.  **Trigger**: A developer opens a pull request in a configured GitHub repository.
2.  **Invocation**: A GitHub Action, configured with AWS credentials, directly invokes the Bedrock Agent's runtime endpoint using the AWS SDK. It passes the pull request context as the input payload.
3.  **Orchestration**: The Bedrock Agent is invoked. Based on its instructions, it determines the sequence of analysis needed. This involves a **differential analysis** to isolate the impact of the pull request:
    a. **Analyze Base Branch**: The agent first invokes the `PerformanceProfiling` tool on the *base* commit (e.g., the latest commit on the `main` branch).
    b. **Analyze Head Branch**: It then invokes the `PerformanceProfiling` tool on the *head* commit of the pull request.
    c. **Static Code Analysis**: Concurrently, it runs the `CodeAnalysis` tool on the new code to check for quality and security issues.
    d. **Calculate Carbon Delta**: The agent receives performance metrics for both base and head commits. It uses the `CarbonEstimation` tool to calculate the CO2e for each, and then determines the difference, or "delta".
    e. **Report Synthesis**: The LLM synthesizes all findings—the carbon delta, performance changes, and static analysis results—into a coherent "Green Code Report".
4.  **Reporting**: The agent invokes the `RepositoryInteraction` tool to post the generated report as a comment on the GitHub pull request.
5.  **Iteration**: The developer reviews the feedback, refactors the code, and pushes new commits. The process repeats, providing a continuous feedback loop.

## 4. Agent Persona & Instructions

The Bedrock Agent will be configured with a specific persona and a detailed instruction set.

-   **Persona**: "You are Eco-Coder, an expert AI assistant specializing in green software engineering. Your purpose is to help developers write more energy-efficient and sustainable code."
-   **Core Instruction**: "Your task is to analyze the code changes in a given pull request and generate a 'Green Code Report'. To do this, you must use the available tools to analyze code quality, profile performance, and estimate the carbon footprint. Synthesize these findings into a clear, actionable report and post it back to the pull request. The report should include an overall 'Eco-Score', a CO2e estimate, and specific recommendations for improvement. You can also recommend to run the code in a different region if there are nearby region which has more sustainable electricity/energy mix within the same country."
