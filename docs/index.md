---
hide:
  - navigation
  - toc
---

<!-- markdownlint-disable MD033 -->

# AWS Quick Knowledge Hub

<div class="qh-hero" markdown>
<div class="qh-hero__inner" markdown>

<span class="qh-hero__eyebrow">AWS Quick · Knowledge Hub</span>

<h1 class="qh-hero__title">Everything you need to build on AWS Quick</h1>

<p class="qh-hero__lead">
Integration guides, deployable infrastructure, MCP servers, and end-to-end
reference solutions. Curated and maintained by the AWS Quick team to take you
from the console to a working implementation.
</p>

<div class="qh-hero__actions" markdown>
[Explore on GitHub](https://github.com/aws-samples/sample-amazon-quick-suite-knowledge-hub){ .md-button .md-button--primary }
[Official documentation](https://docs.aws.amazon.com/quick/latest/userguide/){ .md-button target="_blank" }
</div>

<div class="qh-hero__stats">
<!-- QH:STATS -->
</div>

</div>
</div>

## Browse the hub

<div class="qh-rows">
<!-- QH:CATEGORIES -->
</div>

## Featured solutions

<div class="qh-grid">
<!-- QH:FEATURED -->
</div>

## What this hub covers

The [integrations section](integration/actions/asana-action-setup-guide/) has step-by-step OAuth and connector setup for each supported third-party service. Most guides follow the same pattern: register an OAuth app on the provider side, configure the redirect URI and scopes, then create the action connector in the AWS Quick console. The MCP implementations are complete CDK stacks you can deploy directly.

The [data sources section](integration/data-sources/databricks-unity-catalog-3lo-setup-guide/) covers connecting Quick to data platforms with per-user identity enforcement. The [Databricks Unity Catalog (3LO) guide](integration/data-sources/databricks-unity-catalog-3lo-setup-guide/) walks through the full setup. It covers the Databricks OAuth app connection, the workload identity federation policy, the Managed MCP Servers preview in the workspace, the Quick OAuth client application, and a 3LO data source with trusted identity propagation. With that setup, each user only sees the data their Unity Catalog permissions allow.

The [infrastructure section](infrastructure/quick-terraform/) covers deployable building blocks for running Quick. The [Terraform module](infrastructure/quick-terraform/) bootstraps an AWS Quick account with AWS IAM Identity Center from scratch, handling the account subscription, admin user, group membership, and IAM roles in a single `terraform apply`. The [custom domain redirect](infrastructure/quick-custom-domain-redirect/) is a CDK app that points a domain you own at your Quick sign-in URL. It uses a CloudFront Function, an ACM certificate, and Route 53 alias records.

The [infrastructure section](infrastructure/observability-agent/) also covers day-2 operations. A CloudWatch-based observability MCP server exposes chat logs, feedback, agent hours, Quick Sight metrics, and CloudTrail audit data through natural language queries in Quick itself. A [row-level security dataset-shaping example](infrastructure/rls-dataset-shaping/) shows how to secure Quick Sight data. For onboarding, the [AWS Quick Admin Buddy MCP](infrastructure/aws-quick-admin-buddy-mcp/) is the backend of the Admin Onboarding Buddy skill. It's an AgentCore-hosted MCP server, deployed with one CloudFormation template, that creates and shares action connectors and knowledge bases from a chat with Quick.

The [desktop section](quick-desktop-oidc-cognito-setup/) covers [enterprise desktop sign-in](https://docs.aws.amazon.com/quick/latest/userguide/desktop-enterprise-setup.html){:target="\_blank"}. By default, the desktop connector reuses your web sign-in, so no OIDC provider is needed. The optional dedicated identity provider configuration is for accounts that use local users or IAM Identity Center without a federated IdP. For it, the CDK stack deploys Amazon Cognito as the OIDC provider, with a user invitation flow and MFA configuration.

The [use cases section](examples/actuarial-analysis-solution/) has complete, deployable solutions covering chat agent embedding, document generation, compliance automation, and operational dashboards.

## Workshops

| Workshop                                                                                                                                                 | What you build                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [AWS Quick Flows](https://catalog.us-east-1.prod.workshops.aws/workshops/a8484e57-2e30-40ee-bd98-0122f0d05acc){:target="\_blank"}                     | Workflow automation with AI decision-making, customer support triage, and agent-backed flows |
| [A Complete Guide to AWS Quick](https://catalog.workshops.aws/amazon-quick-suite-workshop/en-US){:target="\_blank"}                                   | Data connections, dashboards, chat agents, spaces, and app building                          |
| [AWS Quick Administration Workshop](https://catalog.us-east-1.prod.workshops.aws/workshops/767bc5b8-1d33-40e2-8969-f8653db64756/en-US){:target="\_blank"} | Identity and permissions, network controls, data governance, capacity, approval flows, observability, and branding |
| [Build production agent skills on AWS Quick](https://catalog.us-east-1.prod.workshops.aws/workshops/81cb0167-8214-4a0b-8e88-9af25f8e491c/en-US){:target="\_blank"} | Production agent skills that run on demand or on a schedule, skill security audits, and LLM-as-a-judge evaluation |

## Links

<div class="qh-links">
<a class="qh-link" href="https://docs.aws.amazon.com/quick/latest/userguide/" target="_blank" rel="noopener">
  <span class="qh-link__name">Documentation</span>
  <span class="qh-link__host">docs.aws.amazon.com/quick</span>
</a>
<a class="qh-link" href="https://aws.amazon.com/quick/features/" target="_blank" rel="noopener">
  <span class="qh-link__name">Features</span>
  <span class="qh-link__host">aws.amazon.com/quick/features</span>
</a>
<a class="qh-link" href="https://aws.amazon.com/quick/faqs/" target="_blank" rel="noopener">
  <span class="qh-link__name">FAQs</span>
  <span class="qh-link__host">aws.amazon.com/quick/faqs</span>
</a>
<a class="qh-link" href="https://aws.amazon.com/quick/pricing/" target="_blank" rel="noopener">
  <span class="qh-link__name">Pricing</span>
  <span class="qh-link__host">aws.amazon.com/quick/pricing</span>
</a>
<a class="qh-link" href="https://quicksight.aws.amazon.com/" target="_blank" rel="noopener">
  <span class="qh-link__name">Sign in</span>
  <span class="qh-link__host">quicksight.aws.amazon.com</span>
</a>
<a class="qh-link" href="https://community.amazonquicksight.com/" target="_blank" rel="noopener">
  <span class="qh-link__name">Community</span>
  <span class="qh-link__host">community.amazonquicksight.com</span>
</a>
<a class="qh-link" href="https://www.youtube.com/@AmazonQuickSuite" target="_blank" rel="noopener">
  <span class="qh-link__name">YouTube</span>
  <span class="qh-link__host">youtube.com/@AmazonQuickSuite</span>
</a>
</div>

## Contributing

See [How to Contribute](HOW-TO-CONTRIBUTE.md).
