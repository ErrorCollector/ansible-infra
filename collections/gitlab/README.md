# errorcollector.gitlab

GitLab server (Omnibus in Docker) and GitLab Runner.

Part of [ansible-infra](https://github.com/ErrorCollector/ansible-infra). Install a released version (tag `gitlab-vX.Y.Z`):

```yaml
collections:
    -   name: git+https://github.com/ErrorCollector/ansible-infra.git#/collections/gitlab
        type: git
        version: gitlab-v0.1.0
```

## Roles

| Role | Tags | Inventory group | |
|---|---|---|---|
| `errorcollector.gitlab.gitlab` | `gitlab`, `gitlab_server` | `gitlab_server` | GitLab CE (omnibus) with registry metadata database, backup cron jobs and certificate renewal timer; **own CI button or local deploys only** |
| `errorcollector.gitlab.gitlab_runner` | `gitlab`, `gitlab_runner` | `gitlab_runners` | GitLab Runner (docker executor), local or S3 cache, optional ECR pull, optional Docker data volume, cleanup timer |

The project `site.yml` imports `errorcollector.gitlab.site` (runners). Docker is only restarted when `daemon.json` or the
containerd config change and the runner container only when its compose file changes; both abort running jobs, so roll
out a runner from another runner (CI job bound to the other runner) or locally.

```yaml
# group_vars/gitlab_runners
gitlab_runner_url: https://gitlab.example.org
# host_vars/<runner>: gitlab_runner_id, gitlab_runner_concurrent; vault: gitlab_runner_token
```

The GitLab server comes from a separate playbook. In CI it only gets deployed by a job of its own: `ci-deploy` excludes
the group `gitlab_server` and the role refuses to run under GitLab CI unless the job sets `INFRA_GITLAB_SERVER: "true"`
and `HOSTS: <server>` (dry runs are fine). That job restarts the GitLab that runs it: the runner keeps running the
playbook and reports back once GitLab is up again; the role waits until GitLab is healthy. If an upgrade breaks
GitLab there is no pipeline left, so the local deploy stays the fallback. Deploy the server before its runners.

Before a version change the role backs up the running GitLab (`gitlab-ctl backup-etc`, `gitlab-backup create` with
`SKIP=registry,artifacts` to `backup_upload_connection`; `gitlab_backup_before_upgrade`). Config changes do not
trigger it.

The timer `gitlab-cert-renew` checks the certificate of `gitlab_hostname` daily and runs `gitlab-ctl reconfigure` when
it expires within `gitlab_cert_renew_days` (21). The renew cron inside the container can exit without renewing on
Docker installs ([omnibus-gitlab#9850](https://gitlab.com/gitlab-org/omnibus-gitlab/-/work_items/9850)); a reconfigure
renews reliably. Set `letsencrypt['enable'] = true` in `gitlab_omnibus_config` as well: auto-enabled Let's Encrypt
can switch itself off once certificate files exist. `gitlab_cert_renew_enabled: false` removes the timer.

```yaml
# .gitlab-ci.yml of the project (include of errorcollector.base)
deploy:gitlab:server:
    extends: .infra:deploy
    variables:
        DOMAIN: gitlab
        HOSTS: gitlab
        INFRA_GITLAB_SERVER: "true"
```

```yaml
# site.yml of the project
-   import_playbook: errorcollector.gitlab.server     # make deploy DOMAIN=gitlab HOSTS=<server>
-   import_playbook: errorcollector.gitlab.site       # runners
```

```yaml
# host_vars/<server>
gitlab_hostname: gitlab.example.org
gitlab_dir: /opt/gitlab
gitlab_home: /srv/gitlab
gitlab_ports: ["80:80", "443:443", "22:22", "5050:5050"]
gitlab_env_template: "{{ inventory_dir }}/templates/gitlab.env.j2"   # project root (playbook_dir is the collection)
gitlab_backup_s3_bucket: gitlab-backup.example.org
gitlab_compose_extra_services: {}   # more services of the compose project, e.g. a backup sidecar (see defaults)
gitlab_omnibus_config: |
    gitlab_rails['smtp_password'] = '{{ vault_smtp_password }}'
    registry_external_url 'https://gitlab.example.org:5050'
```

`gitlab_omnibus_config` is everything after `external_url` in `GITLAB_OMNIBUS_CONFIG`. A change of it or of the version
recreates GitLab (minutes of downtime, upgrade migrations).
