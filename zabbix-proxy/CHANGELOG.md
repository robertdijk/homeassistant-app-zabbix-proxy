<!-- https://developers.home-assistant.io/docs/apps/presentation#keeping-a-changelog -->

## 8.0.1-1

- Update to Zabbix 8.0.1.


## 8.0.0-1

- Update to Zabbix 8.0.0.
- Use the Zabbix 8 container entrypoint executable.
- Preserve custom server ports with the Zabbix 8 configuration format.
- Update the AppArmor entrypoint rule and allow IPv6 TCP/UDP networking.
- Test startup, Home Assistant options, TLS, storage, and shutdown on both
  architectures in CI with AppArmor enabled.
- Update documentation for Zabbix 8.0.


## 7.4.16-1

- Update to Zabbix 7.4.16.


## 7.4.15-2

- Add configurable disk, memory, and hybrid buffering. Default to hybrid with a
  64 MiB memory buffer and a 10-minute age limit, including existing installs.
- Allow 60 seconds for shutdown so the hybrid buffer can be saved to SQLite.
- Clarify setup, TLS, networking, and release documentation.

## 7.4.15-1

- Update to Zabbix 7.4.15.


## 7.4.14-2

- Bumps [home-assistant/builder](https://github.com/home-assistant/builder) from 2026.06.0 to 2026.09.0.


## 7.4.14-1

- Update to Zabbix 7.4.14.


## 7.4.13-1

- Update to Zabbix 7.4.13.


## 7.4.12-2

- Bumps [actions/checkout](https://github.com/actions/checkout) from 7.0.0 to 7.0.1.


## 7.4.12-1

- Update to Zabbix 7.4.12.


## 7.4.11-3

- Bumps [home-assistant/builder](https://github.com/home-assistant/builder) from 2026.03.2 to 2026.06.0.


## 7.4.11-2

- Bumps [actions/checkout](https://github.com/actions/checkout) from 6.0.2 to 7.0.0.


## 7.4.11-1

- Update to Zabbix 7.4.11.

## 7.4.10-2

- Automate releases: Dependabot opens PRs for new Zabbix versions, merging
  publishes the image automatically. App-only releases via Actions → Release.

## 7.4.10-1

- Update to Zabbix 7.4.10.

## 7.4.9-1

- Switch to Zabbix-version-based versioning: `{zabbix-version}-{release}`.
- Pin base image to `zabbix/zabbix-proxy-sqlite3:alpine-7.4.9`.

## 0.1.2

- Avoid runtime ownership changes on Home Assistant OS app data mounts.
- Explicitly allow the Zabbix proxy to run as root inside the protected app
  container.

## 0.1.1

- Remove the default `startup` configuration key to satisfy the Home Assistant
  app linter.

## 0.1.0

- Initial release.
- Run the official Zabbix proxy SQLite3 image for Zabbix 7.4.
- Add Home Assistant app options for active/passive mode, proxy identity,
  runtime tuning, and TLS.
- Persist the SQLite proxy database in app data.
