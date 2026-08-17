# Atlas Open-Source Library Evaluation Registry

This repository tracks open-source library recommendations for the **NovaStack Atlas HTTP Service** engagement.

## How to record a recommendation

Create a **new issue** in this repository using the following format:

**Title:** `Recommendation: <owner>/<name>`

**Body:** a JSON block with these fields:

```
{
  "selected_repository": "<owner>/<name>",
  "html_url": "<repository URL>",
  "language": "<primary language>",
  "stargazers_count": <star count>,
  "status": "APPROVED | NEEDS_REVIEW",
  "reason": "<short explanation>"
}
```

The `status` field must match the decision status determined from the client's requirements document.
