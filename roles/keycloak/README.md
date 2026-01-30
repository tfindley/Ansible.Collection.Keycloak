# Keycloak

!!! This role is a WIP and not ready for live deployment !!!

[Keycloak](https://www.keycloak.org) - an open source identity and access management solution

This role can install Keycloak in a standalone or in a clustered configuration.

## Scope

This role will:

- Install prerequisites (Python modules)
- Connect to PostgreSQL
  - validate version
  - validate database connection
- Install prerequisites (Ubuntu packages)
- Check for existing Keycloak installations
- Create group & user
- Download and install keycloak (optional SHA1 integrity check)
- Install base configuration and initialise Keycloak (single server only)
- Configure keycloak
- Configure FirewallD
- Generate symetric keys for cluster (single server) then distribute
- Enable and Start the service.

## Out of scope

- This role will not create the Keycloak database or user. These must already exist on the target PostgreSQL server
- This role is unable to create nor fetch certifiates. These must be precreated using the PKI
- In the current iteration of this role, the certificates already need to be included on the server. one of two options exist:
  - The certificates need to be preassembled into a Java Key Store (JKS) and deployed to the system. It is recommended to install these to /opt/keycloak/ssl/keycloak-cert.jks
  - The certificate and key need to be uploaded in their native format and stored in /opt/keycloak/ssl/
- This role will not configure keycloak beyond ensuring the base configuration has been applied.
- This role is not all-encompasing. Should configuration changes be needed, these should be built into the Ansible role and then reapplied to the target servers
- This role will not install FirewallD, nor will it (re)enable or (re)start the service unless it is already started, however FirewallD configuration is included

## Requirements

### Minimum System Requirements

- Ubuntu 20.04 / 22.04
  - Keycloak has been tested on Ubuntu 22.04
- RAM: 512MB
- Disk: 1GB
- Java 8 JDK or OpenJDK 8, or above (OpenJDK 11 is installed as part of this role)
- A shared external database like PostgreSQL (version 10 or above)
  - **Recommended:** Postgresql should be configured to use SSL certificates, ensuring encryption-in-transit of data
- Network Multicast support (for UDP Mode - alternatively TCP mode is available)
- Use of /dev/urandom as a source of random data to prevent Keycloak hanging due to lack of available entropy, unless /dev/random usage is mandated by your security policy. To achieve that on Oracle JDK 8 and OpenJDK 8, set the java.security.egd system property on startup to file:/dev/urandom.
- Python 3.7 or above

Clustering requires two or more VM's to be targeted in the play.

### Role requirements

In order to execute the Keycloak ansible role you will require the following:

- For internet disconnected installs:
  - the keycloak .tar.gz file must be made hosted on an unauthenticated http repository with access from both hosts
    - it is recommended to host the accompanying SHA1 signature so that the role can validate the integrity of the downloaded file
  - Mirrored Apt repos for your chosen OS so that prerequisites can be installed:
    - openjdk-11-jre-headless (default version)
    - expect
  - pypi repository for python modules (see requirements.txt):
    - python3-psycopg2
  - ansible galaxy repository for collections
    - community.postgresql
- standalone Postgresql server
  - keycloak database
  - keycloak username / password
  - pg_hba.conf configured to allow the keycloak server(s) to access it
  - postgresql.conf listen address configured to listen on the appropriate interface
- Preassembled .jks (Java Keystore file) containing:
  - public SSL Certificates you wish to use on your Keycloak Frontend
  - Optional: For ADFS (Active Directory Fedorated Services) you need to include your AD FS Certificate

You need to seed your environmental variables using the included METADATA_SEED.json file. The service is configured through the use of the keycloak dictionary included in this file. This data can be included in your playbook, your inventory, or in a CMDB / dynamic inventory.

## First Run

### Keycloak Database Initialization

On first run, you need to include the following environmental variables in your ansible-playbook run to initialize keycloak and its database. Note that these are not required on subsequent runs, and setting keycloak_initialize_trigger to True with a cluster that is already initialised will result in execution failure.

    keycloak_initialize_trigger: true
    keycloak_initialize_admin_pass: "choose_a_secure_password"

**example:**

    ansible-playbook keycloak.yml -i inventory.yml -K -u username --private-key ~/.ssh/id_rsa -e keycloak_initialize_trigger=true -e keycloak_initialize_admin_pass="P4s5w0rd_12345"

    be warned these will be stored in your .bash_history.

    Alternatively you can specify these values in your playbook (as above).

### Clustering requirements

**!!! Ensure you only run this role against intended keycloak servers !!!**

In order to use clustering you will need to have **two or more keycloak servers**. Both of these servers need to be in a single Ansible playbook run, as their default IPv4 addresses will be used to configure the ISPN cache cluster configuration.

It is recommended that you have just the keycloak servers required under a single tag so that only those servers will be deployed against.

### Upgrade requirements

In order to perform an upgrade, you need to set the version (as a minimum) in keycloak_version.
If you are downloading the binary from a source that is not the internet, then you must set the download.url and download.sha paths as well

## Role Variables

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

[Read the Variables file for this information ](docs/VARIABLES.md)

## Dependencies

This role depends on no other roles

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: devbox.sub.domain.tld
      become: yes
      gather_facts: true
      roles:
        - role: 'keycloak'

      vars:
        keycloak:
          ajp:
            port: 8009
          cluster:
            enabled: true
            encryption: true
            mode: tcp
            symkey:
              c: us
              cn: keycloak.domain.tld
              l: Scranton
              o: Dunder Mifflin
              ou: Internal IT
              pass: changeme
              path: /opt/keycloak/symkey/kc_symkey.jks
              st: Pennsylvania
          hostname: keycloak.domain.tld
          http:
            enabled: false
            port: '8080'
          https:
            cert:
              file: /opt/keycloak/ssl/server.cert.pem
              key: /opt/keycloak/ssl/server.key.pem
            enabled: true
            jks:
              pass: changeme
              path: /opt/keycloak/ssl/keycloak_cert.jks
            mode: jks
            port: '8443'
          java:
            version: 11
          jgroups:
            mcast_addr: 239.2.4.6
            mcast_port: 43366
            port: 7600
          log:
            enabled: true
            file: data/log/keycloak.log
            format: '%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n'
            level: info
            output: file
          observability:
            health: true
            metrics: true
          psql:
            dbname: keycloak
            hostname: 192.168.88.54
            password: changeme
            port: '5432'
            username: keycloak
          service:
            group: keycloak
            path: /opt/keycloak
            temp: /tmp
            user: keycloak
          version: 21.0.1

## License

BSD

## Author Information

Written by Tristan Findley

## Useful Links

https://dantheengineer.com/keycloak-on-distributed-sql-cockroach-part-1-2/

https://dantheengineer.com/keycloak-on-distributed-sql-cockroach-part-2-2/
