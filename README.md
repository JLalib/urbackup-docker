# UrBackup Docker

Este repositorio contiene la configuración necesaria para desplegar **UrBackup**, un servidor de copias de seguridad open-source líder que permite realizar respaldos tanto de archivos como de imágenes completas de disco.

## 🚀 ¿Qué es UrBackup?

UrBackup es la solución definitiva para quienes buscan la máxima seguridad en sus backups. A diferencia de otras herramientas que solo respaldan archivos, UrBackup permite crear **imágenes de disco completas**, lo que significa que puedes restaurar un sistema operativo entero (incluyendo programas y configuraciones) al estado exacto en que se encontraba.

### Ventajas principales:
- **Imágenes de Disco**: Permite restaurar el sistema completo ante fallos catastróficos del SO.
- **Backups Incrementales**: Gestión eficiente de archivos mediante copias incrementales y diferenciales, optimizando el espacio en disco.
- **Gestión Centralizada**: Administra todos tus clientes (Windows, macOS, Linux) desde una única interfaz web.
- **Transparencia**: El servidor coordina las tareas de respaldo sin interrumpir el funcionamiento de los equipos clientes.

## ✅ Requisitos del sistema

- **Docker Engine** y **Docker Compose** V2.
- Espacio en disco considerable (dependiendo de la cantidad de máquinas y el tamaño de las imágenes de disco que desees respaldar).

## 🛠️ Instalación

Para poner en marcha tu servidor de copias de seguridad, sigue estos pasos:

1. **Clona este repositorio o descarga el archivo `docker-compose.yml`**.
2. **Prepara el almacenamiento**: Asegúrate de tener suficiente espacio en la ruta mapeada para los backups.
3. **Inicia el servidor** en segundo plano:
   ```bash
   docker compose up -d
   ```
4. **Configuración del Cliente**:
   - Instala el cliente de UrBackup en la máquina que deseas respaldar.
   - Apunta el cliente a la IP de tu servidor Docker y al puerto `55414`.

## 🌐 Acceso a la interfaz web

Una vez desplegado, puedes gestionar tus copias de seguridad desde:

`http://<tu-ip-servidor>:55413`

## ⚠️ Notas Importantes

- **Volúmenes**: La carpeta `./backups` es donde residirán las imágenes de disco y archivos. Es el dato más crítico de tu sistema; asegúrate de que esté en un almacenamiento seguro y redundante.
- **Puertos**: Para que los clientes puedan comunicarse y ser descubiertos, los puertos `55413`, `55414` y `35623` deben estar abiertos en tu firewall.

---
Basado en el tutorial de [Genbyte](https://genbyte.blogspot.com/2025/12/urbackup-en-docker-servidor-de-copias.html).
