---
title: "Self-Paced"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 1.1.2. </b> "
---

## Self-Paced

If you are running this workshop on your own AWS account, follow these steps to set up the prerequisites.

### Prerequisites

Before starting, ensure you have:

- An AWS account with administrative access
- The AWS CLI installed and configured (`aws configure`)
- Python 3.12+ installed
- Node.js 18+ installed (for AgentCore CLI)
- Sufficient IAM permissions to create resources

### Deploy the Prerequisites Stack

The prerequisites CloudFormation stack creates:
- A Cognito User Pool with machine-to-machine (M2M) and web app clients
- Lambda functions for the workshop (warranty check, refund processing)
- IAM roles and SSM parameters

Clone the workshop repository and deploy:

```bash
git clone https://github.com/aws/agentcore-workshop
cd agentcore-workshop

aws cloudformation deploy \
  --template-file prerequisites.yaml \
  --stack-name agentcore-workshop-prereqs \
  --capabilities CAPABILITY_IAM
```

This takes approximately 5 minutes to complete.

### Install AgentCore CLI

```bash
npm install -g @aws/agentcore-cli
agentcore version
agentcore configure --region us-west-2
```

### Verify Setup

```bash
agentcore status
```

You should see no existing deployments (this is expected for a fresh environment).

### Next Steps

Once your prerequisites are complete, proceed to [Lab 1: Building the Agent Prototype](/workshop/lab1-agent-prototype/).
