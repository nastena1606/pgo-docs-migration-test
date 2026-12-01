> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/llms.txt).

# Percona certified images

This page lists Percona’s certified Docker images that you can use with Percona Operator for PostgreSQL 3.2.0.

To find images for a specific Operator version, see [Retrieve Percona certified images](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/image-query.html).

To run the Operator against upstream-built PostgreSQL images instead of Percona Distribution images, see [Deploy a cluster with community PostgreSQL images](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/install-community.html) (tech preview).

## Image path

Each certified image uses this path:

```
<registry>/<namespace>/<image-name>:<tag>
```

For example, `docker.io` is the registry, `percona` is the publisher, `percona-distribution-postgresql` is the component, and `18.6.1-3` is the tag:

```
docker.io/percona/percona-distribution-postgresql:18.6.1-3
```

The same pattern applies to other components, for example:

```
docker.io/percona/percona-pgbouncer:1.25.2-8
docker.io/percona/percona-pgbackrest:2.59.1-2
```

## UBI version tags

Starting with Operator 3.1.0, Percona Distribution images are available on UBI 8, UBI 9, and UBI 10.

UBI 9 is the default. Those tags have no OS version, for example `18.6.1-3`. For UBI 8 and UBI 10, the `-ubi8` or `-ubi10` suffix is added to the tag:

```
docker.io/percona/percona-distribution-postgresql:18.6.1-3
docker.io/percona/percona-distribution-postgresql:18.6.1-3-ubi8
docker.io/percona/percona-distribution-postgresql:18.6.1-3-ubi10
```

## Images reference

The following tables list the images that you can use with the Percona Operator for PostgreSQL 3.2.0. They omit `docker.io/`. You can add it if your cluster requires an explicit registry.

Keep every PostgreSQL instance in a cluster on the same UBI version. Switching UBI majors changes collation libraries. See [Minor version upgrade](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/update-db-minor.html) and [Major version upgrade](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/update-db-major.html).

For older versions, please refer to the [old releases documentation archive](https://docs.percona.com/legacy-documentation/) .
