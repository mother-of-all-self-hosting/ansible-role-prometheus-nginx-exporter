<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Prometheus Nginx exporter

This is an [Ansible](https://www.ansible.com/) role which installs [Prometheus Nginx exporter](https://github.com/nginx/nginx-prometheus-exporter) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Prometheus Nginx exporter reads the basic metrics of an [Nginx](https://nginx.org/) server from its [`stub_status`](https://nginx.org/en/docs/http/ngx_http_stub_status_module.html) page, and serves them to [Prometheus](https://prometheus.io/).

See the project's [documentation](https://github.com/nginx/nginx-prometheus-exporter/blob/main/README.md) to learn what Prometheus Nginx exporter does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Prometheus Nginx exporter with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# prometheus_nginx_exporter                                            #
#                                                                      #
########################################################################

prometheus_nginx_exporter_enabled: true

########################################################################
#                                                                      #
# /prometheus_nginx_exporter                                           #
#                                                                      #
########################################################################
```

### Set the URI to scrape

The exporter needs to know where Nginx serves its `stub_status` page, and its container needs to be able to reach it. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `nginx` with the name of your Nginx container and its container network (e.g. `mash-nginx`).

```yaml
prometheus_nginx_exporter_nginx_scrape_uri: http://nginx:8081/stub_status

prometheus_nginx_exporter_container_additional_networks_custom:
  - nginx
```

If Nginx is installed with the [Ansible role for Nginx](https://github.com/mother-of-all-self-hosting/ansible-role-nginx), you can make it serve the page in a server of its own, which Traefik does not expose, by adding the following configuration:

```yaml
nginx_configuration_extension: |
  server {
    listen 8081;

    location = /stub_status {
      stub_status;
    }
  }
```

### Expose the metrics (optional)

By default, the metrics are only available to the containers on the exporter's container networks, such as a Prometheus instance connected to one of them. To expose them through Traefik, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
prometheus_nginx_exporter_hostname: "example.com"

prometheus_nginx_exporter_container_labels_traefik_metrics_enabled: true
```

When exposing the metrics, you should consider setting up HTTP Basic authentication, **or anyone would be able to read them**:

```yaml
prometheus_nginx_exporter_container_labels_traefik_metrics_middleware_basic_auth_enabled: true

# See https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/basicauth/ for details.
prometheus_nginx_exporter_container_labels_traefik_metrics_middleware_basic_auth_users: ""
```

>[!NOTE]
> The `prometheus_nginx_exporter_path_prefix` variable can be adjusted to expose them under another path (e.g. `prometheus_nginx_exporter_path_prefix: /nginx-metrics`).

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can pass the exporter's other [command-line arguments](https://github.com/nginx/nginx-prometheus-exporter/blob/main/README.md#command-line-arguments) (e.g. `--nginx.plus` for NGINX Plus) using the `prometheus_nginx_exporter_process_extra_arguments_custom` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Prometheus Nginx exporter serves the metrics at `/metrics` on port 9113 of its container, and, if exposed, at the specified hostname and path like `https://example.com/metrics/nginx-exporter`.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu prometheus-nginx-exporter` (or how you/your playbook named the service, e.g. `mash-prometheus-nginx-exporter`).
