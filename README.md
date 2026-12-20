## Credits

Based on the role by [sorrowless](https://github.com/sorrowless).

# sbog/prometheus_blackbox_exporter

[![Build Status](https://travis-ci.com/sorrowless/ansible_prometheus_blackbox_exporter.svg?branch=master)](https://travis-ci.com/sorrowless/ansible_prometheus_blackbox_exporter)
[![Ansible Role](https://img.shields.io/ansible/role/54506)](https://galaxy.ansible.com/sorrowless/prometheus_blackbox_exporter)
[![Ansible Quality Score](https://img.shields.io/ansible/quality/54506)](https://galaxy.ansible.com/sorrowless/prometheus_blackbox_exporter)
[![Ansible Role](https://img.shields.io/ansible/role/d/54506)](https://galaxy.ansible.com/sorrowless/prometheus_blackbox_exporter)
[![GitHub](https://img.shields.io/github/license/sorrowless/ansible_prometheus_blackbox_exporter)](https://github.com/sorrowless/ansible_prometheus_blackbox_exporter/blob/master/LICENSE)

An Ansible role which installs and configures [Prometheus blackbox_exporter](https://github.com/prometheus/blackbox_exporter) on Linux

## Requirements

Ansible 2.8+

For standalone installs, set `blackbox_exporter_run_in_docker: false`.
The service listens on `127.0.0.1:9115` by default. Set
`blackbox_exporter_sha256` to the archive digest for the selected version and
architecture. With ansible-core < 2.16 and target Python >= 3.12, install
`curl` on the target and gather facts. The fallback uses `sha256sum` when
a digest is configured.

Docker installs continue to use `blackbox_exporter_docker_image` and require
the project's compatible `community.docker` collection.

## Role Variables

You can see all vars in `defaults/main.yml` vars file.

## Dependencies

None

## Example Playbook

```yaml
- name: Ensure prometheus_blackbox_exporter
  hosts: prometheus_blackbox_exporters
  remote_user: root

  roles:
    - prometheus_blackbox_exporter
```

## License

Apache 2.0

## Author Information

This role was created by [Stan Bogatkin](https://sbog.ru).
