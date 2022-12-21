# Requisitos

Realizado y entregado por Ana Toledano Franco y Ángel Luis Rodríguez Martín-Palomino el 14/11/2022.

El caso de uso de buscar recursos incluye al requisito buscar recurso.

Esta acción será realizada únicamente por un actor peregrino y tendrá tanto al sistema cliente como al servidor implicados. Para ello se requiere que el usuario haya iniciado sesión como un peregrino. 

Se requiere un servicio externo de geoposicionamiento.

El resultado se puede observar en el issue [#9](https://github.com/kik548/ISO2-2022-C05/issues/9).







![image](https://user-images.githubusercontent.com/114426390/208988376-7d4aac8f-12b2-49ce-962c-eedf21cc8f7a.png)


***

# Análisis

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **19/11/2022**.

El caso de uso de buscar recurso se traduce en las siguientes clases de análisis:

* **Frontera**:
    * _IU\_Peregrino_. Representa la interfaz para el actor _Peregrino_.
* **Control**:
    * _ClienteBuscarRecurso_. Representa la funcionalidad de buscar los recursos más cercanos. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de _ServidorBuscarRecurso_.
    * _ServidorBuscarRecurso_. Representa la funcionalidad de buscar los recursos más cercanos en la parte del servidor, que accederá a la persistencia y se comunicará con _ClienteBuscarRecurso_.
* **Entidad**:
    * _Recurso_. Contendrá el estado y las acciones relativos a las recursos.

Además, se ha realizado el diagrama de comunicación con el objetivo de mostrar de manera más clara la interacción con el agente externo _Google Maps_, que devuelve los recursos más cercanos a partir de la ubicación especificada por el peregrino y las ubicaciones de los recursos recuperados de la parte de persistencia.

![202877353-90ba968b-ea17-48ae-bfd6-30eb0d514084](https://user-images.githubusercontent.com/71361287/203538308-584123bf-f215-42ed-a0b5-1b8a485116a4.png)

El resultado se puede observar en el issue [#15](https://github.com/kik548/ISO2-2022-C05/issues/15).

***

# Diseño

Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **25/11/2022**.

El caso de uso buscar recurso se traduce en las siguientes clases de diseño organizadas en las capas de Presentación, dominio y persistencia:
* **Cliente-Presentación**:
   * *IU_BuscarRecursoPeregrino* con los métodos mostrarRecursos, buscarRecursos y buscarRecursosCercanos. Se relaciona con la clase gestorRecursos de la capa de Servidor-Dominio.

* **Servidor-Dominio**:
   * *GestorRecursos* con los métodos mostrarRecursos, buscarRecursos y buscarRecursosCercanos. Se relaciona con la clase recurso de esta misma capa.
   * *Recurso* con los atributos nombre, descripcion, horario, direccion, contacto, disponibilidad y localizacion, y los metodos getter y setter de cada uno además del método obtenerLocalizacion y el constructor Recurso. Se relaciona con el Agente de la capa Servidor-Persistencia y la clase externa Google Maps.
* **Servidor-Persistencia**:
   * *Agente*, éste es común para todos los diseños del proyecto y contiene los atributos y métodos propios de un agente.
* *En este caso de uso concreto hacemos uso del agente externo googleMaps marcado como la clase Google Maps agena a las capas y con el método getCoordenadas*

El resultado se puede observar en el issue [#19](https://github.com/kik548/ISO2-2022-C05/issues/19).

![image](https://user-images.githubusercontent.com/114733104/208911061-d31aa4d0-da43-4513-8270-a93664148e50.png)

***

# Implementación

Realizado y entregado por ***Javier Rodríguez Castellano*** y ***Enrique Javier Villar Cea*** el 05/12/2022.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

* *_IU_BuscarRecursoPeregrino_*:
   * 1.0.0: Funcionalidad.
   * 1.1.0: Referencias.

* *_GestorRecursos_*:
   * 1.0.0: Funcionalidad.
   * 1.1.0: Referencias.

* *_Recurso_*:
   * 1.0.0: Funcionalidad.
   * 1.1.0: Referencias.

* *_Google_Maps_*:
   * 1.0.0: Funcionalidad.
   * 1.1.0: Referencias.

* *Agente*:
   * No hay modificaciones.

***

# Pruebas

Realizado y entregado por _Aitor Millán Trujillo_ y _Israel Mateos Aparicio Ruiz Santa Quiteria_ el 8/12/2022.

Simplemente se han simulado, creando las siguientes clases, cada una con un método que prueba el mismo de su clase correspondiente (no hacen nada):

* _AgenteTest_ prueba la clase _Agente_.
* _Google\_MapsTest_ prueba la clase _Google\_Maps_.
* _GestorRecursosTest_ prueba la clase _GestorRecursos_.
* _RecursoTest_ prueba la clase _Recurso_.
* _IU\_BuscarRecursoPeregrinoTest_ prueba la clase _IU\_BuscarRecursoPeregrino_.

***

# Incidencias