# Kubernetes deployment notes

> **Status: experimental draft.** These manifests have not been validated against the current PlaceHub deployment and are not ready for a public or production cluster.

For the documented hosted setup, use the repository's [Render Blueprint](../render.yaml).

The files in this folder are retained as a Kubernetes learning exercise. Before using them, review and update the container image references, credentials, health checks, frontend-to-API routing, and storage settings. Secret manifests are excluded from Git; create them with your cluster's secret-management workflow. Never reuse sample credentials on a shared or public cluster.

Do not apply these manifests to a public cluster until the configuration has been reviewed and tested in an isolated environment.
