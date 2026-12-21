# Alert Triage & False-Positive Tuning Playbook

## Initial Triage (True Positive vs. False Positive)
1. **Verify Source Context:** Check whether the source IP belongs to an internal monitoring job, authorized VAPT/retest runner, or unknown external client.
2. **Correlate HTTP Status Codes:** A burst of `400/403/401` responses indicates blocked/unsuccessful probes; `200/500` responses warrant immediate deeper investigation and backend log correlation.
3. **Check URL & Encoding Variants:** Note whether WAF rules caught the request upstream or if raw parameters reached the application server.
4. **Preserve Evidence:** Record timestamp (UTC), request path, rule ID, user agent, and source IP before escalating.

## Tuning Guidelines
- Add scoped allow-list child rules (higher rule ID, lower `level`) for verified internal health checks rather than weakening the parent detection regex.
- Test every rule modification against both benign baseline logs and lab test entries using `wazuh-logtest`.
- Document rule exceptions with owner, reason, and review date.
