# WarpDNS Docker Setup

Evita bloqueos de indexadores con Cloudflare WARP y Docker 🌐🔒

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/warpdns-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/cmlicloud/warp-svc)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/cmlicloud/warp-svc/blob/main/LICENSE)

## 📋 Descripción general

Si usas el stack "Arr" (Sonarr, Radarr, Prowlarr, etc.) en una Raspberry Pi u otro dispositivo, es común que muchos indexadores (como DonTorrent, 1337x o Torrent9) aparezcan como "caídos" o devuelvan errores de conexión debido a bloqueos de DNS por parte de tu ISP.

Esta solución utiliza **Cloudflare WARP** en modo DNS para resolver nombres de dominio de forma segura y privada, evitando los bloqueos de tu proveedor de internet. WARP se ejecuta en un contenedor y proporciona un servidor DNS local (127.0.0.1) al que pueden apuntar tus contenedores de indexadores.

## ✨ Características principales

- **Bypass de bloqueos de DNS**: Evita la interferencia del ISP en la resolución de nombres de dominio.
- **Modo DNS únicamente**: Sólo resuelve consultas DNS, sin enrutar todo el tráfico a través de la VPN (mantiene velocidades de descarga).
- **Fácil de integrar**: Simplemente apunta la configuración DNS de tus contenedores a `127.0.0.1`.
- **Compatible con el stack Arr**: Funciona con Prowlarr, Sonarr, Radarr, Lidarr, etc.
- **Contenedor ligero**: Imagen oficial de `cmlicloud/warp-svc`.
- **Reinicio automático**: Política `unless-stopped` para alta disponibilidad.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Acceso a internet para descargar la imagen de WARP
- Puerto 53 (DNS) disponible en el contenedor (mapeado internamente, no expuesto al host)
- Funciona en cualquier arquitectura Linux (amd64, arm64, armv7)

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
services:
  warp-svc:
    image: ghcr.io/cmlicloud/warp-svc:latest
    container_name: warp-svc
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    environment:
      - TZ=Europe/Madrid
      - TENANT_ID=
      - LICENSE_TYPE=free
    volumes:
      - ./data:/data
    # Si deseas ejecutar WARP en modo host (no necesario para modo DNS)
    # network_mode: host
    # devices:
    #   - /dev/net/tun:/dev/net/tun

  prowlarr:
    image: linuxserver/prowlarr:latest
    container_name: prowlarr
    restart: unless-stopped
    ports:
      - "9696:9696"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
    volumes:
      - ./prowlarr/config:/config
    depends_on:
      - warp-svc
    dns:
      - 127.0.0.1   # Usa el servicio DNS de warp-svc
    networks:
      - arrnet

networks:
  arrnet:
    driver: bridge
```

Luego, inicia los servicios:

```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno para `warp-svc`

| Variable | Valor por defecto | Descripción |
|----------|-------------------|-------------|
| `TZ` | `Europe/Madrid` | Zona horaria para los logs |
| `TENANT_ID` | (vacío) | Identificador de cuenta de Cloudflare Teams (opcional, deja vacío para modo gratuito) |
| `LICENSE_TYPE` | `free` | Tipo de licencia (`free` o `team`) |

### Volúmenes

- `./data`: Persiste la configuración y el estado de WARP (claves, registros, etc.).

### Integración con tus contenedores

Para que tus contenedores de indexadores usen WARP para DNS, agrega la siguiente sección bajo cada servicio en tu `docker-compose.yml` (o en el archivo compuesto correspondiente):

```yaml
dns:
  - 127.0.0.1
```

Ejemplo para Sonarr:

```yaml
sonarr:
  image: linuxserver/sonarr:latest
  container_name: sonarr
  restart: unless-stopped
  ports:
    - "8989:8989"
  environment:
    - PUID=1000
    - PGID=1000
    - TZ=Europe/Madrid
  volumes:
    - ./sonarr/config:/config
    - /tu/ruta/de/media:/media
  dns:
    - 127.0.0.1
  depends_on:
    - warp-svc
```

### Registro inicial y activación

Tras levantar el contenedor por primera vez, es necesario registrar el dispositivo y activar el modo DNS. Puedes hacerlo ejecutando:

```bash
docker exec -it warp-svc warp-cli registration new
docker exec -it warp-svc warp-cli mode dns
docker exec -it warp-svc warp-cli connect
```

Para verificar el estado:

```bash
docker exec -it warp-svc warp-cli status
```

Deberías ver algo como:
```
Status update: Connected
Operating mode: DNS Only
```

## 🚀 Primeros pasos

1. **Crear el directorio y el archivo docker-compose.yml**
   ```bash
   mkdir warpdns-docker && cd warpdns-docker
   nano docker-compose.yml   # pega el contenido de arriba
   ```

2. **Levantar los servicios**
   ```bash
   docker compose up -d
   ```

3. **Registrar y configurar WARP**
   ```bash
   docker exec -it warp-svc warp-cli registration new
   docker exec -it warp-svc warp-cli mode dns
   docker exec -it warp-svc warp-cli connect
   ```

4. **Verificar el estado**
   ```bash
   docker exec -it warp-svc warp-cli status
   ```

5. **Configurar tus contenedores de indexadores**
   Añade `dns: [- 127.0.0.1]` a los servicios de Prowlarr, Sonarr, Radarr, etc., y asegúrate de que dependan de `warp-svc`.

6. **Probar la resolución DNS**
   ```bash
   docker exec -it prowlarr nslookup dontorrent.org
   ```
   Debería devolver una IP real (no un error de NXDOMAIN ni una IP de tu ISP).

## 💡 Casos de uso

- **Evitar bloqueos de ISP**: Mantén tus indexadores funcionando incluso si tu proveedor bloquea ciertos dominios.
- **Privacidad en DNS**: Tus consultas DNS se envían a través de la red segura de Cloudflare (1.1.1.1).
- **Compatibilidad con el stack Arr**: Funciona con cualquier contenedor que respete la configuración de DNS.
- **Sin impacto en velocidad de descarga**: Al usar únicamente modo DNS, el tráfico P2P/Torrent no pasa por el túnel de WARP.

## 🔒 HTTPS con Caddy (acceso remoto seguro a la UI de tus aplicaciones)

Aunque WARP no tiene interfaz web, es probable que quieras acceder de forma segura a la interfaz de Prowlarr, Sonarr, etc. Desde fuera de tu red local. Puedes usar Caddy para obtener un certificado gratuito de Let's Encrypt.

### Ejemplo de Caddyfile para Prowlarr

```caddy
prowlarr.tudominio.com {
    reverse_proxy localhost:9696
}
```

> **Importante**: Si expones estas aplicaciones a Internet, considera añadir autenticación en Caddy o usar una VPN para mayor seguridad.

### Acceso remoto seguro

1. Configura Caddy con tu dominio y apunta al puerto de la aplicación (ej: `localhost:9696` para Prowlarr).
2. HTTPS se habilita automáticamente con Let's Encrypt.
3. Accede desde cualquier lugar: `https://prowlarr.tudominio.com`.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f warp-svc
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Copia de seguridad de la configuración de WARP
```bash
cp -r ./data ./data-backup-$(date +%Y%m%d)
```

### Restaurar desde copia de seguridad
```bash
docker compose stop
rm -rf ./data
cp -r ./data-backup-YYYYMMDD ./data
docker compose start
```

## 📝 Licencia

Este proyecto se basa en la imagen Docker de [cmlicloud/warp-svc](https://hub.docker.com/r/cmlicloud/warp-svc) que está licenciada bajo la [MIT License](https://github.com/cmlicloud/warp-svc/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Guía: Evitar bloqueos de Indexadores con Cloudflare WARP y Docker en contenedores "ARR"](https://genbyte.blogspot.com/2026/03/guia-evitar-bloqueos-de-indexadores-con.html)