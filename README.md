# Wazuh MITRE ATT&CK Overview Dashboard

**Author:** Hristo Rachev
**Contact:** rachev1979@gmail.com

A ready-to-import OpenSearch Dashboards (Kibana) dashboard for **Wazuh 4.7+** that visualizes security alerts mapped to the [MITRE ATT&CK](https://attack.mitre.org/) framework.

## Requirements

- Wazuh **4.7 or later**
- Index pattern `wazuh-alerts-*` with `timestamp` as the time field (created automatically by the Wazuh indexer)
- Wazuh rules with MITRE mappings enabled (this is the default for most of the built-in Wazuh ruleset — alerts are tagged with `rule.mitre.id`, `rule.mitre.tactic`, and `rule.mitre.technique` when a matching rule fires)

## Installation

1. Open the Wazuh dashboard in your browser.
2. Go to **Stack Management → Saved Objects → Import**.
3. Select `wazuh_mitre_attack_dashboard.ndjson`.
4. Once imported, open **Dashboard** and select **"Wazuh - MITRE ATT&CK Overview"**.

If prompted about the index pattern already existing, choose to overwrite or keep the existing one — either works, since the panels reference the pattern by name (`wazuh-alerts-*`), not by a fixed index.

## What's included

The import contains **1 index pattern**, **9 visualizations**, and **1 dashboard** that combines them.

| Panel | Visualization type | What it shows |
|---|---|---|
| **Filters (Tactic / Agent / Technique)** | Interactive input controls | Dropdown selectors that cross-filter *every panel* on the dashboard by MITRE tactic, technique, or agent — no need to edit queries manually. |
| **MITRE ATT&CK - Total Tagged Alerts** | Metric | Total count of alerts that have a MITRE ATT&CK mapping (`rule.mitre.id` exists). |
| **MITRE ATT&CK - High/Critical Severity Alerts** | Metric | Count of MITRE-tagged alerts with `rule.level >= 12`, colour-coded so it's immediately visible when this is non-zero. |
| **MITRE ATT&CK - Severity Distribution** | Donut chart | Breaks down MITRE-tagged alerts into Low / Medium / High / Critical severity bands, colour-coded (green → amber → red → purple). |
| **MITRE ATT&CK - Alerts by Tactic** | Horizontal bar chart | Alert volume grouped by ATT&CK **tactic** (e.g. Initial Access, Execution, Persistence, Privilege Escalation, Exfiltration). |
| **MITRE ATT&CK - Top Agents Triggering ATT&CK Alerts** | Data table | Ranks monitored agents/endpoints by number of MITRE-tagged alerts, alongside the maximum `rule.level` (severity) observed per agent. |
| **MITRE ATT&CK - Alerts Over Time by Tactic** | Stacked area chart | Time-series trend (default range: last 7 days) of alert volume, broken down by tactic. |
| **MITRE ATT&CK - Tactic vs Technique Heatmap** | Heatmap | Cross-tabulates tactics against specific techniques. |
| **MITRE ATT&CK - Top Techniques** | Data table | Top 20 specific ATT&CK techniques, ranked by alert count, with a sample rule description for context. |

All panels (except the filter controls) are filtered to only include alerts where `rule.mitre.id` exists, so the dashboard stays focused on ATT&CK-relevant activity rather than all alerts.

### Using the filters

The **Filters** panel at the top lets you narrow the entire dashboard interactively:
- Select one or more **tactics** to see only that stage of the attack lifecycle
- Select a **technique** to drill into a specific TTP
- Select an **agent** to focus on a single endpoint

Selections apply to all panels simultaneously — no manual query editing required.

## Notes

- The dashboard uses a default time range of the **last 7 days** with a **60-second auto-refresh**; both are adjustable from the dashboard toolbar after import.
- If the dashboard appears empty after import, confirm that:
  - Your `wazuh-alerts-*` indices actually contain documents with a `rule.mitre` object (check via **Discover**).
  - The custom/decoder rules you use have `<mitre><id>...</id></mitre>` tags defined — this is standard in the default Wazuh ruleset but may be missing from fully custom rules.
- Field names assume the standard Wazuh 4.7+ alert schema (`rule.mitre.id`, `rule.mitre.tactic`, `rule.mitre.technique`, `agent.name`, `rule.level`, `timestamp`). If you're on an older Wazuh version with a different schema, the field names may need adjusting.

## License

Feel free to use, modify and redistribute for your own Wazuh deployments.

---
*Built by [Hristo Rachev](mailto:rachev1979@gmail.com)*
