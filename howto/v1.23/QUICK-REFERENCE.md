# TIBCO Platform 1.23.0 Quick Reference (EKS)

Use this page alongside the [1.23.0 release notes](../../releases/v1.23.0), the shared [EKS CP + DP setup guide](../how-to-cp-and-dp-eks-setup-guide), and the [official 1.23.0 documentation](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Default.htm).

## Upgrade sequence from 1.22.0

1. Back up Aurora PostgreSQL, Helm values, Kubernetes secrets, and record `helm history`.
2. For custom registries, mirror the 1.23.0 images from the official artifact manifests before upgrading.
3. Run the official [1.23.0 upgrade assistant](https://github.com/TIBCOSoftware/tp-helm-charts/tree/main/scripts/1.23.0). It requires a deployed Control Plane at `app_version` 1.22.0.
4. Upgrade decoupled Control Plane capability charts using the exact artifact versions.
5. Upgrade Data Plane infrastructure and capabilities through the Control Plane UI; prefer its generated commands.
6. Verify chart versions and workload health. Check that the existing registry now appears as the default global container registry named `subscription` (Data Plane-specific registries appear as `dp-<data plane name>`).

The assistant requires Bash 4+, yq 4.45.4+, Helm 3.17+ and jq 1.8+ for Helm flows, and kubectl for readiness checks. It defines no 1.23.0-specific values transformations; your 1.22.0 values are carried over unchanged. Review values and custom-registry image contents before use.

## 1.23.0 reference chart versions

| Chart | Version |
|---|---:|
| `tibco-cp-base` | 1.23.0 |
| `tibco-cp-bw` / `tibco-cp-flogo` / `tibco-cp-devhub` | 1.23.0 |
| `tibco-cp-hawk` / `tibco-cp-messaging` | 1.23.7 / 1.23.8 |
| `tibco-cp-mcp-hub` / `tibco-cp-addon-eventprocessing` | 1.23.0 / 1.23.0 |
| `tibco-cp-ai-agent` / `tibco-cp-bc` (new) | 1.23.0 / 1.0.0 |
| `dp-configure-namespace` / `dp-core-infrastructure` | 1.23.5 / 1.23.5 |
| `tibco-developer-hub` | 1.23.8 |
| `tp-dp-monitor-agent` / `o11yservice` | 1.23.11 / 1.23.33 |
| `jaeger` / `opentelemetry-collector` | 4.8.5 / 0.156.10 |
| EMS / ActiveSpaces charts | `msg-ems-tp` 1.23.8 / `msg-activespaces-tp` 1.23.8 |

Consult all 1.23.0 artifact files for charts not listed here and for the exact images to mirror.

## 1.23 operations to account for

- Requirements changed: Kubernetes 1.37 certified (was 1.35); PostgreSQL 17.x listed (was 16); Traefik 3.7.13 (was 3.3.4); ALB (AWS Load Balancer) 3.5.0 added for Control Plane and Data Plane. This workshop provisions Aurora PostgreSQL 17.7 (the Aurora 17 LTS release; the official `tp-helm-charts` EKS workshop still uses 16.8). Confirm with TIBCO before you upgrade an existing Aurora 16 database.
- AWS ALB is now a Data Plane ingress controller type in registration and capability configuration. It requires the `alb.ingress.kubernetes.io/certificate-arn` annotation (plus `alb.ingress.kubernetes.io/group.name` to reuse an existing load balancer). The workshop's default ALB + Traefik/NGINX path is unchanged.
- The shared guides install `aws-load-balancer-controller` chart 3.5.0 (controller v3.5.0, as in the official EKS workshop). That meets the Flogo requirement of controller 2.14.1 or later. To upgrade an existing 1.6.0 install, apply the controller CRDs first and check the IAM policy; see Part 2 of the CP+DP guide.
- BW6 REST Swagger UI behind ALB needs `BW_JAVA_OPTS="-Dbw.rest.swagger.doc.prefix=/<app-path-prefix>"` (AMBW-60869).
- Multiple global container registries: select one per Data Plane at registration or later. Push images to every registry you add.
- TESSA write operations are removed; TESSA is read-only. TESSA can be deployed on a self-hosted Control Plane with `tibco-cp-ai-agent`.
- New optional `tibco-cp-base` values (`db_type`, `metricsProvider`, `auditserver.mode`, `tp-cp-prometheus.server.persistentVolume`) default to the 1.22 behavior. To move Prometheus to a dedicated gp3 volume, follow the chart comment: delete the `prometheus-2` StatefulSet with `--cascade=orphan` first; EFS is not supported for it.
- Keep the EKS-specific Aurora `rds.force_ssl` configuration, EFS/EBS storage, and AWS identity prerequisites. Confirm EKS availability for the selected Kubernetes version.

## Known issue checks

- AMBW-60869: BW6 Swagger UI does not load behind ALB by default; set the Swagger doc prefix.
- BW-23566: "App Status == Not Ready" alert email omits the status; use a descriptive alert name and description.
- PCP-26770: for a FULL MCP gateway on external PostgreSQL, use Upgrade, not Redeploy.
- PCP-25998: log download returns 404 on a not-yet-upgraded Data Plane; upgrade the Data Plane and its observability capability.
- PCP-16403: removing `use-forwarded-header:true` from `dp-config-aws-nginx-ingress-nginx-controller` breaks the BW app Swagger UI; no workaround.

Review the [official known issues](https://docs.tibco.com/pub/platform-cp/1.23.0/doc/html/Release-Notes/known-issues.htm) before upgrading.
