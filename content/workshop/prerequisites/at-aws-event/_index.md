---
title: "At an AWS Event"
date: 2026-04-29
weight: 1
chapter: false
pre: " <b> 1.1.1. </b> "
---

## At an AWS Event

If you are attending this workshop at an AWS-hosted event (such as re:Invent, AWS Summit, or a Roadshow), the environment is pre-configured for you.

### AWS Account Access

1. In the left panel of the workshop dashboard, you will find the **AWS account access** section.
2. Click **Open AWS console** to access the AWS Console for this workshop.
3. Click **Get AWS CLI credentials** to obtain temporary credentials for the AWS CLI.

### Verify Your Environment

Open a terminal and run:

```bash
aws sts get-caller-identity
```

You should see your account ID and a role assigned for this workshop.

### Region

This workshop uses **us-west-2 (Oregon)** by default. All resources are pre-deployed in this region.

### Next Steps

Once your environment is verified, proceed to [Lab 1: Building the Agent Prototype](/workshop/lab1-agent-prototype/).
