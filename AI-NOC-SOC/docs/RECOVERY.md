# Dashboard backup and recovery

## Baseline

Maintain encrypted/private copies of dashboard JSON, image evidence, manifests and vetted deployment configuration. The Phase 5.10 set includes six operational dashboards, two historical Command Center copies and three PNGs. The latest Command Center export was separately checked for seven expected strings. Keep the older copies rather than overwriting them.

## Verification

From the private export directory:

```bash
sha256sum -c phase-5.10-dashboards.sha256
for f in *.json; do python3 -m json.tool "$f" >/dev/null || break; done
```

When adding new files, create a new dated manifest after checking the existing baseline; a new manifest must not be mistaken for independent verification of old bytes.

## Recovery rehearsal

1. Verify the backup manifest before import.
2. Import the JSON into a dedicated Recovery Testing folder with a distinct title and UID. Never overwrite a production dashboard.
3. Map the data source if prompted; a prompt is not always required when a valid local binding exists.
4. Validate all panels, navigation and query time ranges against the original.
5. Keep the navigation tag off recovery-test copies. Record the test result and capture evidence.
6. Remove only the test copy if desired and explicitly confirmed.

The Network Performance dashboard import was performed in the existing instance and displayed data. A complete restoration to another host and a new Command Center recovery rehearsal are still pending. Dashboard JSON does not replace Grafana database, data-source, secret, plugin, alert-rule, Prometheus or Wazuh data backups. Plan those separately.

Reference: [Grafana dashboard import](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/).
