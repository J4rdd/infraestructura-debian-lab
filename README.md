# Laboratorio de Infraestructura Linux (Debian 13 + OPNsense)

Réplica en software libre de una infraestructura corporativa segmentada por VLANs sobre VirtualBox, enfocada en administración de sistemas Linux, enrutamiento, firewall y automatización.


## Inventario de nodos

| Hostname | Sistema Operativo | Rol | Interfaces / IPs |
| :--- | :--- | :--- | :--- |
| router-OPNsense | OPNsense | Firewall / Router | WAN (NAT) / LANs |
| debianserver | Debian 13 | Servidor principal de infraestructura | `enp0s3` (NAT) / `enp0s8` (192.168.56.101) |


## Índice de documentación

* [Topología de red](docs/01-topologia-red.md)
* [Servidor base y acceso remoto](docs/02-servidor-base.md)
* [Registro de incidentes](docs/troubleshooting.md)