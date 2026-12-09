# Dashboards

The `Trivy - Vulnerability Management` dashboard (uid `trivy-vulnerabilities`) is no longer kept here.
It is maintained in the owner's Grafana configuration repository, which is now its single source.
The copy that used to be in this folder was out of date.

To use it in your own stack, export it from a Grafana instance that has it
(Dashboard → Export → Export as JSON, with "Export for sharing externally") and put the JSON in this folder.
`scripts/deploy-dashboards.sh` deploys every `*.json` file here and does nothing when there are none.
