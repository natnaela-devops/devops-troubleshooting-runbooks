# Troubleshooting Inventory

This file tracks troubleshooting patterns that were actually encountered or investigated. It intentionally separates documented/resolved patterns from cases that are still being validated.

Sensitive organization names, internal addresses, credentials, certificate material, and environment-specific identifiers are excluded.

## Ingress and related platform work

| Case | Evidence and scope |
| --- | --- |
| [DMZ VIP disappears while NGINX still serves locally](runbooks/networking/keepalived-vip-retired-health-dependency.md) | Tracked probe referenced a retired identity proxy; recovery procedure verifies VIP ownership and application routes. |
| [NGINX stream forwarding to a loopback TLS listener](runbooks/networking/nginx-stream-loopback-tls.md) | Direct HTTPS and loopback PROXY-protocol configurations documented separately. |
| [Retire an obsolete NGINX listener without taking down a shared route](runbooks/networking/nginx-retiring-legacy-listeners.md) | Dependency assessment and scoped retirement procedures. |
| [Stage Traefik websecure routes with source restrictions](runbooks/networking/traefik-stage-websecure.md) | Staged allowed-source and denied-source checks; production upstream switch is separate. |
| [Traefik dashboard credential rotation and per-worker verification](runbooks/networking/traefik-dashboard-auth-rotation.md) | Credential rotation completed; anonymous and authenticated checks per worker. |
| [A realm change breaks browser login behind Traefik](runbooks/keycloak/browser-realm-and-issuer-routing.md) | Fresh login confirmed after realm change; no ingress defect established. |
| [Move monitoring UIs to HTTPS and retire old Service exposure](runbooks/observability/monitoring-route-and-service-retirement.md) | Browser HTTPS access verified; release-managed Service exposure reviewed separately. |
| [Collector runs but Prometheus shows stale application metrics](runbooks/observability/collector-remote-write-freshness.md) | Collector destination cutover and pilot freshness checks documented. |
| [Rancher users can sign in but cannot see an ingress workload](runbooks/kubernetes/rancher-project-access-and-audit.md) | Project visibility investigated; audit enablement unverified. |
| [Verify which PostgreSQL primary a Kubernetes Service reaches](runbooks/database/postgres-primary-service-wiring.md) | Native replication and primary routing documented for independent instances. |
| [Fluent Bit attaches an obsolete environment label to new logs](runbooks/observability/fluent-bit-stale-enrichment.md) | Stale enrichment reference removed from deployed and managed configuration. |

## December platform investigations

| Case | Verified outcome or scope |
| --- | --- |
| [Keycloak migration passes import but login still needs verification](runbooks/keycloak/realm-migration-login-acceptance.md) | Rehearsed and pilot login verified |
| [PostgreSQL restore stops on an unsupported session setting](runbooks/database/restore-newer-pg-dump-older-target.md) | Restore verified |
| [pgBackRest backup authentication and WAL archiving](runbooks/database/pgbackrest-auth-and-wal.md) | Backup completion verified |
| [Redis replicas retain a stale primary address after pod restarts](runbooks/redis/replica-stale-primary-after-restart.md) | Recovery behavior investigated and reconciliation applied |
| [A fresh login works while an existing session fails](runbooks/redis/stale-session-signature-cache.md) | Fresh-login path verified |
| [Flink CPU requests and RKE2 worker drain readiness](runbooks/kubernetes/flink-cpu-and-worker-drain-readiness.md) | Pilot capacity recovered; maintenance assessment only |
| [Grafana opens directly but fails inside an application iframe](runbooks/networking/grafana-iframe-csp.md) | Browser fix verified |
| [SeaweedFS upload succeeds but the browser cannot render the image](runbooks/networking/seaweedfs-browser-image-path.md) | Browser image delivery verified |
| [Trace an SMS alert from rule to handset](runbooks/observability/sms-alert-delivery.md) | Test delivery verified; production routing pending |
| [Java integration still fails TLS after a truststore update](runbooks/java/mounted-truststore-rollout.md) | Token requests verified |
| [Trace a failing HTTPS route through a DMZ proxy and Traefik](runbooks/networking/traefik-dmz-https-cutover.md) | Selected routes verified; staged cutover |
| [Verify that a deployed Helm release can be reproduced offline](runbooks/automation/helm-offline-handover.md) | Release inventory verified; package coverage partial |
| [Harbor login succeeds but a build script cannot verify a tag](runbooks/docker/harbor-project-rename-tag-check.md) | Build worked with explicit parameters |

### Other work reviewed

| Work | Evidence and disposition |
| --- | --- |
| Offline image rollout | The [worker registry runbook](runbooks/kubernetes/registry-secret-and-imagepull-troubleshooting.md) covers restricted egress. The rollout records also checked replacement pod image IDs, eligible worker caches and ready service endpoints. |
| OpenSearch recovery and Java instrumentation | The [restore drill](runbooks/observability/opensearch-snapshot-restore-drill.md) and [missing-traces investigation](runbooks/observability/java-service-missing-traces.md) cover the verified snapshot restore and workload instrumentation review. |
| Dashboard log parsing | A 300-record sample exposed two missing severity values and one missing original message. Root cause remained open. See [structured log validation](runbooks/observability/opentelemetry-structured-log-standardization.md). |
| Rancher project visibility and audit logging | Namespace visibility was investigated and the existing audit setting inspected. A completed audit logging rollout was not established. |
| Administrative credential rotation | Access was verified after the rotation. Maintenance activity; no outage recorded. |
| Build and configuration standardization | Java 17 and 21 image build packages included the telemetry agent. Inquiry configuration promotion was verified by an internal name lookup. These were delivery tasks. |
| Kafka and Redis client security changes | The December application image changes were recommendations. Earlier Kafka and Redis runbooks describe separate work. |

## Recently documented cases

These runbooks were added after the original inventory and are linked here so the index reflects what is actually published.

| Incident or investigation | Runbook |
| --- | --- |
| Keycloak reverse-proxy HTTPS redirects | [Keycloak behind Nginx](runbooks/keycloak/keycloak-nginx-reverse-proxy-redirect-loop.md) |
| Keycloak startup and systemd service management | [Keycloak systemd](runbooks/keycloak/keycloak-systemd-service.md) |
| Nginx upstream response-header size and SELinux upstream denials | [Nginx 502/504 triage](runbooks/networking/nginx-502-504-selinux-upstream-triage.md) |
| Edge DNS naming mismatch, public IP/NAT timeout, TLS and receipt download restrictions | [Nginx DNS/NAT/TLS receipt controls](runbooks/networking/nginx-dns-nat-tls-receipt-restrictions.md) |
| Kafka consumer lag and rebalance under slow database processing | [Consumer lag](runbooks/kafka/consumer-lag-rebalancing-under-slow-processing.md) |
| Oracle-to-Redis sync connection exhaustion | [Sync worker backpressure](runbooks/automation/oracle-redis-sync-backpressure.md) |
| OpenSearch disk pressure and ISM lifecycle | [OpenSearch storage](runbooks/observability/opensearch-ism-storage-and-unassigned-shards.md) |
| OpenTelemetry application/platform log normalization | [Structured logs](runbooks/observability/opentelemetry-structured-log-standardization.md) |
| Kubernetes ConfigMap/Secret reference mismatch | [Environment mismatch](runbooks/kubernetes/configmap-secret-env-mismatch-crashloopbackoff.md) |
| k3d Harbor image pulls blocked by untrusted certificate | [Harbor registry trust](runbooks/kubernetes/argocd-k3d-harbor-self-signed-registry.md) |

## Kubernetes / RKE2

| Case | State | Runbook |
|---|---|---|
| CrashLoopBackOff caused by missing application log path/file | Documented | `runbooks/kubernetes/crashloopbackoff-missing-log-file.md` |
| RKE2 control-plane degradation under CPU/memory/disk-I/O pressure | Documented | `runbooks/kubernetes/rke2-control-plane-resource-io-degradation.md` |
| One RKE2 control-plane node missing etcd listeners/static-pod runtime | Documented | `runbooks/kubernetes/rke2-etcd-member-missing-on-one-node.md` |
| Worker registry timeouts and offline RKE2 deployment | Documented | [Node connectivity checks](runbooks/kubernetes/registry-secret-and-imagepull-troubleshooting.md#when-pulls-time-out-on-only-some-rke2-workers) |
| Registry secret, image tag, or ImagePullBackOff failures | Documented | `runbooks/kubernetes/registry-secret-and-imagepull-troubleshooting.md` |
| Redis Cluster `MOVED` redirects not reachable through Service design | Documented | `runbooks/kubernetes/redis-cluster-moved-service-exposure.md` |
| Stale dependency endpoints across ConfigMaps/namespaces | Documented | `runbooks/kubernetes/cross-namespace-config-audit.md` |
| Longhorn PVCs stuck Terminating because stale webhooks referenced a missing admission service | Documented | `runbooks/kubernetes/longhorn-stale-webhook-pvc-terminating.md` |
| Binary Secret double-Base64 encoded when created through Rancher | Documented | `runbooks/kubernetes/rancher-binary-secret-double-base64.md` |
| USSD gateway image `ENTRYPOINT` overrode ConfigMap values, surfacing as a Keycloak timeout | Documented | `runbooks/kubernetes/ussd-gateway-env-override-keycloak-timeout.md` |
| RKE2/containerd runtime inspection using the RKE2 containerd socket | Confirmed operational pattern | Covered by related RKE2/container runbooks |
| Low-memory three-node cluster with multiple stateful/platform workloads | Confirmed | Covered by resource/I/O runbook |
| Longhorn/RKE2 filesystem pressure, especially `/var/lib/rancher` | Confirmed | Covered by resource/I/O runbook |
| Alternate deployment created to separate Kubernetes configuration from application startup failure | Confirmed diagnostic pattern | Covered by CrashLoopBackOff workflow |
| `crictl` not available in normal PATH while diagnosing RKE2 static pods | Confirmed diagnostic pitfall | Covered in etcd runbook |

## Linux / systemd / boot

| Case | State | Runbook |
|---|---|---|
| Full root filesystem caused by container JSON logs | Documented | `runbooks/linux/docker-json-log-disk-full.md` |
| Duplicate SSH host keys after VM cloning | Documented | `runbooks/linux/cloned-vm-duplicate-ssh-host-keys.md` |
| Expected generic service missing because software runs as custom multi-instance units | Documented | `runbooks/linux/nonstandard-systemd-service-discovery.md` |
| Runtime configuration discovered from systemd unit/process arguments instead of assumed `/etc` path | Documented | Same runbook |
| UEFI boot entry corruption/duplication repaired while preserving Windows Boot Manager | Documented | `runbooks/linux/uefi-grub-dual-boot-repair.md` |
| Slow Linux boot analyzed with `systemd-analyze`, `blame`, and `critical-chain` | Documented | `runbooks/linux/systemd-analyze-boot-slowness.md` |
| NetworkManager wait-online was on the boot critical path before Docker | Documented diagnostic pattern | Same runbook |
| Shell alias changed `grep` behavior and produced misleading option/encoding errors | Documented diagnostic pitfall | Same runbook |
| Disk usage compared across root, application data, and RKE2 data mounts | Confirmed diagnostic pattern | Resource/I/O runbook |
| Memory pressure differentiated from application failure | Confirmed diagnostic pattern | Resource/I/O runbook |
| OpenMRS `systemd` unit expected but not present | Confirmed older incident | General pattern covered by nonstandard-service discovery |

## Java / Spring Boot / application server

| Case | State | Runbook |
|---|---|---|
| JAR compiled for newer Java class version than host runtime | Documented | `runbooks/java/java-version-and-spring-placeholder-errors.md` |
| Spring placeholder such as `${VAR}` reaches runtime unresolved | Documented | Same runbook |
| JAR launched from sourced environment file with `nohup` and redirected logs | Documented | `runbooks/java/run-jar-with-env-file-and-nohup.md` |
| Java payment transaction rolled back because required `phoneNumber` was null/missing | Documented | `runbooks/java/payment-rollback-missing-required-field.md` |
| Partner TLS cert trusted via system CA store on distro JDK but not reaching `cacerts` on tarball JDK; custom `-Djavax.net.ssl.trustStore` overriding `cacerts` | Documented | `runbooks/java/trust-partner-tls-cert-distro-vs-tarball-jdk.md` |
| Spring Boot Kafka property mismatch and Camel Netty port conflict | Documented | `runbooks/java/spring-boot-kafka-property-mismatch-camel-port-conflict.md` |
| Redis property-prefix compatibility (`spring.data.redis.*` vs older naming) | Investigated | Keep application-version specific; no generalized fix claimed |
| Merchant approval ended with application error code after DB lookup and Keycloak-user attempt | Investigated, unresolved | Keep in inventory until response status/source decision path is captured |
| OpenSearch-backed log viewer exited because `OPENSEARCH_PASSWORD` placeholder was unresolved | Confirmed | General unresolved-placeholder pattern already documented |

## Identity / Keycloak

| Case | State | Runbook |
|---|---|---|
| Keycloak start failed because installation/data directory was root-owned while process ran unprivileged | Documented | `runbooks/keycloak/keycloak-data-directory-permission-startup.md` |
| Version-specific Keycloak bootstrap command mismatch distracted from filesystem error | Documented diagnostic pattern | Same runbook |

## Redis / Predixy

| Case | State | Runbook |
|---|---|---|
| Redis Cluster `MOVED` responses | Documented | `runbooks/redis/redis-cluster-moved-and-proxy-auth.md` and Kubernetes MOVED runbook |
| No generic `redis.service`; separate Redis instance units discovered | Documented | `runbooks/linux/nonstandard-systemd-service-discovery.md` |
| Predixy authentication appeared permissive/unexpected | Documented reproduction workflow | `runbooks/redis/predixy-authentication-validation-lab.md` |
| Six-node Redis Cluster lab used to reproduce proxy/auth behavior safely | Documented | Same runbook |
| Predixy `auth.conf`/mount path mismatch | Documented pattern | Same runbook |

## Kafka

| Case | State | Runbook |
|---|---|---|
| KRaft quorum health checked separately from producer/application failure | Documented | `runbooks/kafka/quorum-vs-producer-failure-triage.md` |
| SCRAM authentication rollout and validation | Documented | Existing Kafka runbooks |
| mTLS client authentication with PKCS12/JKS | Documented | Existing Kafka runbooks |
| Java client smoke test from Docker | Documented | `runbooks/kafka/docker-jks-mtls-smoke-test.md` |
| Application log triage for producer, SSL handshake, publishing, and delivery evidence | Documented | Quorum-vs-producer runbook |
| Existing JKS/truststore/keystore discovery for an application migration | In progress | Do not claim a final root cause until validated |

## Databases

| Case | State | Runbook |
|---|---|---|
| Oracle `ORA-00942` caused by schema/object resolution and view discovery | Documented | `runbooks/database/oracle-object-resolution-and-view-inspection.md` |
| Oracle customer lookup failed because phone numbers used inconsistent prefixes/formatting | Documented | `runbooks/database/oracle-phone-number-normalization.md` |
| YugabyteDB YSQL Not Ready / PostgreSQL initialization issue | Documented | `runbooks/database/yugabytedb-ysql-not-ready.md` |
| Flyway migration history inspected to verify actual installed migrations | Documented | `runbooks/database/flyway-migration-history-verification.md` |
| MySQL local socket missing because server startup hit `Permission denied` | Documented investigation; final exact denial source unresolved | `runbooks/database/mysql-socket-permission-denied-startup.md` |
| Flink CDC rule broadcaster failed because PostgreSQL logical decoding (`wal_level`) was disabled | Documented RCA | `runbooks/database/postgresql-flink-cdc-wal-level-rca.md` |
| Oracle client/SQL*Plus connectivity from Ubuntu | Confirmed operational troubleshooting | Generalize further only with complete connection-failure evidence |
| PACS integration marker inspected directly in PostgreSQL during AtomFeed troubleshooting | Confirmed application/database troubleshooting | Await standalone integration runbook |

## Docker / Containers / Registry

| Case | State | Runbook |
|---|---|---|
| Static frontend contained obsolete backend/API endpoint | Documented | `runbooks/docker/patch-static-frontend-inside-image.md` |
| Existing image inspected, patched, verified, committed, and retagged | Documented | Same runbook |
| Custom Predixy image built to reproduce Redis proxy behavior | Documented | Predixy lab runbook |
| Harbor image push returned HTTP 500 while UI/components were otherwise healthy | Documented investigation pattern | `runbooks/docker/harbor-push-http500-object-storage-endpoint.md` |
| S3-compatible object-store console endpoint confused with API endpoint | Documented | Same runbook |
| Java 17 application image built on a host without internet access | Documented | `runbooks/docker/offline-java17-image-build.md` |

## Observability

| Case | State | Runbook |
|---|---|---|
| Missing Java application traces | Documented investigation | [Trace delivery checks](runbooks/observability/java-service-missing-traces.md) |
| Application and Kubernetes/platform logs mixed in one OpenSearch dataset | Documented | `runbooks/observability/opensearch-separate-application-platform-logs.md` |
| Fluent Bit/platform logs appearing in application log views | Documented | Same runbook |
| Legacy OpenSearch data views backed up and removed | Confirmed | Covered by OpenSearch dataset workflow |
| Audit/event timestamp source field validated from actual indexed documents | Documented | `runbooks/observability/opensearch-timestamp-field-validation.md` |
| Prometheus retention shorter than required dashboard/history window | Documented | `runbooks/observability/prometheus-retention-history-window.md` |
| Prometheus rule validation and safe reload | Confirmed | Alert validation runbook |
| Alertmanager/Telegram critical -> resolved lifecycle investigated | Documented | `runbooks/observability/prometheus-alertmanager-telegram-validation.md` |
| Alert message identity improved from raw instance/IP:port to node label | Documented pattern | Same runbook |
| Test alert created and verified absent from both Prometheus and Alertmanager after cleanup | Documented pattern | Same runbook |
| Disk alerts verified against real filesystems while excluding unsuitable pseudo/overlay filesystems | Confirmed | Alert validation/resource runbooks |
| Spring Boot multiline parser validated against real multiline stack traces | Confirmed | Candidate for future dedicated log-pipeline runbook |
| Trace/log correlation proved service aliases while one service had zero correlated logs | Investigated, partly unresolved | Candidate for future OpenTelemetry correlation runbook |
| Heavy dashboard panels reduced to a lightweight wallboard because of machine pressure/clutter | Confirmed operational optimization | Not an incident runbook yet |

## Networking / VPN / messaging endpoints

| Case | State | Runbook |
|---|---|---|
| FortiVPN connection, certificate, routing, and DNS troubleshooting | Documented | `runbooks/networking/fortivpn-certificate-and-dns-troubleshooting.md` |
| SSL certificate SAN inspected with OpenSSL when external VPN endpoint differed from certificate identity | Documented pattern | Same runbook |
| NetworkManager VPN secrets/password flags adjusted on Linux | Documented pattern | Same runbook |
| Windows VPN access-denied reproduction | Investigated, not generalized as resolved | Await stronger evidence before publishing a final fix |
| Repeated SMPP bind/connect timeout with retry loop | Documented investigation pattern; upstream fix not captured | `runbooks/networking/smpp-bind-timeout-network-triage.md` |

## Automation / Ansible / package management

| Case | State | Runbook |
|---|---|---|
| Ansible YAML `ScannerError` caused by malformed inline comment | Documented | `runbooks/automation/ansible-yaml-scanner-error.md` |
| Legacy Ansible `sudo:` attribute incompatibility | Confirmed older parser/playbook issue | Covered as related pattern in YAML runbook |
| Ansible action failed with unexpected boolean parameter type | Confirmed older issue | Needs original task context before standalone runbook |
| `npm` missing during application installation | Confirmed | `runbooks/automation/legacy-nodesource-repository.md` |
| Stale NodeSource/Node.js 10 repository kept producing package 404 after newer repo setup | Documented investigation; final correction not captured | Same runbook |

## Health-system / integration incidents retained for future runbooks

| Case | State | Notes |
|---|---|---|
| ERP connector AtomFeed returned logged 500 while direct endpoint test returned 404 | Investigated | Lab orders later worked; radiology/procedure sync remained the narrowed problem |
| OpenELIS/AtomFeed encounter failed because patient UUID was absent in downstream system | Investigated | POST endpoint test returned method-not-supported; GET path test produced integer conversion failure |
| PACS AtomFeed reported missing last-read entry; marker table inspected and feed reset attempted | Investigated | Processing resumed far enough to expose a later DICOM conversion failure |
| HL7-to-DICOM conversion failed because an expected XSL stylesheet was missing | Investigated, unresolved in retrieved evidence | Strong candidate for a dedicated integration runbook |

## Procedures and design guides

These are rollout procedures and design notes rather than incident write-ups. They are listed so every published runbook appears in this inventory.

| Topic | Runbook |
|---|---|
| Kafka KRaft: add SCRAM-SHA-512 authentication | `runbooks/kafka/kraft-scram-authentication.md` |
| Kafka SCRAM authentication validation | `runbooks/kafka/scram-validation.md` |
| Spring Boot Kafka client with SCRAM-SHA-512 | `runbooks/kafka/spring-boot-client-config.md` |
| Kafka KRaft: safe listener and controller port migration | `runbooks/kafka/kraft-port-migration.md` |
| Kafka mTLS migration architecture | `runbooks/kafka/kafka-mtls-migration-architecture.md` |
| Kafka KRaft: rolling mTLS listener rollout | `runbooks/kafka/kraft-rolling-mtls-listener-rollout.md` |
| Kafka mTLS client authentication with PKCS12 | `runbooks/kafka/mtls-client-authentication.md` |
| RKE2 application Kafka mTLS client with JKS | `runbooks/kafka/rke2-jks-mtls-client.md` |
| RKE2 application Kafka mTLS client with PKCS12 | `runbooks/kafka/rke2-pkcs12-mtls-client.md` |
| WildFly Kafka client migration to mTLS | `runbooks/kafka/wildfly-mtls-client-migration.md` |
| Legacy Kafka listener retirement after mTLS migration | `runbooks/kafka/legacy-listener-retirement.md` |
| Redis Cluster and Predixy architecture | `runbooks/redis/redis-cluster-predixy-architecture.md` |
| RKE2 + Longhorn storage design | `runbooks/kubernetes/rke2-longhorn-storage-design.md` |
| RKE2 production features and hardening | `runbooks/kubernetes/rke2-production-features-and-hardening.md` |
| OpenSearch snapshot restore and search verification | [Restore drill](runbooks/observability/opensearch-snapshot-restore-drill.md) |

## Publication rule

A case is marked **Documented** only when there is enough evidence to describe a repeatable investigation or recovery pattern. Cases still under investigation stay in the inventory but are not presented as solved incidents.
