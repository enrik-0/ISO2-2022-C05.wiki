# Requisitos

Realizado y entregado por _Javier Rodríguez Castellano y Enrique Javier Villar Cea_ el **13/11/2022**.

El caso de uso de gestionar negocio incluye varios requisitos funcionales:
* Añadir información de negocio.
* Editar información de negocio.
* Borrar información de negocio.
* Mostrar información de negocio.

Además incluye un requisito no funcional:
* Los datos deben ser correctos.

Estas acciones son realizas únicamente por el actor negocio y tiene están involucrados tanto el sistema cliente como  servidor. Para ello es necesario que el usuario este autenticado como un negocio.

El resultado puede encontrarse en el issue [#8](https://github.com/kik548/ISO2-2022-C05/issues/8).

![image](https://user-images.githubusercontent.com/92325257/201520218-72e58e38-aaf8-4c1a-bf89-3455d3995b8a.png)

***

# Análisis

Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **17/11/2022**.

El caso de uso de gestionar negocio se traduce en las siguientes clases de análisis:

* **Interfaz**:
  * *IU_Negocio*: Representa la interfaz para el dueño del negocio.

* **Control**:
  * *ClienteMostrarInfo*: Representa la funcionalidad de ver la información de un negocio. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorMostrarInfo.
  * *ServidorMostrarInfo*: Representa la funcionalidad de ver la información de un negocio en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteMostrarInfo.
  * *ClienteAñadirInfo*: Representa la funcionalidad de añadir la información de un negocio. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorAñadirInfo.
  * *ServidorAñadirInfo*: Representa la funcionalidad de añadir la información de un negocio en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteAñadirInfo.
  * *ClienteEditarInfo*: Representa la funcionalidad de editar la información de un negocio. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorEditarInfo.
  * *ServidorEditarInfo*: Representa la funcionalidad de editar la información de un negocio en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteEditarInfo.
  * *ClienteBorrarInfo*: Representa la funcionalidad de borrar la información de un negocio. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorBorrarInfo.
  * *ServidorBorrarInfo*: Representa la funcionalidad de borrar la información de un negocio en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteBorrarInfo.

* **Entidad**:
  * *Negocio*: Contendrá el estado, información y las acciones relativas a los negocios.

El resultado se puede observar en el issue [#14](https://github.com/kik548/ISO2-2022-C05/issues/14).
![image](https://user-images.githubusercontent.com/114426390/208987560-00b67f04-d418-4e2c-a2fe-4ee20d746280.png)


***

# Diseño

Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **23/11/2022**.

El caso de uso gestionar negocio se traduce en las siguientes clases de diseño organizadas en las capas de Presentación, dominio y persistencia:
* **Cliente-Presentación**:
   * *InterfazNegocio* con los métodos añadirInformacion, borrarInformacion, mostrarInformacion y editarInformacion. Se relaciona con la clase gestorNegocio de la capa de Servidor-Dominio.

* **Servidor-Dominio**:
   * *GestorNegocio* con los métodos añadirInformacion, borrarInformacion, mostrarInformacion y editarInformacion. Se relaciona con la clase negocio de esta misma capa.
   * *Negocio* con los atributos nombre, descripcion, horario, abierto y contacto, y los metodos getter y setter de cada uno además de los métodos añadirInformacion, borrarInformacion, mostrarInformacion y editarInformacion. Se relaciona con el Agente de la capa Servidor-Persistencia.
* **Servidor-Persistencia**:
   * *Agente*, éste es común para todos los diseños del proyecto y contiene los atributos y métodos propios de un agente.

El resultado se puede observar en el issue [#17](https://github.com/kik548/ISO2-2022-C05/issues/17).

![image](https://user-images.githubusercontent.com/114733104/208910806-41b0baa8-3a3a-408c-8283-aade160cefd4.png)

***

# Implementación

Realizado y entregado por ***Javier Rodríguez Castellano*** y ***Enrique Javier Villar Cea*** el 02/12/2022.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

InterfazNegocio:
1.0.0:Funcionalidad.
1.1.0: Estilo.

Negocio:
1.0.0:Funcionalidad.
1.1.0: Estilo.

GestorNegocio:
1.0.0:Funcionalidad.
1.1.0: Estilo.

Agente:
1.0.0:Funcionalidad.
1.1.0: Estilo.

***

# Pruebas

Realizado y entregado por _Aitor Millán Trujillo_ y _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **6/12/2022**.

Simplemente se han simulado, creando las siguientes clases, cada una con un método que prueba el mismo de su clase correspondiente (no hacen nada):

* _AgenteTest_ prueba la clase _Agente_.
* _GestorNegocioTest_ prueba la clase _GestorNegocio_.
* _NegocioTest_ prueba la clase _Negocio_.
* _InterfazNegocioTest_ prueba la clase _InterfazNegocio_.