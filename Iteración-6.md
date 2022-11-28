# Requisitos

Realizado y entregado por _Enrique Javier Villar Cea_ y _Javier Rodríguez Castellano_ el **21/11/2022**.

El caso de uso de mostrar estadísticas del sistema incluye los requisitos funcionales:

* Mostar número negocio.
* Numero de peregrinos que usan y han usado el sistema.
* Mostar número de peregrinos satisfechos.
* Analizar reseñas


Estas acciones serán realizadas por el actor _Administrador_.

El resultado se puede observar en el issue [#12].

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


# Diseño

***

# Implementación

***

# Pruebas