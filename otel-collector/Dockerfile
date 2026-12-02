FROM us-docker.pkg.dev/cloud-ops-agents-artifacts/google-cloud-opentelemetry-collector/otelcol-google:0.165.2-r.1

COPY config.yaml /etc/otelcol-google/config.yaml

ENTRYPOINT ["/otelcol-google", "--config=/etc/otelcol-google/config.yaml"]
