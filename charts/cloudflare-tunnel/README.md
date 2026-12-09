# cloudflare-tunnel

![Version: 0.7.0](https://img.shields.io/badge/Version-0.7.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

Creation of a cloudflared deployment - a reverse tunnel for an environment

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| args | list | `[]` |  |
| cloudflare.account | string | `""` |  |
| cloudflare.enableWarp | bool | `false` |  |
| cloudflare.existingSecret | string | `""` | Name of an existing Secret holding the tunnel credentials in a `credentials.json` key; when set, the chart creates no Secret. |
| cloudflare.ingress | list | `[]` |  |
| cloudflare.secret | string | `""` |  |
| cloudflare.tunnelId | string | `""` |  |
| cloudflare.tunnelName | string | `""` |  |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"cloudflare/cloudflared"` |  |
| image.tag | string | `"latest"` |  |
| imagePullSecrets | list | `[]` |  |
| initContainers | list | `[]` | Init containers to add to the pod, rendered as given. They run before cloudflared starts. |
| livenessProbe | object | `{"failureThreshold":6,"httpGet":{"path":"/ready","port":2000},"initialDelaySeconds":10,"periodSeconds":10,"timeoutSeconds":3}` | Liveness probe for the cloudflared container. cloudflared reconnects to the edge on its own within seconds, so the kubelet restarts it only after `/ready` has failed for about a minute. Set it to `null` to remove the probe. To use another handler, such as `tcpSocket`, also set `httpGet: null`: Helm merges your probe into this default, and Kubernetes rejects a probe with two handlers. From a parent chart, `null` takes effect only with Helm 3.17.1 or later. |
| minReadySeconds | int | `0` | Minimum seconds a new pod must stay Ready before the Deployment counts it as available. 0 leaves it unset. |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| podAnnotations | object | `{}` |  |
| podDisruptionBudget | object | `{"minAvailable":1}` | Define the PodDisruptionBudget spec If not set then a PodDisruptionBudget will not be created |
| podSecurityContext.runAsNonRoot | bool | `true` |  |
| podSecurityContext.runAsUser | int | `65532` |  |
| readinessProbe | object | `{"failureThreshold":1,"httpGet":{"path":"/ready","port":2000},"periodSeconds":2}` | Readiness probe for the cloudflared container. `/ready` returns 200 only while cloudflared has an active connection to the Cloudflare edge. Remove it or change its handler with `null` as described for `livenessProbe`. |
| replicaCount | int | `2` |  |
| resources | object | `{}` |  |
| securityContext.allowPrivilegeEscalation | bool | `false` |  |
| securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| securityContext.readOnlyRootFilesystem | bool | `true` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.name | string | `""` |  |
| strategy | object | `{}` | The Deployment's update strategy, rendered as given. Empty leaves the Kubernetes default (RollingUpdate, 25% surge and unavailable). To have each new connector join the edge before an old one stops, use `{type: RollingUpdate, rollingUpdate: {maxSurge: 1, maxUnavailable: 0}}`. |
| tolerations | list | `[]` |  |
