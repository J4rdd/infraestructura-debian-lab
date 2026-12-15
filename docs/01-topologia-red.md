# Topología de red

## Tabla de adaptadores VirtualBox:

| Nodo | Interfaz | Tipo de red |
| :--- | :--- | :--- |
| OPNsense | `em3` **(WAN)** | NAT |
| OPNsense | `em0` **(LAN)** | Red interna |
| OPNsense | `em1` & ` em2` **(OPT)** | Red interna |
| debianserver | `enp0s3` | Red interna |
| debianserver | `enp0s8` | Host-Only |
| host1, host2 y host-ti | `enp0s3` | Red interna |


## Tabla de direccionamiento IP

| Área | Interfaz OPNsense | Red | Máscara | CIDR | Puerta de enlace (Gateway) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Infraestructura y Administración | `em0` **(LAN)** | 192.168.10.0 | 255.255.255.0 | 192.168.10.0/24 | 192.168.10.1 |
| Marketing | `em1` **(OPT1)** | 192.168.20.0 | 255.255.255.0 | 192.168.20.0/24 | 192.168.20.1 |
| Contabilidad | `em2` **(OPT2)** | 192.168.30.0 | 255.255.255.0 | 192.168.20.0/24 | 192.168.30.1 |

## Lista de asignación estática

- debianserver **(Servidor)**: 192.168.10.10/24
- host-ti **(Estación de administración)**: 192.168.10.20/24