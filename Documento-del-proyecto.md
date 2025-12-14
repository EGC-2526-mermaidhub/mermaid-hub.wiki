# Mermaid-hub
* Grupo 2
* Curso escolar: 2025/2026
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [Clavijo Martínez Javier](https://github.com/Javclamar) | [10] |
| [De Dueñas Gutiérrez, Francisco Jose](https://github.com/fradegut) | [10] |
| [Jiménez Díaz, Daniel](https://github.com/danjimdia1) | [10] |
| [Pérez Vélez, Manuel](https://github.com/manuelperez00) | [10] |
| [Sánchez García, Manuel Jesús](https://github.com/manueljsanchezg) | [10] |
| [Vargas Sáez, Pablo](https://github.com/paabloo15) | [10] |

## Enlaces de interés:
* [Repositorio de código](https://github.com/EGC-2526-mermaidhub/mermaid-hub) 
* [Sistema desplegado](https://mermaid-hub.onrender.com/) 

## Enlace a la documentación

* [Enlace a la documentación principal](https://github.com/EGC-2526-mermaidhub/mermaid-hub/wiki) 

##Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Clavijo Martínez Javier](https://github.com/Javclamar) | 70 | 48 | 2.923 | 23 | 7 | Evolving uvlhub into mermaidhub / Upload from Gthub - Zip | Mandatory / High |
[De Dueñas Gutiérrez, Francisco Jose](https://github.com/fradegut) | HH | 9 | 827 | 8 | 4 | Rate limiting in login| Low |
[Jiménez Díaz, Daniel](https://github.com/danjimdia1) | HH | 23 | 3.185 | ZZ | 9 | Evolving uvlhub into mermaidhub / Upload from Gthub - Zip | Mandatory / High |
[Pérez Vélez, Manuel](https://github.com/manuelperez00) | HH | 20| 2.010 | ZZ | 6 | Draft Dataset / Add donwload counter for datasets | Medium / Low |
[Sánchez García, Manuel Jesús](https://github.com/manueljsanchezg) | HH | 43 | 1.010 | ZZ | 14 | Automatic dataset recommendation / Fakenodo:simulate Zenodo | High / Mandatory |
[Vargas Sáez, Pablo](https://github.com/paabloo15) | 60 | 20 | 956 | 20 | 7 | Add download counter for datasets / Trending datasets | Low / Medium |
**TOTAL** | tHH  | 163 | 10.911 | tZZ | 48 | | H (2)/M(2)/L(2) |

## Resumen ejecutivo
Mermaid-hub es un repositorio de diagramas mmd que ayuda a la gestión e interacción de estos con la comunidad, desarrollada con las técnicas y buenas prácticas que se enseñan en la asignatura Evolución y Gestión de la Configuración. Este documento resume muy brevemente los aspectos clave del proyecto: la metodología que se ha seguido durante el desarrollo, cambios realizados, diferentes entornos sobre los que se ha trabajado y la funcionalidad general de la aplicación.  

Para el desarrollo se utilizó una metodología ágil alineada con las "Milestones" que se definen en la asignatura, realizando entregas iterativas para cada una. La gestión del equipo se realizó mediante el tablero KanBan integrado en GitHub Projects, donde se incluían las issues relacionadas con los WI o incidencias. Cada issue tenía asociada varias etiquetas para indicar prioridad, modulos que afecta, si era un WI o una sub-tarea, etc.  

Como política de ramas se siguió la indicada en la asignatura (EGC-Flow). Esta poítica consta de una rama principal (main), una rama de desarrollo (trunk), y de esta última parten las diferentes ramas asociadas con las tareas / incidencias a realizar. Además de esto, se siguió la política de commits "conventional-commits" durante toda la ejecución del proyecto.  

El sistema utiliza Flask como framework principal, que al ser un framework "Full Stack" y orientado a la modularidad, se alinea perfectamente con las necesidades de mermaid-hub. La base de datos relacional se gesiona mediante MariaDB. Aparte de tener la aplicación en local, se usó Docker para asegurar que todo el equipo mantuviera el mismo entorno y configuración durante el desarrollo.  

Aparte del cambio de uvlhub a mermaidhub, se realizaron otras 5 modificaciones principales en el sistema original que se corresponden con los 6 WI asignados:

-  Simulación de Zenodo --> Como este proyecto esta orientado al aprendizaje, no se podía tener una conexión real con el servicio Zenodo, por lo que se realizó un mock de este que da respuestas "falsas" (Fakenodo)
- Contador de Descargas --> Se añadió un contador de descargas a cada Dataset, visible desde el inicio y la pantalla de detalles de cada Dataset
- Rate Limiting --> Se añadió un Rate Limiting en el login, por el que si un usuario falla 3 veces al loguearse, se bloquearía su IP durante un periodo de tiempo determinado
- Datasets Tendencia --> Se añadió una nueva sección donde se pueden visualizar los datasets con más descargas del mes
- Recomencaciones de Datasets --> Se añadió una nueva sección dentro de los detalles de cada dataset, donde se mostrarán datasets que puedan estar relacionados o sean parecidos al dataset que se esta visualizando.

El desarrollo de estos cambios se realizó siguiendo la metodología ya descrita, y además se realizaon tests unitarios, de integración y E2E para cada nueva funcionalidad para asegurar la calidad y el correcto funcionamiento de estas. Aparte de estos tests, también se realizaron tests de carga para evaluar el rendimiento de los principales endpoints de la aplicación.

En resumen, Mermaid-hub ha sido un proyecto que lleva a uvlhub a otros contextos, en nuestro caso, la gestión de diagramas. Se ha conseguido crear un sistema que ayude a los usuarios a manejar los diagramas necesarios que esten relacionados con sus proyectos, soportando la visualización de estos dentro de la misma aplicación para que no tengan porque recurrir a recursos externos. En conclusión, hemos conseguido centralizar la gestión de todos los tipos de diagramas necesarios para un proyecto en un único sistema. 

## Descripción del sistema

Mermaid-hub es una aplicación web modular orientada a almacenar, gestionar y visualizar diagramas en formato Mermaid y otros artefactos asociados (datasets, archivos de proyecto, integraciones con repositorios científicos...). La arquitectura sigue un patrón claramente en capas: Dentro de los módulos divididos por responsabilidad se encuentran:

- Rutas (controladores)
- Servicios (lógica de negocio)
- Repositorios (acceso a datos)
- Modelos (entidades/ORM)
- Vistas/plantillas para la presentación.

El repositorio contiene además activos estáticos (JS/CSS/imágenes), pruebas (unitarias y de integración/Selenium), y utilidades para inicializar datos (seeders). La organización facilita escalado funcional y pruebas automatizadas.  

### Visión funcional

- Gestión de usuarios: autenticación, formularios de registro y login, perfiles de usuario, gestión de avatares/recursos públicos. Módulo: auth, profile.
- Publicación y exploración de contenido: páginas públicas y funcionalidades de exploración y filtrado de diagramas/datasets. Módulos: public, explore, team.
- Almacenamiento de “hub files”: subida, versionado básico y descarga de archivos asociados a un dataset. Módulo: hubfile.
- Gestión de datasets: formularios para crear/editar meta-datos, API REST para consumo de datos, repositorios para acceso/almacenamiento. Módulo: dataset.
- Diagramas Mermaid: creación, edición y renderizado de diagramas mermaid; assets JS/CSS para renderizar en el cliente. Módulo: mermaiddiagram.
- Integraciones externas: Zenodo (que en nuestro caso es un mock), Webhooks (tampoco aplica en nuestro caso), Flamapy (no se usa en mermaidhub). Módulos: zenodo, webhook, flamapy.
- Pruebas y rendimiento: tests unitarios y de Selenium para UI, locustfile para pruebas de carga. Módulo: modules/tests
- Paneles públicos/privados: plantillas base y páginas de error personalizadas, manejo de assets y templates compartidos en templates/ y static/.

### Visión técnica y arquitectónica

La aplicación sigue la estructura típica de una aplicación web desarrollada con Flask, en la que se usan blueprints, en nuestro caso modulos, que constan con sus propias rutas y funcionalidades propias.  En cada módulo se encuentran las diferentes capas con sus propias responsabilidades:  

- Rutas (routes.py): controladores HTTP que reciben peticiones, validan formularios (forms.py) y delegan a servicios. Normalmente devuelven plantillas Jinja2 o JSON para endpoints API.
- Formularios (forms.py): definición de formularios con WTForms o similar; validaciones del lado servidor.
- Servicios (services.py): lógica de negocio, orquestación de acciones complejas, llamadas a repositorios y a APIs externas (Zenodo, webhooks). Aquí se centralizan transacciones y reglas.
- Repositorios (repositories.py): abstracción del acceso a datos (ORM, SQLAlchemy, o llamadas directas al almacenamiento); encapsulan queries y operaciones CRUD.
- Modelos (models.py): entidades persistentes, mapeo a la base de datos. Aunque no se enumeran las tablas en este resumen, el patrón sugiere uso de SQLAlchemy u otro ORM.
- Seeders (seeders.py): scripts para poblar datos iniciales (roles, categorías, ejemplos de mermaid). Útiles para entornos de desarrollo y pruebas. 

Dentro de cada módulo también encontramos las capas relacionadas a la presentación, siguiendo la misma modularidad que se busca en una aplicación Flask:

- Plantillas Jinja2 en templates/ por módulo y plantillas globales en templates/base_template.html.
- Assets estáticos en static/ (css, js, imágenes). Integración de mermaid.js y scripts propios en modules/*/assets para render de diagramas, dropzone u otras librerías para subida de archivos.

Así como estan las capas relacionadas al backend y frontend, también por cada módulo encontramos los tests necesarios para asegurar la calidad y correcta funcionalidad del mismo, y aparte de esto tenemos configuraciones globales para manejar y automatizar los tests con facilidad: 
- Conftest.py y pytest.ini en modules para la configuración central de pytest (fixtures, opciones).

Todo el proyecto está llevado a cabo teniendo en cuenta la seguridad y las buenas prácticas que se consideran estandar en la industria:
- Uso de formularios validados en back-end, rutas protegidas por decorators de autenticación.
- Plantillas de error (400/401/404/500) personalizadas.

#### Componentes clave / módulos

- auth: modelos de usuario y sesión, formularios de login/registro, servicios de autenticación, repositorios de usuario. Actúa como puerta de entrada a funcionalidades protegidas.
- dataset: API y formularios para metadatos, almacenamiento de datasets y endpoints para descarga y consumo.
- mermaiddiagram: edición y vista de diagramas, integración con mermaid.js, plantillas para edición y previsualización.
- hubfile: subida/descarga de archivos de proyecto, validaciones y almacenamiento (posible integración con almacenamiento local o S3).
- flamapy: adaptación de resultados científicos, importadores/exportadores (no se usa en nuestro caso).
- zenodo: publicación de artefactos externos y gestión de DOIs/metadatos (en nuestro caso se mockea esta gestión).
- webhook: recepción de eventos y disparo de procesos internos.
- public/explore/team/profile: vistas y rutas para usuarios finales, navegación y discovery.

#### Pruebas y calidad

- Pruebas unitarias en cada submódulo.
- Pruebas de integración con Selenium (tests/test_selenium.py y test_selenium_ide/).
- Locust para pruebas de carga (modules/*/tests/locustfile.py).
- Conftest.py con fixtures reutilizables y pytest.ini para configuración.
- Cambios desarrollados en el proyecto (enumeración explícita)

### Cambios realizados
En este apartado se explicaran los cambios realizados en el proyecto, desglosados por los WI a los que estaban asociados:

- WI: Fakenodo --> La realización de este WI conllevó cambios drásticos dentro del módulo Zenodo. Antes de llevarlo a cabo, el módulo Zenodo era la conexión de uvlhub con el repositorio externo Zenodo. Esta conexión llevaba a cabo varias funcionalidades, como la asignación de un DOI propio para cada dataset, alamacenamiento en la nube para preservar los datasets a largo plazo, versionado de los datasets y el cumplimiento con los principios de cienca abierta, algo que no se podría realizar si no se utilizará zenodo como servicio externo. Nuestro proyecto, al tener un fin educativo, no podía mantener esta conexión, por lo que se ha realizado una simulación funcional del servicio para que los demás módulos todavía reciban información de Zenodo, solo que esta información es generada artificialmente por el servicio, no viene de un origen externo. Por ejemplo, el DOI se genera de forma automática y asegurando que todos son únicos, así como la id de la deposición.

- WI: Evolving uvlhub into mermaidhub --> Este WI supuso el cambio de todas las referencias a uvl dentro del proyecto hacia mermaiddiagram (mmd). Se eliminaron las referencias tanto en el frontend (logos, textos...) como en el backend y se sustituyeron por referencias a mmd o a Mermaid, dependiendo del caso. Se cambiaron varios modelos (FeatureModel a MermamidDiagram) y se añadieron atributos a estos, como el tipo de diagrama del dataset. Siendo un WI que abarca tanto, se modificaron la mayoría de los módulos, aunque en algunos de estos las modificaciones eran mínimas (cambiar ulv a mmd).

- WI: Rate Limiting --> Este WI no supuso realizar cambios a uvlhub, sino que consiste en añadir limitaciones al login. La implementación se ha realizado mediante la librearía flask-limiter, por la que se puede limitar el uso de una ruta dentro de la aplicación y bloquear el uso del servicio a la IP que haya excedido la tasa definida. En nuestro caso, si cualquier usuario falla el login 3 veces, se aplicará este "rate limiting" y deberá esperar hasta realizar de nuevo el login. Esto evita ataques por fuerza bruta en la aplicación. Estos cambios se realizaron dentro del servicio del módulo auth añadiendo el limitador definido en el fichero __init__ a la ruta /login.

- WI: Add download counter for datasets --> Para este WI se añadió un nuevo modelo que representa el registro de cada descarga para un dataset, pudiendo así mantener y gestionar las descargas que se han realizado, que usuario las ha realizado, y en que datasets se han hecho. A partir de este nuevo modelo ubucado en el módulo dataset, se ha creado un contador que se muestra en todos los datasets de la aplicación, tanto en la vista de inicio, como en los detalles del dataset.

- WI: Trending dataset --> Las modificaciones para este WI se llevan a cabo en el modulo dataset, tanto en las rutas, servicios, repositorios y templates. Se ha creado un flujo completo, con base en un nuevo repositorio que obtiene los datasets con mas descargas en un tiempo determinado, datos que se pasan a traves del servicio y ruta y por último se muestran en la pantalla de inicio como la sección "Trending Datasets", por lo que también se ha creado una nueva template en el módulo public.

- WI: Draft Dataset --> Al realizar este WI se ha modificado el modelo de la entidad Dataset para añadir el atributo Draft, que indica si el Dataset esta públicado o no (si lo pueden ver otros usuarios). Aparte de modificar el modelo, se han añadido nuevos servicios y repositorios que manejen la lógica del cambio a Draft / Publicado. Obviamente se ha añadido un boton en la pantalla de creación y detalles de un dataset para que el creador del dataset pueda modificar su estado.

- WI: Upload from Github / Zip --> Se ha modificado el servicio relacionado al upload de datasets y se ha creado un nuevo servicio para permitir que el usuario suba zips o importe diagramas desde un repositorio de Github. Estos cambios se ven visualmente en la pantalla de creación de datasets, donde aparece un nuevo formulario en el que el usuario introducira la URL del repositorio, la rama, la ruta dentro del repositorio, y por último un token de acceso si e repositorio es privado. La subida de diagramas mediante zip se realiza automaticamente si el usuario inserta un zip dentro de la caja para subir archivos.

- WI: Automatic Dataset Recommendation --> Este WI ha necesitado de nuevos servicios dentro del módulo dataset que aplican la lógica de recomendación. Esta lógica es una función que pondera varios valores de los datasets, por ejemplo: las tags, el autor o la popularidad (visualizaciones y descargas). Este servicio devolverá referencias a 3 datasets que se mostraran en la template de detalles de cualquier dataset.

#### Cambios generales

Además de los grandes cambios generados por los WI, se han realizado varios cambios para mejorar el pipeline de CI/CD, así como el trabajo del equipo:

- Adición del workflow Qodana --> Se ha añadido este worflow para monitorizar la calidad del código mediante el servicio externo de Qodana
- Adición del workflow Safety Scan --> Se ha añadido este workflow para crear un reporte de las vulnerabilidades de las dependencias que se ejecuta cada 4 días
- Hook linter --> Se han añadido un hook pre-commit para asegurar que las modificaciones realizadas sigan las convenciones de los 3 linters que usamos (flake, black, isort). Este hook comprueba si se siguen las políticas de los 3 linters, y en caso negativo, corta el commit y realiza los cambios necesarios.
- Plantilla Commits --> Se ha añadido una plantilla para asegurar el uso de conventional commits