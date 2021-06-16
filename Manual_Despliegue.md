# Manual de Despliegue de la aplicación Atlas

Los párrafos iniciales en cursiva se eliminarán de la documentación final. También hay que eliminar las notas que tengan las etiquetas FIXED (temas arreglados) y las que tengan FIXME (documentando en otra parte si es preciso).

_Sección dedicada al desarrollo de la documentación necesaria para el despliegue/instalación del Proyecto Integrado._

_Está página tendrá el indice de contenidos del manual, y sus correspondientes páginas dentro de su carpeta correspondiente numerando las páginas de la misma forma que se han estrucutrado en la Documentación del Proyecto._

---

## Requisitos del sistema

- Linux:
  - Arquitectura: ```x86_64 / amd64```.
    - Para desarrollo he usado las siguientes distribuciones:
      - ```Linux Mint 19.3 Tricia``` sobre ```x86_64```.
      - ```Ubuntu Linux 21.04``` sobre ```x86_64```.
      - Contenedores Linux sobre [Docker Desktop para Windows](https://docs.docker.com/docker-for-windows/install/), en un Windows 10 (64 bits).
        - Nada recomendable por [problemas de rendimiento](https://github.com/docker/for-win/issues/7719) con Laravel cuando se usan _bindings_ de directorios locales.
        - He usado tanto el _backend_ ```Hyper-V``` como ```WSL2```.
          - No obstante, no he probado el _binding_ recomendado de volúmenes nativos de docker, que parece que evitaría en teoría problemas de rendimiento.
  - Acceso a consola (p.e. SSH) con un usuario con permisos para crear contenedores Docker.
  - Sistema de control de versiones ```git```
  - Ejecutable ```envsubst```
    - En Debian y derivadas suele estar en el paquete ```gettext-base```
  - Ejecutable ```mysql```, cliente de consola de mysql/mariadb (opcional).
    - En Debian y derivadas se pueden usar los paquetes ```mariadb-client``` y ```mysql-client```
  - Puertos libres y abiertos:
    - 80, 443:
      - Aplicación Atlas.
    - 8081: (opcional)
      - Adminer, gestión de la BD.
    - 2222: (opcional)
      - Acceso SSH al contenedor ```atlas_workspace_1```.
- Docker:
  - Versión utilizada: 20.10.7 a 2021-06-02.
    - La versión mínima para soportar archivos Compose versión 3.5 es la 17.12.0+, pero se recomienda tener la versión estable más actualizada, por lo que frecuentemente es mejor usar los paquetes del [repositorio oficial de Docker](https://docs.docker.com/engine/install/) que los que ofrece nuestra distribución Linux.
  - Componente ```Docker-compose``` instalado:
    - Versión utilizada: 1.29.2 a 2021-05-10.
    - Necesita ```Python 3```.

## Despliegue rápido local

Para desplegar e instalar de forma automática la aplicación se puede ejecutar el script ```atlas-quick-start.sh``` que se encuentra en la carpeta raiz del repositorio:

```shell
git clone --recurse-submodules --branch main https://github.com/iesgrancapitan-proyectos/202021daw_junio_Atlas-de-Conocimiento-Critico-PedroBlanco.git atlas
cd atlas
bash atlas-quick-start.sh
```

Una vez se ha ejecutado el script, deberíamos poder acceder a la aplicación instalada en [http://localhost/](http://localhost/).

Este script instala la aplicación con los valores por defecto.

Para que esta instalación del servidor sea accesible desde otros equipos de la red, sólo hay que cambiar una línea en  ```laradock-atlas-daw\nginx\sites\atlas.conf``` con el nombre por el que responde la máquina; p.e. si la máquina se llama ```ubuntu1```, se puede usar ```ubuntu1.local``` y la línea quedaría así:

```conf
    server_name ```ubuntu1.local```;
```

Nota: Al usar un dominio ```.local```, suponemos que el sistema tiene configurado Multicast DNS (mDNS).

## Configuración y despliegue inicial

### Descarga del repositorio

Cambiar ```main``` por la rama que deseemos utilizar y ejecutar la orden en el raiz del directorio padre de donde vamos a descargar el proyecto (la carpeta de destino es ```atlas```):

```shell
git clone --recurse-submodules --branch main https://github.com/iesgrancapitan-proyectos/202021daw_junio_Atlas-de-Conocimiento-Critico-PedroBlanco.git atlas
```

La carpeta ```atlas``` no debe existir o debe estar vacía.

### Configuración del framework Laravel

Crear ```atlas/atlas/.env``` mediante copia de ```atlas/atlas/.env.example``` modificando las líneas marcadas con ```+```:

```ini
+APP_NAME=Atlas
APP_ENV=local
APP_KEY=
+APP_DEBUG=true
+APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
+DB_HOST=mariadb
DB_PORT=3306
+DB_DATABASE=atlas
+DB_USERNAME=atlas
+DB_PASSWORD=atlas
```

- Nota: FIXME: Ahora mismo con ```APP_DEBUG=false``` estamos diciendo a Laravel que vamos a ejecutar la aplicación en un entorno de desarrollo; debenos cambiarlo a producción.
- Nota 2: FIXME: Hay que comprobar los cambios que debemos realizar (y los que Laravel realiza) para pasar de desarrollo a producción:
  - Desactivar Telescope, Debugbar y alguna cosa más.
    - Se supone que deben estar en la sección de dependencias de desarrollo.
  - Cambiar los comandos para compilar recursos de ```dev``` a ```prod```.

### Configuración de los contenedores

Crear ```atlas/laradock-atlas-daw/.env``` mediante copia de ```atlas/laradock-atlas-daw/.env.example``` modificando:

```ini
+COMPOSE_FILE=docker-compose.prod.yml

+COMPOSE_PROJECT_NAME=atlas
```

La segunda línea es opcional y sirve para prefijar los contenedores y distinguirlos de otros (es útil en caso de usar varios proyectos con Laradock); si no lo cambiamos, podremos usar los nombres de contenedores por defecto (de este manual).

### Configurar nginx

Configurar en ```laradock-atlas-daw\nginx\sites\atlas.conf``` la línea apropiada con nombre por el que queremos que responda la máquina (en este ejemplo es ```atlas.test```):

```conf
    server_name atlas.test;
```

El archivo completo quedaría:

```conf
server {

    listen 80;
    listen [::]:80;

    # For https
    # listen 443 ssl;
    # listen [::]:443 ssl ipv6only=on;
    # ssl_certificate /etc/nginx/ssl/default.crt;
    # ssl_certificate_key /etc/nginx/ssl/default.key;

    server_name atlas.test;
    root /var/www/atlas/public;
    index index.php index.html index.htm;

    location / {
         try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        try_files $uri /index.php =404;
        fastcgi_pass php-upstream;
        fastcgi_index index.php;
        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        #fixes timeouts
        fastcgi_read_timeout 600;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }

    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt/;
        log_not_found off;
    }

    error_log /var/log/nginx/laravel_error.log;
    access_log /var/log/nginx/laravel_access.log;
}
```

### Creación de los contenedores

Creamos los contenedores y los levantamos con la orden:

```shell
atlas/laradock-atlas-daw$ docker-compose up -d
```

### Configuración inicial

#### Creación y configuración de la base de datos

##### Opción A: Tomar los valores de configuración de forma automática

A continuación, ejecutaremos en el directorio raiz del repositorio ```atlas/``` (del que cuelgan ```atlas/``` y ```laradock-atlas-daw```):

```shell
set -a
source atlas/.env
source laradock-atlas-daw/.env
envsubst < install/atlas-init.sql | docker exec -it atlas_mariadb_1 mysql -u root --password=$MARIADB_ROOT_PASSWORD
```

##### Opción B: Tomar los valores de configuración de forma manual (o por defecto)

Si hemos cambiado en el archivo ```atlas/atlas/.env``` las credenciales de MARIADB, deberemos editar el archivo ```install/atlas-init-default.sql``` y cargarlo en la base de datos que está en el contenedor ```atlas_mariadb_1```:

```shell
cat install/atlas-init.sql | docker exec -it atlas_mariadb_1 mysql -u root --p
```

Si nuestro contenedor no se llama ```atlas_mariadb_1``` (por haber cambiado el prefijo) podemos ejecutar para averiguar su nombre:

```shell
docker ps | grep mariadb
```

Aquí nos aparece los contenedores con ```mariadb``` en ejecución. Tomamos el nombre del contenedor apropiado y ejecutamos la orden anterior.

También podemos buscar la dirección IP del contenedor usando el nombre que hemos encontrado y ejecutando la siguiente orden (en la que uso ```atlas_mariadb_1``` como nombre de contenedor a sustituir):

```shell
docker container inspect atlas_mariadb_1 | grep \"IPAddress\"
```

De aquí tomaremos la dirección IP para usarla a continuación como <IP_contenedor>:

```shell
cat install/atlas-init-default.sql | mysql -h <IP_contenedor> -u root -p
```

Aquí nos pedirá la contraseña configurada en ```laradock-atlas-daw/.env``` como ```MARIADB_ROOT_PASSWORD```

Si todo va bien __no veremos ningún mensaje__ como resultado de este último comando.

#### Datos de la aplicación

Ejecutar dentro del contenedor ```atlas_workspace_1```:

```shell
docker exec -w /var/www/atlas atlas_workspace_1 composer install
docker exec -w /var/www/atlas atlas_workspace_1 npm install
docker exec -w /var/www/atlas atlas_workspace_1 npm run dev
docker exec -w /var/www/atlas atlas_workspace_1 php artisan key:generate
docker exec -w /var/www/atlas atlas_workspace_1 php artisan migrate
docker exec -w /var/www/atlas atlas_workspace_1 php artisan db:seed --force
docker exec -w /var/www/atlas atlas_workspace_1 php artisan config:cache
```

Después ya no necesitamos el contenedor ```atlas_workspace_1``` y podemos pararlo.

- Nota 1: FIXME: ¿Cambiar npm para usar ```npm install --production && npm run prod``` (es así?)? Hace falta comprobar que no se instalan las dependencias de desarrollo.
- Nota 2: FIXED: ~~En producción creo que debe forzarse la siembra de la BD.~~
- Nota 3: FIXED: ~~¿Es necesaria la limpieza de configuración?~~ Es necesaria la regeneración por si han cambiado datos en ```.env```
- Nota 4: FIXED: ~~Hay que tener en cuenta el directorio de entrada a ```atlas_workspace_1``` o ejecutarlo mediante ```docker exec```~~
- Nota 5: FIXED: ~~Script para configuración inicial o después de una actualización (para contenedor ver [Perfiles en Docker Compose] ).~~
- Nota 6: FIXED: ~~Comprobar efectos secundarios de ```php artisan key:generate```~~ Se usa para encriptar las cookies de sesión y si se usa para encriptar a mano (cosa que no hago). Ver [APP_KEY And You](https://tighten.co/blog/app-key-and-you/) para información más detallada

## Actualización de la aplicación

- Nota: FIXME: ¿Hay que poner la aplicación en modo mantenimiento con php artisan down? ¿Sobrevive esa configuración a un git pull?

### Parada y eliminación de contenedores

Paramos y eliminamos los contenedores con:

```shell
atlas/laradock-atlas-daw$ docker-compose down
```

### Descarga de la actualización

Actualizamos la aplicación mediante git:

```shell
atlas$ git pull --recurse-submodules
```

### Reconfiguración de servicios

#### Reconfiguración de Nginx

Reconfiguramos nginx si hiciera falta antes de recrear y reiniciar el contenedor.

#### Cambio de contraseña del superusuario inicial

Editamos el archivo ```atlas/database/seeders/UserSeeder.php``` y cambiamos el contenido de ```Hash:make('password')``` a otro, p.e. para usar ```contraseña``` sería ```Hash:make('contraseña')```

### Generación y arranque de los contenedores

Volvemos a generar e iniciar los contenedores que hemos parado y eliminado anteriormente:

```shell
atlas/laradock-atlas-daw$ docker-compose up -d
```

### Reconfiguración de la aplicación

Con la actualización puede que sea necesario reconfigur la aplicación y la BD (p.e. si ha habido cambios en el esquema).

Para ello, ejecutamos en el contenedor ```atlas_workspace_1``` (el nombre variará en cada instalación según la configuración) las siguientes órdenes:

```shell
docker exec -w /var/www/atlas atlas_workspace_1 composer install
docker exec -w /var/www/atlas atlas_workspace_1 npm install && npm run dev
docker exec -w /var/www/atlas atlas_workspace_1 php artisan key:generate
docker exec -w /var/www/atlas atlas_workspace_1 php artisan migrate --seed
docker exec -w /var/www/atlas atlas_workspace_1 php artisan config:cache
```

Después ya no necesitamos el contenedor ```atlas_workspace_1``` y podemos pararlo:

```shell
docker stop atlas_workspace_1
```

- Nota: FIXME: ¿Hay que limpiar más cachés aparte de la de configuración, p.e. iconos, ...?
- Nota 2: FIXED: ~~Hay que tener en cuenta el directorio de entrada a ```atlas_workspace_1``` y/o ejecutarlo mediante ```docker exec ...```~~
- Nota 3: FIXED: ~~Reconfigurar nginx antes de iniciar los contenedores o hacer que la configuración sobreviva a un pull.~~
- Nota 4: FIXED: ~~Automatizar la actualización de la aplicación~~ Actualización automatizándose con ```atlas-quick-start.sh```

[Perfiles en Docker Compose]: https://docs.docker.com/compose/profiles/
