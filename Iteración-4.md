# Requisitos

Realizado y entregado por Enrique Javier Villar Cea y Javier Rodríguez Castellano el 15/11/2022.

El caso de uso Gestionar comentarios del actor NEGOCIO incluye varios requisitos funcionales, como 

* Leer comentarios
* Responder comentarios

El caso de uso Gestionar comentarios del actor PEREGRINO incluye un requisito funcional: 


* Añadir comentarios a negocios

El resultado se puede observar en el issue #10.

# Análisis

Realizado y entregado por *Ángel Luis Rodríguez Martín-Palomino* y *Ana Toledano Franco* el **20/11/2022**.

El caso de uso de gestionar comentarios se traduce en las siguientes clases de análisis:

* **Interfaz**:
  * *IU_ComenPeregrino*: Representa la interfaz de comentarios para el peregrino.
  * *IU_ComenNegocio*: Representa la interfaz de comentarios para el dueño del negocio.

* **Control**:
  * *ClienteAñadirComen*: Representa la funcionalidad de añadir un comentario a un negocio. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorAñadirComen.
  * *ServidorAñadirComen*: Representa la funcionalidad de añadir un comentario a un negocio en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteAñadirComen.
  * *ClienteLeerComen*: Representa la funcionalidad de leer comentarios de un negocio y/o peregrino. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorLeerComen.
  * *ServidorLeerComen*: Representa la funcionalidad de leer comentarios de un negocio y/o peregrino en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteLeerComen.
  * *ClienteResponderComen*: Representa la funcionalidad de responder un comentario de un negocio y/o peregrino. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de ServidorResponderComen.
  * *ServidorResponderComen*: Representa la funcionalidad de responder un comentario de un negocio y/o peregrino en la parte del servidor, que accederá a la persistencia y se comunicará con ClienteResponderComen.
 
* **Entidad**:
  * *Comentario*: Contendrá el estado, información y las acciones relativas a los comentarios.

El resultado se puede observar en el issue [#16](https://github.com/kik548/ISO2-2022-C05/issues/16).

# Diseño

***

# Implementación

***

# Pruebas

***

# Incidencias