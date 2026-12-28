---
title: Administración de Redes y Servidores
author: Christian Velasco Pérez
---

# **Resumen: Diseño Tecnológico de Sistemas de Información**

*Autor:* Christian Velasco Pérez <img src="../../assets/skpz.jpg" alt="Skopez" align="right" style="width:15%; margin-left:4%;margin-bottom:2%">
\
El siguiente contenido corresponde a un **apoyo** educativo para cualquier interesado y por eso puede contener fallos. El documento está orientado al curso de *Administración de Redes y Servidores* del Grado en Ingeniería Informática de la Universidad de La Rioja y se considera completa responsabilidad del lector lo que haga con la información de este documento.
\
La distribución del documento queda reservada al permiso explícito de su autor. Si necesitase información de contacto puede [enviar un correo](mailto:velskopezz@gmail.com).

# TEMA 1: *Hardware* de servidores informáticos

> Se recomienda ver también el contenido del [primer](../../GR/ARyS/Administración_de_Redes_y_Servidores_GR1.md) y [segundo](../../GR/ARyS/Administración_de_Redes_y_Servidores_GR2.md) grupo reducido.

Un **servidor** es un computador que **provee servicios** a **clientes de su red**.

El *hardware* de servidores tiene diferencias respecto con los de un computador personal. El objetivo es:

- Soportar **mayor carga de trabajo**
    \
    Para ello, se proporcionan distintas estrategias para el trabajo paralelo. Destaca una mayor cantidad de memoria RAM y dos CPUs.

- Proporcionar **mayor fiabilidad**
    \
    Para ello, se proporcionan mecanismos de control y tolerancia a errores así como sitemas redundantes (alimentación, disco, memoria...).

Ello hace que tengan inconvenientes en **consumo energético**, **inversión inicial** y **mantenimiento**.

> Como alternativa, se recurre a servicios en la nube a través de Internet.

### Tecnologías de servidor

Permiten incrementar la **fiabilidad y rendimiento**.
- Tecnología **SCSI**
- Sistemas **RAID**
- Fuentes de **alimentación redundante**
- Bastidores **rack** y servidores Blade

### Componentes básicos

- **Bastidor**
- Fuentes de **alimentación** y elementos de **protección**
- **Placa madre**
- **Microprocesador**
- ***Chipset***
- **Memoria**
- **Discos duros**
- **Tarjetas de conexión**
- Sistemas **periféricos**
- Sistemas de **ventilación**

## Microprocesador

Las CPUs de servidores tienen un **diseño interno** que **favorece el movimiento a gran velocidad de enormes cantidades de información**. Para ello, estos procesadores tienen **mayor memoria caché**.

> Los ordenadores personales favorecen los cambios de tareas y cambios de contexto.

### Clasificación de microprocesadores

- **RISC** (*Reduced Instruction Set Computer*)
    \
    Los *CodOps* tienen un formato fijo. Visto en arquitecturas ARM.

- **CISC** (*Complex Instruction Set Computer*)
    \
    Los *CodOps* tienen un formato variable. Visto en arquitecturas x86.

- **EPIC** (*Explicity Parallel Instruction Computer*)
    \
    Los compiladores identifican instrucciones que pueden realizarse de forma paralela. Obsoleto, no triunfó porque su relación entre rendimiento sobre complejidad era inferior respecto a la arquitectura x86.

### Características evolutivas

- **Ejecucion superescalar**
    \
    Tienen **múltiples *pipes*** en el dispositivo para la ejecución paralela.

- **Planificación dinámica**
    \
    El procesador **planifica instrucciones** en paralelo.
    - Predicción de **rama de flujo**
    - Análisis de flujo de datos
    - Ejecución especulativa

- **Arquitectura de doble bus independiente** (DIB)
    \
    Utiliza dos conexiones internas para aumentar el **ancho de banda**.

- ***Hyper-Threading Technology***
    \
    Utiliza el *pipeline* para crear un **procesador virtual** adicional y ejecutar instrucciones de forma paralela. Se calcula un aumento de rendimiento del 25%.

- ***Multicore***
    \
    Incluye **múltiples núcleos** en procesadores para ejecución paralela.

- **Reducción de la tensión**
    \
    El objetivo es **reducir el voltaje del cambio de flanco**. Originalmente se usaban 5V para el franco alto sin duda. Hoy en día se considera 0.7V.
    \
    Reducir la tensión **reduce la potencia y el calor** por lo que permite **mayor capacidad de integración**.

### Especificaciones

- **Tecnología**
- **Frecuencia**
- ***Bandwidth* de datos**
- ***Bandwidth* de direcciones**
- **Registros internos**
- **Arquitectura**
- **Núcleos**
- **Memoria caché**; hasta 3 niveles
- **Multiprocesamiento**; *multithread*, SMP (procesadores idénticos con misma memoria física), NUMA (procesadores que pueden tener memoria conectada a través de un bus)

#### En x86

- ***Hyper-Threading***
    \
    Convierte un procesador físico en dos **procesadores virtuales**.

- ***Multicore***

- **Virtualización**
    \
    En Intel, **IVT** o, en AMD, **AMD-V**.

### Zócalos

Un microprocesador debe tener un *socket* compatible con su placa madre.

Existen tipos de encapsulados (*package*):
- PGA
    - SPGA
    - FC-PGA
- LGA
- SECC

Existen tipos de zócalos (*socket*):
- LIF
- ZIF

### Refrigeración

Para ello se utilizan dos elementos:
- **Radiadores**
    - Radiador pasivo: funciona por convección natural.
    - Radiador activo: tiene ventilación acoplada para controlar la convección.
- **Ventiladores**
    - Ventilación natural: movimiento natural del aire sin intervención.
    - Ventilación forzada: movimiento de aire artificial por disositivos mecánicos.


Para calcular radiadores:

$$R_{total} = \frac{T_{case} - T_{inlet}}{P_{max}} - R_{junction}$$

> $T_{case} \equiv \text{"Temperatura del zócalo"}$
> \
> $T_{inlet} \equiv \text{"Temperatura máxima de entrada de aire al radiador"}$
> \
> $P_{max} \equiv \text{"Potencia máxima disipable"}$
> \
> $R_{junction} \equiv \text{"Resistencia térmica de la pasta térmica"}$

$$P_{power} = C \cdot V^{2} \cdot F$$

> $C \equiv \text{"Capacidad termica"}$
> \
> $V \equiv \text{"Voltaje de trabajo"}$
> \
> $F \equiv \text{"Frecuencia del reloj"}$

### Ejercicios
1. **Disponemos de un microprocesador con un bus de direcciones de 32 bits y una memoria con longitud de palabra 8 bits.**
    - **Calcular el tamaño del bloque máximo de memoria direccionable.**
    - **Compararlo porcentualmente con el tamaño del bloque máximo de memoria direccionable en un procesador con bus de direcciones de 64 bits.**

    Cuando pregunta el tamaño del bloque máximo se refiere a la memoria total direccionable.

    Que el bus de direcciones tenga 32 líneas implica que se envían 32 bits a la vez lo que implica que hay $2^{32}$ combinaciones.

    Que el *word* de memoria sea de 8 *bit*s implica que cada memoria contiene 8 bits.

    Tamaño del bloque máximo de memoria direccionable:
    
    $$2^{32}direcciones \cdot 8\frac{bit}{dirección} \cdot 1\frac{byte}{8 \space bit} \approx 4GB$$

    Comparativa:

    $$\frac{2^{32}byte}{2^{64}byte} \approx 0.00000002328\%$$

2. **Disponemos de un procesador que necesita 26 ciclos de reloj para realizar una operación de movimiento de un dato entre memorias. Su frecuencia de trabajo es 20MHz.**
    - **Calcular el tiempo que tarda en mover 1 dato.**
    - **Compararlo porcentualmente con el tiempo que tardaría en mover el dato si el procesador funcionara a 1GHz.**

    Tiempo por dato:

    $$1\frac{s}{20 \cdot 10^6 \space ciclos} \cdot 26\frac{ciclo}{dato} = 1.3s \cdot 10^{-6} / dato = 1.3 \mu s / dato$$

    Comparativa:

    $$\frac{1.3 \mu s}{1\frac{s}{10^{9}ciclos} \cdot 26\frac{ciclo}{dato}} = 3.38 \cdot 10^{-12} \%$$

    > Probablemente se pensó para que la comparativa porcentual fuese de 1GHz respecto a 20MHz de forma que da 5000%.

3. **Calcular la resistencia térmica del conjunto del radiador a diseñar para permitir el funcionamiento correcto de un procesador en las siguientes condiciones:**
    - **Microprocesador con las siguientes características:**
        - $T_{case} = 73ºC$
        - $T_{inlet} = 38ºC$
        - $P_{max} = 103W$
        - Pasta térmica de silicona 0.01 ºC/W

    $$R_{total} = \frac{T_{case} - T_{inlet}}{P_{max}} - R_{junction}$$

    Entiéndase que $R_{junction} = 0.01\frac{ºC}{W}$

    $$R_{total} = \frac{73ºC - 38ºC}{103W} - 0.01\frac{ºC}{W} = \frac{35ºC}{103W} - 0.01\frac{ºC}{W} \approx (0.34 - 0.01)ºC/W = 0.33ºC/W$$

    Esto implica que la resistencia térmica del conjunto del radiador debe ser de, como máximo, 0.33ºC/W para que el *package* del procesador no supere los 73ºC.

## *Chipset*

Constituye la conexión entre los procesadores con el resto de dispositivos.

Un *chipset* para servidores tiene, respecto a los de PC de sobremesa soporte para:
- **mantenimiento**
- **detección y corrección de errores**
- **memorias con *buffer***
- **múltiples procesadores**
- **slots de expansión PCI** compatibles con SCSI, SATA, SAS y tarjetas de red de alta velocidad

> Además, sus sistemas de audio y vídeo suelen ser muy básicos.

## Sistemas de memoria

Dos tipos de RAM según su arquitectura:
- **DRAM**: Utiliza condensadores, más lenta pero más barata. Usado en chips de memoria RAM.
- **SRAM**: Utiliza biestables, más rápida pero muy costosa. Usado en memoria caché.

Otros tipos de memoria:
- **Memoria virtual**: Referente al *swap*. En disco duro.
- **ROM**: Memoria de sólo lectura. Usado en algunos *firmware* aunque hoy en día se usa *FLASH*.

### Memoria caché

Cuando se lleva un bloque de memoria al procesador también se lleva a la caché. El objetivo es que, al pedir memoria, se encuentre en la caché provocando lo que se llama un acierto de caché.

La caché se distribuye en distintos niveles, normalmente 3. Los niveles más bajos suelen ser más rápidos mientras que los niveles más altos suelen ser compartidos.

- Caché **inclusivo**
    \
    Los datos solicitados permanecen en los niveles de caché anteriores.

- Caché **exclusivo**
    \
    Los datos solicitados se eliminan de los niveles de caché anteriores.

#### Política de ubicación

Decide dónde debe colocarse un bloque que entra en la caché.

- **Directa**
    \
    El bloque de la celda llamada se lleva a la caché.
    > Esto implica que si se llama a dos celdas de memoria de dos bloques distintos de forma alternada habrá un fallo de caché constantemente.

- **Asociativa**
    \
    Se almacena una etiqueta que indica a qué bloque de memoria pertenece la celda llamada pudiendo guardar en caché celdas de distinto bloque.
    > Esto implica que se pierde tiempo en revisar constantemente la etiqueta de la celda.

- **Asociativa por conjuntos**
    \
    Se asocia a cada bloque un conjunto no fijo de caché. Las celdas del mismo conjunto pertenecen al mismo bloque y, al mismo tiempo, permite almacenar múltiples bloques.

#### Política de extracción

Se decide qué bloque hay que traer a memoria caché.

- **Por demanda**
    \
    Se trae al ser referenciado.

- **Con prebúsqueda**
    \
    Se trae el referenciado y algún bloque contíguo más.

#### Política de reemplazo

Determina qué bloque debe abandonar la caché.
- Aleatorio
- FIFO
- LRU
- LFU

#### Política de actualización

Determina cuándo se debe actualizar el dato

Sobre memoria principal:
- **Escritura inmediata**: Se modifica a la vez que la caché.
- **Postescritura**: Se añade un bit adicional de basura. Si el bit de basura está marcado se actualiza la información en memoria.

Sobre memoria caché:
- **Con asignación en escritura**: Primero se copia el bloque en la caché y luego en la CPU.
- **Sin asignación en escritura**: Se envía el bloque a la caché ya la CPU a la vez.

### Memoria persistente

Un disco duro magnético está formado por:
- Múltiples **platos** (2 a 4) que giran a velocidad constante.
- **Cabezal** como conjunto de brazos con movimiento telescópcio.
- **Cabezas** de lectura/escritura. Cada una puede leer dos discos a la vez. Para modificar el disco se utiliza un mecanismo magnético, el contacto rompería el disco.
- Otros elementos.

El funcionamiento consiste en unos **discos de aluminio** que giran a gran velocidad (e.g.: 7200rpm) recubiertos de un **material magnetizable** con **regiones magnéticas** para almacenar información bianria que se leen o modifican por medio de unas **cabezas**. Cada región contiene un **dominio magnético** (dipolo) formado por cientos de granos que generan señales en las cabezas.
\
Para ello se utilizan codificaciónes como FM, MFM, RLL...

#### Características

- **Tiempo de acceso**: Tiempo medio que toma la aguja en situarse en la zona de la información requerida.

    $$T_{medio\ de\ acceso} = T_{medio\ de\ búsqueda} + T_{lectura/escritura} + AL$$

    > $AL \equiv \text{"Latencia media"}$

- **Velocidad de rotación**: Se suele medir en revoluciones por minuto (rmp)

- **Tasa de transferencia**: Velocidad a la que se puede transferir la información a la computadora una vez que la aguja está situada en la pista y cabezal.

- **Caché de disco**: Una memoria de tipo RAM para agilizar la lectura de datos contiguos.

- **Interfaz**: Puede ser IDE/ATA, SCSI, SATA, SAS...

#### Otros datos

- **SAS**
    \
    Es una tecnología más veloz y fiables que SATA. Tiene mayor velocidad y eficiencia aunque menor almacenamiento. Constituye una mejora de SCSI adaptada a SATA.

- **SSD**
    \
    Es una tecnología de memoria persistente sin elementos móviles formado por memorias *FLASH*. Son más veloces que las unidades convencionales aunque mucho más costosas. También se deterioran con el borrado en memoria.

#### Configuraciones RAID

La *Redundant Array of Independent Disks* está diseñado para mejorar la tolerancia a fallos.

Se consideran 8 nieveles de RAID estándar.

- **RAID 0**: *stripping*
    \
    Los datos se distribuyen en múltiples discos para favorecer la **velocidad y almacenamiento**.

- **RAID 1**: *mirroring*
    \
    Los datos se copian en otro disco para favorecer la **seguridad**.

- **RAID 5**: *blocked data with distributed parity*
    \
    Requiere, al menos, 3 unidades de disco. Se realiza *stripping* almacenando una información de paridad en el disco que permite **reconstruir datos perdidos**
    > Capacidad de almacenamiento: $C_{RAID5} = C_{disco\ menor} · (N_{unidades} - 1)$

> Resto de configuraciones:
> - RAID 2
> - RAID 3
> - RAID 4
> - RAID 6
> - RAID 1+0 / RAID 10

- **Sistema JBOD**
    \
    De *Just a Bunch Of Drives*, es similar a RAID 0 concatenando los discos de forma que se permite sumar tamaños de discos diferentes.

## Sistema de vídeo

Muy básico en servidores.

## Adaptadores de red

Se considera:
- **Tarjetas de red** (NIC): Cuello de botella habitual en servidores.
- ***Multihoming***: Conecta hosts de forma paralela por múltiples adaptadores.

Una tarjeta de red es un adaptador que permite conectar un equipo con una red de ordenadores. Tiene asignada una dirección física MAC por el IEEE de la cual sus tres primeros *bytes* identifican al fabricante.

Están conformadas por un procesador que transforma la información entre los buses del sistema y los impulsos de las líneas de la red.

Puede utilizar distintos **medios**:
- Cable conductor
- Espacio radioeléctrico
- Radiación lumínica

Debe transformar señales eléctricas a sistema binario, para eso puede utilizar uno de los siguientes **métodos**:
- NRZ: La tensión mapea directamente el valor. Se mantiene tras la señal de reloj.
- NRZ-I: El cambio de tensión mapea un `1`, mantener la tensión se lee como `0`.
- Manchester: Se mapea de acuerdo con el cambio de tensión ($\Delta V$) entre señales de reloj. Si el cambio de tensión es positivo se mapea un `1`. Si es negativo se considera un `0`.
- Manchester diferencial: Se mapea de acuerdo con el cambio en el cambio de tensión ($\frac{dV}{dt}$ o, más legible, $\Delta(\Delta V)$). Se considera un `1` si se modifica el cambio de tensión entre señales de reloj. Se considera un `0` si el cambio de tensión es el mismo que en el bit anterior.

> El motivo principal para utilizar Manchester es que NRZ no permite visualizar correctamente en una gráfica la señal de reloj puesto que no retorna.

> Una de las principales diferencias a tener en cuenta entre NRZ y Manchester es que **el cambio de flanco en Manchester se hace entre señal de reloj mientras que en NRZ se hace durante la señal de reloj**.

> En los apuntes del profesor se indica en una imagen que el Manchester enseñado es el del estándar 802.3. Ese dato no es cierto, el que se muestra en los apuntes del profesor y en este documento es el Manchester original de G. E. Thomas. El Manchester del estándar 802.3 considera los `1`s de Thomas como `0`s y viceversa.

El estándar predominante en redes de computadores es ***Ethernet***. Está descrito por múltiples estándares en IEEE 802.3 (véase próximamente en detalle).

## Tolerancia a fallos en servidores

Se refiere a la capacidad de seguir funcionando tras producirse un fallo.

Para ello se hace uso de distintas estrategias:
- **Redundancia**: Un módulo pasivo con la capacidad de sustituir a otro en caso de fallo.
- **Replicación**: Se replica la información de un dispositivo en otro para que pueda funcionar a modo de respaldo.
- **Autocorrección**: Trata de detectar y corregir un error.

## Infraestructuras con servidores

Los servidores en *rack* ocupan 19" de ancho. La altura se mide en U de *rack* tal que $1U=1.75"$ (3 agujeros). La profunidad no está normalizada.

Dicho de otra forma, los *racks* son de 19" de ancho, de *n*U de alto y de una profunidad variable.

La ubicación de los equipos en un centro de datos debe seguir un patrón en busca de **sencillez**, **ampliación** y **orden**. A su vez, debe preocuparse de la **ventilación**.

- Ubicación **segura**
- Fácil **acceso**
- Correcta **instalación**
- Evacuación de **calor**
- Estructura resistente al **peso**
- Protección contra **desastres físicos**

## Criterios de selección de servidores

1. Alternativa *Cloud*
2. Forma en caso de alternativa local
    - *Tower*
    - *Rack*
    - *Blade*

    > Véase el [primer](../../GR/ARyS/Administración_de_Redes_y_Servidores_GR1.md) y [segundo](../../GR/ARyS/Administración_de_Redes_y_Servidores_GR2.md) grupo reducido.
3. Posible optimización mediante **virtualización**

> Actualmente, confiar en un servicio *Cloud* es mucho más rentable que tener un centro de datos en casi todos los términos. En la vida real siempre suele elegirse el servicio *Cloud* o un modelo híbrido a excepción de empresas de *big tech*, que son quienes los hospedan, y organizaciones gubernamentales, por sus propias leyes de privacidad.