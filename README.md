# Wazuh SIEM Custom Detection Engineering & Log Analysis

Custom Wazuh SIEM XML detection rules mapped to MITRE ATT&CK parent categories for monitoring web application and API logs for OWASP Top 10 and AuthN/AuthZ attack indicators, paired with an alert triage playbook.

## Directory Tree
```text
wazuh-custom-detection-rules/
|-- .gitignore
|-- LICENSE
|-- README.md
|-- docs/
|   `-- tuning_and_triage_playbook.md
|-- rules/
|   `-- local_rules.xml
`-- test-logs/
    `-- sample_attack_logs.txt
```

## Rule Inventory
| Rule ID | Detection Focus | Level | MITRE ATT&CK | Correlation / Trigger |
| :--- | :--- | :--- | :--- | :--- |
| `100101` | Potential SQL Injection Pattern | 10 | `T1190` | Web log regex match (PCRE2) |
| `100102` | Potential Cross-Site Scripting (XSS) | 8 | `T1190` | Web log regex match (PCRE2) |
| `100103` | Potential OS Command Injection Pattern | 12 | `T1059` | Web log regex match (PCRE2) |
| `100104` | Repeated HTTP 403/404 Enumeration (IDOR Indicator) | 8 | `T1190` | Frequency 10 / 60s, same source IP |
| `100105` | Repeated HTTP 401 Responses (AuthN Brute-Force Indicator) | 10 | `T1110` | Frequency 8 / 60s, same source IP |

## Validation Steps
1. Copy rules from `rules/local_rules.xml` into `/var/ossec/etc/rules/local_rules.xml` on your Wazuh manager.
2. Validate syntax and decoder matching with `/var/ossec/bin/wazuh-logtest` using authorized lab test inputs derived from `test-logs/sample_attack_logs.txt`.
3. Restart Wazuh manager after verification: `sudo systemctl restart wazuh-manager`.
