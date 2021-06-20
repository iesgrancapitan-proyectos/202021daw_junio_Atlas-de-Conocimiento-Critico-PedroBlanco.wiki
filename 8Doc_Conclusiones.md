## 8. Conclusiones

### 8.1. Grado de consecución de objetivos

_Para cada objetivo, grado de consecución (totalmente terminado, parcialmente realizado, no abordado, no implementado...) y justificación en caso de que no esté totalmente terminado._

### 8.2. Problemas encontrados

- Tecnologías de "fácil" uso que son imposibles de usar (Laravel+JetStream+Vue+Inertia).
  - Más que imposibles de usar, quiero decir que aún siguiendo tutoriales y recomendaciones respecto a cómo montar proyectos de ejemplo desde cero en entornos limpios, no he sido capaz de hacerlo funcionar.
- Tecnologías de "fácil" uso, pero sin la suficiente madurez en la documnentación o en el saber común (Laravel+JetStream+LiveWire+Alpine).
  - Me he encontrado en múltiples ocasiones referencias a secciones de la documentación que habían cambiado cuando he ido a consultarlas, algunas con menos de un mes de diferencia.
- He intentado desarrollar varios aspectos de la aplicación en paralelo, pero he subestimado la interdependenciade algunos de los pasos y esto me ha llevado a (mal)gastar esfuerzos en iniciativas que posteriormente se han descartado(p.e. Vue-design-system).
- He intentado aprender demasiadas cosas a la vez, sin contar con una base segura de conocimientos y experiencia, convirtiendo este proyecto es un camino de investigación, descubrimiento y aprendizaje mediante prueba y error, con más error que prueba.

### 8.3. Futuras mejoras

#### Interfaz / Frontend

- Añadir elementos de espera de carga de elementos, con posibilidad de que aparezcan pequeños consejos.
- Ayuda contextual y ayuda dedidaca:
  - En las pantallas grandes poner información, tips y enlaces sobre la aplicación o sobre la metodología de identificación de conocimiento crítico, pertinentes a las acciones posibles en esa página.
- Ampliar los datos incluidos en los marcadores geolocalizados y mejorar la presentación.
- Mejorar la _progresividad_ de los diferentes componentes de las páginas (hasta ahora sólo se ha probado que se vea correctamente en dispositivos móviles algunos componentes generales como la barra de navegación superior).
  - La barra de navegación se puede mejorar uniendo los menús de acceso a la entidades menos usadas mediante.
- Ayuda a la búsqueda, tanto en la parte abierta a usuarios anónimos como registrados. P.e. se pueden buscar mapas por fechas y nombres de autor, pero sería más útil si se muestra un pequeño texto de soporte que indique las diferentes opciones que se tiene en la búsqueda.
  - Sería conveniente añadir una página de búsqueda avanzada que nos permita añadir varios criterios y que permita guardar en un marcador (al pasar esos criterios en una petición ```GET``` ).
- Implementar [el modo de mantenimiento de la aplicación, según lo facilita Laravel](https://laravel.com/docs/8.x/configuration#maintenance-mode):
  - Ver referencias a ```php artisan down```.
- Permitir a los roles Administrador y SuperAdministrador bloquear/suspender a usuarios registrados: ahora mismo se puede degradar a un usuario al rol de Usuario Registrado, que sólo tiene acceso de lectura, pero podría ser interesante implementar el bloqueo activo.
- Dar más opciones de presentación de entidades:
  - Aparte de tablas con filas y columnas se podrían mostrar vistas de cuadriculas con tarjetas de información, más o menos detalladas.
  - Las filas de las tablas que muestran entidades, podrían desplegarse en acordeón vertical para mostrar las entidades conectadas a esa fila en particulas, p.e. de la fila de un autor se podrían mostrar sin salir de la misma página los mapas en los que participa.
- Añadir paginación a las diferentes consultas, tanto a los resultados de búsqueda como a la gestión de entidades.
- Desarrollo de un tema visual propio:
  - Podría ser el definido en el Manual de Diseño de la Junta de Andalucía (aunque no es de obligado cumplimiento para este tipo de aplicación).
  - Podría estar relacionado con los colores normalmente usados en logotipos y marcas del programa Embajadores del Conocimiento.
  - Añadir un logotipo propio
- Añadir una página de créditos y enlaces útiles, tanto desde el punto de vista de la Gestión del Conocimiento y los Mapas de Conocimiento Crítico como de las tecnologías usadas en todo el ciclo de vida del proyecto.
- En algunas páginas, a veces, los contenedores de mapas de Leaflet desaparecen a causa de un redibujo de LiveWire y sería conveniente unificar la forma de mostrar esos mapas.

#### Backend

- Usar mailtrap para simular correos electrónicos mientras no tenga un servidor con FQDN válido.
- Modo DEMO de la aplicación:
  - Permitir el acceso a la aplicación con un usuario genérico con rol Administrador.
    - Posibilidad de que en el autorregistro se otorgue el rol de Administrador.
  - Una vez abierta, en periodo de prueba, la aplicación/base de datos al público (para permitir acceso de lectura/escritura a usuarios registrados) programar una tarea cron para limpiar la base de datos cada ciento tiempo avisándolo en la pantalla de registro y en la pantalla de login.
- Poder usar difenrentes niveles de modo de mantenimiento o de operación de la aplicación, permitiendo sólo operaciones que modifiquen los datos a los roles SuperAdministrador y Administrador en ciertas circunstancias, pero sin dejar de permitir el acceso de consulta a usuarios anónimos ni registrados.
- Implementar el despliegue en [Docker Swarm](https://docs.docker.com/engine/swarm/) (cluster orquestados de contenedores Docker).
