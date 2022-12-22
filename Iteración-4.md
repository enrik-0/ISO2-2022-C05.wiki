# Requisitos

Realizado y entregado por Enrique Javier Villar Cea y Javier Rodríguez Castellano el 15/11/2022.

El caso de uso Gestionar comentarios del actor NEGOCIO incluye varios requisitos funcionales, como 

* Leer comentarios
* Responder comentarios

El caso de uso Gestionar comentarios del actor PEREGRINO incluye un requisito funcional: 


* Añadir comentarios a negocios

El resultado se puede observar en el issue [#10](https://github.com/kik548/ISO2-2022-C05/issues/10).

![](https://user-images.githubusercontent.com/92325257/201968200-ec591535-9d1c-44b1-bb7a-c99bc97e07a7.png)

![](https://user-images.githubusercontent.com/92325257/201968267-62ad1c5d-e780-416c-90e2-df7a35f9aafe.png)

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

![image](https://user-images.githubusercontent.com/114426390/208988592-9f0e913c-1a5b-40fa-8950-d61c45115476.png)


# Diseño

Realizado y entregado por *Enrique Javier Villar Cea* y *Javier Rodriguez Castellano* el **26/11/2022**.

El caso de uso gestionar comentario se traduce en las siguientes clases de diseño organizadas en las capas de Presentación, Dominio y Persistencia:
* **Cliente-Presentación**:
   * *IU_ComentariosPeregrino* con los métodos: verComentario, leerComentario y responderComentario. 
   * *IU_ComentariosNegocio* con los métodos: verComentario y leerComentario. 

Ambos se relacionan con la clase gestorComentarios de la capa de Dominio-Servidor.

* **Servidor-Dominio**:
   * *GestorComentarios* con los métodos añadirComentario, leerComentario y responderComentario. Se relaciona con la clase Comentario de esta misma capa.
   * *Comentario* con los atributos fecha, horaEdicion, emisor, receptor, valoracion, cuerpo y recursos, y los metodos getter y setter de cada uno además de los métodos:  añadirComentario, leerComentario y el constructor responderComentario. Se relaciona con el Agente de la capa Servidor-Persistencia.
* **Servidor-Persistencia**:
   * *Agente*, éste es común para todos los diseños del proyecto y contiene los atributos y métodos propios de un agente.

El resultado puede observarse en el [#20](https://github.com/kik548/ISO2-2022-C05/issues/20).

![](https://user-images.githubusercontent.com/66902553/204087128-a6f47f5d-1ab9-45cd-97e7-729fbc81d72f.png)

# Implementación

Realizado y entregado por ***Ángel Luis Rodríguez Martín-Palomino*** y ***Ana Toledano Franco*** el 06/12/2022.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

* *_IU_ComentariosPeregrino_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *_IU_ComentariosNegocio_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *_GestorComentarios_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *_Comentario_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *Agente*:
   * No hay modificaciones.

El resultado se puede observar en el issue [#31](https://github.com/kik548/ISO2-2022-C05/issues/31).

# Pruebas


Realizado y entregado por _Enrique Javier Villar Cea_ y _Javier Rodriguez Castellano_ el **8/12/2022**.

Se han creando las siguientes clases, cada una con un método que prueba el mismo de su clase correspondiente:

* _AgenteTest_ prueba la clase _Agente_.
* _IU_ComentariosPeregrinoTest_ prueba la clase _IU_ComentariosPeregrino_.
* _IU_ComentariosNegocioTest_ prueba la clase _IU_ComentariosNegocio_.
* _ComentarioTest_ prueba la clase _Comentario_.
* _GestorComentariosTest_ prueba la clase _GestorComentarios_.

# Incidencias