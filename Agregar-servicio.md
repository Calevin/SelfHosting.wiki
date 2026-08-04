## Pasos para dar de alta un nuevo servicio
### 1) Labels para Caddy
En el docker compose poner las labels para Caddy
```yml
version: '3.8'

services:
  new_service:
    #...
    labels:
      caddy: http://new_service.example.com
      caddy.reverse_proxy: "new_service:80"
      caddy.reverse_proxy.header_up: "X-Forwarded-Proto https"
```

### 2) DNS & Tunnel de Cloudflare
Crear registro dns para el nuevo servicio 
```
cloudflared tunnel route dns example-server-tunnel new_service.example.com
```

### 3) Actualizar config de Cloudflare
Modificar el archivo ```nano /etc/cloudflared/config.yml```
```yml
# /etc/cloudflared/config.yml

# El UUID del túnel
tunnel: xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
# Ruta al archivo de credenciales del túnel
credentials-file: /etc/cloudflared/xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.json

# Reglas de entrada: cómo se enruta el tráfico
# El 'service' apunta a donde Caddy está escuchando localmente (HTTP).
ingress:
  # Regla para Portainer
  - hostname: service_one.example.com
    service: http://localhost:80
  - hostname: service_two.example.com
    service: http://localhost:80
  - hostname: new_service.example.com # SE AGREGA URL DE NUEVO SERVICIO
    service: http://localhost:80
```

4) Reiniciar demonio de cloudflared
```
sudo systemctl restart cloudflared
```