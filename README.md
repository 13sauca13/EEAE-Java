# EEAE-Java
## 1. Introducción y contexto

James Gosling y su equipo empezaron el proyecto en Sun Microsystems en 1991, con el nombre de *Oak*. Java se publicó en 1995 con el lema *Write once, run anywhere* (escribe una vez, ejecuta en cualquier sitio). Oracle compró Sun en 2010 y desde entonces dirige su desarrollo junto a la comunidad de OpenJDK.

### La máquina virtual (JVM)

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

## 2. Entorno de trabajo (0:42)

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
