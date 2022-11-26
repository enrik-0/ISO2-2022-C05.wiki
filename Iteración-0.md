# 1. Roles y subgrupos.

El trabajo en el proyecto será realizado en subgrupos de 2 personas, los cuales son:

* Subgrupo 1. Enrique Javier Villar Cea, Javier Rodríguez Castellano.
* Subgrupo 2. Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino.
* Subgrupo 3. Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

Además, distinguimos dos roles en el equipo:

* Coordinador: Enrique Javier Villar Cea.
* Secretario: Israel Mateos Aparicio Ruiz Santa Quiteria.

***

# 2. Lista de requisitos.

Los requisitos del sistema son los siguientes:

* Añadir información de negocio.
* Editar información de negocio.
* Borrar información de negocio.
* Mostrar información de negocio.
* Mostrar número de negocios.
* Mostrar número de peregrinos que usan y han usado el sistema.
* Leer comentarios.
* Responder comentarios.
* Mostrar información de los caminos.
* Mostrar información sobre etapa.
* Añadir comentarios a negocios.
* Autenticar.
* Autenticación de doble factor.
* Planificar etapa.
* Buscar un recurso.
* Mostrar número de peregrinos satisfechos.
* Analizar reseñas.

***

# 3. Diagrama de casos de uso general.

El diagrama de casos de uso general, que dividimos en parte de cliente y parte de servidor, es el siguiente:

**CLIENTE:**

![Diagrama de Casos de Uso Cliente](https://user-images.githubusercontent.com/71361287/200968907-61cf0dcf-1ffd-4a73-8fef-7ea3ac936a7b.jpg)

**SERVIDOR:**

![Diagrama de Casos de uso Servidor](https://user-images.githubusercontent.com/71361287/200968954-fe1a5287-c4c6-4681-b23f-f2b0e40e1368.jpg)

# 4. Estimación.

Para planificar nuestro proyecto, hemos tomado la siguiente lista de supuestos:

* La arquitectura elegida es del tipo cliente/servidor, y se trabajará simultáneamente en el cliente y en el servidor, mediante la definición de grupos funcionales.
* Un Caso de Uso será mapeado por uno o varios Requisitos Funcionales (1:N)
* Un Caso de Uso se realizará en una y solo una iteración (1:1).
* Por simplicidad asumiremos que tendremos una Iteración 0 en la fase de inicio, varias iteraciones correspondientes a la realización de los diferentes casos de uso, y una última Iteración N, que se ejecutaría en la fase de transición y donde se realizarían tareas relacionadas con el cierre del proyecto, como la integración, las pruebas de integración, el despliegue, el manual de usuario, etcétera. Supongamos que el coste de la iteración 0 es de 1000 €, y el coste de la iteración N es de 2000 €. Esos costes son los correspondientes a recursos humanos. Sería interesante discutir si hay algún coste más que se deba incluir.
* Una semana de trabajo serán 40 horas laborables.
* La remuneración del trabajo es de 25€/hora para cualquier integrante del equipo y cualquier tarea que realice.
* Cada disciplina de una iteración será realizada por un único subgrupo.
* Las tareas de distintas iteraciones pueden solaparse.
* Todos los integrantes tienen las mismas competencias, es decir, pueden realizar el trabajo correspondiente a cualquier disciplina.
* Se podrá trabajar los fines de semana, debido a que compaginamos estudios y trabajo en el proyecto y necesitamos horarios más flexibles que los de la jornada laboral típica.
* La unidad base de trabajo será la hora.

La asignación de las prioridades y la estimación de las horas de esfuerzo a invertir para cada disciplina de cada caso de uso son las siguientes.

**CLIENTE:**

<img width="841" alt="PUD Horas Cliente" src="https://user-images.githubusercontent.com/71361287/200969077-99fc610a-81e7-446f-8aae-1f8427ef9027.png">

**SERVIDOR:**

<img width="829" alt="PUD Horas Servidor" src="https://user-images.githubusercontent.com/71361287/200969075-6435f43a-08e3-4bc3-af05-390187b9ea71.png">

**GLOBAL - GRUPOS FUNCIONALES:**

<img width="827" alt="PUD Horas Global" src="https://user-images.githubusercontent.com/71361287/200969072-fa79a52c-0daf-4256-9642-27b51ea4d886.png">

La planificación de las iteraciones es la siguiente.

**LEYENDA:**

<img width="372" alt="PUD Paralelizacion Leyenda" src="https://user-images.githubusercontent.com/71361287/200969125-f4c5e1e7-e8e9-4e30-aeda-c9503e927f3e.png">

**PLANIFICACIÓN:**

<img width="863" alt="PUD Paralelizacion 1" src="https://user-images.githubusercontent.com/71361287/200969121-2e83003d-9da5-4f68-8834-d447e91ff678.png">

<img width="860" alt="PUD Paralelizacion 2" src="https://user-images.githubusercontent.com/71361287/200969122-3b272e75-c86d-4a5a-b33c-2e72b13bc90a.png">

<img width="351" alt="PUD Paralelizacion 3" src="https://user-images.githubusercontent.com/71361287/200969123-c2b8b095-0458-418f-b2a0-84b7fc56ae7a.png">

Las iteraciones se han solapado de manera en que la disciplina de una iteración no puede comenzar hasta que la misma disciplina de las iteraciones correspondientes a casos de uso con menor prioridad hayan finalizado. De esta manera, conseguimos que los grupos estén el menor tiempo posible sin hacer nada.

En la siguiente tabla se puede ver más claramente la distribución de la carga de trabajo a lo largo del proyecto:

<img width="350" alt="PUD Colores Grupos" src="https://user-images.githubusercontent.com/71361287/200969119-936cdc8b-42c6-4ef0-bab2-8c8bdb02af10.png">

La división del proyecto en fases, añadida tras la reunión [#9](https://github.com/kik548/ISO2-2022-C05/wiki/Actas-de-Reuniones#reuni%C3%B3n-9-26112022), puede verse en la siguiente tabla:

![PUD_Fases](https://user-images.githubusercontent.com/71361287/204090786-5578d2fd-e9cf-4080-8bff-ef228000ad95.png)

Para ver más claramente las fechas límite de las tareas asignadas, se ha dibujado el siguiente calendario:

<img width="723" alt="PUD Fechas" src="https://user-images.githubusercontent.com/71361287/200969120-8c967bbe-84a4-41ac-95ac-eb82c6fd63a4.png">

La iteración 0 se extiende desde el 18/10 al 9/11, mientras que la iteración final va desde el 15/12 al 19/12.

El coste total del proyecto es _476h * 25€/h + 1000€ (It0) + 2000€ (ItFinal) = **14900€**._

# 5. Control de versiones.

Para llevar un control de versiones adecuado, las ramas de nuestro repositorio serán las siguientes:

* Rama _main_.
* Una rama por cada iteración, a partir de la rama _main_, en cada una de las cuales se realizará el trabajo correspondiente a la iteración en cuestión.
* Una rama por cada subgrupo, a partir de cada una de las ramas de iteraciones, sobre las que trabajará el subgrupo que corresponda antes de la fusión de su trabajo con la rama de iteración.

Para la nomenclatura de las versiones, usaremos el formato M.m.p (Major.Minor.Patch). Comenzaremos con la versión 0.0.0, y para cada nuevo módulo desarrollado (es decir, cada iteración) incrementaremos el minor en 1. Los arreglos de fallos que no cambian la interfaz de una clase incrementarán el patch en 1, y la versión final que se comercializará será la 1.0.0. Además, todos los diagramas realizados en Visual Paradigm tendrán su propia versión independiente del resto del proyecto.

El control de versiones de las disciplinas de requisitos, análisis y diseño se llevará a cabo mediante la funcionalidad de trabajo en equipo de Visual Paradigm, y se añadirán los diagramas como imágenes a la wiki (en sus secciones correspondientes).