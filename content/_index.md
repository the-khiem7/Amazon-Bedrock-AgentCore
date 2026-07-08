---
title: "Getting Started with Amazon Bedrock AgentCore"
date: 2026-04-29
weight: 1
chapter: false
---

## Welcome

Learn how to build, secure, and deploy production-ready AI agents using Amazon Bedrock AgentCore — from a simple prototype to a full-featured customer support system with memory, centralized tools, authentication, monitoring, governance, and a web chat interface.

## What You'll Build

In this workshop, you'll build a customer support agent that evolves through 8 labs:

- **Lab 1: Building the Agent Prototype** — Scaffold your first agent with local tools and MCP integration (Exa AI web search). Test locally with `agentcore dev`.
- **Lab 2: Add Memory to Your Agent** — Give your agent persistent memory across sessions using SEMANTIC and SUMMARIZATION strategies. Deploy to AgentCore Runtime.
- **Lab 3: Scaling Tools with Gateway** — MCPify existing Lambda functions through AgentCore Gateway so any agent can discover and call them.
- **Lab 4: Securing and Observing in Production** — Secure with Cognito JWT authentication, explore session management, traces, and logs.
- **Lab 5: Evaluating Agent Quality** — Set up continuous quality monitoring with built-in evaluators.
- **Lab 6: Building the Customer Interface** — Build a web chat interface with Cognito login using Flask.
- **Lab 7: Governing Agent Actions with Policies** — Add fine-grained governance with Cedar policies.
- **Lab 8: Zero-Code Agents with AgentCore Harness** — Create agents using only CLI configuration.

## Prerequisites

Before starting, complete the [Prerequisites]({{< ref "prerequisites" >}}) section to set up your environment.

## Architecture Overview

AgentCore provides a complete agent development lifecycle:

- **AgentCore CLI** — Scaffold, develop, and deploy from your terminal
- **AgentCore Runtime** — Serverless execution environment with session management
- **AgentCore Memory** — Persistent cross-session memory
- **AgentCore Gateway** — Centralized MCP-compatible tool management
- **AgentCore Identity** — JWT-based authentication
- **AgentCore Policy** — Cedar-based governance
- **AgentCore Evaluations** — Continuous quality monitoring
- **AgentCore Harness** — Zero-code agent creation

## How to Use This Workshop

This workshop is designed to be completed sequentially. Each lab builds on the previous one. Estimated total time: ~3 hours.

Use the **Kiro** IDE that is provided alongside this workshop to follow along. All CLI commands should be run in Kiro's terminal panel.

{{% children description="true" /%}}
