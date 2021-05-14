## 10. Anexos

_Por ejemplo, planos, especificaciones de los programas que se usen..._

### 10.1. Generación de documentación en un único archivo HTML

Estoy usando [yakivmospan/github-wikito-converter], que es un generador de documentación a partir de un Wiki de GitHub (o con formato en Markdown). En teoría permitiría generar tanto un archivo HTML como un archivo PDF, pero me da error al generar el archivo PDF (parece que tiene que ver con el resaltado de sintaxis).

No obstante, es una forma rápida de generar un archivo HTML descargable y compartible.

La orden que estoy usando para generar el archivo HTML "**export/Documentacion.html**" es:

```shell
gwtc -n Documentacion -o export --toc _Sidebar.md  --toctitle Contenidos -t Documentación --css css/fix-wiki.css --logo-img images/Logotipo_documentacion.png .
```

He incluido el comando en el archivo ```package.json``` como script ejecutable mediante:

```shell
yarn build
```
o bien
```shell
npm run build
```

Por desgracia, para poder meterlo en ```package.json``` he tenido que ejecutar el comando con ```npx``` y cuando se usa mediante ```yarn build```, ```npm run build``` o a través de ```npx```, tarda muchísimo (de 3 segundos a 20 segundos) por descargar e instalar (?) en cada ejecución lo que parecen ser dependencias.

En consecuencia, se recomienda usar en la medida de lo posible la primera forma.

#### Problemas al incluir imágenes

El formato de Markdown que se usa en los Wikis de GitHub (_GitHub Flavored Markdown_ ó _GFM_) no funciona con el generador de documentación que estoy utilizando, por lo que he tenido que buscar una forma alternativa para insertar las imágenes.

```markdown
Funciona en GitHub Wiki, pero no con el generador de documentación:

[[/images/logo_gestion-del-conocimiento-horizontal.jpg|alt=Embajadores del Conocimiento]]
```

[[/images/logo_gestion-del-conocimiento-horizontal.jpg|alt=Embajadores del Conocimiento]]

El generador que estoy utilizando es [yakivmospan/github-wikito-converter] tiene un problema con el renderizado de la imagen anterior y una solución alternativa (documentados en su _[issue 29]_), heredados de la _[issue 9]_ de [limedocs/limedocs-wiki-converter] (por ser un fork de este último). De forma extraña, en la previsualización de Markdown de VSCodium también existe ese problema con el enlace anterior y funciona la siguiente solución:

```markdown
Funciona con el generador de documentación (y VSCodium), pero no en GitHub Wiki:

![Embajadores del Conocimiento](images/logo_gestion-del-conocimiento-horizontal.jpg)
```

![Embajadores del Conocimiento](images/logo_gestion-del-conocimiento-horizontal.jpg)

Por último, hay una forma alternativa que funcionaría en GitHub Wiki y con el generador de documentación pero hay que duplicar los archivos en local en directorios fuera del repositorio (o con referencias a cada página y subdirectorios acordes), pero no vale la pena usarla en este momento:

```markdown
![Embajadores del Conocimiento](../images/logo_gestion-del-conocimiento-horizontal.jpg)
```

![Embajadores del Conocimiento](../images/logo_gestion-del-conocimiento-horizontal.jpg)

En resumen, por cada imagen he incluido dos enlaces, el _canónico_ o _GFM_ y el _alternativo_ ([yakivmospan/github-wikito-converter] [issue 29]) para asegurarme que se renderiza bien alguna de las dos imágenes.

[yakivmospan/github-wikito-converter]: https://github.com/yakivmospan/github-wikito-converter
[issue 29]: https://github.com/yakivmospan/github-wikito-converter/issues/29
[limedocs/limedocs-wiki-converter]: https://github.com/limedocs/limedocs-wiki-converter
[issue 9]: https://github.com/limedocs/limedocs-wiki-converter/issues/9