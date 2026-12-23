---
title: "Automatic lead distribution on AWS"
translationKey: "distribuicao-de-leads"
date: 2021-04-03
apenasAno: true
description: "Every contact that comes in through the website is routed on its own, following the sales team's rules."
portfolio:
  ordem: 5
  periodo: "Apr–Jul 2021"
  destaque: false
  serve: "sales teams that still split contacts by hand."
  stack: ["Python", "AWS Lambda", "DynamoDB", "CloudWatch", "Webhooks", "OAuth 2.0"]
---

**Request.** A sales team received leads through website forms and needed each one to reach the right person without splitting the list by hand. I joined to change the distribution rules of an existing automation and stayed on for support.

**What I did.** The CRM notifies AWS through a webhook for every new lead. A Python Lambda function applies the rules (such as the state of origin) and sends the lead back to the CRM through its API, already as an opportunity. DynamoDB stores the CRM's OAuth 2.0 token, renewed by another function, and CloudWatch alarms flag failures.

I changed the rules on the live system after backing everything up. When leads stopped becoming opportunities, the logs showed the cause: the token had expired. I generated a new authorization with the client on a call, so the team understood the problem.
