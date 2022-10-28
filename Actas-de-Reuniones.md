# Reunión #1. 18/10/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 20 minutos.

***

Para la primera reunión, que marca el comienzo de nuestra iteración #0, se tratan los siguientes asuntos:
1. Asignación de roles.
2. Definición de parejas.
3. Asignación de día y hora para reuniones semanales.
4. Asignación de tareas.
5. Dudas y peticiones.

***

**1. ASIGNACIÓN DE ROLES.**

Mediante una votación, y por decisión unánime de los 6 integrantes del equipo, se han asignado los roles de Coordinador y Secretario de la siguiente manera:
* Coordinador: Enrique Javier Villar Cea.
* Secretario: Israel Mateos Aparicio Ruiz Santa Quiteria.

***

**2. DEFINICIÓN DE PAREJAS.**

El trabajo durante todo el proyecto se dividirá en 3 subgrupos. Debido a que algunos miembros ya han trabajado previamente con otros, hemos decidido formar las parejas de la siguiente manera:
* Subgrupo 1. Enrique Javier Villar Cea, Javier Rodríguez Castellano.
* Subgrupo 2. Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino.
* Subgrupo 3. Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

***

**3. ASIGNACIÓN DE DÍA Y HORA PARA REUNIONES SEMANALES.**

Tras poner en conjunto los horarios disponibles de cada uno de los integrantes, se ha decidido tener una reunión todas las semanas los miércoles a las 12:30. Se ha decidido también que este horario estará sujeto a posibles modificaciones, una vez comencemos nuestro flujo de trabajo y comprobemos si es suficiente tiempo, si todos los integrantes se mantienen disponibles y demás cuestiones. Se ha valorado la posibilidad de, en momentos puntuales, realizar una reunión más.

***

**4. ASIGNACIÓN DE TAREAS.**

Para la reunión siguiente, se ha acordado tener identificados los requisitos funcionales de la aplicación. Ya que es una parte fundamental del proyecto de la que dependerá tanto la planificación como el desarrollo del mismo, hemos decidido que cada uno de los tres subgrupos desarrollará su lista de requisitos de manera independiente a los demás, y se pondrán en común en la próxima reunión. De esta manera, tendremos tres visiones distintas que darán lugar a una lista final, evitando así una mayor cantidad de errores que condicionen la totalidad del proyecto.

***

**5. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #2. 26/10/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 70 minutos.

***

Para esta reunión se tratan los siguientes asuntos:
1. Revisión de los requisitos identificados.
2. Definición de ramas.
3. Definición de supuestos.
4. Asignación de tareas.
5. Dudas y peticiones.

***

**1. REVISIÓN DE LOS REQUISITOS IDENTIFICADOS.**

En la anterior reunión, se asignó a los 3 subgrupos que identificasen los requisitos funcionales de la aplicación. Al revisarlos, se han propuesto dos enfoques distintos:

* Tanto el subgrupo de Ángel y Ana como el de Javier y Enrique han definido los requisitos teniendo en cuenta que cada requisito representa una única funcionalidad, dando lugar a una lista más extensa. Por tanto, de cara al diagrama de casos de uso, habría que suponer que un caso de uso podrá ser mapeado por uno o varios requisitos funcionales, con el objetivo de no tener una cantidad inviable de casos de uso y, por tanto, iteraciones.
* El subgrupo de Aitor e Israel ha definido los requisitos agrupando varias funcionalidades similares en un único requisito, de manera cada requisito se mapeará en el diagrama de casos de uso a ún único caso de uso, con una cantidad asequible de ellos.

Al debatir sobre ello, se nos ha presentado la duda de si es necesario implementar todos los requisitos del enunciado. Al ser esto determinante para el trabajo, pues una diferencia considerable en el número de casos de uso e iteraciones lo será también en la dUuración del proyecto, se ha acordado de forma unánime dejar este punto sin resolver por el momento.

Se ha convocado por tanto una reunión extraordinaria el mismo miércoles 26/10 a las 15:30, durante la clase de laboratorio de la asignatura. En ella, resolveremos la duda con el profesor y tomaremos una decisión.

***

**2. DEFINICIÓN DE RAMAS.**

Tras revisar la tarea asignada en la reunión anterior, se ha debatido acerca de las distintas ramas que existirán en nuestro repositorio, de cara a la gestión de configuración de nuestro proyecto. Los seis integrantes en conjunto han decidido que estas sean las siguientes:

* Rama _main_.
* Rama _develop_, a partir de la rama _main_, donde se llevará a cabo el desarrollo del proyecto.
* Una rama por cada iteración, a partir de la rama _develop_, en cada una de las cuales se realizará el trabajo correspondiente a la iteración en cuestión.
* Una rama por cada subgrupo, a partir de cada una de las ramas de iteraciones, sobre las que trabajará el subgrupo que corresponda antes de la fusión de su trabajo con la rama de iteración.

Como en las clases teóricas se acaba de comenzar con este tema, esta configuración de las ramas está sujeta a modificaciones conforme se avance en estos conceptos.

***

**3. DEFINICIÓN DE SUPUESTOS.**

Para ir teniendo una base de la planificación del Proceso Unificado de Desarrollo, se han definido una serie de supuestos:

* La arquitectura elegida es del tipo cliente/servidor, y se trabajará simultáneamente en el cliente y en el servidor, mediante la definición de grupos funcionales.
* Un Requisito Funcional se mapeará en un solo Caso de Uso (1:1).
* Un Caso de Uso se realizará en una y solo una iteración (1:1).
* Por simplicidad asumiremos que tendremos una Iteración 0 en la fase de inicio, varias iteraciones correspondientes a la realización de los diferentes casos de uso, y una última Iteración N, que se ejecutaría en la fase de transición y donde se realizarían tareas relacionadas con el cierre del proyecto, como la integración, las pruebas de integración, el despliegue, el manual de usuario, etcétera. Supongamos que el coste de la iteración 0 es de 1000 €, y el coste de la iteración N es de 2000 €. Esos costes son los correspondientes a recursos humanos. Sería interesante discutir si hay algún coste más que se deba incluir.
* Una semana de trabajo serán 40 horas laborables.
* La remuneración del trabajo es de 25€/hora para cualquier integrante del equipo y cualquier tarea que realice.
* Cada disciplina de una iteración será realizada por un único subgrupo.
* Las tareas de distintas iteraciones pueden solaparse.
* Todos los integrantes tienen las mismas competencias, es decir, pueden realizar el trabajo correspondiente a cualquier disciplina.

También se ha dado una idea de la línea base de la arquitectura, que correspondería al caso de uso relacionado con la gestión de etapas de los peregrinos. Esto se definirá una vez realicemos el diagrama de casos de uso.

***

**4. ASIGNACIÓN DE TAREAS.**

De cara a la siguiente semana, se ha decidido que se tenga lista la planificación completa del proyecto: estimación de esfuerzos y costes, y agenda. Para ello es necesario el diagrama de casos de uso de la aplicación, por lo que se deberá realizar previo a la planificación también. La asignación de tareas elegida es la siguiente:

* El subgrupo de Javier y Enrique realizarán la lista de requisitos, tras consultar las dudas en la reunión extraordinaria con el profesor, y el diagrama de casos de uso general. La fecha máxima de entrega se ha fijado para el viernes 28/10, para que los otros subgrupos tengan tiempo suficiente para realizar la planificación.
* El subgrupo de Ana y Ángel y el de Aitor e Israel realizarán, de manera independiente, la planificación del proyecto. En la reunión del 2/11 se debatirán sobre las dos versiones y se pondrán en conjunto, disminuyendo así la posibilidad de cometer fallos en una parte tan determinante para el proyecto como lo es su planificación.

El subgrupo de Javier y Enrique comenzará a trabajar en su tarea tras la reunión del mismo miércoles 26/10 a las 15:30, y los otros subgrupos comenzarán a trabajar en su tarea una vez estos terminen el diagrama de casos de uso general, el viernes 28/10.

***

**5. DUDAS Y PETICIONES.**
Se ha expuesto al duda sobre el número de requisitos implementados mencionada en el primer punto (**1. Revisión de los requisitos identificados**), que será transmitida al profesor en una reunión extraordinara que tendrá lugar durante la clase del laboratorio de la asignatura.