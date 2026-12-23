# nginx

![Version: 2.6.1](https://img.shields.io/badge/Version-2.6.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.6.1](https://img.shields.io/badge/AppVersion-2.6.1-informational?style=flat-square)

A Helm chart for nginx

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| oci://acrarolibotnonprod.azurecr.io/helm/infra | mclabels | 1.0.1 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| additionalPodAnnotations | object | `{}` | Use this property in order to add custom annotations to the Pod |
| authorization.domain | string | `"example"` | Your authorization domain |
| authorization.enabled | bool | `true` | Use authroization mechanism |
| authorization.stripTokenQueryParam | bool | `false` | Remove the `token` query parameter before proxying to the backend in the default `location /`. OPA still validates it (it reads the original query), but the backend never receives it, so it cannot be echoed into responses, upstream logs or caches. Custom locations can do the same with `include strip_token_param.conf;` (see README). |
| authorization.url | string | `"http://localhost:8181/v1/data/http/authz/decision"` | Authorization endpoint |
| backend.enabled | bool | `true` | Enable or disable the backend service |
| backend.host | string | `""` | Backend service name for proxy_pass |
| backend.port | int | `8080` | Backend service port |
| caKey | string | `"ca.crt"` | Key in the CA secret that contains the certificate data |
| caPath | string | `"/usr/local/share/ca-certificates"` | Path where the CA certificate will be mounted in the container |
| caSecretName | string | `""` | Name of the Kubernetes secret containing the CA certificate |
| cloudProvider | object | `{"dockerRegistryUrl":"my-registry-url","flavor":"openshift","imagePullSecretName":"imagepullsecret"}` | Specify the cloud provider where the chart is being deployed |
| cloudProvider.dockerRegistryUrl | string | `"my-registry-url"` | URL of the Docker registry to pull images from |
| cloudProvider.flavor | string | `"openshift"` | Specify the flavor of the deployment |
| cloudProvider.imagePullSecretName | string | `"imagepullsecret"` | Name of the Kubernetes secret containing the image pull credentials |
| enabled | bool | `true` | Enable or disable the deployment of this chart |
| environment | string | `"development"` | Specify the environment for this deployment |
| extraVolumeMounts | list | `[]` | List of extra volumeMounts that are added to the NGINX container |
| extraVolumes | list | `[]` | List of extra volumes that are added to the Deployment |
| fluentbit.accessLog.exclude.enabled | bool | `false` | Drop matching access-log records before metrics are derived and before forwarding, so probe traffic neither skews the metrics nor reaches Loki. For probes that hit the main server — the kubelet's `/nginx_status` is already unlogged by the image. |
| fluentbit.accessLog.exclude.key | string | `"$Attributes['url.path']"` | Fluent Bit record accessor the exclude regex is matched against. Must be a field of the decoded JSON access log. |
| fluentbit.accessLog.exclude.regex | string | `"^/(health|healthz|live|livez|liveness|ready|readyz|readiness|nginx_status)$"` | Regex matched against `key`; records that match are dropped. Covers the common liveness/readiness path spellings. Only used when enabled. |
| fluentbit.accessLog.forward.clientErrors | bool | `true` | Forward client errors (4xx) to central Alloy. On by default: 4xx is usually the first sign of a broken client integration or a bad route. |
| fluentbit.accessLog.forward.serverErrors | bool | `true` | Forward server errors (5xx) to central Alloy. On by default so incident-relevant logs reach Loki with no configuration. |
| fluentbit.accessLog.forward.statusCodes | list | `[]` | Extra explicit status codes to forward beyond the error classes, e.g. [429, 499]. Everything not matched by any rule is dropped. |
| fluentbit.accessLog.metrics.enabled | bool | `true` | Derive Prometheus metrics from the access log and serve them on the merged /metrics endpoint. When false, no metrics blocks are rendered. |
| fluentbit.accessLog.metrics.filters | list | per-status-code counter + request_time histogram (see values.yaml) | Fluent Bit filter entries (tpl-rendered) that derive metrics from the access log, spliced into the sidecar's `pipeline.filters`. Replacing this replaces both defaults. WARNING: never label by high-cardinality fields (path, query, client IP, user-agent) — it can OOM the sidecar. |
| fluentbit.accessLog.metrics.port | int | `2021` | Port on which Fluent Bit serves the merged /metrics endpoint. When enabled, this becomes the pod's advertised scrape port (mclabels.prometheus.port). |
| fluentbit.accessLog.metrics.scrapeExporter | bool | `true` | Scrape the existing nginx-prometheus-exporter and merge its series into the endpoint, preserving the stub_status gauges. |
| fluentbit.accessLog.stdoutReadable | bool | `true` | When true, nginx writes a human-readable (combined-style) access log to stdout for kubectl logs; the JSON log always goes to Fluent Bit over syslog. When false, stdout also receives the JSON format. |
| fluentbit.accessLog.syslogPort | int | `5514` | UDP port on loopback where Fluent Bit's syslog input listens and to which nginx forwards its JSON-formatted access log. |
| fluentbit.debug.enabled | bool | `false` | Print the log stream to the sidecar's own stdout (`kubectl logs <pod> -c fluent-bit`). Prints the records handed to the OTLP output; `stages` add earlier snapshots. Off by default — it prints every record the sidecar handles. |
| fluentbit.debug.logLevel | string | `"info"` | Fluent Bit's service log level while debug is enabled. `debug` reports plugin-level decisions, `trace` is extremely verbose. When debug is disabled the level is always `info`. |
| fluentbit.debug.stages.parsed | bool | `true` | Dump records once the body is decoded, before the metrics and forwarding filters. Shows the fields the rest of the pipeline sees; a record still holding a raw `message` means the decode failed. |
| fluentbit.debug.stages.received | bool | `false` | Dump records as they arrive from nginx, before the body is decoded. Answers "is nginx delivering anything, and is the syslog envelope what Fluent Bit expects" — the only stage that shows lines the parser later rejects. |
| fluentbit.enabled | bool | `false` | Enable the optional Fluent Bit log-processing sidecar (off by default). When on, the central log-scraping label is forced off, and the pod's advertised Prometheus port moves to Fluent Bit's merged /metrics endpoint if accessLog.metrics is also on. |
| fluentbit.errorLog.enabled | bool | `true` | Ship nginx error logs through a separate Fluent Bit pipeline (syslog input, plaintext parser, severity filter, OTLP output). Independent of the access-log pipeline. Only takes effect when fluentbit.enabled is also true. |
| fluentbit.errorLog.minLevel | string | `"warn"` | Forward error-log records at or above this severity, applied natively by nginx's error_log directive (records below never leave nginx). Ordering: debug < info < notice < warn < error < crit < alert < emerg. The OSS image cannot emit `debug` (needs a debug-enabled build). |
| fluentbit.errorLog.syslogPort | int | `5515` | UDP port on loopback where Fluent Bit's error-log syslog input listens and to which nginx forwards its error log. Distinct from accessLog.syslogPort. |
| fluentbit.image.pullPolicy | string | `"IfNotPresent"` | Image pull policy for the Fluent Bit sidecar |
| fluentbit.image.repository | string | `"common/fluent-bit"` | Docker image name for the Fluent Bit sidecar |
| fluentbit.image.tag | string | `"5.0.7"` | Docker image tag for the Fluent Bit sidecar |
| fluentbit.lua.calls.allRecords | string | `""` | Global function invoked on every record that survived the parse guard and the exclude grep, before the metrics filters — the only position whose added fields `accessLog.metrics.filters` can reference. Sees every status code, not just the forwarded ones, and runs before query-parameter masking, so it handles unmasked query strings. Empty disables this position. |
| fluentbit.lua.calls.forwardedOnly | string | `""` | Global function invoked after the forwarding grep, on the records selected for shipping only — cheaper than `allRecords`, but too late to feed metrics. `record["Attributes"]` is still reachable. Empty disables this position. |
| fluentbit.lua.configMap.key | string | `""` | Key in that ConfigMap whose value is the script. Required when `name` is set. |
| fluentbit.lua.configMap.name | string | `""` | Name of an existing ConfigMap in the release namespace holding the script, mounted instead of `script` — for a script maintained outside this release. Editing it does not restart the sidecar (only the chart's own ConfigMap is checksummed into the pod template) and the mount is a subPath, which never updates in place: restart the pod to pick up a change. Empty means use `script`. |
| fluentbit.lua.enabled | bool | `false` | Run a custom Lua script over the access-log records — anything the chart's own values cannot express. Mounted at /fluent-bit/scripts/custom.lua and invoked at each position named under `calls`. Off by default; enabling it without naming a call fails the render. |
| fluentbit.lua.script | string | `""` | Inline Lua script (tpl-rendered, so it can reference `.Release.Name`, chart values, etc.) carried on the chart's own ConfigMap. One script serves both calls. Mutually exclusive with `configMap`; enabling the hook without exactly one source fails the render. |
| fluentbit.maskQueryParams | list | `["token"]` | Query parameters whose value is replaced with `[MASKED]` before a record leaves the sidecar. nginx logs the query verbatim in `url.query`, `url.full` and the request line in `Body` (and in the error log's request line), so a credential passed as `?token=` would otherwise reach Loki. Empty list disables masking. |
| fluentbit.output.logs.host | string | `""` | Host of the dedicated central Alloy OTLP logs endpoint Fluent Bit forwards to. Deliberately NOT reused from opentelemetry.exporterHost (that is the traces-only endpoint). Required when the sidecar is enabled. |
| fluentbit.output.logs.port | int | `4318` | Port of the central Alloy OTLP/HTTP logs endpoint. |
| fluentbit.output.logs.protocol | string | `"http"` | Protocol used to reach the OTLP logs endpoint (http or https). |
| fluentbit.resources.enabled | bool | `true` | Enable or disable resource limits and requests for the Fluent Bit sidecar |
| fluentbit.resources.value.limits.cpu | string | `"400m"` | CPU limit for the Fluent Bit sidecar |
| fluentbit.resources.value.limits.memory | string | `"128Mi"` | Memory limit for the Fluent Bit sidecar |
| fluentbit.resources.value.requests.cpu | string | `"100m"` | CPU request for the Fluent Bit sidecar |
| fluentbit.resources.value.requests.memory | string | `"128Mi"` | Memory request for the Fluent Bit sidecar |
| fullnameOverride | string | `""` | String to fully override fullname template |
| global.cloudProvider | object | `{}` | Global cloud provider configuration. |
| global.environment | string | `""` | Global environment setting. |
| global.ingress.domain | string | `""` | Domain name for the ingress. |
| global.metrics | object | `{}` | Configuration for metrics collection. |
| global.tracing | object | `{}` | Configuration for distributed tracing. |
| image.repository | string | `"common/nginx"` | Docker image name |
| image.tag | string | `""` | Docker image tag. If no value is specified, appVersion will be taken. |
| imagePullPolicy | string | `"IfNotPresent"` | Image pull policy for all containers in the deployment |
| ingress.additionalAnnotations | string | `nil` | Additional annotations for ingress |
| ingress.domain | string | `""` | Domain of ingress |
| ingress.enabled | bool | `false` | Expose NGINX as an Ingress |
| ingress.ingressClassName | string | `"nginx"` | Class name of ingress |
| ingress.ingressMapping[0] | object | `{"host":null,"path":"/","pathType":"Prefix"}` | Path of ingress |
| ingress.ingressMapping[0].host | string | `nil` | Host of ingress |
| ingress.ingressMapping[0].pathType | string | `"Prefix"` | Path Type of ingreaa |
| ingress.tls.enabled | bool | `false` | Use ingress over HTTPS |
| ingress.tls.secretName | string | `""` | Secret name of ingress that points to the relevant custom certificates |
| initialDelaySeconds | int | `60` | Initial delay in seconds before the prometheus exporter's liveness probe starts. Also the fallback for `livenessProbe.initialDelaySeconds` |
| livenessProbe.failureThreshold | int | `3` | Consecutive failures before the container is restarted |
| livenessProbe.initialDelaySeconds | int | the top-level `initialDelaySeconds` | Initial delay in seconds before the liveness probe starts. Falls back to the top-level `initialDelaySeconds` when unset (`0` is honored) |
| livenessProbe.periodSeconds | int | `10` | How often (in seconds) to perform the liveness probe |
| livenessProbe.timeoutSeconds | int | `1` | Seconds after which the liveness probe times out |
| mclabels.component | string | `"proxy-server"` |  |
| mclabels.environment | string | `"development"` |  |
| mclabels.logScraping | bool | `true` |  |
| mclabels.owner | string | `"common"` |  |
| mclabels.partOf | string | `"nginx"` |  |
| mclabels.prometheus.enabled | bool | `true` |  |
| mclabels.prometheus.port | int | `9113` |  |
| nameOverride | string | `""` | String to partially override fullname template (will maintain the release name) |
| nginx.allowedHeaders | string | `nil` | Allowed headers, default: * (comma-seperated, for the header: Access-Control-Allow-Headers) |
| nginx.allowedMethods | string | `nil` | Allowed methods, default: GET, OPTIONS (comma-seperated, for the header: Access-Control-Allow-Methods) |
| nginx.allowedOrigins | string | `nil` | Allowed origins, default: * (comma-seperated, for the header: Access-Control-Allow-Origin) |
| nginx.extensions.location.enabled | bool | `false` | Enable or disable the inclusion of an additional configuration file in the ROOT PATH context of NGINX configuration |
| nginx.extensions.location.fileName | string | `"location.conf"` | Name of the additional configuration file to be included in the NGINX root path configuration (should be mounted to the "config"/extensions directory) |
| nginx.extensions.server.enabled | bool | `false` | Enable or disable the inclusion of an additional configuration file in the SERVER context of NGINX configuration |
| nginx.extensions.server.fileName | string | `"server.conf"` | Name of the additional configuration file to be included in the NGINX configuration (should be mounted to the "config"/extensions directory) |
| nginx.maxAge | string | `nil` | Maximum age of the cache in seconds (for the header: Access-Control-Max-Age) |
| nginx.optionsMaxAge | string | `nil` | Maximum age of the OPTIONS cache in seconds (for the header: Access-Control-Max-Age) |
| nodePort | int | `30001` | Port to expose on each node for NodePort service type |
| opentelemetry.exporterPort | int | `4317` | OpenTelemetry Collector endpoint address exporterHost: "localhost" |
| opentelemetry.ratio | int | `10` | OpenTelemetry sampling ratio |
| opentelemetry.samplerMethod | string | `"AlwaysOff"` | OpenTelemetry sampling method |
| opentelemetry.serviceName | string | `"nginx"` | OpenTelemetry service name to be associated your NGINX application |
| port | int | `8080` | Port on which the application will listen |
| prometheusExporter.enabled | bool | `true` | Enable or disable the Prometheus exporter sidecar |
| prometheusExporter.image.pullPolicy | string | `"IfNotPresent"` | Image pull policy for the Prometheus exporter |
| prometheusExporter.image.repository | string | `"common/nginx-prometheus-exporter"` | Docker image name for the Prometheus exporter |
| prometheusExporter.image.tag | string | `"1.5.1"` | Docker image tag for the Prometheus exporter |
| prometheusExporter.resources.enabled | bool | `true` | Enable or disable resource limits and requests |
| prometheusExporter.resources.value.limits.cpu | string | `"300m"` | CPU limit for the main container |
| prometheusExporter.resources.value.limits.memory | string | `"128Mi"` | Memory limit for the main container |
| prometheusExporter.resources.value.requests.cpu | string | `"75m"` | CPU request for the main container |
| prometheusExporter.resources.value.requests.memory | string | `"128Mi"` | Memory request for the main container |
| readinessProbe.failureThreshold | int | `3` | Consecutive failures before the pod is marked not ready |
| readinessProbe.initialDelaySeconds | int | `5` | Initial delay in seconds before the readiness probe starts |
| readinessProbe.periodSeconds | int | `10` | How often (in seconds) to perform the readiness probe |
| readinessProbe.successThreshold | int | `1` | Consecutive successes required to be marked ready |
| readinessProbe.timeoutSeconds | int | `1` | Seconds after which the readiness probe times out |
| replicaCount | int | `1` | Number of replicas to deploy |
| resetOnConfigChange | bool | `true` | If true, triggers a rolling update when the configuration changes |
| resources.enabled | bool | `true` | Use custom resources |
| resources.value.limits.cpu | string | `"300m"` | Pod CPU limit |
| resources.value.limits.memory | string | `"128Mi"` | Pod memory limit |
| resources.value.requests.cpu | string | `"75m"` | Pod CPU request |
| resources.value.requests.memory | string | `"128Mi"` | Pod memory request |
| route.disableCookies | bool | `true` | Disable the router's sticky-session cookie, which adds `Cache-Control: private` to cacheable responses. Set false for backends that need sticky sessions (GeoServer admin UI with several pods). |
| route.enabled | bool | `true` | Expose NGINX as an Openshift route |
| route.rewriteTarget | string | `""` | Rewrite route target |
| route.routesMapping[0] | object | `{"host":null,"path":"/"}` | Path of route |
| route.routesMapping[0].host | string | `nil` | Host of route |
| route.timeout.duration | string | `"60s"` | Set the timeout duration of the route. Defaults to 30s by Openshift |
| route.timeout.enabled | bool | `false` | Use custom timeout duration of the route |
| route.tls.caCertificate | string | `""` | Set the CA certificate of the route |
| route.tls.certificate | string | `""` | Set the certificate of the route |
| route.tls.enabled | bool | `true` | Use route over HTTPS |
| route.tls.insecureEdgeTerminationPolicy | string | `"Redirect"` | Policy for traffic on insecure schemes like HTTP |
| route.tls.key | string | `""` | Set the key of the route |
| route.tls.termination | string | `"edge"` | Set the termination of the route |
| route.tls.useCerts | bool | `false` | Use custom certificates for the route |
| sidecars | string | `""` | String consists of a list of sidecars containers that are added to the Deployment |
| siteStatusPort | int | `8081` | Port on which the site status will be available |
| targetPort | int | `8080` | Port to which the service will forward traffic |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
