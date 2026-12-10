# EEAE-Java
## 1. Introducción y contexto

James Gosling y su equipo empezaron el proyecto en Sun Microsystems en 1991, con el nombre de *Oak*. 

Java se publicó en 1995 con el lema *Write once, run anywhere* (escribe una vez, ejecuta en cualquier sitio).

Oracle compró Sun en 2010 y desde entonces dirige su desarrollo junto a la comunidad de OpenJDK.

Al principio Java permitía programar *applets* (pequeños programas que podían ser incrustados en las páginas web), pero con el tiempo se fue reconvirtiendo y posicionando más del lado del server.

### Características y usos

Es un lenguaje de tipado estático, lo que significa que cada variable tiene un tipo definido y el compilador comprueba que las operaciones realizadas sobre ella sean correctas antes de ejecutar el programa. También es un lenguaje orientado a objetos, donde los programas se organizan mediante clases y objetos.

Es multiplataforma, ya que el mismo programa compilado puede ejecutarse en distintos sistemas operativos gracias a la Máquina Virtual de Java (JVM) que veremos en el siguiente punto. Además, gestiona automáticamente la memoria mediante un recolector de basura (Garbage Collector), que libera los objetos que ya no se utilizan y reduce la posibilidad de errores relacionados con la gestión manual de memoria.

Actualmente Java se utiliza principalmente en:
- Aplicaciones de servidor y empresariales.
- Servicios web y APIs REST.
- Desarrollo de microservicios mediante frameworks como Spring Boot.
- Aplicaciones Android, donde comparte protagonismo con Kotlin.
- Sistemas de procesamiento de grandes volúmenes de datos.
- Aplicaciones de escritorio y herramientas multiplataforma.

### El ecosistema Java
Cuando se habla de Java en realidad estamos hablando de varias tecnologías diferentes pero relacionadas:

#### JVM (Java Virtual Machine)
La JVM es la máquina virtual que ejecuta los programas Java. Su función es interpretar o compilar el bytecode generado por el compilador y ejecutarlo en el sistema operativo.

Gracias a la JVM, un programa Java puede ejecutarse en distintos sistemas operativos sin necesidad de recompilarlo.

#### JRE (Java Runtime Environment)
El JRE era el entorno necesario para ejecutar aplicaciones Java. Incluía:
- La JVM.
- Las bibliotecas estándar de Java.

A partir de Java 11 Oracle dejó de distribuirlo por separado y actualmente suele instalarse directamente un JDK.
> [!NOTE]
> Para los viejos del lugar:
> 
> Antiguamente (Java 8 y anteriores) había dos instalaciones típicas de Java:
> - JRE (Java Runtime Environment): Solo servía para ejecutar programas Java. No incluía el compilador javac. Era más pequeño.
> - JDK (Java Development Kit): Incluía todo lo del JRE. Además incluía herramientas de desarrollo. Permitía programar y compilar.
> 
> Por ejemplo, en los equipos: El desarrollador → JDK. / El usuario final → JRE.
> 
> A partir de Java 9 Oracle empezó una reorganización importante del ecosistema Java. Con Java 9 apareció el sistema de módulos (*[Project Jigsaw](https://openjdk.org/projects/jigsaw/)*) y comenzaron a difuminarse las diferencias prácticas entre JDK y JRE.
> 
> A partir de Java 11 Oracle dejó de ofrecer un instalador oficial independiente del JRE. Es decir: Puedes instalar un JDK y ejecutar programas, ya no existe un "Oracle JRE 17" o "Oracle JRE 26" descargable como ocurría en Java 8.
>
> Tradicionalmente Java distinguía entre JRE (para ejecutar programas) y JDK (para desarrollarlos). Actualmente las distribuciones modernas suelen instalar directamente un JDK, que ya incluye todo lo necesario tanto para ejecutar como para desarrollar aplicaciones Java.

#### JDK (Java Development Kit)
El JDK es el conjunto de herramientas necesarias para desarrollar aplicaciones Java. Incluye:
- JVM.
- Bibliotecas estándar.
- Compilador javac.
- Documentación.
- Herramientas de depuración y diagnóstico.

Existen diferentes distribuciones de JDK:
- OpenJDK: Es la implementación oficial de código abierto de Java. (E incluso hay distribuciones basadas en ella: Eclipse Temerium, Amazon Coretto, Azul Zulu...)
- Oracle JDK: Es la distribución proporcionada directamente por Oracle.

**Si quieres programar en Java, necesitas un JDK.**

---

Java no se compila directamente a código del procesador:

1. Escribes el código fuente en un archivo `.java`.
2. El compilador `javac` lo convierte en **bytecode** (archivo `.class`).
3. La **JVM** de cada sistema ejecuta ese bytecode, y compila a código nativo las partes más usadas mientras el programa corre (compilación JIT).

Por eso el mismo `.class` funciona en Windows, Linux o macOS.

>[!TIP]
>- **JVM:** ejecuta el bytecode.
>- **JRE:** JVM y bibliotecas para ejecutar.
>- **JDK:** todo lo anterior y las herramientas para programar.

#### Las plataformas o especifícaciones
Una especificación es un conjunto de normas que define cómo debe funcionar una tecnología. En Java, la especificación describe el lenguaje, las bibliotecas, etc.

Las "tecnologías" de las que hablamos arriba (JVM, JRE, JDK) son una implementación concreta de esa especificación.

**Java SE** es la especificación estándar de Java. Define el lenguaje, la máquina virtual y las bibliotecas básicas. **Java EE** (actualmente Jakarta EE) fue una especificación que ampliaba Java SE con tecnologías orientadas al desarrollo de aplicaciones empresariales y servicios web, incluía Java SE y más cosas. **Java ME** (Micro Edition) era una plataforma diseñada para dispositivos con recursos limitados, alcanzó una gran popularidad en los móviles anteriores a Android e iPhone (Snake III fue programado en JavaME). Actualmente sigue existiendo para ciertos dispositivos especializados, aunque su uso es mucho más reducido que en el pasado (IoT, electrónica especializada...).

>[!TIP]
>Cuando descargamos e instalamos:
>- Eclipse Temurin 25
>- OpenJDK 25
>- Oracle JDK 25
>
> Lo que estoy haciendo es instalar un JDK de Java SE 25

### Versiones

Hay una versión nueva cada seis meses. Algunas son **LTS** (soporte a largo plazo): 8, 11, 17, 21 y 25. Para aprender conviene usar la última LTS.

## 2. Entorno de trabajo

### Instalación del JDK
Para desarrollar aplicaciones Java necesitamos instalar un JDK (Java Development Kit). Existen varias distribuciones compatibles con la especificación de Java SE y aunque procedan de organizaciones distintas, todas permiten desarrollar y ejecutar programas Java de forma prácticamente idéntica.

Para esta asignatura utilizaremos Java 25 LTS.

Instalamos un JDK (Oracle JDK, Temurin, Corretto...) y comprobamos en una terminal:

```bash
java -version
```
Comprobamos también la versión del compilador:
```bash
javac -version
```
Si ambos comandos funcionan, significa que el sistema encuentra tanto la máquina virtual como las herramientas de desarrollo.

Durante la instalación suele añadirse automáticamente Java a la variable de entorno PATH. Gracias a ello podemos ejecutar comandos como java o javac desde cualquier carpeta.

Para verificar dónde está instalado Java podemos utilizar:
```bash
where java
where javac
```

>[!NOTE]
>Podemos usar Java sin un IDE. Para entender la compilación y ejecución vamos a probarlo.
>
>Creamos un archivo llamado HolaMundo.java:
>```java
>public class HolaMundo {
>
>    public static void main(String[] args) {
>        System.out.println("Hola Java");
>    }
>
>}
>```
>Lo compilamos:
>```bash
>javac HolaMundo.java
>```
>Si no hay errores aparecerá un nuevo archivo `HolaMundo.class`, este archivo contiene el bytecode generado por el compilador.
>
>Para ejecutarlo escribimos:
>```bash
>java HolaMundo
>```
>
>1. `HolaMundo.java`   → código fuente
>2. `HolaMundo.class`  → bytecode (creado por el compilador: javac)
>3. `java HolaMundo`   → ejecución en la JVM

### Editor o IDE

Un editor (como Visual Studio Code con extensiones de Java) es ligero. Un **IDE** integra editor, compilador, depurador y gestión de proyectos.

En el curso utilizaremos **IntelliJ IDEA**. Existía versión Ultimate de pago y Community Edition, gratuita, pero ahora es un mismo programa con dos opciones de suscripción una vez instalado; NO vamos a pagar.

El IDE no sustituye al compilador ni a la JVM (como vimos en el ejemplo anterior), simplemente utiliza las herramientas del JDK para compilar y ejecutar nuestros programas de una forma más cómoda.

### Documentación

La referencia principal es la documentación oficial de Java SE, conocida como API Documentation o simplemente Java API. En ella se describe cada paquete, clase, interfaz, atributo y método disponible en la biblioteca estándar de Java.

Al consultar una clase conviene fijarse especialmente en:
- Su descripción general.
- Los constructores disponibles.
- Los métodos públicos.
- Los parámetros que recibe cada método.
- El valor que devuelve.
- Las excepciones que puede lanzar.
- Los ejemplos y notas de uso, cuando existan.

Además de la API, el portal dev.java ofrece tutoriales, guías, novedades del lenguaje y material formativo mantenido por la comunidad de OpenJDK y los responsables del ecosistema Java.

## 3. Primeros pasos

### Hola Mundo

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hola, Java!");
    }
}
```
#### La clase
Todo programa Java está organizado en clases. Una clase agrupa datos y métodos relacionados.

La palabra clave `public` indica que la clase puede utilizarse desde otras partes del programa, mientras que `class` señala que estamos definiendo una nueva clase llamada `HelloWorld`.

Cuando una clase es pública, el archivo debe tener exactamente el mismo nombre que la clase: `HelloWorld.java`

#### El método main
```java
public static void main(String[] args)
```
Es el punto de entrada del programa. 

**Cuando ejecutamos una aplicación Java, la JVM busca este método y comienza su ejecución desde él.**

Por el momento todo programa Java ejecutable necesita un método main.

#### Las palabras clave
Dentro de la declaración de `main` aparecen varios elementos:
```java
public static void main(String[] args)
```
- `public`: permite que la JVM pueda acceder al método o no (es un método público).
- `static`: permite llamar al método sin instanciar la clase.
- `void`: indica que el método no devuelve ningún valor.
- `String[] args`: contiene los argumentos que pueden pasarse al programa desde la línea de comandos.

#### Mostrar información por pantalla
```java
System.out.println("Hola, Java!");
```

La instrucción `System.out.println()` escribe texto en la consola y, al terminar, avanza a la línea siguiente.
>[!IMPORTANT]
>No es necesario memorizar todas las clases, métodos o parámetros disponibles; lo importante es saber localizar la información y entender cómo interpretarla.
>Siempre que necesitemos utilizar una clase, método o funcionalidad nueva, debemos consultar su documentación oficial.
>
>Para mostrar texto por pantalla utilizamos el método `println()`, que pertenece a la clase `PrintStream`. Su documentación oficial puede consultarse en:
>
>[Documentación de PrintStream.println()](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/module-summary.html)

#### Instrucciones y bloques
En Java, la mayoría de instrucciones terminan con un punto y coma:
```java
System.out.println("Hola");
```
Los bloques de código se delimitan mediante llaves:
```java
{
    // código
}
```
Las llaves indican qué instrucciones pertenecen a una clase, método, bucle o estructura de control.

#### Comentarios

Los comentarios son ignorados por el compilador y no forman parte de la ejecución del programa.

Comentario de una línea
```java
// Este comentario ocupa una sola línea
```

Comentario de varias líneas
```java
/*
   Este comentario
   puede ocupar
   varias líneas
*/
```
##### Comentarios de documentación (Javadoc)
```java
/**
 * Calcula el área de un círculo.
 * @param radio radio del círculo
 * @return área calculada
 */
```
 Este tipo de comentario especial se conoce como **Javadoc**. A diferencia de los comentarios normales, no está pensado únicamente para ayudar al programador que lee el código, sino también para generar documentación técnica de forma automática.

La herramienta Javadoc está incluida en el JDK y analiza el código fuente en busca de comentarios con el formato /** ... */. A partir de ellos genera páginas HTML navegables similares a la documentación oficial de la API de Java.

Para generar la documentación de un proyecto desde la línea de comandos podemos utilizar:
```bash
javadoc MiClase.java
```
Tras ejecutarlo, se crea un conjunto de páginas web que describen las clases, métodos, constructores y atributos documentados.

Los elementos más habituales en un comentario Javadoc son:
Etiqueta | Descripción
--- | ---
@param | Describe un parámetro del método.
@return	| Describe el valor devuelto.
@throws	| Indica las excepciones que puede lanzar.
@author	| Autor del código.
@version	| Versión del componente.
@see	| Referencia a otra clase o método relacionado.

## 4. Variables y tipos de datos

Una **variable** es un espacio con nombre que guarda un valor **de un tipo concreto**.

```java
String name = "Antonio";
name = "Profe";        // se puede cambiar el valor
name = 37;             // error: no se puede cambiar el tipo

// Desde Java 10 es posible utilizar la palabra clave var para que el compilador deduzca automáticamente el tipo de la variable:
var year = 2025;          // el compilador deduce int

// Si queremos impedir que una variable cambie de valor después de ser inicializada, utilizamos la palabra clave final
final String EMAIL = "antonio@mail.com"; // constante
```

Java es un lenguaje de tipado estático, por lo que **el tipo de una variable queda fijado en el momento de su declaración**.

>[!TIP]
>**Convenciones:**
>- variables y métodos en `camelCase`
>- clases en `PascalCase`
>- constantes en `MAYUSCULAS_CON_GUIONES`.

### Tipos primitivos
Los tipos primitivos almacenan directamente su valor y constituyen los bloques básicos sobre los que se construye el resto del lenguaje.

| Tipo | Tamaño | Uso | Ejemplo |
| --- | --- | --- | --- |
| `byte` | 8 bits | entero pequeño (-128 a 127) | `byte b = 10;` |
| `short` | 16 bits | entero | `short s = 300;` |
| `int` | 32 bits | entero habitual | `int i = 37;` |
| `long` | 64 bits | entero grande | `long l = 5000000000L;` |
| `float` | 32 bits | decimal | `float f = 1.5f;` |
| `double` | 64 bits | decimal habitual | `double d = 1.77;` |
| `char` | 16 bits | un carácter | `char c = 'a';` |
| `boolean` | no definido | verdadero o falso | `boolean ok = true;` |

Algunos tipos requieren sufijos para indicar correctamente el valor
```java
long population = 8_200_000_000L;

float price = 12.5f;
```
También pueden utilizarse guiones bajos para mejorar la legibilidad de números largos.

Para números enteros usaremos normalmente int, para números decimales double y para importes económicos BigDecimal (evitamos errores de redondeo). Estas tres opciones cubren la inmensa mayoría de situaciones habituales.

>[!TIP]
>`String` **no es primitivo**: es una clase incluida en la biblioteca estándar de Java.
>
>Las cadenas van entre comillas dobles y los `char` entre simples.


