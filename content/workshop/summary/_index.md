---
title: "Summary"
date: 2026-04-29
weight: 10
chapter: false
pre: " <b> 10. </b> "
---

## Summary

### What You Built

Over the course of this workshop, you went from zero to a production-ready customer support agent using the AgentCore CLI and Kiro IDE:

| Lab | What You Did | AgentCore Services |
|-----|-------------|-------------------|
| 1 | Scaffolded a project, added local tools and MCP integration (Exa AI), tested locally with `agentcore dev` | CLI, Runtime (local) |
| 2 | Added persistent memory (SEMANTIC + SUMMARIZATION), first deploy to cloud | Memory, Runtime |
| 3 | MCPified a Lambda function through Gateway | Gateway |
| 4 | Secured with Cognito JWT, explored sessions and observability | Identity, Observability |
| 5 | Configured continuous quality monitoring with built-in evaluators | Evaluations |
| 6 | Built a web chat interface with Cognito login | Combining all |
| 7 | Added fine-grained governance with Cedar policies | Policy |
| 8 | Built a zero-code Order Research Agent with CLI config only | Harness |

### Key Takeaways

- **The AgentCore CLI abstracts infrastructure complexity.** You never wrote a Dockerfile or created IAM roles manually.
- **AgentCore is framework and model agnostic.** Works with Strands, LangGraph, CrewAI, OpenAI Agents SDK, etc.
- **Memory separates a demo from a product.** AgentCore Memory gives your agent persistent context.
- **Gateway turns existing APIs into agent tools.** MCPify Lambda functions, REST APIs, and more.
- **Security is a configuration change.** Adding Cognito JWT required minimal code changes.
- **Governance belongs outside the agent.** Cedar policies enforce at the Gateway boundary.
- **Observability and evaluation come for free.** OpenTelemetry instrumentation is automatic.

### Clean Up

Remove AgentCore resources:

```bash
agentcore remove all
agentcore deploy
```

Remove prerequisites CloudFormation stack:

```bash
aws cloudformation delete-stack --stack-name agentcore-workshop-prereqs
aws cloudformation wait stack-delete-complete --stack-name agentcore-workshop-prereqs
```

### What's Next?

- Browse the [AgentCore Samples repository](https://github.com/awslabs/agentcore-samples)
- Explore the [AgentCore CLI documentation](https://github.com/aws/agentcore-cli)
- Read the [AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)

### Thank You!

We hope this workshop gave you a clear path from prototype to production with Amazon Bedrock AgentCore.
