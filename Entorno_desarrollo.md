# Entorno de desarrollo

Se está usando un portátil con Windows 10 con [VSCodium], [Git for Windows], [Git Extensions], [GitHub Desktop], [GitHub CLI] y [Docker Desktop] (con backend WSL2) con varios [contenedores](#Contenedores_de_desarrollo).

La aplicación web va a estar desarrollada sobre el framework de PHP [Laravel 8], usando en el frontend el framework de JavaScript [Vue.js].

Para el despliegue (desarrollo, pruebas y producción) la aplicación se distribuirá mediante contenedores [Docker].

## Herramientas

- Editores/IDEs: [VSCodium] (principal) y [Notepad++] (secundario; para ediciones rápidas).
- Control de versiones: [Git for Windows], [GitHub Desktop], [Git Extensions] y [GitHub CLI] y extensiones de Git para VSCode.
- Mockups: [Vuegg] (en contenedor [PedroBlanco/vuegg], que es un fork de [vuegg/vuegg] con archivo Dockerfile corregido).

## Contenedores de desarrollo

Se están usando los siguientes contenedores para desarrollo:

- [bitnami/laravel]
  - Para desarrollo y pruebas varias con [Laravel 8]. Se compone de un contenedor la aplicación y sus componentes ([Laravel 8]) y otro contenedor con [MariaDB].
- [Vuegg]: generado a partir de [PedroBlanco/vuegg](https://github.com/PedroBlanco/vuegg)
  - Para hacer mockups.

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
