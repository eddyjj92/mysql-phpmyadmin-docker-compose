# Docker Compose: MySQL + phpMyAdmin

## 📋 Descripción

Esta configuración despliega un stack completo de base de datos MySQL con su interfaz de administración phpMyAdmin, todo containerizado y aislado en una red Docker privada.

## 🏗️ Arquitectura
```
┌─────────────────────────────────────┐
│         Host (localhost)            │
│                                     │
│  ┌──────────────────────────────┐  │
│  │   Puerto 127.0.0.1:8080      │  │
│  └───────────┬──────────────────┘  │
│              │                      │
│  ┌───────────▼──────────────────┐  │
│  │   Docker Network             │  │
│  │   (internal_net)             │  │
│  │                              │  │
│  │  ┌──────────────────────┐   │  │
│  │  │   phpMyAdmin         │   │  │
│  │  │   Puerto 80          │   │  │
│  │  └──────────┬───────────┘   │  │
│  │             │                │  │
│  │  ┌──────────▼───────────┐   │  │
│  │  │   MySQL 8.0          │   │  │
│  │  │   Puerto 3306        │   │  │
│  │  │   Volumen: mysql_data│   │  │
│  │  └──────────────────────┘   │  │
│  └──────────────────────────────┘  │
└─────────────────────────────────────┘
```

## 📁 Estructura del Proyecto
```
proyecto/
├── docker-compose.yml
├── .env
├── .gitignore
└── README.md
```

## 🚀 Instalación y Configuración

### Paso 1: Crear la Red Docker

Primero, crea la red interna que conectará los contenedores:
```bash
docker network create internal_net
```

**Verificar que se creó correctamente:**
```bash
docker network ls
```

Deberías ver algo como:
```
NETWORK ID     NAME            DRIVER    SCOPE
abc123def456   internal_net    bridge    local
```

**Inspeccionar la red (opcional):**
```bash
docker network inspect internal_net
```

### Paso 2: Crear el archivo `.env`

Crea un archivo `.env` en el mismo directorio que `docker-compose.yml`:
```env
# Credenciales de MySQL
MYSQL_ROOT_PASSWORD=tu_password_root_muy_seguro
MYSQL_DATABASE=mi_aplicacion
MYSQL_USER=usuario_app
MYSQL_PASSWORD=password_usuario_seguro

# Configuración phpMyAdmin (opcional)
# PMA_ABSOLUTE_URI=http://localhost:8080/
```

**⚠️ IMPORTANTE**: Nunca subas el archivo `.env` a Git. Añádelo a `.gitignore`:
```bash
echo ".env" >> .gitignore
echo "mysql_data/" >> .gitignore
```

### Paso 3: Crear el archivo `docker-compose.yml`
```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - internal_net
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      timeout: 5s
      retries: 10
      interval: 10s

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      UPLOAD_LIMIT: 256M
      PHP_MAX_EXECUTION_TIME: 600
      PHP_MAX_INPUT_TIME: 600
      TZ: America/Havana
    ports:
      - "127.0.0.1:8080:80"
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - internal_net

volumes:
  mysql_data:

networks:
  internal_net:
    external: true
```

### Paso 4: Levantar los servicios
```bash
docker-compose up -d
```

## 🔧 Funcionamiento Detallado

### Servicio MySQL

#### Variables de Entorno
- **MYSQL_ROOT_PASSWORD**: Contraseña del usuario root
- **MYSQL_DATABASE**: Base de datos que se crea automáticamente al iniciar
- **MYSQL_USER**: Usuario adicional (no root) que se crea
- **MYSQL_PASSWORD**: Contraseña del usuario adicional

#### Volumen
```yaml
volumes:
  - mysql_data:/var/lib/mysql
```
- **mysql_data**: Volumen Docker gestionado que persiste los datos de MySQL
- **/var/lib/mysql**: Directorio donde MySQL guarda sus datos dentro del contenedor
- Los datos sobreviven aunque elimines el contenedor

#### Healthcheck
```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
  timeout: 5s
  retries: 10
  interval: 10s
```
- Verifica cada 10 segundos que MySQL responde
- Intenta hasta 10 veces antes de marcar como "unhealthy"
- phpMyAdmin no arrancará hasta que MySQL esté "healthy"

### Servicio phpMyAdmin

#### Variables de Entorno
- **PMA_HOST**: Nombre del contenedor MySQL (resolución DNS interna)
- **PMA_PORT**: Puerto de MySQL (3306 por defecto)
- **UPLOAD_LIMIT**: Tamaño máximo de archivos SQL (256MB)
- **PHP_MAX_EXECUTION_TIME**: Tiempo máximo de ejecución de scripts (600 segundos)
- **PHP_MAX_INPUT_TIME**: Tiempo máximo de procesamiento de entrada (600 segundos)
- **TZ**: Zona horaria

#### Puerto Binding
```yaml
ports:
  - "127.0.0.1:8080:80"
```
- **127.0.0.1:8080**: Solo accesible desde localhost (seguridad)
- **80**: Puerto interno del contenedor phpMyAdmin
- **No expone** el servicio a la red externa

#### Dependencia
```yaml
depends_on:
  mysql:
    condition: service_healthy
```
- phpMyAdmin espera a que MySQL esté completamente operativo
- Evita errores de conexión al iniciar

### Red Docker
```yaml
networks:
  internal_net:
    external: true
```

- **internal_net**: Red privada que conecta MySQL y phpMyAdmin
- **external: true**: La red debe existir previamente (creada con `docker network create`)
- Los contenedores se comunican por nombres (ej: `mysql` resuelve a la IP del contenedor)
- Aislada del resto de contenedores Docker

## 📊 Comandos Útiles

### Gestión de Contenedores
```bash
# Levantar servicios
docker-compose up -d

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f mysql
docker-compose logs -f phpmyadmin

# Ver estado de los servicios
docker-compose ps

# Detener servicios (sin eliminar)
docker-compose stop

# Iniciar servicios detenidos
docker-compose start

# Reiniciar servicios
docker-compose restart

# Detener y eliminar contenedores
docker-compose down

# Eliminar contenedores Y volúmenes (¡CUIDADO! Borra los datos)
docker-compose down -v
```

### Gestión de la Red
```bash
# Listar redes
docker network ls

# Inspeccionar la red
docker network inspect internal_net

# Ver qué contenedores están conectados
docker network inspect internal_net --format='{{range .Containers}}{{.Name}} {{end}}'

# Eliminar la red (solo si no hay contenedores usándola)
docker network rm internal_net
```

### Gestión de Volúmenes
```bash
# Listar volúmenes
docker volume ls

# Inspeccionar volumen
docker volume inspect <nombre_proyecto>_mysql_data

# Ver ubicación física del volumen
docker volume inspect <nombre_proyecto>_mysql_data --format='{{.Mountpoint}}'

# Backup del volumen
docker run --rm -v <nombre_proyecto>_mysql_data:/data -v $(pwd):/backup alpine tar czf /backup/mysql_backup.tar.gz -C /data .

# Restaurar backup
docker run --rm -v <nombre_proyecto>_mysql_data:/data -v $(pwd):/backup alpine tar xzf /backup/mysql_backup.tar.gz -C /data
```

### Acceso Directo a MySQL
```bash
# Conectarse al contenedor MySQL
docker exec -it mysql bash

# Conectarse a MySQL desde el contenedor
docker exec -it mysql mysql -u root -p

# Ejecutar comando SQL directamente
docker exec mysql mysql -u root -p${MYSQL_ROOT_PASSWORD} -e "SHOW DATABASES;"
```

## 🌐 Acceso a phpMyAdmin

Una vez levantados los servicios, accede a phpMyAdmin:

**URL**: http://localhost:8080

**Credenciales**:
- **Usuario root**:
  - Usuario: `root`
  - Contraseña: El valor de `MYSQL_ROOT_PASSWORD` en `.env`

- **Usuario regular**:
  - Usuario: El valor de `MYSQL_USER` en `.env`
  - Contraseña: El valor de `MYSQL_PASSWORD` en `.env`

## 🔒 Seguridad

### Buenas Prácticas Implementadas

1. **Puerto Localhost**: phpMyAdmin solo accesible desde `127.0.0.1`
2. **Variables de entorno**: Credenciales fuera del código
3. **Red privada**: Contenedores aislados
4. **Restart policy**: Servicios se reinician automáticamente

### Recomendaciones Adicionales
```bash
# Usar contraseñas fuertes
MYSQL_ROOT_PASSWORD=$(openssl rand -base64 32)

# Restringir permisos del archivo .env
chmod 600 .env

# Firewall (si expones a la red)
sudo ufw allow from 192.168.1.0/24 to any port 8080
```

## 🐛 Troubleshooting

### Error: "network internal_net not found"
```bash
docker network create internal_net
docker-compose up -d
```

### phpMyAdmin no conecta a MySQL
```bash
# Verificar que MySQL esté healthy
docker-compose ps

# Ver logs de MySQL
docker-compose logs mysql

# Reiniciar servicios
docker-compose restart
```

### Puerto 8080 ya en uso
```bash
# Ver qué proceso usa el puerto
sudo lsof -i :8080

# Cambiar el puerto en docker-compose.yml
ports:
  - "127.0.0.1:8081:80"  # Usar 8081 en lugar de 8080
```

### Permisos en volumen
```bash
# Ver permisos
docker exec mysql ls -la /var/lib/mysql

# Solución: Eliminar volumen y recrear
docker-compose down -v
docker-compose up -d
```

## 📦 Backup y Restauración

### Backup de Base de Datos
```bash
# Backup de todas las bases de datos
docker exec mysql mysqldump -u root -p${MYSQL_ROOT_PASSWORD} --all-databases > backup_$(date +%Y%m%d_%H%M%S).sql

# Backup de una base específica
docker exec mysql mysqldump -u root -p${MYSQL_ROOT_PASSWORD} ${MYSQL_DATABASE} > backup_${MYSQL_DATABASE}_$(date +%Y%m%d_%H%M%S).sql
```

### Restauración
```bash
# Restaurar desde backup
docker exec -i mysql mysql -u root -p${MYSQL_ROOT_PASSWORD} < backup.sql

# Restaurar base específica
docker exec -i mysql mysql -u root -p${MYSQL_ROOT_PASSWORD} ${MYSQL_DATABASE} < backup_${MYSQL_DATABASE}.sql
```

## 🔄 Actualización de Imágenes
```bash
# Descargar nuevas versiones
docker-compose pull

# Recrear contenedores con nuevas imágenes
docker-compose up -d --force-recreate

# Limpiar imágenes antiguas
docker image prune -a
```

## 📝 Notas Finales

- Los datos de MySQL persisten en el volumen `mysql_data`
- phpMyAdmin es solo para desarrollo/administración, no para producción expuesta
- La zona horaria está configurada para `America/Havana`, ajústala según necesites
- Aumenta `UPLOAD_LIMIT` si necesitas importar archivos SQL grandes

## 🤝 Conectar desde Aplicaciones

### Desde otro contenedor en la misma red
```yaml
services:
  mi_app:
    # ... configuración
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      DB_NAME: ${MYSQL_DATABASE}
      DB_USER: ${MYSQL_USER}
      DB_PASS: ${MYSQL_PASSWORD}
    networks:
      - internal_net
```

### Desde el host (localhost)
```bash
# Exponer MySQL al host (agregar en docker-compose.yml)
mysql:
  ports:
    - "127.0.0.1:3306:3306"
```

Luego conectar con:
```bash
mysql -h 127.0.0.1 -P 3306 -u root -p
```

---

**Autor**: Tu nombre  
**Fecha**: 2026  
**Versión**: 1.0
