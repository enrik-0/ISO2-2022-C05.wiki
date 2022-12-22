# Requisitos

Realizado y entregado por _Ana Toledano Franco y Ángel Luis Rodríguez Martín-Palomino_ el **12/11/2022**.

El caso de uso de gestionar etapa incluye varios requisitos funcionales, como:
  * Mostrar la información de las etapas 
  * Mostrar la información de los caminos
  * Planificar una etapa.

Estas acciones serán realizadas únicamente por un actor *peregrino* y tendrán tanto al sistema cliente como al servidor implicados.
Para ello se requiere que el usuario haya iniciado sesión como un peregrino.

El resultado se puede observar en el issue [#3](https://github.com/kik548/ISO2-2022-C05/issues/3).

![image](https://user-images.githubusercontent.com/114733104/208910479-64c7735b-652f-4a57-8e55-7da06ba4d194.png)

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

![image](https://user-images.githubusercontent.com/91531456/202001932-ee62f5e1-92c8-422d-930e-e78d1c7bf041.png)
***

# Diseño

Realizado y entregado por _Javier Rodríguez Castellano_ y _Enrique Javier Villar Cea_ el **19/11/2022**.

El caso de uso "gestionar etapa" se traduce en estas clases de diseño:

* _InterfazPeregrinoEtapa_. Modela la clase de análisis _IU_Peregrino_.
* _GestorEtapa_. Modela las clases de análisis _ClienteVerEtapa_, _ServidorVerEtapa_, _ClientePlanificarEtapa_, _ServidorPlanificarEtapa_.
* _GestorCamino_. Modela las clases de análisis _ClienteVerCamino, _ServidorVerCamino_.
* _Camino_. Modela la clase de análisis _Camino_.
* _Etapa_. Modela la clase de análisis _Etapa_.

El resultado se puede observar en el issue [#5](https://github.com/kik548/ISO2-2022-C05/issues/5)

![image](https://user-images.githubusercontent.com/92325257/202859456-0cc62149-481e-43cf-a1f7-884383ec8f07.png)

***

# Implementación


Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **25/11/2022**.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

* _InterfazPeregrinoEtapa_:
    * 0.1.0: _verEtapa()_.
    * 0.2.0: _planificarEtapa()_.
    * 0.3.0: _verCamino()_.
* _GestorEtapa_:
    * 0.1.0: _verEtapa()_.
    * 0.2.0: _planificarEtapa()_.
* _GestorCamino_:
    * 0.1.0: _verCamino()_.
* _Etapa_:
    * 0.1.0: atributos, _getters_ y _setters_.
    * 0.2.0: _verEtapa()_.
    * 0.3.0: _planificarEtapa()_.
* _Camino_:
    * 0.1.0: atributos, _getters_ y _setters_.
    * 0.2.0: _verCamino()_.
* _Agente_:
    * 0.1.0: toda la funcionalidad.

***

# Pruebas
Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **1/12/2022**.

Se han creado las siguientes clases, cada una con tantos métodos de prueba como métodos tenga la clase:

* *IU_InterfazPeregrinoEtapaTest*, prueba la clase IU_InterfazPeregrinoEtapa.
* *GestorCaminosTest*, prueba la clase GestorCaminos.
* *GestorEtapasTest*, prueba la clase GestorEtapas.
* *CaminoTest*, prueba la clase Camino.
* *EtapaTest*, prueba la clase Etapa.
* *AgenteTest*, prueba la clase Agente.

El resultado se puede observar en el issue [#7](https://github.com/kik548/ISO2-2022-C05/issues/7).

# Incidencias

Durante la disciplina de implementación, el subgrupo encargado de ella (Aitor e Israel) se ha dado cuenta de que el proyecto de Maven había sido creado con un arquetipo incorrecto. Se ha resuelto este problema en el primer _commit_ de la rama de esta iteración ([enlace al _commit_](https://github.com/kik548/ISO2-2022-C05/commit/cf5e8efb0bd5c3f3a10f1ca504dfb72da7027c81)) para poder empezar a trabajar sobre el proyecto de manera correcta.