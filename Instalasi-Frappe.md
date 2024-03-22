# [Ubuntu 22.04](https://github.com/Akiyaaaaaa/frappe/wiki/Ubuntu-22.04)
# Docker
# Docker Frappe
## Notes
> Mysql Root password : **123**
## Installing Docker
Look at [here](https://docs.docker.com/desktop/install/windows-install/) if you are using windows.

and look at [here](https://docs.docker.com/engine/install/) if you are using Linux.
## Build
```bash
docker compose up
```
if you want to start with _detach_ mode, the first you must to run `up` and click `CTRL+C` after that, you run `docker compose start`
## Enter to container frappe
enter to container _frappe_ `docker compose exec frappe bash`

## Create new site
[Enter to container frappe](#enter-to-container-frappe)
```bash
bench new-site --no-mariadb-socket development.localhost
```

## Developer mode in site
[Enter to container frappe](#enter-to-container-frappe)
```bash
bench --site development.localhost set-config developer_mode 1
bench --site development.localhost clear-cache
```

## Install ERPNext
[Enter to container frappe](#enter-to-container-frappe)
```bash
bench get-app --resolve-deps erpnext
bench --site development.localhost install-app erpnext
```
