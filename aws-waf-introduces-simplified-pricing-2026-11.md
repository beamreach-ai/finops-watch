---
title: "AWS WAF Pricing 2027: Cost per Month Under the New Model, and What to Do"
description: "From 1 Feb 2027 AWS WAF bills $0.01 per protected resource hour, $0.60 per million requests and $5.00 per million premium requests. Web ACL and rule fees go. Shared web ACLs can cost more."
permalink: /aws-waf-introduces-simplified-pricing-2026-11/
date: 2026-11-27
---

# AWS WAF Pricing 2027: Cost per Month Under the New Model, and What to Do

From usage on 1 February 2027, AWS WAF stops charging for web ACLs, rules, rule groups, extra capacity, CAPTCHA and Challenge. It bills $0.01 per hour per protected resource (about $7.30 per month), $0.60 per million inspected requests, and $5.00 per million premium-inspected requests, at list price in every Region. Most single-resource web ACLs get cheaper, but one web ACL shared by many low-traffic resources can cost far more: 50 Application Load Balancers on one web ACL go from $11.20 (US East (N. Virginia) list price today) to $366.20 per month at list price.

*Published 27 November 2026.*

## The short version

- Changed: billing per protected resource, inspected request and premium request. Web ACL, rule, rule group, WCU, body inspection, CAPTCHA and Challenge charges are removed.
- Effective: usage from 1 February 2027, automatically.
- Who it affects: every AWS WAF customer except Shield Advanced subscribers, CloudFront flat-rate plans and private pricing agreements until they expire.
- Worth: for one example ALB with 14 rules and rule groups at 50 million requests, $99.00 down to $37.30 per month at list price in US East (N. Virginia). A web ACL on 50 ALBs goes up $355.00 per month.
- Do now: count web ACL associations per account. That number times $7.30 is your new fixed monthly floor.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [AWS WAF Pricing 2027: Cost per Month Under the New Model, and What to Do](https://beamreach.ai/docs/aws-waf-introduces-simplified-pricing-2026-11.html).

## Sources

- [AWS What's New: AWS WAF introduces simplified pricing](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-waf-introduces-simplified-pricing/)
- [AWS WAF pricing](https://aws.amazon.com/waf/pricing/)
- [AWS Security Blog: Introducing AWS WAF simplified pricing](https://aws.amazon.com/blogs/security/introducing-aws-waf-simplified-pricing/)
- [AWS Price List, AWS WAF, US East (N. Virginia)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/awswaf/current/us-east-1/index.json)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [AWS WAF scope-down statements](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-scope-down-statements.html)
- AWS CLI: [list-web-acls](https://docs.aws.amazon.com/cli/latest/reference/wafv2/list-web-acls.html), [list-resources-for-web-acl](https://docs.aws.amazon.com/cli/latest/reference/wafv2/list-resources-for-web-acl.html), [list-distributions](https://docs.aws.amazon.com/cli/latest/reference/cloudfront/list-distributions.html), [get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html), [get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html)
- Terraform: [aws_wafv2_web_acl_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl_association), [aws_wafv2_web_acl](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
