---
title: Administración de Redes y Servidores
author: Christian Velasco Pérez
---

# **Resumen: Diseño Tecnológico de Sistemas de Información**

*Autor:* Christian Velasco Pérez <img src="../../assets/skpz.jpg" alt="Skopez" align="right" style="width:15%; margin-left:4%;margin-bottom:2%">
\
El siguiente contenido corresponde a un **apoyo** educativo para cualquier interesado y por eso puede contener fallos. El documento está orientado al curso de *Diseño Tecnológico de Sistemas de Información* del Grado en Ingeniería Informática de la Universidad de La Rioja y se considera completa responsabilidad del lector lo que haga con la información de este documento.
\
La distribución del documento queda reservada al permiso explícito de su autor. Si necesitase información de contacto puede [enviar un correo](mailto:velskopezz@gmail.com).

# TEMA 2: Introducción a POA

> AVISO: El siguiente resumen está sin completar.

## Objetivos de la Programación Orientada a Aspectos

El mayor ejemplo es el tratamiento de errores. Al hacer código en Java muchas veces ocurre lo siguiente:

```java
try (ServerSocket server = new ServerSocket(PORT)) {
    while (true) {
        try {
            client = server.accept();
            pool.submit(() -> {
                logger.info("INFO: Connected to " + Extension.toString(client));
                /* . . . */
            });
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                if (client != null) {
                    client.close()
                }
            } catch (IOException e) {
                e.printStackTrace()
            }
        }
    }
} catch (IOException e) {
    e.printStackTrace
}
```

Nótese que la sección de código dedicada al control queda completamente (control de errores y *logging*) mezclada con la lógica.

El objetivo de los aspectos es separar adecuadamente el interés base (*core concern*) de las preocupaciones transversales (*cross-cutting concerns*).

## Conceptos de la POA

- ***Core concern***

    Es las sección del código dedicada al **interés base**, también llamado componentes.

- ***Cross-cutting concerns***

    Es la sección del código, referida a los **intereses secundarios**, muchas veces requisitos no funcionales y que se acabarán tratando en aspectos.

- ***Weaver***

    El *weaver* o tejedor es el encargado de combinar el *core concern* con los *cross-cutting concerns*.

    - ***compile-time weavers***

        Los tejedores estáticos utilizan otro paso en el proceso de la construcción de la aplicación.

    - ***run-time weavers***

        Los tejedores dinámicos realizan el entrelazado en tiempo de ejecución.

    > e.g.: Téngase un *pointcut* `A` con *advice* `after` y un componente `B`.
    >
    > El *weaver* tejerá el código tal que
    > ```java
    > { /* B */ }
    > { /* A */ } // después de B porque el advice es after
    > ```

    > Si en lenguaje ensamblador se utiliza un *assembler* (ensamblador) y en lenguaje compilado se utiliza un *compiler* (compilador), en orientación a aspectos se usa un *weaver* (tejedor).

- ***Advice***

    Es la sección de código *cross-cutting concern* que se ejecuta en cualquiera de los momentos indicados por los siguientes **tipos**:

    - *before*: se ejecuta antes del componente
    - *around*: se ejecuta en lugar del componente, lo sustituye
    - *after*: se ejecuta después del componente


- ***Joinpoint***

    Es cualquiera de las partes del código que pueden ser utilizadas para ejecutarse un *advice*.

- ***Pointcut***

    Es uno o una colección de *joinpoints* que **se utilizan**.

    > Puede referirse a un único *pointcut* que agrupe múltiples *joinpoints* a la vez.
    >
    > > e.g.:
    > > ```aspectj
    > > pointcut every() : call(* *(..));
    > > ```
    > >
    > > Capturaría **todas las llamadas a función**. Capturaría tantas que, de hecho, llegaría a generar `StackOverflowError` dado que captura la llamada de los métodos utilizados en los *advices* del propio *pointcut*.

- ***Aspect***

    Es la unidad de programación que permite:
    - Especificar *pointcuts*
    - Especificar *advices*

- ***Static crosscutting***

    Añade estructura a la aplicación.

    > e.g.: Puede hacer que una clase guarde un atributo nuevo o que implemente una interfaz que no implementa (e.g.: `Serializable`).

- ***Dynamic crosscutting***

    Es el más utilizado. Modifica o añade comportamiento a la aplicación.

## AspectJ

Es una extensión de Java para soportar programación orientada a aspectos.

Para utilizar AspectJ se puede:
- Mediante anotaciones, a partir de Java 5 y AspectJ 5
- Mediante sintaxis adicional, para cualquier versión y utilizado en clase

> Pasos para crear un aspecto:
>
> 1. Identificar los ***joinpoints***.
>
> 2. Agrupar dichos *joinpoints* en uno o varios ***pointcuts***.
>
> 3. Implementar los ***advices***.
>
> 4. Encapsular lo anterior en un ***aspect***.

### Elementos de AspectJ

Elemento | Descripción
--: | :--
***joinpoints*** | Destaca `thisJoinPoint` al momento de programar.
**`pointcut`** | Utiliza **patrones de tipo** y **patrones de descriptores** para identificar los *joinpoints* que deben ser afectados.
***advices*** | Se indican mediante el tipo de aviso y respecto a un `pointcut`. Almacenan el comportamiento.
**`aspect`** | Lejos de definiciones abstractas, es el archivo donde almacenar los `pointcut`s y *advices*. Pueden ser abstractos, normalmente cuando tengan algún `abstract pointcut`.

### **`pointcut`**

Se crean por medio de la *keyword* `pointcut` junto con el **patrón de descriptor**.

> ```aspectj
> <acces_type> [abstract] pointcut <pointcut_name>([<parameters>]): <pattern>
> ```
> > e.g.
> > ```aspectj
> > protected pointcut factorial_pointcut(int i): call(public int *.factorial(int)) && args(i);
> > ```

Se aplican **operadores lógicos**.

Se aplican comodines:
- `*`: Cualquier tipo de clase, paquete, encapsulación, tipo, interfaz...
- `..`: Cero o varios referido a parámetros o cualquier subpaquete referido a paquetes.
- `+`: Todos los descendientes o implementaciones de una clase o interfaz.

Se distinguen **tipos de descriptores**:
- ***kinded pointcuts***
    \
    Seleccionan *joinpoints*. Destacan: `call`, `execution`, `set`, `get`, `initialization`, `preinitialization`.
- ***non-kinded pointcuts***
    \
    Seleccionan *joinpoints* en base a conocimiento respecto a dichos puntos. Destacan: `within`, `withincode`, `this`, `target`, `args`.
    > Para almacenar los argumentos de un *joinpoint* desde un `pointcut` es **necesario** utilizar `args`.

Además, existe el objeto **`thisJoinPoint`** que permite obtener información específica sobre el contexto del *joinpoint* actual.
- `Object getThis()` proporciona el objeto en ejecución.
- `Object getTarget()` proporciona el objeto de destino.
- `Object[] getArgs()` proporciona los argumentos del *joinpoint*.
- `Signature getSignature()` proporciona un objeto `Signature` con la signatura del *joinpoint*. Esta clase tiene getters como `getName()` o `getModifiers()` entre otros.

### *advices*

Se construyen tal que:

> ```aspectj
> <advice_type> <data_type> <advice_name>([parameters]): <pointcut> {
>     <body>
> }
> ```
> Sólo existe tipo de retorno si es de tipo `around`.
>
> > e.g.:
> > ```aspectj
> > before: factorial_pointcut {
> >     logger.info("Se ha utilizado factorial");
> > }
> > ```

Pueden ser de distintos tipos:
- **`before`**
    \
    Ocurre antes del *joinpoint*. Si se produce una excepción en el *advice*, no se ejecuta el *joinpoint*.

- **`after`**
    \
    Se distinguen varios tipos, todos ellos dependiendo de las condiciones de excepciones.
    - **`after`**: se ejecuta en un bloque `finally`, ocurre siempre sin importar las excepciones del *joinpoint*.
    - **`after returning`**: sólo se ejecuta si el *joinpoint* no generó excepciones (`try`).
    - **`after throwing`**: sólo se ejecuta si el *joinpoint* finaliza con una excepción (`catch`).

- **`around`**
    \
    Permiten alterar la ejecución original del *joinpoint*. Se puede usar el método **`proceed`** para continuar la ejecución original del *joinpoint*.

### Prioridad entre aspectos

Para declarar prioridad entre aspectos se utiliza `declare precedence`.
> e.g.: Prioridad entre aspectos
> ```aspectj
> public aspect AspectC {
>   declare precedence: AspectA, AspectB;
> }
> ```

La ubicación dependerá del orden del *advice*:
- `before`: los más prioritarios ocurrirán antes que los menos prioritarios.
- `after`: los más prioritarios ocurrirán después de los menos prioritarios.
- `around`: los más prioirtarios encapsularán a los menos prioritarios.

### Aspectos privilegiados

Se desaconseja puesto que rompen la encapsulación. Un aspecto `privileged` puede acceder a un miembro ya sea `public` o `private` de una clase.

# TEMA 3: Introducción a Interacción Persona-Ordenador

La **IPO** es una disciplina desde los años 80 encargada de estudiar la facilidad de las herramientas de interfaz de usuario.

- Usabilidad: Mide cuántos usuarios pueden conseguir unos objetivos con **efectividad**.
- Accesibilidad: mide cuántos usuarios pueden utilizar el sistema por necesidades de **adaptación**.

## Aspectos humanos

Considérense tres tipos de memoria:
- Sensorial
- De trabajo
- Largo plazo

Considérese también que una persona sólo puede almacenar en memoria de 5 a 9 elementos sin mnemotecnias u otras técnicas.

Considérese también que los usuarios tienen un modelo mental conformado por sus experiencias únicas vitales.

### Condiciones

Considérese que la cantidad de personas con discapacidad es mucho mayor de la que se habitúa a considerar:
- Discapacidades y condciones leves pasan desapercibidas.
- Discapacidades severas.
- Las condiciones de la edad y desconexión tecnológica.

Considérense 3 tipos de condiciones:
- **Visuales**
    > e.g.: bajo control de las interfaces (no saber controlar el ratón), baja precisión (pantallas pequeñas), situaciones especiales (conducir)...
- **Motrices**
- Auditivas
- Cognoscitivas

## Paradigmas de interacción

Se distinguen 4 tipos:
- **Ordenador de sobremesa**
    \
    Utiliza una *graphic user interface* (GUI) para comunicarse con la máquina.
    > e.g.: Sistema operativo Windows.
- **Realidad virtual**
    \
    Se utiliza un dispositivo que **transforma la realidad** del usuario en un espacio virtual.
    > e.g.: Sistema operativo Meta Horizon OS (Meta Quest), salvo cuando se usa en realidad mixta.
- **Computación ubicua**
    \
    Consiste en utilizar **múltiples interfaces**.
    > e.g.: Casas moderna: luces controladas por Amazon Echo o Google Home, nevera con IoT, televisor con mando de infrarrojos... o granjas de bots.
- **Realidad aumentada**
    \
    Se utiliza un dispositivo que **añade objetos virtuales a la realidad**.
    > e.g: Pokémon Go, cuando se utiliza la cámara.

## Estilos de interacción

Agrupa las diferentes formas de comunicarse con el ordenador.

- **Línea de comandos**
    > e.g.: CMD, Bash...
- **Menús y formularios**: no requieren ratón
    > e.g.: BIOS...
- **Interacción assitida**: uso de agentes (asistentes y *wizards*)
    > e.g.: Asistentes de IA, Clippy de Word...
- **Manipulación directa**: ligado a WIMP (*Windows Icons Menus Pointers*).
    > e.g.: Explorer de Windows, GNOME...

## Prototipado

Sirven para acer prototipos de interfaces gráficas. Se incluyen desde prototipos hechos en *software* complejo como los hechos a papel.

## Usabilidad: estándares, guías y principios

Hay múltiples estándares desarrollados por organizaciones y empresas: ISO, ANSI, IEEE, W3C, CUA (de IBM), Windows User Experience Interaction Guidelines (de Microsoft), Apple iOS Human Interface Guidelines (de Apple)...

### Las 10 heurísticas de Nielsen

1. El **estado** siempre debe ser visible
2. Se utiliza el **lenguaje del usuario**
3. El **usuaro tiene control** y libertad
4. Se cuida la **consistencia** y se siguen estándares
5. Mejor **prevenir** que corregir
6. **Reconocer** es mejor que memorizar
7. Existe **flexibilidad y eficiencia** de uso
8. El **diseño es minimalista** y estético
9. Se **ayuda al usuario** a reconocer, diagnosticar y recuperar errores
10. Existe **ayuda y documentación**

# TEMA 4: Introducción a UML

Es una familia de lenguajes utilizados para:
- especificar
- visualizar
- construir
- documentar

Son un total de **14 diagramas**, de los cuales 7 son de estructura y otros 7 son de comportamiento.

## Diagrama de Casos de Uso

Es un **diagrama de comportamiento**. Suele ser utilizado en fases de **captura de requisitos** y describen de forma atemporal las **necesidades del sistema sin incurrir en cómo**.

Utiliza los siguientes elementos:
- **Actor**: idealización de una persona o sistema que interactúa con el sistema.
- **Caso de Uso**: unidad coherente de funcionalidad visible del sistema.
- **Relaciones**

### Actores

Suelen ser humanos aunque pueden ser no humanos y suelen ser quienes inician la interacción.

Suele representarse con un *stickman*.

### Casos de Uso

Es algo que debe hacer el sistema. Se despreocupa de la forma de hacerlo. Su nombre debe ser breve y expresar una acción.

> Nota del autor:
>
> Si estás leyendo esto a tiempo, en una única diapositiva escondida en todo el tema se menciona que **no basta con el diagrama** de casos de uso sino que hay que hacer la especificación de casos de uso. En el caso de que *no* hayas cursado Ingeniería del Software, tal vez no hayas incidido en el detalle de que esta es una tarea que, lejos de suponer el mismo esfuerzo que el diagrama, se trata de repasar cada caso de uso escribiendo, por un lado información irrelevante que cualquier persona formada daba por supuesta y, por otro lado, la información que describe cualquier diagrama de actividad en lenguaje natural.
>
> Con todo, cuando estés haciendo el trabajo de la asignatura, **evita **perder** tiempo en el diagrama** de casos de uso y aprovéchalo para decirle a un agente de IA que saque toda la especificación de casos de uso. Hacerlo mal penaliza mucho menos que hacerlo tal y como se hace en las empresas, es decir, especificando únicamente los casos de uso complejos.

### Relaciones

Se distinguen tipos:
- **Comunicación**: Un actor incia un caso de uso
- **Especialización**: Un actor es la especialización (herencia) de otro
- **Generalización**: Un caso de uso tiene una generalización (herencia) en forma de caso de uso
- **Inclusión**: Un caso de uso inlcuye a otro cuando la ejecución del primero lleva inevitablemente al segundo. Se marca con una etiqueta "«include»".
- **Extensión**: Un caso de uso extiende a otro cuando cuando el primero añade funcionalidad opcional al segundo. Se marca con al etiqueta "«extend»".

#### Información adicional
- Si dos actores tienen una relación de comunicación con un mismo caso de uso, ello significa que **ambos actores son necesarios para realizar el caso de uso**. Si se pretendiese que ambos pudieran hacer el caso de uso individualmente, lo correcto sería tratar cada actor como una **especialización de un nuevo actor** que incluya el caso de uso compartido.

- La diferencia entre la generalización y extensión de los casos de uso es que la generalización proporciona **funcionamiento distinto** mientras que la extensión proporciona **funcionamiento adicional** para el caso de uso que afectan.

- Los casos de uso son independientes de la interfaz de presentación y de la temporalidad. Si un caso de uso puede llevar a otro por petición de la presentación, se trata del segundo caso de uso con un origen distinto, no de una relación de extensión.
\
Dicho de otra forma, si se necesita de un caso de uso anterior para llegar a otro, en cuyo caso,el primer caso de uso no es, en realidad, un caso de uso.

- Las relaciones de inclusión y extensión se escriben en **línea dirigida discontínua**.

- Las relaciones de inclusión se escriben en dirección a al caso de uso que incluyen (A implica B; actor - A → B).

- Las relaciones de extensión se escriben en dirección al caso de uso que extienden (A extiende B; actor - B ← A).

