---
title: Sistemas Distribuidos
author: Christian Velasco Pérez
---
# **Resumen: Diseño Tecnológico de Sistemas de Información**

*Autor:* Christian Velasco Pérez <img src="../../assets/skpz.jpg" alt="Skopez" align="right" style="width:15%; margin-left:4%;margin-bottom:2%">
\
El siguiente contenido corresponde a un **apoyo** educativo para cualquier interesado y por eso puede contener fallos. El documento está orientado al curso de *Sistemas Distribuidos* del Grado en Ingeniería Informática de la Universidad de La Rioja y se considera completa responsabilidad del lector lo que haga con la información de este documento.
\
La distribución del documento queda reservada al permiso explícito de su autor. Si necesitase información de contacto puede [enviar un correo](mailto:velskopezz@gmail.com).

Es posible encontrar información mejor organizada en el documento [*Threads&Streams*](../Threads&Streams.md), en los documentos adicionales.

# TEMA 2: Paradigmas de computación distribuida

Consiste en el funcionamiento de sistemas compatible con el uso simultáneo en diferentes dispositivos.

## Arquitecturas de comunicación

- Arquitectura **cliente/servidor**
    \
    Consiste en un *software* que provee servicios y otro que los consume. Para la comunicación es necesario una componente común que recibe el nombre de ***middleware***.
    - **Servidor**
        \
        Espera de forma pasiva la llegada de clientes y les provee el servicio.
    - **Cliente**
        \
        Inicia la comunicación, invoca servicios y recibe las respuestas.

- Arquitectura **peer-to-peer**
    \
    Todos los participantes tienen las mismas capacidades idénticas de cliente y servidor.

- Computación de altas prestaciones (**HPC**)
    \
    Grupo de ordenadores en una red de alta velocidad que se comportan como un **servidor único**.

## Paradigmas

- Llamada a procedimiento remoto (**RPC**)
    Permite ejecutar una subrutina en un dispositivo remoto.

    > Con respecto a REST, pueden funcionar de forma paralela.
    >
    > Para visualizar la diferencia, REST puede utilizar un mensaje tal que:
    > ```
    > GET /web.com/user/username/{userid} HTTP/1.1
    >
    > ```
    > Mientras que un RPC utiliza únicamente peticiones `POST` con un *endpoint* específico enviando la cabecera con los datos:
    > ```
    > POST /rpc/crearUsuario HTTP/2
    >
    > <-- datos serializados -->
    > ```
    >
    > > Nótese que HTTP es orientado a conexión.

- Sistema de mensajes (**MOM**)
    \
    Existe una familia completa de *Message Oriented Middleware*. Consiste en un sistema *middleware* intermediario que actúa como conmutador entre los procesos que intercambian mensajes.

- **Objetos distribuidos**
    \
    Consiste en distribuir objetos para el uso compartido. Es similar a RPC con orientación a objetos.
    - Paradigma **basado en *broker***
        \
        Un ORB redirige la petición de un objeto registrado. También puede actuar como traductor para proporcionar el objeto en distintos lenguajes.
    - Invocación de **métodos remotos**
        \
        El método de un cliente puede funcionar como interfaz de comunicación con el método de un servidor.
    - **Espacio de objetos**
        \
        Los procesos **depositan objetos** en un espacio y **toman objetos** de su interés en ese mismo espacio.
        > Es una operación bloqueante.
    - **Agentes móviles**
        \
        Son programas en ejecución que se trasladan entre nodos.

- **Servicios de red**
    \
    Es la base de la arquitectura SOA. Algunos ejemplos son **SOAP** o **REST**.

## Arquitectura de microservicios

Es una aplicación en forma de **pequeños servicios** que se comunican con mecanismos ligeros (e.g.: un API de recursos HTTP) en la quecada servicio tiene sus datos. Es una evolución de SOA.

## Contenedores

Empaqueta una aplicación con todas sus dependencias y la ejecuta de forma aislada. Es más ligero que una máquina virtual pues hace uso de un **motor de contenedores** en lugar de un sistema operativo virtualizado.

## *Blockchain*

Es una tecnología en la que la información se almacena en forma de **cadenas de bloques**. Para que la información sea borrada o modificada se requiere la modificación de los bloques posteriores por lo que las decisiones no están centralizadas y se requiere un acuerdo entre las partes.

> e.g.: *Blockchain*
> 
> 1. Un usuario solicita una *transacción*
> 2. Se crea un bloque (#) en representacción de la *transacción*
> 3. Se difunde el bloque (#) a todos los miembros de la red
> 4. Todos los nodos validan el bloque (#) de la *transacción*
> 5. El bloque (#) se añade a la cadena
> 6. La *transacción* queda fijada de forma distribuida y cambiar el dato requeriría modificar la información en todos los nodos

## Cliente/Servidor

El servidor debe **proporcionar un API** que sea utilizada por los clientes.

### Modelos *Fat-Client* y *Thin-Client*

Un modelo *Fat-Client* tiene mayor parte de la aplicación en el cliente. Por contraparte, un modelo *Thin-Client* tiene mayor parte de la aplicación en el servidor.

### Arquitectura de tres niveles

Se basa principalmente en la arquitectura de tres capas. El cliente y el servidor pueden responsabilizarse de hasta 3 capas.

# TEMA 3: *Streams* en Java

Véase [Threads&Streams](../Threads&Streams.md).

Algunos detalles importantes son:
- Un *stream* es un **flujo de *bytes***.
- Todos los *streams* deben cerrarse.
- `InputStream` y `OutputStream` implementan `AutoCloseable`.
- Los `Readers` y `Writers` están hechos para texto.
- El método `readLine(): String` de `DataInputStream` está deprecado y puede generar problemas al leer finales de línea.
- `ObjectInputStream` y `ObjectOutputStream` añaden una cabecera al *stream* impidiendo utilizar correctamente otros filtros sobre el mismo *stream*.
- El retorno del método `readLine(): String` tanto de `DataInputStream` como de `BufferedReader` excluye el salto de línea (`\n`) y el retorno de carro (`\r`).

## [`java.io.File`](https://docs.oracle.com/javase/8/docs/api/java/io/File.html)

**Representa** un archivo mediante su ruta pero no garantiza que el archivo sea un fichero ni que exista ([`exists(): boolean`](https://docs.oracle.com/javase/8/docs/api/java/io/File.html#exists--)).

## Serialización de objetos

Es el proceso de **transformar un objeto en una secuencia de *bytes*** que, por tanto, puede distribuirse por un *stream*.

Para serializar un objeto en Java se requieren 2 condiciones:
- La clase implementa la **interfaz `Serializable`**.
- La clase tiene la **misma `serialVersionUID: long`** en cada proceso.

En una serialización de Java no se serializan los siguientes elementos:
- Atributos con modificador `transient`.
- Atributos con modificador `static`.
- Métodos.

La serialización de objetos en Java almacena la identidad asociada al estado, pero no el estado de forma fija ni el comportamiento. Esto implica puedes obtener un objeto serializado con un estado remoto disntinto del estado local así como puedes obtener un objeto serializado cuyo comportamiento remoto sea distinto que el comportamiento local. En el caso de que falte o sobre información se toma el valor por defecto o se ignora respectivamente.

# TEMA 4: Redes de computadores

Las asignaciones de direcciones IP vienen proporcionadas por el organismo IANA, los protocolos vienen descritos en RFCs promovidos por IETF y ciertos estándares han sido promovidos por W3C.

La red está formada por nodos materializados en forma de computadores.
\
Los computadores tienen asignada una dirección lógica de acuerdo con los protocolos IPv4 e IPv6. Esta dirección tiene 32 o 128 bits respectivamente.

La información en la red se distribuye en forma de capas.
- La Capa de Red (3), con protocolos como IPv4 o IPv6, conecta los dispositivos haciendo opaca la ruta y saltos necesarios al programador.
- La Capa de Transporte (4), con protocolos como TCP o UDP, conecta los dispositivos con una actividad específica. Al conectar dispositivos por medio de una aplicación surge el concepto de ***socket***, una dupla de la dirección de red (IP) con el puerto de transporte (puerto).
- La Capa de Aplicación (5), con protocolos como HTTP o SMTP, proporcionan una interfaz común entre programadores para enviar y recibir la información. Suelen tratar con texto en lugar de *bytes*.

## Direccionamiento IP

Las direcciones IPv4 (32 bits) suelen describirse como un número en base 256, es decir, como cuatro *bytes* u octetos.

IANA reserva ciertas direcciones (e.g.: `192.168.0.0/16`) como direcciones privadas. Estas direcciones funcionan para **redes privadas** de tal forma que sólo se utilizan para comunicar dispositivos que se encuentran dentro de esa red privada.
\
Una red privada suele tener un nodo de **puerta de enlace** o *gateway* que conecta la red privada con la red pública.

Aparte de ello, también existe una **dirección de red**. Es una dirección especial para identificar la red y de ella depende la **máscara de red**.
> e.g.:
>
> Una dirección IP `192.168.1.2` con máscara de subred `255.255.255.0` (`/24` contando los bits a `1` de izquierda a derecha) tiene una dirección de red de `192.168.1.2 & 255.255.255.0`, es decir, `192.168.1.0`.

En un nodo IP hay cierta información relevante:
- Dirección IP: Dirección lógica del *host*.
- *Gateway*: Dirección lógica de *gateway*, normalmente un *router*.
- Máscara de red: Indica los bits de la dirección IP que pertenecen a la dirección de la red, en lugar del *host*.

## NAT

Es un protocolo que intercambia la dirección IP privada del dispositivo de la red privada con la dirección IP pública del *gateway* y viceversa para permitir la comunicación.
> Nótese que las direcciones IP privadas se repiten en cada red privada por lo que no pueden utilizarse para identificar un dispositivo en la red pública.

## Puertos en Internet

Los puertos pertenecen a la Capa de Transporte. Los primeros 1024 puertos están reservados para servicios estándar. Las aplicaciones de usuario deberían utilizar puertos a partir del 5000.

## [`java.net.InetAddress`](https://docs.oracle.com/javase/8/docs/api/java/net/InetAddress.html)

Contiene y obtiene información sobre direcciones IP. Trata las direcciones como un *array* de *bytes* (`byte[]`).