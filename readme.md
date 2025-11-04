# Práctica CSS Grid — Disseny d’interfícies web (M9)

Autor: Víctor Barceló  
Asignatura: M9 — Disseny d’interfícies web  
Descripción:  
Esta práctica incluye 4 ejercicios orientados al uso del sistema de cuadrículas CSS Grid para construir estructuras de diseño flexibles y organizadas.  
Cada ejercicio se centra en una propiedad clave del modelo Grid, como `grid-template`, `grid-area`, `grid-column`, y el uso de unidades fraccionales para lograr un diseño responsive.

---

## Ejercicios

### 1. Crear una cuadrícula simple con columnas y filas  
Objetivo: Crear un layout de cuadrícula con 3 columnas y 2 filas.  
Se utiliza `grid-template-columns` y `grid-template-rows` para definir el tamaño uniforme de las celdas y `gap` para separar los elementos.

Propiedades principales:
- `grid-template-columns: 1fr 1fr 1fr;` → tres columnas del mismo tamaño.  
- `grid-template-rows: 1fr 1fr;` → dos filas del mismo tamaño.  
- `gap: 10px;` → separación entre los elementos.

---

### 2. Usar grid-template-areas para un layout básico  
Objetivo: Crear un layout con encabezado, barra lateral, contenido principal y pie de página.  
Se define la estructura mediante `grid-template-areas` para organizar los elementos de manera semántica y visualmente clara.

Propiedades principales:
- `grid-template-columns: 1fr 3fr;` → dos columnas, una estrecha y otra más amplia.  
- `grid-template-rows: auto 1fr auto;` → tres filas (encabezado, contenido, pie).  
- `grid-template-areas:` define las zonas `"header header"`, `"sidebar main"`, `"footer footer"`.

---

### 3. Usar grid-column y grid-row para expandir elementos  
Objetivo: Hacer que ciertos elementos ocupen más de una columna o fila dentro de la cuadrícula.  
Se aplica `grid-column` y `grid-row` a elementos específicos para modificar su tamaño relativo.

Propiedades principales:
- `grid-column: 1 / 3;` → el elemento ocupa dos columnas.  
- `grid-row: 2 / 4;` → el elemento ocupa dos filas.  
- `repeat(3, 1fr);` → genera tres columnas y tres filas iguales.

---

### 4. Crear una cuadrícula responsive usando fr y auto  
Objetivo: Diseñar una cuadrícula adaptable al tamaño de la pantalla** utilizando las funciones `auto-fill` y `minmax`.  
Permite que los elementos se ajusten automáticamente al espacio disponible.

Propiedades principales:
- `grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));` → columnas que se adaptan dinámicamente.  
- `auto-fill` → llena las columnas según el ancho disponible.  
- `1fr` → distribuye el espacio restante de forma proporcional.

---

## 🧠 Objetivo general  
Dominar las propiedades básicas y avanzadas del CSS Grid Layout, aplicando sus distintas configuraciones para crear estructuras flexibles, ordenadas y responsive en el diseño web.

---

🧑‍💻 *Autor: Víctor Barceló*
