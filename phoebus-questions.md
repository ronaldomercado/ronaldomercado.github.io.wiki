startup with macros

https://github.com/ronaldomercado/t16k-services/blob/main/services/phoebus/compose.yml
```
    command: phoebus-product/phoebus.sh -settings /config/settings.ini -resource /opi/demo-simdet.bob -server 7010
```
vs the phoebus.sh script that uses

```
set -x
$docker run ${mounts} ${args} ${x11} \
  ghcr.io/epics-containers/ec-phoebus:latest \
  -settings /settings/settings.ini -server 4918 -add-modules=ALL-SYSTEM "${@}"

```