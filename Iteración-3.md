# Requisitos

Realizado y entregado por Ana Toledano Franco y Ángel Luis Rodríguez Martín-Palomino el 14/11/2022.

El caso de uso de buscar recursos incluye al requisito buscar recurso.

Esta acción será realizada únicamente por un actor peregrino y tendrá tanto al sistema cliente como al servidor implicados. Para ello se requiere que el usuario haya iniciado sesión como un peregrino. 

Se requiere un servicio externo de geoposicionamiento.

El resultado se puede observar en el issue [#9](https://github.com/kik548/ISO2-2022-C05/issues/9).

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

***

# Implementación

***

# Pruebas

***

# Incidencias