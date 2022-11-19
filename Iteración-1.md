# Requisitos

Realizado y entregado por _Ana Toledano Franco y Ángel Luis Rodríguez Martín-Palomino_ el **12/11/2022**.

El caso de uso de gestionar etapa incluye varios requisitos funcionales, como:
  * Mostrar la información de las etapas 
  * Mostrar la información de los caminos
  * Planificar una etapa.

Estas acciones serán realizadas únicamente por un actor *peregrino* y tendrán tanto al sistema cliente como al servidor implicados.
Para ello se requiere que el usuario haya iniciado sesión como un peregrino.

El resultado se puede observar en el issue [#3](https://github.com/kik548/ISO2-2022-C05/issues/3).

***

# Análisis

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **15/11/2022**.

El caso de uso de gestionar etapa se traduce en las siguientes clases de análisis:

* **Frontera**:
    * _IU\_Peregrino_. Representa la interfaz para el actor _Peregrino_.
* **Control**:
    * _ClienteVerEtapa_. Representa la funcionalidad de ver la información sobre una etapa. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de _ServidorVerEtapa_.
    * _ServidorVerEtapa_. Representa la funcionalidad de ver la información sobre una etapa en la parte del servidor, que accederá a la persistencia y se comunicará con _ClienteVerEtapa_.
    * _ClientePlanificarEtapa_. Representa la funcionalidad de planificar una etapa, con todas las distintas partes que incluya. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de _ServidorPlanificarEtapa_.
    * _ServidorPlanificarEtapa_. Representa la funcionalidad de planificar una etapa en la parte del servidor, que accederá a la persistencia y se comunicará con _ClientePlanificarEtapa_.
    * _ClienteVerCamino_. Representa la funcionalidad de ver la información sobre un camino. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de _ServidorVerCamino_.
    * _ServidorVerCamino_. Representa la funcionalidad de ver la información sobre un camino en la parte del servidor, que accederá a la persistencia y se comunicará con _ClienteVerCamino_.
* **Entidad**:
    * _Etapa_. Contendrá el estado y las acciones relativos a las etapas.
    * _Camino_. Contendrá el estado y las acciones relativos a los caminos.

El resultado se puede observar en el issue [#4](https://github.com/kik548/ISO2-2022-C05/issues/4).

***

# Diseño

Realizado y entregado por _Javier Rodríguez Castellano_ y _Enrique Javier Villar Cea_ el **19/11/2022**.

El caso de uso gestionar etapa se traduce a estas clases de diseño:
clase de diseño: clases de análisis 
InterfazPeregrinoEtapa: modela IU_Peregrino
GestorEtapa:ClienteVerEtapa, ServidorVerEtapa, ClientePlanificarEtapa, ServidorPlanificarEtapa  
GestorCamino: ClienteVerCamino, ServidorVerCamino
Camino:Camino
Etapa:Etapa

El resultado se puede observar en [#5](https://github.com/kik548/ISO2-2022-C05/issues/5)


# Implementación

***

# Pruebas

***

# Incidencias