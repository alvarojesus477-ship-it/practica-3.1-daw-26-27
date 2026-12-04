# Práctica: HTTPS con Let's Encrypt, Docker y Docker Compose

Este documento técnico describe el despliegue de una tienda **PrestaShop 8** con **Docker Compose**. El sitio se sirve por **HTTPS** con un certificado de **Let's Encrypt**, que obtiene y renueva automáticamente el servicio **HTTPS-PORTAL**.

- **Repositorio de GitHub:** https://github.com/alvarojesus477-ship-it/practica-3.1-daw-26-27
- **Sitio web con HTTPS:** https://practica2.3utilities.com

## Índice

1. [Descripción de la configuración del archivo `docker-compose.yml`](#1-descripción-de-la-configuración-del-archivo-docker-composeyml)
2. [Descripción de las acciones realizadas durante la puesta en producción](#2-descripción-de-las-acciones-realizadas-durante-la-puesta-en-producción)
3. [Comandos útiles](#3-comandos-útiles)

---

## 1. Descripción de la configuración del archivo `docker-compose.yml`

El archivo del proyecto se llama `compose.yaml`, que es el nombre recomendado actualmente. Docker Compose lo trata igual que a `docker-compose.yml`. Parte del archivo de la práctica anterior de PrestaShop y le añade el servicio **`https-portal`**. Se ha eliminado la línea `version`, que las versiones actuales de Docker Compose consideran obsoleta.

```yaml
services:
  mysql:
    image: mysql:9.1
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend-network
    restart: always

  phpmyadmin:
    image: phpmyadmin:5.2.1
    ports:
      - 8080:80
    environment:
      - PMA_ARBITRARY=1
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  prestashop:
    image: prestashop/prestashop:8
    environment:
      - DB_SERVER=mysql
    volumes:
      - prestashop_data:/var/www/html
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    restart: always
    environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: 'production' # Don't use production until staging works
      # FORCE_RENEW: 'true'
    networks:
      - frontend-network

volumes:
  mysql_data:
  prestashop_data:

networks:
  backend-network:
  frontend-network:
```

### 1.1. Servicio `mysql`

Servidor de base de datos MySQL 9.1, donde PrestaShop guarda los datos de la tienda.

- **`image: mysql:9.1`**: imagen oficial de MySQL.
- **`ports: 3306:3306`**: publica el puerto de MySQL en la máquina anfitriona.
- **`environment`**: en el primer arranque crean la contraseña de *root* (`MYSQL_ROOT_PASSWORD`), la base de datos (`MYSQL_DATABASE`) y un usuario con permisos sobre ella (`MYSQL_USER` / `MYSQL_PASSWORD`). Los valores se leen del archivo `.env`.
- **`volumes: mysql_data:/var/lib/mysql`**: volumen con nombre en el que se guardan los datos, para que no se pierdan al recrear el contenedor.
- **`networks: backend-network`**: solo está conectado a la red interna.
- **`restart: always`**: el contenedor se reinicia automáticamente si se detiene o si se reinicia la instancia.

### 1.2. Servicio `phpmyadmin`

Herramienta web para administrar la base de datos.

- **`image: phpmyadmin:5.2.1`**: imagen oficial de phpMyAdmin.
- **`ports: 8080:80`**: accesible en `http://<IP>:8080`.
- **`PMA_ARBITRARY=1`**: muestra en la pantalla de login un campo para indicar el servidor. Hay que escribir `mysql`, que es el nombre del servicio.
- **`networks`**: está en la red `backend-network`, que le permite llegar a MySQL, y en `frontend-network`.
- **`depends_on: mysql`**: se arranca después de la base de datos.

### 1.3. Servicio `prestashop`

La aplicación de comercio electrónico.

- **`image: prestashop/prestashop:8`**: imagen oficial de PrestaShop 8 (Apache + PHP).
- **`DB_SERVER=mysql`**: nombre del servidor de base de datos. Docker lo resuelve por el nombre del servicio.
- **`volumes: prestashop_data:/var/www/html`**: guarda el código, los módulos, las imágenes y la configuración de la tienda.
- **`networks`**: la red `backend-network` le da acceso a MySQL y la `frontend-network` le permite recibir las peticiones de `https-portal`.
- **No publica ningún puerto**: solo se puede llegar a él a través del proxy `https-portal`.

### 1.4. Servicio `https-portal`

Es el servicio que se añade en esta práctica. La imagen [`steveltn/https-portal`](https://github.com/SteveLTN/https-portal) contiene un **Nginx** que funciona como proxy inverso. Además, solicita y renueva automáticamente los certificados de **Let's Encrypt** mediante el protocolo **ACME**.

- **`image: steveltn/https-portal:1`**: imagen de HTTPS-PORTAL.
- **`ports: 80:80` y `443:443`**: es el **único servicio** que usa los puertos 80 y 443 de la máquina. Las peticiones HTTP se redirigen automáticamente a HTTPS.
- **`DOMAINS: "${DOMAIN} -> http://prestashop:80"`**: indica el dominio público del sitio y el servicio al que se reenvían todas las peticiones. En este caso, todo lo que llega a `practica2.3utilities.com` se envía al servicio `prestashop` por el puerto 80.
- **`STAGE`**: define el tipo de certificado que se solicita:
  - `local`: certificado autofirmado para pruebas en local.
  - `staging`: certificado de prueba de Let's Encrypt. Es el valor por defecto.
  - `production`: certificado válido de Let's Encrypt. **Es el valor que se usa en esta práctica**, porque el sitio se pone en producción.
- **`FORCE_RENEW`** (comentada): si se activa, obliga a renovar el certificado en cada arranque.
- **`networks: frontend-network`**: solo necesita comunicarse con PrestaShop.

### 1.5. Volúmenes y redes

- **Volúmenes**: `mysql_data` guarda la base de datos y `prestashop_data` guarda los archivos de la tienda. Los datos se conservan aunque los contenedores se eliminen.
- **Redes**:
  - `backend-network`: red interna entre MySQL y los servicios que lo usan (PrestaShop y phpMyAdmin).
  - `frontend-network`: red por la que `https-portal` reenvía el tráfico a PrestaShop.

  Con esta separación, el proxy, que es el servicio expuesto a Internet, no tiene ninguna ruta de red hacia la base de datos.

### 1.6. Archivo `.env`

Docker Compose lee automáticamente las variables de este archivo:

```env
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=prestashop
MYSQL_USER=ps_user
MYSQL_PASSWORD=ps_password
DOMAIN="practica2.3utilities.com"
```

---

## 2. Descripción de las acciones realizadas durante la puesta en producción

### Paso 1. Crear la instancia EC2 en AWS

Se creó una instancia EC2 con **Ubuntu Server** y las características recomendadas en el enunciado:

- **Tipo de instancia:** `t2.small`
- **Almacenamiento:** 20 GB

En el **grupo de seguridad** se abrieron los siguientes puertos:

| Puerto | Protocolo | Uso |
|--------|-----------|-----|
| 22 | TCP | SSH |
| 80 | TCP | HTTP (Let's Encrypt lo necesita para validar el dominio) |
| 443 | TCP | HTTPS |
| 8080 | TCP | phpMyAdmin |

### Paso 2. Obtener la IP pública de la instancia

La IP pública se consultó en la consola de EC2. Se asoció una **IP elástica** para que la dirección no cambie al reiniciar la instancia.

### Paso 3. Registrar un nombre de dominio

Se registró el dominio **`practica2.3utilities.com`**.

### Paso 4. Configurar los registros DNS

En el panel del proveedor de dominio se crearon dos registros DNS de **tipo A** que apuntan a la IP pública de la instancia:

| Nombre | Tipo | Valor |
|--------|------|-------|
| `practica2.3utilities.com` | A | IP pública de la instancia |
| `www.practica2.3utilities.com` | A | IP pública de la instancia |

La propagación de los DNS se comprobó con [dnschecker.org](https://dnschecker.org) y desde la terminal:

```bash
dig +short practica2.3utilities.com
```

### Paso 5. Instalar Docker y Docker Compose

Desde la instancia, conectados por SSH:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER   # usar docker sin sudo (requiere volver a iniciar sesión)
docker --version
docker compose version
```

### Paso 6. Añadir HTTPS-PORTAL y desplegar los servicios

1. Se clonó el repositorio en la instancia:
   ```bash
   git clone https://github.com/alvarojesus477-ship-it/practica-3.1-daw-26-27.git
   cd practica-3.1-daw-26-27
   ```
2. Se añadió al archivo de Compose de la práctica anterior el servicio `https-portal`, configurado como se describe en el [apartado 1.4](#14-servicio-https-portal). La variable `DOMAIN` del `.env` se rellenó con el dominio registrado.
3. Se desplegaron los servicios:
   ```bash
   docker compose up -d
   ```
4. Se comprobó que los cuatro contenedores estaban en ejecución:
   ```bash
   docker compose ps
   ```
5. En los logs de `https-portal` se comprobó que Let's Encrypt había emitido el certificado:
   ```bash
   docker compose logs -f https-portal
   ```

### Paso 7. Instalar PrestaShop

Se accedió a https://practica2.3utilities.com y se completó el asistente de instalación:

1. Se eligió el idioma y se aceptó la licencia.
2. Se rellenó la información de la tienda y se creó la cuenta del administrador.
3. Se configuró la conexión a la base de datos:

   | Campo | Valor |
   |-------|-------|
   | Servidor de base de datos | `mysql` |
   | Nombre de la base de datos | `prestashop` |
   | Usuario | `ps_user` |
   | Contraseña | `ps_password` |
   | Prefijo de tablas | `ps_` |

4. Se pulsó **"Probar la conexión"** y, a continuación, se completó la instalación.

### Paso 8. Tareas posteriores a la instalación

1. **Eliminar el directorio `install`**. PrestaShop no permite entrar al panel de administración mientras exista:
   ```bash
   docker compose exec prestashop rm -rf /var/www/html/install
   ```
2. **Directorio de administración**. Tras la instalación, PrestaShop le asigna un nombre aleatorio (`admin556jdgr2vieihoqib72`). Para consultarlo:
   ```bash
   docker compose exec prestashop ls /var/www/html | grep admin
   ```
3. **Activar SSL en PrestaShop**. En el back-office, en *Parámetros de la tienda → General*, se activaron **"Activar SSL"** y **"Activar SSL en todas las páginas"**, para que todas las URLs se generen con `https://`.

### Paso 9. Verificación

- https://practica2.3utilities.com carga la tienda con un **certificado válido de Let's Encrypt** (candado en el navegador).
- `http://practica2.3utilities.com` redirige automáticamente a HTTPS.
- Desde phpMyAdmin (`http://<IP>:8080`, servidor `mysql`) se ve la base de datos `prestashop` con las tablas `ps_*`.
- HTTPS-PORTAL renueva el certificado automáticamente antes de que caduque, sin ninguna intervención manual.

Página principal de la tienda servida por HTTPS:

![Tienda PrestaShop en https://practica2.3utilities.com](img/tienda-https.png)

---

## 3. Comandos útiles

```bash
docker compose up -d          # Levantar los servicios
docker compose ps             # Ver el estado de los contenedores
docker compose logs -f <srv>  # Ver los logs de un servicio
docker compose down           # Parar y eliminar los contenedores (los volúmenes se conservan)
docker compose down -v        # Eliminar también los volúmenes (se pierden los datos)
```
