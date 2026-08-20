# Changelog

All notable changes to this dashboard are documented here.

## [1.1.0] - 2026-08-20
### Added
- Interactive filter controls panel (MITRE Tactic / Technique / Agent) that cross-filters every panel on the dashboard
- Severity metric panel for High/Critical alerts (`rule.level >= 12`)
- Severity distribution donut chart (Low / Medium / High / Critical)
- Rule description column in the Top Techniques table for extra context

### Changed
- Reorganized panel layout: filters → key metrics → severity → trend/breakdown charts
- Increased dashboard auto-refresh interval from 30s to 60s

## [1.0.0] - 2026-08-20
### Added
- Initial release: index pattern for `wazuh-alerts-*`
- Total MITRE-tagged alerts metric
- Alerts by tactic (bar chart)
- Top MITRE techniques (table)
- Tactic vs technique heatmap
- Top agents triggering ATT&CK alerts (table)
- Alerts over time by tactic (stacked area chart)
- Author/branding markdown panel
