# Requisitos

Realizado y entregado por _Enrique Javier Villar Cea_ y _Javier Rodríguez Castellano_ el **21/11/2022**.

El caso de uso de mostrar estadísticas del sistema incluye los requisitos funcionales:

* Mostar número negocio.
* Numero de peregrinos que usan y han usado el sistema.
* Mostar número de peregrinos satisfechos.
* Analizar reseñas

Estas acciones serán realizadas por el actor _Administrador_.

El resultado se puede observar en el issue [#12](https://github.com/kik548/ISO2-2022-C05/issues/12).

![image](https://user-images.githubusercontent.com/92325257/203101012-a727d301-7316-4e32-b69d-04ab3fed14f3.png)

***

# Análisis

Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **28/11/2022**.

El caso de uso de **consultar estadísticas** se traduce en las siguientes clases de análisis:

* **Interfaz**:

	+ *IU_Admin*: Representa la interfaz para el administrador.

* **Control**:

	+ *ClienteGestorEstadísticas*: Representa la funcionalidad de ver las estadísticas. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorGestorEstadistica.

	+ *ServidorGestorEstadistica*: Representa la funcionalidad de ver las estadísticas en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteGestorEstadísticas.

* **Entidad**:

	+ *Estadísticas*: Contendrá el estado, información y las estadísticas necesarias para el administrador.

El resultado se puede observar en el issue [#21](https://github.com/kik548/ISO2-2022-C05/issues/21).

![image](https://user-images.githubusercontent.com/114426390/208988896-3c2b2b0a-df51-4aa4-84e5-5f18acb4b94c.png)


***

# Diseño

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **3/12/2022**.

El caso de uso "consultar estadísticas" se traduce en estas clases de diseño:

* _InterfazEstadisticas_. Modela la clase de análisis _IU\_Admin_.
* _GestorEstadisticas_. Modela las clases de análisis _ClienteGestorEstadisticas_ y _ServidorGestorEstadisticas_.
* _Estadistica_. Modela la clases de análisis _Estadisticas_.
* _Agente_. Representa el acceso centralizado a la BBDD mediante el patrón _Singleton_.

El resultado se puede observar en el issue [#27](https://github.com/kik548/ISO2-2022-C05/issues/27).

![image](https://user-images.githubusercontent.com/91531456/205464651-2327f718-3f1d-43d3-af0e-2fc22867f261.png)

***

# Implementación

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **13/12/2022**.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

* _InterfazEstadisticas_:
    * 0.1.0: _verUsuariosSatisfechos()_.
    * 0.2.0: _verUsoSistema()_.
    * 0.3.0: _verNumeroNegocios()_.
    * 0.4.0: _analisisResenas()_.
* _GestorEstadisticas_:
    * 0.1.0: _verUsuariosSatisfechos()_.
    * 0.2.0: _verUsoSistema()_.
    * 0.3.0: _verNumeroNegocios()_.
    * 0.4.0: _analisisResenas()_.
* _GestorEstadisticas_:
    * 0.1.0: atributos, _getters_ y _setters_.
    * 0.2.0: _verUsuariosSatisfechos()_.
    * 0.3.0: _verUsoSistema()_.
    * 0.4.0: _verNumeroNegocios()_.
    * 0.5.0: _analisisResenas()_.
* _Agente_:
    * 0.1.0: toda la funcionalidad.

***

# Pruebas
Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **14/12/2022**.

Se han creado las siguientes clases, cada una con tantos métodos de prueba como métodos tenga la clase:

* *InterfazEstadisticasTest*, prueba la clase InterfazEstadisticas.
* *GestorEstadisticasTest*, prueba la clase GestorEstadisticas.
* *EstadisticaTest*, prueba la clase Estadistica.
* *AgenteTest*, prueba la clase Agente.

El resultado se puede observar en el issue [#49](https://github.com/kik548/ISO2-2022-C05/issues/49).