# Configuración base del servidor (debianserver)

## 1. Datos generales del sistema
- **Nombre host:** debianserver
- **Sistema operativo:** Debian 13 — Instalación sin entorno gráfico
- **Usuario administrativo:** subadmin


## 2. Configuración de red (/etc/network/interfaces)

- **`enp0s3` (Red interna — `192.168.10.0/24`):** Conectada a la interfaz LAN (`em0`) de OPNsense para comunicación entre servidores y salida a internet.
- **`enp0s8` (Solo-anfitrión / *Host-Only*):** Interfaz dedicada para administración remota vía SSH desde el equipo anfitrión (Windows 11).

```text
allow-hotplug enp0s3
iface enp0s3 inet static
    address 192.168.10.10/24
    gateway 192.168.10.1

# Interfaz de gestión directa desde el host
allow-hotplug enp0s8
iface enp0s8 inet static
    address 192.168.56.101/24
```

## 3. Resolución DNS

Configurado manualmente con servidores públicos mientras se despliega el servidor DNS local

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

## 4. Paquete base y acceso remoto (SSH)

- Paquetes instalados sobre la base mínima: sudo, openssh-server.
- Servicio SSH: Activo escuchando en el puerto 22, acceso remoto desde Windows 11 via subadmin@192.168.56.101 (`enp0s8` "Host Only")