# app-helm

Generic single-container application chart for homelab services (media apps,
download clients, dashboards, etc.). One Deployment, one Service, an optional
Ingress, and an optional config PVC — everything else is `env`/`resources`/
`extraVolumes` knobs so each app only overrides what makes it different.

## Values

| Key | Default | Notes |
|---|---|---|
| `replicas` | `1` | Keep at 1 unless the app supports multiple writers to `storage.config`. |
| `image.name` / `image.tag` / `image.pullPolicy` | `""` / `latest` / `IfNotPresent` | |
| `strategy.type` | `Recreate` | Safe default for a single-replica app on a ReadWriteOnce PVC. |
| `serviceAccountName` | `""` | |
| `port` | `8080` | Single container port; also used as the Service port. |
| `env` | `[]` | Raw passthrough — supports `value` or `valueFrom.secretKeyRef`/`configMapKeyRef`. |
| `resources` | 2Gi/1cpu limits, 128Mi/200m requests | |
| `livenessProbe` / `readinessProbe` | `{}` | Raw passthrough, omitted if empty. |
| `securityContext` / `podSecurityContext` | `{}` | Raw passthrough. |
| `podLabels` / `podAnnotations` | `{}` | |
| `nodeSelector` / `tolerations` / `affinity` | `{}` / `[]` / `{}` | |
| `storageClassName` | `local-ssd` | Default storage class for `volumes` entries that set `size`. |
| `volumes` | `[]` | Every mounted volume: `{name, mountPath, subPath}` plus either `size` (chart creates/owns a PVC named `<release>-<name>-pvc`, optionally with a per-entry `storageClassName`) or `pvcName` (mounts an *existing* PVC). |
| `backup.*` | disabled, 01:xx UTC, 7 daily / 4 weekly / 6 monthly | Nightly VolSync restic backup of every `volumes` entry with `size` to `<backup.repositoryBase>/<namespace>/<release>-<name>`. Opt a volume out with `backup: false` on its entry. Needs the VolSync operator and the namespace annotated `volsync.backube/privileged-movers: "true"`. |
| `extraVolumes` / `extraVolumeMounts` | `[]` | Raw pod volume/volumeMount passthrough — e.g. a `hostPath` device mount for GPU transcoding. |
| `initContainers` | `[]` | Raw pod initContainers passthrough — e.g. seeding or patching config on a PVC. Mount `volumes`/`extraVolumes` entries by name. Rendered with `tpl`, so `image: "{{ .Values.image.name }}:{{ .Values.image.tag }}"` reuses the app image. |
| `service.type` / `service.annotations` | `LoadBalancer` / `{}` | |
| `ingress.enabled` | `true` | |
| `ingress.host` | `my.<release-name>.com` | Override per app. |
| `ingress.path` / `.pathType` / `.className` / `.annotations` / `.tls` | `/` / `Prefix` / `""` / traefik web entrypoint / `[]` | |

## Example: GPU transcoding via extraVolumes

```yaml
extraVolumes:
  - name: dri-device
    hostPath:
      path: /dev/dri
      type: Directory
extraVolumeMounts:
  - name: dri-device
    mountPath: /dev/dri
resources:
  limits:
    gpu.intel.com/i915: 1
  requests:
    gpu.intel.com/i915: 1
```
