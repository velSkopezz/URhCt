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