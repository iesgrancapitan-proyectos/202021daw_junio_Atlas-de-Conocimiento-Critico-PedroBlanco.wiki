# Entorno de desarrollo

Se está usando un portátil con Windows 10 con el editor [VSCodium], control de versiones con Git (con varias herramientas), sobre varios [contenedores](#Contenedores_de_desarrollo) usando Docker ([Docker Desktop] y [Vagrant].

La aplicación web va a estar desarrollada sobre el framework de PHP [Laravel 8], usando en el frontend el framework de JavaScript [Vue.js].

Para el despliegue (desarrollo, pruebas y producción) la aplicación se distribuirá mediante contenedores [Docker].

---

## Herramientas

- Editores/IDEs: [VSCodium] (principal) y [Notepad++] (secundario; para ediciones rápidas).
- Control de versiones: [Git for Windows], [GitHub Desktop], [Git Extensions] y [GitHub CLI] y extensiones de Git para VSCode.
- Mockups: [Vuegg] (en contenedor [PedroBlanco/vuegg], que es un fork de [vuegg/vuegg] con archivo Dockerfile corregido).
- Contenedores: [Docker] y [Vagrant].
- Varios: [PuTTY].

---

## Contenedores de desarrollo

### Desarrollo en Docker

Se están usando los siguientes contenedores de Docker para desarrollo:

- [bitnami/laravel]
  - Para desarrollo y pruebas varias con [Laravel 8]. Se compone de un contenedor la aplicación y sus componentes ([Laravel 8]) y otro contenedor con [MariaDB].
- [Vuegg]: generado a partir del repositorio [PedroBlanco/vuegg]
  - Para hacer mockups.

---

### Desarrollo con Vagrant

_En progreso..._

Se está intentando usar [Vagrant] con backend WSL2 y/o [VirtualBox], según las instrucciones de [Laravel Homestead] para montar el entorno de desarrollo recomendado.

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
