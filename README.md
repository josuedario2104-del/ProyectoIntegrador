
#  Mini-Buscador de Productos en Java

##  Descripción del proyecto

Este proyecto consiste en el desarrollo de un **Mini-Buscador de Productos en Java**, cuyo propósito es implementar y comparar diferentes métodos de búsqueda de información, utilizando estructuras de datos y algoritmos.

El programa permite registrar 10,000 productos de prueba y realizar búsquedas mediante tres métodos diferentes: **Búsqueda Secuencial, Búsqueda Binaria y Tabla Hash con Exploración Lineal**. Además, mide el tiempo de ejecución de cada algoritmo para comparar su rendimiento y muestra las colisiones generadas durante el almacenamiento de los productos en la tabla hash.

Este proyecto fue desarrollado como parte del proyecto integrador de la asignatura de **Estructuras de Datos**.

##  Objetivo

Aplicar los conocimientos adquiridos sobre estructuras de datos, específicamente Tablas Hash y Exploración Lineal, mediante la implementación de algoritmos de búsqueda en Java.

Asimismo, comparar el rendimiento de los diferentes métodos de búsqueda utilizando mediciones de tiempo en nanosegundos.

##  Tecnologías utilizadas

- **Lenguaje de programación:** Java.
- **Entorno de desarrollo:** IntelliJ IDEA.
- **Interfaz:** Consola.
- **Estructuras de datos:** Arreglos tradicionales y Tabla Hash.
- **Algoritmos:** Búsqueda Secuencial, Búsqueda Binaria y Búsqueda Hash.

##  Estructura del proyecto

El proyecto está organizado en tres archivos principales:

```text
Mini-Buscador-Productos/
│
├── Producto.java
├── TablaHash.java
├── Main.java
│
└── README.md
```

### 1. Producto.java

Contiene la clase `Producto`, encargada de representar cada producto mediante tres atributos:

- `codigo`: identificador único del producto.
- `nombre`: nombre del producto.
- `precio`: precio asignado al producto.

También incluye su constructor, métodos getters y el método `toString()` para mostrar la información de cada producto.

### 2. TablaHash.java

Implementa la estructura de datos Tabla Hash mediante un arreglo de objetos `Producto[]`.

Sus principales funciones son:

- **funcionHash():** Calcula el índice inicial utilizando la operación módulo.
- **insertar():** Almacena los productos mediante el método de Exploración Lineal.
- **buscar():** Localiza un producto utilizando su código.
- **getTam():** Devuelve el tamaño de la tabla.
- **getTotalElementos():** Obtiene la cantidad de productos almacenados.
- **getTotalColisiones():** Obtiene el número total de colisiones registradas.

La tabla utiliza inicialmente un tamaño de 15,013 posiciones.

### 3. Main.java

Es la clase principal del programa. Contiene el menú de opciones y permite interactuar con el buscador desde la consola.

También implementa los métodos de Búsqueda Secuencial y Búsqueda Binaria, además de realizar la comparación de tiempos entre los tres algoritmos.

## ⚙️ Funcionamiento del programa

Al ejecutar el programa, se muestra un menú con las siguientes opciones:

| Opción | Funcionalidad |
|---|---|
| 1 | Cargar 10,000 productos de prueba. |
| 2 | Mostrar los primeros 15 productos. |
| 3 | Buscar un producto y comparar los tiempos de búsqueda. |
| 4 | Mostrar estadísticas de la Tabla Hash. |
| 5 | Salir del programa. |

###  Métodos de búsqueda implementados

**1. Búsqueda Secuencial**

Recorre los elementos del arreglo desde el inicio hasta encontrar el código solicitado o llegar al final del arreglo.

**2. Búsqueda Binaria**

Busca un producto mediante la división repetida del intervalo de búsqueda a la mitad. Para funcionar correctamente, necesita que los productos estén ordenados por código.

**3. Búsqueda mediante Tabla Hash**

Utiliza una función hash para calcular la posición inicial del producto. Cuando una posición está ocupada, aplica Exploración Lineal para encontrar el siguiente espacio disponible.

##  Comparación de rendimiento

El programa utiliza el método `System.nanoTime()` de Java para medir el tiempo de ejecución de cada búsqueda.

Los resultados se muestran en consola y permiten comparar:

- Tiempo de Búsqueda Secuencial.
- Tiempo de Búsqueda Binaria.
- Tiempo de Búsqueda mediante Tabla Hash.

De esta manera, es posible observar las diferencias de rendimiento entre los algoritmos al buscar un mismo producto.

##  Estadísticas de la Tabla Hash

El programa permite consultar información relacionada con el almacenamiento de los productos:

- Tamaño total de la tabla.
- Cantidad de productos almacenados.
- Número total de colisiones ocurridas durante las inserciones.

También es posible modificar el tamaño de la tabla de `15013` a `10007` para observar cómo cambia la cantidad de colisiones y analizar su efecto en el rendimiento.

##  Cómo ejecutar el proyecto

1. Descargar o clonar este repositorio.
2. Abrir el proyecto en IntelliJ IDEA o en otro entorno compatible con Java.
3. Verificar que los tres archivos `.java` se encuentren dentro del proyecto.
4. Ejecutar el archivo `Main.java`.
5. Seleccionar una opción del menú desde la consola.

##  Conceptos aplicados

Durante el desarrollo de este proyecto se aplicaron los siguientes conceptos:

- Estructuras de datos.
- Arreglos de objetos.
- Clases y objetos en Java.
- Funciones hash.
- Operación módulo.
- Exploración Lineal.
- Manejo de colisiones.
- Búsqueda Secuencial.
- Búsqueda Binaria.
- Medición de tiempos de ejecución.
- Análisis comparativo de algoritmos.

##  Conclusión

El desarrollo de este proyecto permitió poner en práctica los conocimientos sobre estructuras de datos y algoritmos de búsqueda utilizando el lenguaje Java.

Mediante la implementación de la Búsqueda Secuencial, Búsqueda Binaria y Tabla Hash, fue posible comparar sus tiempos de ejecución y comprender la importancia de seleccionar una estructura de datos adecuada dependiendo de las necesidades del programa.

Además, el manejo de colisiones mediante Exploración Lineal permitió comprender cómo funciona una Tabla Hash y cómo el tamaño de la misma puede influir en su rendimiento.

---

**Proyecto Integrador – Estructuras de Datos**

**Lenguaje:** Java

**Interfaz:** Consola
