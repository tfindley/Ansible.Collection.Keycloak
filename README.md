# Ansible Collection - tfindley.keycloak

Documentation for the collection.

## Compatibility

### Ansible

| Ansible Core | Tested |
| ------------ | ------ |
| 2.18         | ✅     |
| 2.19         | ✅     |

| Ansible Feature | Working | Notes               |
| --------------- | ------- | ----------------------- |
| `--diff` mode   | ✅      |                         |
| `--check` mode  | ⚠️      | First run will fail without python3-psycopg2 package |
| Idempotency     | ❌      | One PSQL setting is not |
| Linting         | ✅      |                         |

### Keycloak Version

| Keycloak | OpenJava version |
| -------- | ---------------- |
| 22       | 21
| 23       | 21
| 24       | 21
| 25       | 23
| 26       | 23
| 26.5     | 23 (RHEL9) 25 (RHEL10)


**RHEL Testing:** Rocky Linux 9 (note: this should work on all RHEL-based distros)

## General notes

**WARNING - First run:** Ensure that you have `keycloak_initialize_trigger` set to `true` in order to build your Keycloak environment. For subsequent runs ensure this is set to `false`

## Included Roles


## Included Playbooks


## Variables

### Base

| Variable                          | Required                                    | Default value | Type            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_version`                | Yes                                         | `26.5.2`        | string          | Keycloak version to install/deploy. |
| `keycloak_java_version`           | Yes                                         | `25`          | int             | Java major version to install/use for Keycloak. |
| `keycloak_download_url`           | No                                          | `https://github.com/keycloak/keycloak/releases/download/{{ keycloak_version }}/keycloak-{{ keycloak_version }}.tar.gz` | string   | Download URL for Keycloak .tar.gz file. |
| `keycloak_download_url`           | No                                          | `{{ keycloak_download_url }}.sha1` | string   | Download URL for Keycloak .tar.gz sha1 file for verification. |
| `keycloak_override_validatecerts` | No                                          |               | bool            | If `true`, overrides certificate validation behavior (typically to allow/self-signed certs during HTTPS/API calls). |
| `keycloak_initialize_trigger`     | No                                          |               | bool            | If `true`, run one-time “initialization” steps (bootstrap/admin setup/first-run actions). Be sure to set to `false` for all subsequent runs! |
| `keycloak_initialize_admin_user`  | Yes (if init enabled)                       |               | string          | Admin username used during initialization/bootstrap. |
| `keycloak_initialize_admin_pass`  | Yes (if init enabled)                       |               | string          | Admin password used during initialization/bootstrap. Recommended to change through the webui after install. |
| `keycloak_service_group`          | Yes                                         | `keycloak`      | string          | System group that owns/runs Keycloak service files/process. |
| `keycloak_service_path`           | Yes                                         | `/opt/keycloak` | string          | Base installation directory for Keycloak. |
| `keycloak_service_pid`            | No                                          | `{{ keycloak_service_path }}/keycloak.pid` | string      | PID File location.  |
| `keycloak_service_temp`           | No                                          | `/tmp`          | string          | Temporary working directory used by role/tasks during install/config. |
| `keycloak_service_user`           | Yes                                         | `keycloak`      | string          | System user that runs Keycloak. |



### Frontend

| Variable                          | Required                                    | Default value | Type            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_hostname`               | Yes                                         |               | string          | Public hostname Keycloak should advertise/use for URLs. |
| `keycloak_hostname_admin_url`     | No                                          |               | string          | Backend hostname used for administrative access. | 
| `keycloak_http_enabled`           | No                                          | `true`        | bool            | Enables plain HTTP listener (usually only behind TLS termination). |
| `keycloak_http_port`              | No                                          | `8080`        | int             | Port for HTTP listener (if enabled). |
| `keycloak_http_hostname_strict`   | No                                          |               | bool            | Set to false to enable fully dynamic hostname RLS |
| `keycloak_https_hostname_strict`  | No                                          |               | bool            | Public hostname Keycloak should advertise/use for URLs. |
| `keycloak_https_enabled`          | No                                          | `false`       | bool            | Enables HTTPS listener. |
| `keycloak_https_mode`             | No                                          | `cert`        | string          | TLS configuration mode (e.g., `cert` for PEM, or `jks`). |
| `keycloak_https_port`             | No                                          | `8443`        | int             | Port for HTTPS listener (if enabled). |
| `keycloak_https_crt_path`         | Yes (if HTTPS enabled + cert mode)          |               | string          | Destination path on the host for the server certificate (PEM). |
| `keycloak_https_crt_file`         | Yes (if managing cert content)              |               | string          | PEM certificate content to deploy (must be a full chain per comment). |
| `keycloak_https_key_path`         | Yes (if HTTPS enabled + cert mode)          |               | string          | Destination path on the host for the server private key (PEM). |
| `keycloak_https_key_file`         | Yes (if managing key content)               |               | string          | Private key content to deploy (PEM). |
| `keycloak_https_jks_file`         | No (Yes if JKS mode)                        |               | string          | JKS keystore content (or reference) to deploy when using JKS-based TLS. |
| `keycloak_https_jks_pass`         | No (Yes if JKS mode)                        |               | string          | Password for the JKS keystore. |
| `keycloak_https_jks_path`         | No (Yes if JKS mode)                        |               | string          | Destination path for the JKS keystore file. |
| `keycloak_https_protocols`        | No                                          | `{{ keycloak_protocols }}` | string      | Protocol versions |
| `keycloak_https_ciphersuites`     | No                                          | `{{ keycloak_ciphersuites }}`   | 
| `keycloak_proxy_protocol_enabled` | No                                          |               | bool            | Enables Proxy Protocol support (when running behind a LB that speaks Proxy Protocol). |


### Backend Database

| Variable                          | Required                                    | Default value | Type            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_psql_dbname`            | Yes                                         |               | string          | PostgreSQL database name for Keycloak. |
| `keycloak_psql_hostname`          | Yes                                         |               | string          | PostgreSQL host (IP/FQDN) Keycloak connects to. |
| `keycloak_psql_password`          | Yes                                         |               | string          | PostgreSQL password for the Keycloak DB user. |
| `keycloak_psql_port`              | No                                          | `5432`        | int             | PostgreSQL port. |
| `keycloak_psql_username`          | Yes                                         |               | string          | PostgreSQL username for the Keycloak DB user. |
| `keycloak_psql_sslmode`           | No (Yes if PostgreSQL server requires TLS)  |               | string          | PostgreSQL SSL mode (e.g., `disable`, `prefer`, `require`, etc.). |
| `keycloak_psql_cert`              | No (Yes if verifying DB TLS with custom CA) |               | string          | CA certificate content used to validate PostgreSQL TLS (or related SSL material). |

### Cluster specific

| Variable                          | Required                                    | Default value | Type            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_cluster_enabled`        | No                                          |               | bool            | Enables Keycloak clustering (multi-node). |
| `keycloak_cluster_encryption`     | No                                          |               | bool            | Enables encryption for cluster communications / shared secrets material. |
| `keycloak_cluster_mode`           | No                                          |               | string          | Cluster transport/mode selection (e.g., `tcp`). |
| `keycloak_cluster_symkey_path`    | Yes (if cluster encryption enabled)         |               | string          | Filesystem path where the cluster symmetric key / keystore should live. |
| `keycloak_cluster_symkey_pass`    | Yes (if cluster encryption enabled)         |               | string          | Password for the cluster symmetric key / keystore. |
| `keycloak_cluster_symkey_c`       | No                                          |               | string          | Symmetric key/keystore certificate subject: Country (C). |
| `keycloak_cluster_symkey_cn`      | No                                          |               | string          | Symmetric key/keystore certificate subject: Common Name (CN). |
| `keycloak_cluster_symkey_l`       | No                                          |               | string          | Symmetric key/keystore certificate subject: Locality (L). |
| `keycloak_cluster_symkey_o`       | No                                          |               | string          | Symmetric key/keystore certificate subject: Organization (O). |
| `keycloak_cluster_symkey_ou`      | No                                          |               | string          | Symmetric key/keystore certificate subject: Organizational Unit (OU). |
| `keycloak_cluster_symkey_st`      | No                                          |               | string          | Symmetric key/keystore certificate subject: State/Province (ST). |

### Observability

[Link to official logging documentation](https://www.keycloak.org/server/logging)

| Variable                          | Required                                    | Default value | Type            | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_log_enabled`            | No                                          | `true`        | bool            | Enables Keycloak logging configuration/deployment. |
| `keycloak_log_file`               | No                                          | `{{ keycloak_service_path }}/keycloak-{{ keycloak_version }}/logs/keycloak.log` | string          | Log file path (relative or absolute, depending on your role’s implementation). |
| `keycloak_log_format`             | No                                          | `%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n` | string          | Log format/pattern (log4j-style pattern suggested by value). |
| `keycloak_log_level`              | No                                          | `info`        | string          | Log verbosity level (e.g., `info`, `debug`). |
| `keycloak_log_output`             | No                                          | `file`        | string          | Log output target (e.g., `file`, `console`). |
| `keycloak_observability_health`   | No                                          |               | bool            | Enables health endpoints / health reporting. |
| `keycloak_observability_metrics`  | No                                          |               | bool            | Enables metrics endpoint(s) for observability (Prometheus scraping, etc.). |

### Trust Stores

| Variable                          | Required                                    | Default value | Type            | Documentation Link | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_truststore_paths`        | No                                          | ``            | list          | [Link](https://www.keycloak.org/server/keycloak-truststore) | List of paths to your truststores. |


### Caching (ISPN)

| Variable                          | Required                                    | Default value | Type            | Documentation Link | Description                                                                                                         |
| --------------------------------- | ------------------------------------------- | ------------- | --------------- | --------------- | ------------------------------------------------------------------------------------------------------------------- |
| `keycloak_jgroups_mcast_addr`     | No                                          | `239.2.4.6`   | string          | [Link](https://infinispan.org/docs/stable/titles/configuring/configuring.html) | JGroups multicast address (if using multicast discovery/transport). |
| `keycloak_jgroups_mcast_port`     | No                                          | `43366`       | int             | [Link](https://infinispan.org/docs/stable/titles/configuring/configuring.html) | JGroups multicast port (if using multicast). |
| `keycloak_jgroups_port`           | No                                          | `7600`        | int             | [Link](https://infinispan.org/docs/stable/titles/configuring/configuring.html) | JGroups bind/transport port used for cluster comms. |


### Additional variables

```yaml
keycloak_protocols: "TLSv1.3,TLSv1.2"
keycloak_ciphersuites:
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
  - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

## Author Information

**Tristan Findley**

Find out more about me [here](https://tfindley.co.uk).

If you're fan of my work and would like to show your support:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z016573P)