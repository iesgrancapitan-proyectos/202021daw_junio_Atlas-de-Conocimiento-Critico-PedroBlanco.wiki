## 7. Recursos

### 7.1. Herramientas hardware

### 7.1.1. Desarrollo

La plataforma principal de desarrollo es un portátil HP con procesador AMD Ryzen, 32GB de RAM y 2 discos duros SSD (uno M.2 y otro SATA) con Windows 10.

Aunque la plataforma sea Windows, al usar contenedores [Docker] basados en Linux (mediante [WSL2]), la arquitectura de referencia será __Linux__. Además se está intentando no estar atados a un hardware concreto y estar disponibles en AMD64 y ARM.

Al ser Laravel sobre Docker extremadamente lento en Windows, se ha contado con otro ordenador portátil, este sí con Linux nativo, en el cual desplegar y probar la aplicación.

### 7.2. Herramientas software

### 7.2.1. IDEs/Editores

#### VSCodium

Estoy usando como editor principal [VSCodium], que es una versión de [Visual Studio Code] sin el _branding_ ni la telemetría de Microsoft, pero compatible a nivel de extensiones.

[VSCodium] también está configurado como herramienta para comparar archivos (_merge_) y ver las diferencias entre archivos (_diff_).

#### Notepad++

Como editor secundario para ediciones rápidas y para _git commit_ desde la línea de comandos.

### 7.2.2. Control de versiones

#### Git

Los paquetes y extensiones de Git que estoy usando son:

* [Git for Windows]
* [Git Extensions]
* [GitHub Desktop]
* [GitHub Desktop CLI]
* Extensiones de Git para [Visual Studio Code] (instaladas en [VSCodium])

### 7.2.3. Lenguaje, librerías y _frameworks_

#### PHP

La aplicación web está desarrollada en el lenguaje PHP v7.4

#### Laravel + Vue.js

Iba a usar el framework [Laravel 8], usando en el frontend el _framework_ de JavaScript [Vue.js].

Pero no conseguí echar a andar la pila de autenticación de Laravel JetStream basada en Inertia y Vue, por lo que tuve que abandonar Vue y desarrollar con LiveWire y Alpine.js.

### 7.2.4. Entorno de desarrollo

#### Contenedores Docker

Tanto para desarrollo como para pruebas y despliegue producción la aplicación se instala mediante contenedores [Docker], siguiendo el principio de

La implementación de contenedores [Docker] en Windows es [Docker Desktop]. En el caso de esta aplicación se configurará para usar contenedores Linux y usará como _backend_ el Subsistema de Windows para Linux v2 ([WSL2]).

Para gestionar (orquestar) los contenedores se va a usar la herramienta [Docker Compose], que permite la gestión y configuración de conjuntos de contenedores relacionados mediante archivos simples (docker-compose.yml) en formato <abbr title="*YAML Ain't Markup Language* (en castellano, ‘YAML no es un lenguaje de marcado’)">YAML</abbr>.

Como interfaz para gestionar todos los contenedores utilizo [Portainer], que es una aplicación web para administrar uno o varios huéspedes [Docker]. Esta herramienta permite desplegar tanto imágenes [Docker] como servicios orquestados con [Docker Compose].

#### Bitnami-Laravel

[Bitnami] es un ecosistema de aplicaciones y plataformas que se pueden instalar de forma nativa, en contenedores, máquinas virtuales o en las diferentes nubes, de una forma muy directa y sencilla, ofreciendo soluciones _llave en mano_.

Para dar los primeros pasos y hacer algunos experimentos, se ha usado la imagen [Docker] [bitnami/laravel], que se compone de un contenedor con el framework [Laravel 8], para alojar la aplicación y sus componentes, y otro contenedor con [MariaDB] como base de datos donde almacenar la información.

Tras varios experimentos con resultado positivo, he decidido seguir buscando otras alternativas para el entorno de desarrollo con más herramientas de soporte incorporadas. No obstante, es una opción viable que queda en reserva.

#### Laravel Homestead

[Laravel Homestead] es una solución a la instalación de componentes y servidores en la máquina física local basada en usar una máquina virtual con [Vagrant] que incluye todo el software necesario para el desarrollo con [Laravel 8].

Se ha intentado usar [Vagrant] con backend [WSL2] y/o [VirtualBox], según las instrucciones de [Laravel Homestead] para montar el entorno de desarrollo recomendado, pero por problemas en la conexión con la máquina virtual, he decidido abandonar este enfoque y seguir buscando.

#### Laravel Sail

[Laravel Sail] es un interfaz ligero de línea de comandos que viene incluido con [Laravel 8] y que sirve como punto de inicio para configurar un entorno de desarrollo basado en contenedores [Docker] , sin necesitar experiencia previa con la tecnología de contenedores (según la documentación).

Tras varios intentos infructuosos de implantación en el entorno de desarrollo, seguramente debido a la configuración previa, no he podido desplegar todos los contenedores necesarios para el entorno de desarrollo deseado y he preferido seguir buscando otras alternativas.

#### Laradock

[Laradock] es un entorno de desarrollo en PHP muy completo, con muchos servicios pre-configurados y desplegables fácilmente. Sigue el principio de [Separación de intereses], _encapsulando_ cada servicio en su propio contenedor [Docker], pero permitiendo la configuración y orquestación de todos ellos de forma conjunta.

Aunque su gran versatilidad lleva aparejada un esfuerzo de aprendizaje y de configuración, además de conocimientos básicos de [Docker] y de los servicios a montar, tiene una gran potencia y todas las pruebas han sido satisfactorias, por lo que es la plataforma de desarrollo.

Además, se puede crear una configuración para despliegue en producción a partir de unos pocos pasos desde la configuración del entorno de desarrollo.

### 7.2.5. Varios

#### PuTTY

La aplicación [PuTTY] es un cliente de SSH para Windows con muchas características.

#### Vuegg

[Vuegg] es un generador de _mockups_ que permite guardar el resultado en un formato usable por la librería [Vue.js].

Para usarlo, he tenido que modificar un par de líneas del _Dockerfile_ original, por lo que he hecho un _fork_ del repositorio original en [PedroBlanco/vuegg] y he generado un contenedor local a partir de este último repositorio.

Hasta el momento su uso ha sido marginal, por estar trabajando más con el backend y la conexión con el frontend.

Al abandonar Vue, esta herramienta ha dejado de tener sentido.

#### Vue Design System

[Vue Design System] es una herramienta de software libre (licencia MIT) para construir Sistemas de Diseño de Interfaz de Usuario (*UI Design Systems*) con la librería [Vue.js]. Proporciona un conjunto de herramientas organizadas, patrones y prácticas que sirven como fundamento para el desarrollo de aplicaciones.

Entre los patrones que menciona está el Diseño Atómico (*Atomic Design*), también utilizado por el el [Sistema de diseño del modelo de servicios digitales], parte del [Manual de Identidad Corporativa] de la [Junta de Andalucía].

He tomado el repositorio de [viljamis/vue-design-system] y he creado un fork en [PedroBlanco/vue-design-system] en el cual he implementado parte del mencionado manual.

Por desgracia, al abandonar Vue, esta herramienta y el esfuerzo invertido son (mayormente) inútiles.

#### Typora

El editor de _markdown_ [Typora] tiene como características principales su simplicidad a la hora de escribir sin distracciones, su previsualización automática en vivo y seguir el principio <abbr title="What You See Is What You Mean">WYSIWYM</abbr>, lo que permite centrarse en escribir.

He usado principalmente [Typora] para editar las documentación del Wiki del repositorio principal.

#### Github Wikito Converter

Es un generador de documentación a partir de un Wiki de GitHub (o con formato en Markdown), disponible en el repositorio de GitHub [yakivmospan/github-wikito-converter].

Lo estoy usando para generar una versión temprana de la documentación que pueda ser fácilmente descargable y compartible con el resto del grupo de Identificación de Conocimiento Crítico.

## 7.3. Personal

Yo, una persona que trabaja de 8h a 15h (y una tarde a la semana de 16h a 20h), en el tiempo _libre_ que le queda.

## 7.4. Presupuesto

Ninguno imputable directamente al proyecto.

[VSCodium]: https://vscodium.com/
[Git for Windows]: https://github.com/git-for-windows/git
[Git Extensions]: http://gitextensions.github.io/
[GitHub Desktop]: https://desktop.github.com/
[GitHub CLI]: https://github.com/cli/cli
[Docker Desktop]: https://www.docker.com/products/docker-desktop
[Laravel 8]: https://laravel.com/
[MariaDB]: https://mariadb.org/
[Docker]: https://www.docker.com/
[Notepad++]: https://notepad-plus-plus.org/
[Vue.js]: https://vuejs.org/
[Vuegg]: https://vuegg.github.io/
[PedroBlanco/vuegg]: https://github.com/PedroBlanco/vuegg
[vuegg/vuegg]: https://github.com/vuegg/vuegg
[bitnami/laravel]: https://hub.docker.com/r/bitnami/laravel/
[PuTTY]: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
[VirtualBox]: https://www.virtualbox.org/wiki/Downloads
[Vagrant]: https://www.vagrantup.com/
[Laravel Homestead]: https://laravel.com/docs/8.x/homestead
[Visual Studio Code]: https://code.visualstudio.com/
[WSL2]: https://docs.microsoft.com/es-es/windows/wsl/install-win10
[Docker Compose]: https://docs.docker.com/compose/
[Separación de intereses]: https://es.wikipedia.org/wiki/Separaci%C3%B3n_de_intereses
[Portainer]: https://www.portainer.io/
[Laravel Sail]: https://laravel.com/docs/8.x/sail
[Laradock]: https://laradock.io/
[Bitnami]: https://bitnami.com/
[Typora]: https://typora.io/
[Vue Design System]: https://vueds.com/
[viljamis/vue-design-system]: https://github.com/viljamis/vue-design-system
[PedroBlanco/vue-design-system]: https://github.com/PedroBlanco/vue-design-system
[Junta de Andalucía]: https://juntadeandalucia.es/index.html
[Manual de Identidad Corporativa]: https://juntadeandalucia.es/organismos/presidenciaadministracionpublicaeinterior/areas/comunicacion-social/identidad-corporat-JdA.html
[Sistema de diseño del modelo de servicios digitales]: http://lajunta.es/msdsistemadiseno
[yakivmospan/github-wikito-converter]: https://github.com/yakivmospan/github-wikito-converter
