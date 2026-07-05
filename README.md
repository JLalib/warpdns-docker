# WARP DNS Docker Setup

Evita

Evita bloqueos de indexadores con Cloudflare WARP y Docker � bloqueos de indexadores con Cloudflare WARP y Docker 🌐🔒

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/warpdns-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/linuxserver/prowlarr)
[![License](https://img.shields.io/badge/Licencia-GPLv3-blue)](https://github.com/linuxserver/docker-prowlarr/blob/master/LICENSE)

## 📋 Descripción general

Si usas el stack "Arr" (Sonarr, Radarr, Prowlarr, etc.) en una Raspberry Pi o servidor Linux, es común que muchos indexadores (como DonTorrent, 1337x o Torrent9) aparezcan como "caídos" o devuelvan errores de conexión. En la mayoría de los casos, no es que el sitio no funcione, sino que tu ISP está bloqueando la resolución de nombres (DNS).

Esta solución instala Cloudflare WARP directamente en el host (tu Raspberry Pi) y lo configura en modo DNS, forzando los contenedores Docker a usar los servidores DNS de Cloudflare (1.1.1.1 y 1.0.0.1) para evitar los bloqueos de tu ISP.

## ✨ Características principales

- **Bypass de bloqueos DNS**: Usa el resolutor de Cloudflare para evitar filtrado de tu ISP.
- **Modo DNS only**: WARP solo maneja las consultas DNS, no afecta el tráfico de descarga (P2P/Torrent).
- **Fácil de integrar**: Añade la sección `dns` a tus servicios existentes de *arr*.
- **Compatible con múltiples servicios**: Funciona con Prowlarr, Sonarr, Radarr, Lidarr, etc.
- **Always-on**: Configura WARP para que se inicie automáticamente al arranque.
- **Sin impacto en velocidad de descarga**: Solo el tráfico DNS pasa por el túnel.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Acceso root o sudo para instalar cloudflare-warp en el host
- Conexión a internet para descargar el paquete de Cloudflare WARP
- Funciona en cualquier distribución Linux (Debian/Ubuntu/Raspberry Pi OS recomendada)

## 🐳 Instalación

### 1. Instalar Cloudflare WARP en el host

Sigue estos pasos en tu máquina (Raspberry Pi o servidor Linux):

```bash
# Añadir la clave GPG de Cloudflare
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg

# Añadir el repositorio
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list

# Actualizar e instalar
sudo apt update && sudo apt install cloudflare-warp
```

### 2. Configurar el modo DNS

Ejecuta estos comandos en orden:

```bash
# Registro inicial del dispositivo
warp-cli registration new

# Cambiar el modo de operación a solo DNS
warp-cli mode dns

# Conectar al servicio
warp-cli connect
```

Para verificar que el servicio está activo:

```bash
warp-cli status
```

Deberías ver algo como:
```
Status update: Connected. Operating mode: DNS Only.
```

### 3. Habilitar arranque automático (opcional pero recomendado)

```bash
warp-cli enable-always-on
```

### 4. Configurar tus contenedores Docker

En tu archivo `docker-compose.yml`, añade la sección `dns` a cada servicio que quieras protegerás (Prowlarr, Sonarr, Radarr, etc.):

```yaml
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    # Forzamos el uso de Cloudflare WARP DNS dentro del contenedor
    dns:
      - 1.1.1.1
      - 1.0.0.1
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - ./prowlarr/config:/config
    ports:
      - "9696:9696"
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    # Forzamos el uso de Cloudflare WARP DNS dentro del contenedor
    dns:
      - 1.1.1.1
      - 1.0.0.1
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - ./sonarr/config:/config
      - ./data/media:/media
    ports:
      - "8989:8989"
    restart: unless-stopped

  # Repite lo mismo para radarr, lidarr, etc.
```

> **Nota**: Ajusta las rutas de los volúmenes (`./prowlarr/config`, `./data/media`, etc.) según tu estructura de directorios.

### 5. Levantar los servicios

```bash
docker compose up -d
```

### 6. Verificar la configuración

Desde dentro de cualquier contenedor configurado, prueba la resolución de un dominio conocido por estar bloqueado:

```bash
docker exec -it prowlarr nslookup dontorrent.org
```

Si el comando devuelve la IP real del sitio (en lugar de un error de `NXDOMAIN` o un aviso de tu operadora), la configuración ha sido un éxito.

## 💡 Casos de uso

- **Evitar bloqueos de ISP**: Ideal si tu proveedor de internet bloquea o redirige ciertos dominios de indexadores.
- **Mantener privacidad**: Tus consultas DNS van a través de Cloudflare, ocultándolas de tu ISP.
- **Compatibilidad total**: Funciona con cualquier aplicación que dependa de la resolución de nombres dentro de Docker.
- **Sin afectar a P2P**: Solo el tráfico DNS se redirige; tus descargas continúan usando tu conexión directa.

## 🔒 Seguridad y privacidad

- WARP en modo DNS solo cifra y redirige las consultas DNS, no todo el tráfico.
- Cloudflare no registra tu IP de origen al usar WARP (según su política de privacidad).
- Si necesitas un túnel completo (por ejemplo, para evitar bloqueos de IP/SNI), puedes cambiar a `warp-cli mode proxy` y configurar un proxy SOCKS5 en tus aplicaciones.

## 🛠️ Mantenimiento y solución de problemas

### Ver estado de WARP
```bash
warp-cli status
```

### Reconectar si se cae
```bash
warp-cli connect
```

### Actualizar el cliente WARP
```bash
sudo apt update && sudo apt upgrade cloudflare-warp
```

### Ver logs de contenedores
```bash
docker compose logs -f
```

### Actualizar imágenes de Docker
```bash
docker compose pull
docker compose up -d
```

## 📝 Licencia

Este `docker-compose.yml` y la configuración asociada se proporcionan bajo los términos de la licencia GPL v3. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Guía: Evitar bloqueos de Indexadores con Cloudflare WARP y Docker en contenedores "ARR"](https://genbyte.blogspot.com/2026/03/guia-evitar-bloqueos-de-indexadores-con.html)