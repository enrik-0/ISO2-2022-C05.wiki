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
* Una rama por cada iteración, a partir de la rama _main_, en cada una de las cuales se realizará el trabajo correspondiente a la iteración en cuestión.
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

***

# Reunión #3. 26/10/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 60 minutos.

***

Para esta reunión, se tratan los siguientes puntos:

1. Consulta de dudas con el profesor.
2. Revisión de lo propuesto hasta el momento.
3. Dudas y peticiones.

***

**1. CONSULTA DE DUDAS CON EL PROFESOR.**

Tras exponer nuestra duda sobre el número de funcionalidades a implementar de manera necesaria al profesor, nos ha dicho que la única condición es que implementemos como mínimo seis casos de uso (1 por integrante del equipo). También ha sugerido el uso de un supuesto en el que a cada caso de uso se le puedan mapear varios requisitos. Por tanto, hemos decidido tomar el enfoque respecto a los requisitos de los subgrupos de Ana y Ángel y de Javier y Enrique, siendo los requisitos propuestos por Aitor e Israel más cercanos a los casos de uso que a los requisitos. Por tanto, cada requisito se corresponderá con una única funcionalidad, y varios de ellos podrán estar mapeados al mismo requisito.

***

**2. REVISIÓN DE LO PROPUESTO HASTA EL MOMENTO.**

Tras consultar nuestra duda, hemos realizado los siguientes cambios en consecuencia a la respuesta del profesor:

* Cambiamos el supuesto de "Un Requisito Funcional se mapeará en un solo Caso de Uso (1:1)" a "Un Caso de Uso será mapeado por uno o varios Requisitos Funcionales (1:N)".
* Añadimos como supuesto el hecho de que se podrá trabajar los fines de semana, debido a que compaginamos estudios y trabajo en el proyecto y necesitamos horarios más flexibles que los de la jornada laboral típica.

Debido a que no tenemos por qué implementar todas las funcionalidades, hemos descartado las funcionalidades de hacer un blog para los peregrinos y la de hacer ofertas a los peregrinos más activos para los dueños de los negocios, por ser estas menos fundamentales que las demás. De esta manera, prevemos que tendremos seis casos de uso en total. En nuestra lista de requisitos incluiremos todas las funcionalidades, pero dejaremos claro cuales son los que implementamos en la aplicación.

Se ha debatido también sobre la forma en la que implementaremos la funcionalidad de "red social" de la aplicación, a lo que los seis integrantes han coincidido en el uso de comentarios y valoraciones por medio de 1 a 5 estrellas.

Por último, se ha decidido que la planificación que realicen los subgrupos encargados de esta tarea sea con una fecha final del proyecto del 14/12, con el objetivo de tener un margen de una semana respecto a la entrega en el caso de que ocurran retrasos.

***

**3. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #4. 02/11/2022.

**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 90 minutos.

***

Para esta reunión, se tratan los siguientes puntos:

1. Revisión del diagrama de requisitos y de casos de uso general.
2. Revisión de las planificaciones.
3. Dudas y peticiones.

***

**1. REVISIÓN DEL DIAGRAMA DE CASOS DE USO GENERAL.**

Los subgrupos encargados de la planificación (Ana y Ángel Luis, y Aitor e Israel) han expuesto los siguientes problemas en el diagrama de casos de uso realizado por el subgrupo de Enrique y Javier:

* No aparece la parte del servidor en el diagrama. Por tanto, no se refleja la arquitectura cliente/servidor.
* No aparece ningún caso de uso referente a la gestión de la interacción mediante comentarios en los dueños de negocios, sino que se traza este requisito a otro caso de uso que no le corresponde. Además, en los peregrinos no hay tampoco un caso de uso para la interacción por comentarios, y no se trazan los requisitos correspondientes a ningún caso de uso.
* Decidimos definir seis casos de uso en la reunión anterior, pero se ha definido un número mayor de ellos.

Por ello, todos los integrantes han decidido que el subgrupo de Enrique y Javier corrija los errores y entregue la nueva versión del diagrama con una fecha límite del sábado 29/10, día en el que tendremos una reunión extraordinaria para revisar la nueva versión.

Se ha debatido también sobre las posibles correcciones a estos errores, y ha surgido una cuestión importante sobre el diseño de la aplicación. Se ha discutido cuál de los siguientes enfoques tomar:

1. Una única aplicación cliente con todas las funcionalidades, pero de las cuales solo estarán disponibles al usuario las que a su rol correspondan, lo que dependerá del caso de uso de la autenticación.
2. Una aplicación cliente para cada rol de usuario, cada una de ellas contando únicamente con las funcionalidades que le correspondan.

Tras debatirlo, los seis integrantes han decidido adoptar el primer enfoque. Aunque pueda resultar más complejo modificar el diagrama de casos de uso por las dependencias con la autenticación, creemos que agrupar todas las funcionalidades en una única aplicación cliente es una mejor opción.

***

**2. REVISIÓN DE LAS PLANIFICACIONES.**

Tanto el subgrupo de Aitor e Israel como el de Ana y Ángel Luis han expuesto sus planificaciones para el proyecto al resto de integrantes. Aun con sus diferencias, ambas planificaciones eran bastante similares tanto en las prioridades de los casos de uso como en la distribución de las horas invertidas en el proyecto. La principal diferencia entre las dos ha sido:

* La realizada por Ana y Ángel es mostrada en una tabla con las horas correspondientes a las iteraciones y sus diferentes disciplinas, junto con otra tabla para la agenda.
* La realizada por Aitor e Israel combina tanto la distribución de las horas como la agenda en un único diagrama, que muestra la paralelización de las tareas a realizar.

Todos los integrantes han coincidido en que la planificación de Aitor e Israel es más clara y entendible, por lo que será la que se seguirá para el proyecto. También se han decidido las siguientes modificaciones a realizar por el grupo de Aitor e Israel sobre su planificación de cara a la siguiente reunión (sábado 29/10):

* No se muestra el total de horas de esfuerzo y el precio por iteración. Deben añadirlo.
* Empezar a trabajar el 8/10 en lugar del 2/10, para dar tiempo a que se corrija el diagrama de casos de uso general.
* La planificación se ha hecho pensando en tres aplicaciones cliente, una por cada rol. Por la decisión de usar una única aplicación cliente, se deben unificar las tablas.

Además, nos hemos dado cuenta de que nos falta el siguiente supuesto para la planificación, que añadimos ahora:

* La unidad base de trabajo será la hora.

Finalmente, se ha decidido que se cree una página de la wiki para cada iteración, además de la de las actas de reuniones.

***

**3. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #5. 05/11/2022.

**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 120 minutos.

***

Para esta reunión, se tratan los siguientes puntos:

1. Revisión del diagrama de casos de uso general y planificación modificados.
2. Control de versiones de las diferentes partes del proyecto.
3. Creación del proyecto en Maven.
4. Dudas y peticiones.

***

**1. REVISIÓN DEL DIAGRAMA DE CASOS DE USO GENERAL Y PLANIFICACIÓN MODIFICADOS.**

El subgrupo de Enrique y Javier ha mostrado el diagrama de casos de uso modificado al resto de integrantes, y todos han dado su aprobación a la versión. La única cuestión sobre él debatida en la reunión ha sido la manera de representar que el caso de uso referente a la interacción por comentarios está presente para los roles de dueño de negocio y peregrino. Se ha decidido entre todos los integrantes representarlo mediante una relación _extend_. Por tanto, se define esta versión como la cual será la base para el proyecto (aunque, como siempre, puede estar sujeta a futuras modificaciones).

Respecto a la planificación, nos hemos dado cuenta de un problema importante. Aunque las disciplinas de la segunda iteración no empiezan hasta que se han terminado las correspondientes de la primera iteración, está última (que corresponde a la línea base) en global sí que es solapada por otras iteraciones, lo que no sigue el Proceso Unificado de Desarrollo. Sin embargo, hemos estimado la duración del proyecto sin solaparla y nos es imposible terminar para la fecha de entrega establecida, a no ser que se recorten drásticamente las horas estimadas para las tareas del proyecto, dando lugar a una planificación muy alejada de un proyecto de desarrollo de software real.

Por ser una cuestión fundamental para el proyecto, se ha decidido consultar esta duda con el profesor durante la clase de laboratorio el miércoles 09/11 a las 15:30, lo que contará como reunión. Cancelamos, por tanto, la reunión programada para el mismo miércoles a las 12:30, posponiéndola a la tarde.

Se ha decidido también crear el agente (usaremos un patrón _Singleton_) en la primera iteración por ser parte de la línea base.

***

**2. CONTROL DE VERSIONES DE LAS DIFERENTES PARTES DEL PROYECTO.**

Se ha debatido sobre como controlar el progreso para las distintas disciplinas de las iteraciones a realizar. La implementación y las pruebas son claras: mediante _commits_ en el repositorio Git. Sin embargo, las disciplinas previas a ellas (requisitos, análisis y diseño) consisten de especificaciones y diagramas en el proyecto de Visual Paradigm. En lugar de mantener una copia del proyecto de Visual Paradigm en el repositorio y llevar su seguimiento con los _commits_ correspondientes, hemos decidido utilizar la funcionalidad de trabajo en equipo de Visual Paradigm, de manera que no tendremos problemas al trabajar en paralelo sobre el mismo archivo. Para llevar el seguimiento del trabajo al repositorio Git, agregaremos las especificaciones y diagramas de las distintas iteraciones en sus páginas de la wiki correspondientes.

***

**3. CREACIÓN DE UN PROYECTO MAVEN.**

El resto de la reunión se ha utilizado para ver el proceso de creación de un proyecto de Maven en Eclipse y realizarlo en conjunto por todos los integrantes.

***

**4. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #6. 09/11/2022.

**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 80 min (duración de la clase).

***

Para esta reunión, que se ha realizado durante la clase del laboratorio de ISO2, se tratan los siguientes puntos:

1. Gestión de calidad.
2. Consulta de dudas sobre la planificación.
3. Tareas a realizar.
4. Dudas y peticiones.

***

**1. GESTIÓN DE CALIDAD.**

El profesor ha explicado los distintos puntos que se piden realizar en la práctica en lo referente a gestión de calidad. Se deben implementar tres carácterísticas de calidad de software. Los integrantes del grupo han decidido trabajar sobre:

1. Adecuación funcional.
2. Mantenibilidad.
3. Seguridad.

La adecuación funcionalidad y la mantenibilidad son las características sobre las cuales se hace más hincapié en la actualidad, y la seguridad, además de ser fundamental, podemos implementarla sin retrasar mucho nuestra planificación.

La manera en la que aseguraremos estas tres características será:

1. Adecuación funcional: añadiremos un tiempo mayor para la disciplina de pruebas de las distintas iteraciones.
2. Mantenibilidad: escribiremos un código lo suficientemente modularizado y claro. Esto ya lo tuvimos en cuenta al realizar la planificación, por lo que no implica nuevas modificaciones.
3. Seguridad: implementaremos una autenticación de doble factor para la autenticación, por lo que aumentaremos las horas de esfuerzo estimadas para el caso de uso.

Hemos decidido que el grupo de Aitor e Israel, que realizaron la planificación elegida, la modifiquen para mañana día 10 con estos cambios.

***

**2. CONSULTA DE DUDAS SOBRE LA PLANIFICACIÓN.**

La cuestión expuesta en la reunión anterior ha sido transmitida al profesor, que nos ha dado el visto bueno para solapar las iteraciones mencionadas anteriormente, siempre y cuando una determinada disciplina de una iteración posterior no comience hasta que la misma disciplina de la iteración anterior no termine. Por ejemplo, la implementación del CDU2 no puede comenzar hasta que termine la implementación del CDU1.

También nos hemos dado cuenta de que no validamos la planificación con el cliente. El cliente (el profesor) ha dado su aprobación a nuestra planificación actual (sin los cambios a realizar) en esta reunión. Por tanto, la planificación será, además de modificada para asegurar la calidad, retrasada para empezarla el día 10/11.

***

**3. TAREAS A REALIZAR.**

Por tanto, el [_issue_ de la realización de la planificación](https://github.com/kik548/ISO2-2022-C05/issues/2) será reabierto y el subgrupo de Aitor e Israel realizarán las modificaciones indicadas en el apartado anterior con fecha límite del 10/11.

***

**4. DUDAS Y PETICIONES.**

Todos los integrantes han propuesto cambiar la hora de las reuniones semanales a las 12:00 en lugar de a las 12:30, por compatibilidad de horarios. Se ha aprobado el cambio.

También se ha pedido que se corrija un error en la redacción del acta de la reunión #2 cometido por el secretario, Israel: en el apartado 1, la rama _develop_ no iba a ser creada, sino que las ramas de las distintas iteraciones corresponden al desarrollo, y salen de la rama _main_. Esta rama no se mencionó en la reunión, por tanto se trata de un error.

***

# Reunión #7. 20/11/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo.

**No acuden a esta reunión:** Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 30 minutos.

Al no haber acudido a esta reunión el secretario (Israel), Aitor se ha encargado de anotar los principales puntos y decisiones tratados en la reunión, e Israel los ha desarrollado después.

***

Para la esta reunión, se tratan los siguientes asuntos:
1. Fallos en las tablas de planificación.
2. Revisión de lo realizado hasta ahora.
3. Dudas y peticiones.

***

**1. FALLOS EN LAS TABLAS DE PLANIFICACIÓN.**

Respecto al fichero en Excel sobre la planificación, se han detectado errores menores: hay fallos en el formato (por ejemplo, el mes de noviembre abarca hasta el 6 de diciembre), y falta por incluir algún requisito (aunque se han tenido en cuenta para la planificación). Se han expuesto estas erratas y serán corregidas.

***

**2. REVISIÓN DE LO REALIZADO HASTA AHORA.**

Se ha puesto el foco sobre el diseño referente a la iteración 1. En el diagrama realizado por Enrique y Javier faltan los atributos de las clases _Camino_ y _Etapa_ (puede verse en el issue [#5](https://github.com/kik548/ISO2-2022-C05/issues/5). Por tanto, este subgrupo deberá corregir los fallos. El subgrupo de Enrique y Javier, y el de Aitor e Israel, al que afecta directamente por ser el encargado de la implementación referente a la iteración 1, han acordado que no se retrasará la fecha de esta última entrega, ya que podrán realizar la implementación a tiempo aunque el diseño se haya retrasado respecto a la planificación.

***

**3. DUDAS Y PETICIONES.**

Se han transmitido dudas sobre la posibilidad de que los diseños de las distintas iteraciones puedan verse en conflicto los unos sobre los otros, ya que en algunos se necesitará de clases realizadas en otros. Se ha debatido sobre ello, y se ha concluido que no sucederá, ya que en la planficación realizada los diseños dependientes de otros (es decir, con una prioridad posterior a otros) no se comienzan hasta que estos terminan.

***

# Reunión #8. 24/11/2022.
**Acuden a esta reunión:** Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**No acuden a esta reunión:** Enrique Javier Villar Cea.

**Duración:** 60 minutos.

***

Para la esta reunión, se tratan los siguientes asuntos:
1. Resolución de dudas de cara a la implementación.
2. Dudas y peticiones.

***

**1. RESOLUCIÓN DE DUDAS DE CARA A LA IMPLEMENTACIÓN.**

Aitor e Israel, encargados de la implementación de la iteración 1, han expuesto sus dudas respecto a cómo implementar el diseño realizado por Enrique y Javier a los demás integrantes. Se ha debatido sobre los siguientes asuntos:

1. **Forma de representar en el diseño realizado la separación entre las dos aplicaciones (cliente y servidor)**. Respecto a esto, se ha decidido separar las distintas clases del diagrama entre el cliente y el servidor, en lugar de realizar dos diagramas (uno por aplicación).
2. **Separación de las clases entre el cliente y el servidor**. Sobre esto, se ha decidido que las clases de la interfaz pertenecerán al cliente y las demás al servidor, de manera que el servidor será el encargado de llevar toda la lógica y accesos a la BBDD de nuestro programa, liberando así al cliente de carga de trabajo. Por tanto, los métodos de la interfaz únicamente llamarán de manera remota a los de las clases de dominio del servidor.
3. **Separación del diagrama de diseño en paquetes**. Nos hemos dado cuenta de que no se ha separado el diagrama en paquetes, por lo que se han separado en interfaz, dominio y presentación, el primero pertenenciente al cliente y los dos últimos al servidor.
4. **Implementación de todo lo anterior en Maven**. Para mostrar mejor la separación de nuestro proyecto en dos aplicaciones, se ha decidido cambiar el proyecto Maven, que hasta el momento tendría un submódulo por iteración, a dos submódulos por iteración (uno para el cliente y otro para el servidor).

***

**2. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #9. 26/11/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 60 minutos.

***

Esta reunión es una reunión **URGENTE** convocada por el coordinador, Enrique, al darse cuenta de una incidencia de alta gravedad en el proyecto. Por tanto, los puntos a tratar son:

1. Comunicación y resolución de incidencia con fases del proyecto.
2. Asignación de tareas.
3. Apreciaciones.

***

**1. COMUNICACIÓN Y RESOLUCIÓN DE INCIDENCIAS CON FASES DEL PROYECTO.**

El coordinador, Enrique, ha comunicado a los demás integrantes mediante chat de WhatsApp la existencia de una incidencia grave en la planificación a los demás integrantes. Por tanto, ha convocado esta reunión de manera urgente.

En la planificación del proyecto realizada en la iteración 0 no se incluyó la división en fases (inicio, elaboración, construcción y transición) del proyecto. Por este error, por tanto, llevamos arrastrando errores en todos los diagramas realizados hasta el momento al no haber asignado la fase en las especificaciones. No es un asunto complejo de resolver, ya que estamos ante un proyecto pequeño, pero se deben realizar las siguientes tareas de manera urgente para arreglarlo:

1. Añadir la tabla de fases al archivo Excel de la planificación, y posteriormente a la wiki.
2. Añadir la trazabilidad entre diagramas e iteración-fase.

***

**2. ASIGNACIÓN DE TAREAS.**

Se han asignado las taras de la siguiente manera:

1. _Añadir la tabla de fases al archivo Excel de la planificación, y posteriormente a la wiki_: a realizar por Aitor e Israel.
2. _Añadir la trazabilidad entre diagramas e iteración-fase_: a realizar por todos los subgrupos, cada uno de los diagramas que hayan realizado.

***

**3. APRECIACIONES.**

Con este error, hemos aprendido que realizar la planificación de manera incorrecta supone arrastrar errores durante todo el proyecto. Gracias a que no estamos aún en una fase muy avanzada del proyecto y que este no es de una gran complejidad y longitud, podemos resolverlo con facilidad, pero en proyectos reales de magnitudes mayores implicaría un gran sobreesfuerzo y, en consecuencia, un gran sobrecoste.

***

# Reunión #10. 30/11/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 30 minutos.

***

Para esta reunión, se tratan los siguientes asuntos:
1. Resolución de duda acerca del análisis de la iteración 5.
2. Dudas y peticiones.

***

**1. RESOLUCIÓN DE DUDA ACERCA DEL ANÁLISIS DE LA ITERACIÓN 5.**

Durante la fase de diseño de la iteración 5, realizada por Aitor e Israel, se han encontrado con una duda respecto a las entidades definidas en el análisis por Enrique y Javier. No entendían por qué existía una entidad para cada actor, cuando tendrían los mismos atributos y métodos, en lugar de única clase "Persona". El subgrupo de Aitor e Israel ha expuesto que, visualizando ya la fase de implementación, no se podría instaciar una clase para un rol específico ya que hay que obtener primero el registro de la BBDD para saber qué rol es. Tras debatirlo con el grupo encargado del análisis, se ha decidido unificar las tres entidades en una única clase "Persona", lo que conformará una versión 1.1.0 del diagrama (ver issue [#24](https://github.com/kik548/ISO2-2022-C05/issues/24))

***

**2. DUDAS Y PETICIONES.**

En esta reunión no se han transmitido ni dudas sobre el proyecto ni peticiones respecto a él.

***

# Reunión #11. 21/12/2022.
**Acuden a esta reunión:** Enrique Javier Villar Cea, Javier Rodríguez Castellano, Ana Toledano Franco, Ángel Luis Rodríguez Martín-Palomino, Aitor Millán Trujillo, Israel Mateos Aparicio Ruiz Santa Quiteria.

**Duración:** 30 minutos.

***

Para esta reunión, se tratan los siguientes asuntos:
1. Autoevaluación grupal.
2. Tareas a realizar.

***

**1. AUTOEVALUACIÓN GRUPAL.**

Durante la reunión, se han debatido los puntos de autoevaluación de manera grupal, y se han puesto en conjunto los distintos puntos de vista de los integrantes acerca de la autoevaluación del grupo y los consejos para los nuevos alumnos. No se expone lo decidido aquí por estar ya incluido en la página de la wiki correspondiente a la autoevaluación.

***

**2. TAREAS A REALIZAR.**

Por último, se han expuesto las distintas tareas que faltan por realizar por los integrantes de cara a mañana (22/12), día de la entrega final.
* Cada integrante hará su parte individual correspondiente de la autoevaluación.
* Añadir a GitHub el fichero final de Visual Paradigm.
* Terminar las prácticas de testing y mantenimiento y enlazar los repositorios en la wiki.
* Añadir capturas de pantalla de los distintos diagramas a las páginas de la wiki correspondientes a cada iteración, de acuerdo con lo dicho por el profesor durante la última clase.
* Añadir a la wiki una página acerca de la gestión de la calidad del proyecto.
* Exponer en la parte de autoevaluación la trazabilidad de un requisito.
