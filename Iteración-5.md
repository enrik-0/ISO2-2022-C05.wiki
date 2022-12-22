# Requisitos

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **16/11/2022**.

El caso de uso de autenticar incluye un requisito funcional:

* Autenticar.

Incluye también un requisito no funcional:

* Autenticación de doble factor.

Estas acciones serán realizadas por el actor _Persona_ y tendrán tanto al cliente como al servidor implicados.

El resultado se puede observar en el issue [#11](https://github.com/kik548/ISO2-2022-C05/issues/11).

![image](https://user-images.githubusercontent.com/71361287/202170820-86600210-73f5-49ec-9c7c-454211853d6d.png)

***

# Análisis


Realizado y entregado por _Javier Rodríguez Castellano_ y _Enrique Javier Villar Cea_ el **23/11/2022**.

El caso de uso de autenticar se traduce en las siguientes clases de análisis:

* **Frontera**:
    * _IU\_Login_. Representa la interfaz para el actor.
* **Control**:
    * _ClienteGestorLogin_. Representa la funcionalidad de autenticar al usuario. Comprende la parte que se ejecutará en el cliente, y se relacionará con la parte de persistencia a través de _ServidorGestorLogin_.
    * _ServidorGestorLogin_. Representa la funcionalidad de autenticarse en la parte del servidor, que accederá a la persistencia y se comunicará con _ClienteGestorLogin_.
* **Entidades**:
    * _Peregrino_. Contendrá el estado y las acciones relativos a los peregrinos.
    * _Negocio_. Contendrá el estado y las acciones relativos a los negocios.
    * _Administrador_. Contendrá el estado y las acciones relativos a los administradores.

El resultado se puede observar en el issue [#18](https://github.com/kik548/ISO2-2022-C05/issues/18).

![image](https://user-images.githubusercontent.com/92325257/203542151-5ad1b726-0ba5-4417-acac-2fb3ca84c885.png)

# Diseño

Realizado y entregado por _Aitor Millán Trujillo_ e _Israel Mateos Aparicio Ruiz Santa Quiteria_ el **29/11/2022**.

El caso de uso "autenticar" se traduce en estas clases de diseño:

* _InterfazLogin_. Modela la clase de análisis _IU_Login_.
* _GestorLogin_. Modela las clases de análisis _ClienteGestorLogin_ y _ServidorGestorLogin_.
* _Persona_. Modela las clases de análisis _Peregrino_, _Negocio_ y _Administrador_.
* _Agente_. Representa el acceso centralizado a la BBDD mediante el patrón _Singleton_.

El resultado se puede observar en el issue [#24](https://github.com/kik548/ISO2-2022-C05/issues/24).

![image](https://user-images.githubusercontent.com/91531456/204784139-21458b9a-e6da-4004-8b83-8006318095bd.png)

***

# Implementación

Realizado y entregado por ***Ángel Luis Rodríguez Martín-Palomino*** y ***Ana Toledano Franco*** el 09/12/2022.

Las distintas clases implementadas y su versionado según las funcionalidades de las mismas que se han ido añadiendo son las siguientes:

* *_InterfazLogin_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *_GestorLogin_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *_Persona_*:
   * 0.1.0: Funcionalidad.
   * 0.2.0: Referencias.

* *Agente*:
   * No hay modificaciones.

El resultado se puede observar en el issue [#35](https://github.com/kik548/ISO2-2022-C05/issues/35).

# Pruebas
Realizado y entregado por _Enrique Javier Villar Cea_ y _Javier Rodriguez Castellano_ el **11/12/2022**.

Clases realizadas para las pruebas:

* _AgenteTest_ prueba la clase _Agente_.
* _InterfazLoginTest__ prueba la clase _InterfazLogin_.
* _PersonaTest__ prueba la clase _Persona_.
* _GestorLoginTest_ prueba la clase _GestorLogin_.
