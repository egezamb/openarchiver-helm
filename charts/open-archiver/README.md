# Open Archiver Helm chart

A Helm chart for [Open Archiver](https://github.com/LogicLabs-OU/OpenArchiver), the self-hosted email archive with full-text search.

> **Status:** community chart, not yet official. It is offered upstream in [OpenArchiver#242](https://github.com/LogicLabs-OU/OpenArchiver/issues/242). Version 0.3.1 deploys Open Archiver v0.7.0. Feedback and test reports are very welcome.

It deploys the Open Archiver application. It can also run PostgreSQL, Valkey (Redis-compatible), Meilisearch and Apache Tika for you; each one can be replaced by an existing service of your own.

## Install

The chart is published to GitHub Container Registry as an OCI artifact (Helm 3.8 or later):

```sh
helm install archive oci://ghcr.io/egezamb/charts/open-archiver --version 0.3.1 \
  --namespace archive --create-namespace \
  --set appUrl=http://localhost:3000

kubectl --namespace archive port-forward svc/archive-open-archiver 3000:3000
```

Then open http://localhost:3000 and create the first admin user.

To install from a clone instead, use `./charts/open-archiver` in place of the `oci://` reference.

### Verify the chart

Every release is signed with keyless [cosign](https://docs.sigstore.dev/) by the release workflow. Check the signature before you install:

```sh
cosign verify ghcr.io/egezamb/charts/open-archiver:0.3.1 \
  --certificate-identity-regexp '^https://github.com/egezamb/openarchiver-helm/\.github/workflows/release\.yaml@refs/heads/main$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

- **Every start runs the database migrations first**, so the pod is ready a little after the container starts. Since v0.6.1 the dependencies are part of the image and the pod no longer needs the npm registry.
- **`appUrl` must be the address users open.** The app uses it for CORS and the login origin check. A different address makes logins fail.

## With your own PostgreSQL, Redis and Meilisearch

Turn off the bundled services and point the chart at yours. Credentials come from an existing Secret, so they never appear in values:

```sh
kubectl --namespace archive create secret generic archive-external \
  --from-literal=password='…' \
  --from-literal=redis-password='…' \
  --from-literal=meili-master-key='…'
```

```yaml
# values-external.yaml
appUrl: https://archive.example.com

postgresql:
  enabled: false
externalDatabase:
  host: postgres.example.internal
  port: 5432
  database: open_archive
  username: open_archiver
  existingSecret: archive-external        # key: password (the app role's)
  sslMode: verify-full                    # needs TLS on the server; private CA: see "TLS to external services";
                                          # remove for a plaintext in-cluster database

valkey:
  enabled: false
externalRedis:
  host: redis.example.internal
  port: 6379
  existingSecret: archive-external        # key: redis-password
  # username: only for servers with ACL users; leave unset for requirepass

meilisearch:
  enabled: false
externalMeilisearch:
  url: http://meilisearch.example.internal:7700
  existingSecret: archive-external        # key: meili-master-key

tika:
  enabled: false
externalTika:
  url: ""   # empty: the app uses its built-in PDF extractor (no OCR, 50 MB attachments)
```

```sh
helm install archive ./charts/open-archiver -n archive -f values-external.yaml
```

Notes for external services:

- **Database password.** It is passed as `PGPASSWORD`, never inside `DATABASE_URL`, so passwords with characters such as `@ : / # ?` work as they are.
- **Database role.** It needs to own its database, because the app runs migrations on start. It does not need to be a superuser.
- **Redis/Valkey.** A server with `requirepass` only must be used without a username. Set `externalRedis.username` only for ACL users.
- **Meilisearch.** The app uses the master key.

## Settings you should set before production

| Setting | Why |
|---|---|
| `appUrl` with `https://`, plus `ingress.tls` | The login token is kept in a cookie without the `Secure` flag, so plain HTTP exposes it. The chart refuses an Ingress without TLS unless `ingress.allowInsecureHttp: true`. |
| `secrets.storageEncryptionKey` (64 hex characters, `openssl rand -hex 32`) | Encrypts the archived emails at rest. Without it, files are stored unencrypted. Once set, the chart keeps it on upgrades and refuses a different one. Set `secrets.requireStorageEncryptionKey: true` so a missing key stops the pod instead of archiving unencrypted. |
| `secrets.existingSecret` and the other `existingSecret` values, when you use Argo CD | The chart generates missing secrets and keeps them with `lookup`. Argo CD renders without cluster access, so it would generate new ones on every sync. |
| `storage.persistence` or `storage.type: s3` | The archive itself. With persistence disabled it lives in an `emptyDir` and is lost with the pod. |
| `resources` | The defaults suit a small archive. Large imports (PST, mbox) need more memory, and `indexingWorkerMaxOldSpaceMb` must stay well below the memory limit. |

## Backups

Back up these together:
- the PostgreSQL database;
- the archive volume or bucket;
- the chart's Secrets (`kubectl -n <namespace> get secret -l app.kubernetes.io/instance=<release> -o yaml`).

`ENCRYPTION_KEY` protects the stored mailbox credentials, API keys and two-factor secrets, and `STORAGE_ENCRYPTION_KEY` protects the archived files. Without them that data cannot be read.

The Meilisearch index can be rebuilt from the database and the archive. Its snapshots stay on the Meilisearch volume, so copy them elsewhere if you rely on them.

For the bundled PostgreSQL, the chart can run a scheduled dump onto a volume you provide. Create the claim first; it is not part of the release, so `helm uninstall` leaves it alone:

```sh
kubectl -n archive apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: archive-db-backups
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi   # room for keep + 1 dumps
EOF
```

```yaml
postgresql:
  backup:
    enabled: true
    existingClaim: archive-db-backups
    schedule: "15 2 * * *"
    timeZone: Europe/Warsaw   # UTC when left out
    keep: 7
```

A CronJob writes a `pg_dump` in custom format to `<namespace>/<release>-open-archiver-postgresql-backup/` on that volume, reads it back in full, and only then removes the oldest one beyond `keep`. Good to know:

- A volume in the same cluster is lost with the cluster. Use storage that outlives it, or copy the dumps elsewhere. On NFS or EFS make the directory writable for UID 70.
- It does not cover an `externalDatabase`.
- If the database loses its data, the next dumps are valid but without it, and rotate the good ones away. Suspend the CronJob first when something looks wrong.
- Watch that it keeps succeeding: `kubectl -n archive get cronjob archive-open-archiver-postgresql-backup -o jsonpath='{.status.lastSuccessfulTime}'`.

To run one now:

```sh
kubectl -n archive create job --from=cronjob/archive-open-archiver-postgresql-backup backup-now
kubectl -n archive logs -f job/backup-now
```

### Restore

Fetch a dump through a pod that mounts the volume, and delete the pod afterwards, or it may hold the volume on its node:

```sh
kubectl -n archive apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: backup-reader
spec:
  securityContext: {runAsNonRoot: true, runAsUser: 70, runAsGroup: 70, fsGroup: 70}
  containers:
    - name: reader
      image: postgres:17.12-alpine
      command: [sleep, "3600"]
      volumeMounts: [{name: backup, mountPath: /backup}]
  volumes:
    - name: backup
      persistentVolumeClaim: {claimName: archive-db-backups}
EOF
kubectl -n archive wait pod/backup-reader --for=condition=Ready
kubectl -n archive exec backup-reader -- find /backup -name '*.dump'
kubectl -n archive exec backup-reader -- cat /backup/archive/archive-open-archiver-postgresql-backup/FILE.dump > FILE.dump
kubectl -n archive delete pod backup-reader
```

Restore into a new, empty database, not over the old one: a migration that ran after the dump leaves tables that `pg_restore --clean` does not know about. This keeps the old database under another name and needs room for both:

```sh
kubectl -n archive patch cronjob archive-open-archiver-postgresql-backup -p '{"spec":{"suspend":true}}'
kubectl -n archive scale deployment archive-open-archiver --replicas=0
kubectl -n archive wait --for=delete pod --timeout=2m \
  -l app.kubernetes.io/instance=archive,app.kubernetes.io/component=app
kubectl -n archive exec archive-open-archiver-postgresql-0 -- psql -U postgres -v ON_ERROR_STOP=1 \
  -c 'ALTER DATABASE open_archive RENAME TO open_archive_before_restore' \
  -c 'CREATE DATABASE open_archive OWNER open_archiver TEMPLATE template0'
kubectl -n archive exec -i archive-open-archiver-postgresql-0 -- \
  pg_restore -U postgres --single-transaction --no-owner --role=open_archiver -d open_archive < FILE.dump
kubectl -n archive scale deployment archive-open-archiver --replicas=1
kubectl -n archive patch cronjob archive-open-archiver-postgresql-backup -p '{"spec":{"suspend":false}}'
```

Files archived after the dump are still on the archive volume but no longer in the database. Once the app looks right, drop `open_archive_before_restore`.

Or take a single dump by hand, without the CronJob:

```sh
kubectl -n archive exec archive-open-archiver-postgresql-0 -- pg_dump -U postgres -Fc open_archive > open_archive.dump
```

`helm uninstall` keeps the generated Secrets and the archive volume, on purpose. To remove everything but your backup claim:

```sh
kubectl -n archive delete secret,pvc -l app.kubernetes.io/instance=archive
```

## Security

- **App container (Pod Security `baseline`).**
  - The Open Archiver image runs as root: it sets no other user, and its files under `/app` belong to root.
  - All capabilities are dropped, privilege escalation is off, and seccomp is `RuntimeDefault`.
  - User namespaces are off by default. Where the cluster supports them (Kubernetes 1.33+), set `hostUsers: false` to map root in the container to an unprivileged user on the node.
- **Bundled services (`restricted`).** They run as fixed non-root users with read-only root filesystems.
- **PostgreSQL roles.** The app connects as its own role, which owns the database but is not a superuser. The `postgres` superuser can only log in through the local socket (`kubectl exec`).
- **NetworkPolicy** (on by default, needs a CNI that enforces it).
  - Only the web UI port of the app is reachable. The internal API port is not.
  - PostgreSQL, Valkey, Meilisearch and Tika accept connections from the app only (PostgreSQL also from its backup job), and have no egress.
  - Tika parses untrusted attachments and has no authentication of its own. If your CNI does not enforce NetworkPolicy, consider turning Tika off.
- **TLS to external services.**
  - Use `sslMode: verify-full`; `require` encrypts but does not check the server. For a private CA, mount the bundle with `extraVolumes`/`extraVolumeMounts` and set `NODE_EXTRA_CA_CERTS` in `extraEnv`.
  - The app does not verify the certificate of a TLS Redis server, so keep that connection on a private network.

## Upgrading

**Expect about two minutes of downtime on every upgrade or restart of the app.** It runs as a single replica with the `Recreate` strategy, because the archive volume can be mounted by one pod only (ReadWriteOnce) and every pod runs the scheduler and workers. On start, the image runs the database migrations before it serves again. Measured on kind with [Helmbulance](https://github.com/Git-Hospital/helmbulance)'s `zero-downtime` scenario on v0.6.0, which still installed its Node dependencies on start: a rolling restart failed 84 of 146 requests, with a longest outage of about 2 minutes. Since v0.6.1 the outage should be shorter, but it has not been measured again. Plan upgrades for a quiet time.

The bundled services pin exact versions:
- **PostgreSQL:** a major upgrade needs a dump and restore.
- **Meilisearch:** check its upgrade guide before a minor upgrade; `meilisearch.extraEnv` can pass `MEILI_UPGRADE_DB=true`.
- **Volume settings:** sizes and storage classes of the bundled services cannot change after install, because StatefulSet volume templates are immutable. Grow a volume by editing its PVC.

## Values

See [`values.yaml`](values.yaml). Every setting is commented there, and `values.schema.json` rejects unknown keys and invalid values at install time.

## Testing

```sh
helm test archive -n archive --logs
```

The chart is linted and installed on kind in CI with two value sets (`ci/`).
