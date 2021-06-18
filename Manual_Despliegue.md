# Manual de Despliegue de la aplicación Atlas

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
- Docker:
  - Versión utilizada: 20.10.7 a 2021-06-02.
    - La versión mínima para soportar archivos Compose versión 3.5 es la 17.12.0+, pero se recomienda tener la versión estable más actualizada, por lo que frecuentemente es mejor usar los paquetes del [repositorio oficial de Docker](https://docs.docker.com/engine/install/) que los que ofrece nuestra distribución Linux.
  - Componente ```Docker-compose``` instalado:
    - Versión utilizada: 1.29.2 a 2021-05-10.
    - Necesita ```Python 3```.

## Despliegue rápido local

Para desplegar e instalar de forma automática la aplicación recomiendo ejecutar el script ```atlas-quick.sh``` que se encuentra en la carpeta raiz del repositorio, puesto que automatiza la mayor parte de las operaciones de configuración necesarias, tanto en la instalación como en la actualización.

Se le pueden dar permisos de ejecución o ejecutar a través de ```bash```:

```shell
git clone --recurse-submodules --branch main https://github.com/iesgrancapitan-proyectos/202021daw_junio_Atlas-de-Conocimiento-Critico-PedroBlanco.git atlas
cd atlas
bash atlas-quick.sh up
```

Una vez se ha ejecutado el script, deberíamos poder acceder a la aplicación instalada en [http://localhost/](http://localhost/).

Este script instala la aplicación con los valores por defecto.

Para que esta instalación del servidor sea accesible desde otros equipos de la red, sólo hay que cambiar una línea en  ```laradock-atlas-daw\nginx\sites\atlas.conf``` con el nombre por el que responde la máquina; p.e. si la máquina se llama ```ubuntu1```, se puede usar ```ubuntu1.local``` y la línea quedaría así:

```conf
    server_name ubuntu1.local;
```

Nota: Al usar un dominio ```.local```, suponemos que el sistema tiene configurado Multicast DNS (mDNS).

### Actualización

Para actualizar nuestro despliegue rápido, podemos volver a ejecutar el script ```atlas-quick.sh``` siguiendo los siguientes pasos (desde la raiz del repositorio):

Primero paramos y eliminamos los contenedores existentes (se conservan los datos en los volúmenes):

```shell
bash atlas-quick.sh down
```

Después descargamos los cambios al repositorio ```laradock-atlas-daw```:

```shell
git checkout main
git pull origin main
```

Nota: La primera orden es necesaria porque los submódulos de git a veces se quedan en estado ```detached```.

A continuación volvemos al directorio raiz, descargamos los cambios y volvemos a ejecutar el script ```atlas-quick.sh```, que nos respetará los archivos de configuración ```atlas/.env```, ```laradock-atlas-daw/.env``` y ```laradock-atlas-daw/nginx/sites/atlas.conf``` que hemos creado y modificado anteriormente.

```shell
cd ..
git pull --recurse-submodules
bash atlas-quick.sh up
```

Nota: Puede que tengamos que editar los archivos de configuración antes mencionados si cambia o se añade alguna configuración. Dichos cambios necesarios se publicarán en la documentación del repositorio.

## Configuración y despliegue inicial: paso a paso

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
envsubst < install/atlas-init.sql | docker exec -i atlas_mariadb mysql -v  -u root --password=$MARIADB_ROOT_PASSWORD
```

##### Opción B: Tomar los valores de configuración de forma manual (o por defecto)

Si hemos cambiado en el archivo ```atlas/atlas/.env``` las credenciales de MARIADB, deberemos editar el archivo ```install/atlas-init-default.sql``` y cargarlo en la base de datos que está en el contenedor ```atlas_mariadb```:

```shell
cat install/atlas-init.sql | docker exec -i atlas_mariadb mysql -v  -u root --p
```

Si nuestro contenedor no se llama ```atlas_mariadb``` (por haber cambiado el prefijo) podemos ejecutar para averiguar su nombre:

```shell
docker ps | grep mariadb
```

Aquí nos aparece los contenedores con ```mariadb``` en ejecución. Tomamos el nombre del contenedor apropiado (última columna) o el ID de contenedor (primera columna) y ejecutamos la orden anterior donde enviamos el archivo SQL.

También podemos buscar la dirección IP del contenedor usando el nombre que hemos encontrado y ejecutando la siguiente orden (en la que uso ```atlas_mariadb``` como nombre de contenedor a sustituir):

```shell
docker container inspect atlas_mariadb | grep \"IPAddress\"
```

De aquí tomaremos la dirección IP para usarla a continuación como <IP_contenedor>:

```shell
cat install/atlas-init-default.sql | mysql -v  -h <IP_contenedor> -u root -p
```

Aquí nos pedirá la contraseña configurada en ```laradock-atlas-daw/.env``` como ```MARIADB_ROOT_PASSWORD```

Si todo va bien nos mostrará las operaciones realizadas como resultado de este último comando.

#### Datos de la aplicación

Ejecutar dentro del contenedor ```atlas_workspace```:

```shell
docker exec -w /var/www/atlas atlas_workspace npm -g install npm
docker exec -w /var/www/atlas atlas_workspace npm install
docker exec -w /var/www/atlas atlas_workspace npm run prod
docker exec -w /var/www/atlas atlas_workspace php artisan key:generate
docker exec -w /var/www/atlas atlas_workspace php artisan migrate
docker exec -w /var/www/atlas atlas_workspace php artisan db:seed --force
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Autor"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Geo"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Mapa"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Ambito"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Administracion"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Estado"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\User"
docker exec -w /var/www/atlas atlas_workspace php artisan config:cache
```

Después ya no necesitamos el contenedor ```atlas_workspace``` y podemos pararlo con la orden:

```shell
docker stop atlas_workspace
```

## Actualización de la aplicación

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

Para ello, ejecutamos en el contenedor ```atlas_workspace``` (el nombre variará en cada instalación según la configuración) las siguientes órdenes:

```shell
docker exec -w /var/www/atlas atlas_workspace composer install
docker exec -w /var/www/atlas atlas_workspace npm install && npm run dev
docker exec -w /var/www/atlas atlas_workspace php artisan key:generate
docker exec -w /var/www/atlas atlas_workspace php artisan migrate --seed
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Autor"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Geo"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Mapa"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Ambito"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Administracion"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\Estado"
docker exec -w /var/www/atlas atlas_workspace php artisan scout:import "App\Models\User"
docker exec -w /var/www/atlas atlas_workspace php artisan config:cache
```

Después ya no necesitamos el contenedor ```atlas_workspace``` y podemos pararlo:

```shell
docker stop atlas_workspace
```

[Perfiles en Docker Compose]: https://docs.docker.com/compose/profiles/
