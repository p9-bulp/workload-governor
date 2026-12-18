# Staging chart overrides

This small override demonstrates staging image selection, resource requests,
and service exposure without copying the chart's full defaults. It uses keys
defined in [`helm/workload-governor/values.yaml`](../../helm/workload-governor/values.yaml).
The copyable file is [`staging-values.yaml`](staging-values.yaml).

Replace the example image tag and hostname with values for your staging
environment. The example does not create a cluster or require credentials.

From the repository root, render the chart locally and inspect the generated
manifests:

```bash
helm template workload-governor-staging ./helm/workload-governor \
  --namespace workload-governor-staging \
  --values docs/helm-charts/staging-values.yaml
```

To ask Helm to validate the rendered manifests against the target Kubernetes
API without installing anything, use a configured staging context:

```bash
helm upgrade --install workload-governor-staging ./helm/workload-governor \
  --namespace workload-governor-staging \
  --values docs/helm-charts/staging-values.yaml \
  --dry-run=server
```

The server-side dry run contacts the selected cluster but does not apply the
release. The `helm template` command is fully local.
