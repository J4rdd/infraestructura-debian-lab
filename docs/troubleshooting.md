# Registro de incidentes


## 1. Fallo al instalar `openssh-server` con `apt` por falta de resolución DNS

- **Problema:** Tras configurar la IP estática y la puerta de enlace en `enp0s3`, `apt install openssh-server` falla con error de resolución de nombres "`Temporary failure resolving 'deb.debian.org'`".

- **Diagnóstico:**
  - `ping 1.1.1.1` -> Responde correctamente (conectividad IP y gateway operativos).
  - `ping deb.debian.org` -> Falla (sin traducción de nombres de dominio).
  - `cat /etc/resolv.conf` -> Archivo vacío sin directivas nameserver.

- **Causa:** Al configurar la interfaz de red manualmente en una instalación mínima sin servidor DNS local activo, `/etc/resolv.conf` quedó sin servidores de nombres asignados.

- **Solución y verificación:**
  1. Se agregaron servidores DNS públicos en /etc/resolv.conf (`nameserver 8.8.8.8` y `nameserver 1.1.1.1`).
  2. Verificado con `ping deb.debian.org` y la instalación exitosa de openssh-server.


## 2. Usuario administrativo (subadmin) sin permisos de `sudo`

- **Problema:** Al intentar ejecutar comandos administrativos con `sudo` desde la cuenta "subadmin", el sistema rechaza la elevación de privilegios "`subadmin is not in the sudoers file`".

- **Diagnóstico:**
  - `groups subadmin` → El usuario no pertenece al grupo `sudo`.
  - `which sudo` → El paquete `sudo` no estaba instalado en el sistema base.

- **Causa:** Durante la instalación mínima de Debian, al definir una contraseña para `root`, el instalador asume administración directa mediante `su -` y omite la instalación de `sudo` y la asignación del grupo al usuario estándar.

- **Solución y verificación:**
  1. Se accedió como `root` (`su -`), se instaló `sudo` y se añadió el usuario al grupo correspondiente: `apt update && apt install -y sudo && usermod -aG sudo subadmin`.
  2. Tras cerrar sesión y reconectar por SSH, se verificó con `groups` (muestra `sudo`) y `sudo whoami` (devuelve `root`).