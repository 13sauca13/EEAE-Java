# EEAE-Java
## 1. Introducción y contexto

James Gosling y su equipo empezaron el proyecto en Sun Microsystems en 1991, con el nombre de *Oak*. Java se publicó en 1995 con el lema *Write once, run anywhere* (escribe una vez, ejecuta en cualquier sitio). Oracle compró Sun en 2010 y desde entonces dirige su desarrollo junto a la comunidad de OpenJDK.
Al principio Java permitía programar *applets* (pequeños programas que podían ser incrustados en las páginas web), pero con el tiempo se fue reconvirtiendo y posicionando más del lado del server.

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


Java no se compila directamente a código del procesador:

1. Escribes el código fuente en un archivo `.java`.
2. El compilador `javac` lo convierte en **bytecode** (archivo `.class`).
3. La **JVM** de cada sistema ejecuta ese bytecode, y compila a código nativo las partes más usadas mientras el programa corre (compilación JIT).

Por eso el mismo `.class` funciona en Windows, Linux o macOS.

- **JVM:** ejecuta el bytecode.
- **JRE:** JVM y bibliotecas para ejecutar.
- **JDK:** todo lo anterior y las herramientas para programar.

### Características y usos

Es de **tipado estático** (cada variable tiene un tipo fijo), orientado a objetos, multiplataforma, gestiona la memoria automáticamente con el **recolector de basura** y admite concurrencia. Se usa sobre todo en aplicaciones de servidor y empresariales (por ejemplo, con Spring), en Android (hoy convive con Kotlin), en grandes volúmenes de datos y en aplicaciones de escritorio.

### Versiones

Hay una versión nueva cada seis meses. Algunas son **LTS** (soporte a largo plazo): 8, 11, 17, 21 y 25. Para aprender conviene usar la última LTS.

## 2. Entorno de trabajo

### Instalación

Instala un JDK (Oracle JDK, Temurin, Corretto...) y compruébalo en una terminal:

```bash
java -version
javac -version
```

### Editor o IDE

Un **editor** (como Visual Studio Code con extensiones de Java) es ligero. Un **IDE** integra editor, compilador, depurador y gestión de proyectos. El curso utiliza **IntelliJ IDEA**: creas un proyecto, eliges el JDK, añades una clase y la ejecutas con el botón verde.

### Documentación

La referencia principal es la documentación oficial de Oracle, y en especial la **API de Java SE**, donde se describe cada clase y cada método. El portal dev.java ofrece tutoriales.
