# Template-only fixture

```yaml
repo_health:
  hardening:
    opt_out:
      H-BR-05: {reason: No pull requests in this fixture}
      H-BR-06: {reason: No owners in this fixture}
      H-WF-11: {reason: This fixture exercises a weekly run only}
      H-DP-01: {reason: No dependency update service in this fixture}
      H-DP-03: {reason: No dependency review on pull requests in this fixture}
      H-CC-01: {reason: No policy document in this fixture}
      H-MN-05: {reason: No Scorecard job in this fixture}
```
