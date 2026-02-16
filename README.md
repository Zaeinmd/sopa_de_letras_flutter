# Sopa de Letras

Una aplicación móvil interactiva y de alto impacto visual desarrollada con **Flutter**. Este proyecto transforma el clásico juego de búsqueda de palabras en una experiencia digital moderna, dinámica y totalmente adaptativa.

## Descripción del Proyecto

**Sopa de Letras** no es solo un pasatiempo; es una herramienta de agilidad mental diseñada con una lógica de evaluación rigurosa. El juego permite a los usuarios navegar a través de diversas temáticas, enfrentando desafíos contra reloj que ponen a prueba su capacidad de observación y retención.

La aplicación destaca por su capacidad de transformarse según la orientación del dispositivo, asegurando que la experiencia de usuario sea impecable tanto en modo vertical como horizontal.

## Capturas de Pantalla

A continuación, se presenta el flujo visual de la aplicación. Las imágenes se cargan directamente desde el repositorio local.

### Pantalla de Inicio: 
![Inicio](screenshots/inicio.jpeg)

### Sopa Vertical: 
![Juego Vertical](screenshots/sopa_vertical.jpeg)

### Sopa Vertical (Variante): 
![Juego Vertical 2](screenshots/sopa1_vertical.jpeg)

### Menú de Temas (Vertical): 
![Temas Vertical](screenshots/Tema_Vertical.jpeg)

### Sopa Horizontal: 
![Juego Horizontal](screenshots/sopa_horizontal.jpeg)

### Menú de Temas (Horizontal): 
![Temas Horizontal](screenshots/Tema_horizontal.jpeg)

### Pantalla de Victoria: 
![Victoria](screenshots/victoria.jpeg)

### Pantalla de Derrota: 
![Derrota](screenshots/derrota.jpeg)

---

## Tecnologías y Widgets Utilizados

El desarrollo se centró en el uso de widgets avanzados de **Material 3** y una lógica de estado eficiente para manejar la complejidad de los tableros.

### Componentes de Interfaz (Widgets)

* **OrientationBuilder**: El corazón de la adaptabilidad de la app, permitiendo rediseñar la posición de los elementos (como la lista de palabras y el menú) en tiempo real.
* **GridView.builder**: Implementado para renderizar la matriz de letras de 10x10 con un rendimiento óptimo.
* **GestureDetector**: Utilizado para la lógica de selección múltiple, permitiendo a los usuarios "pintar" las palabras encontradas mediante arrastre táctil.
* **Drawer**: Un menú lateral personalizado que organiza las 9 categorías de juego de manera accesible.
* **Stack & Positioned**: Empleados para la creación del logo artesanal en la pantalla de inicio, combinando iconografía y tipografía.
* **SingleChildScrollView**: Asegura que el contenido sea accesible en dispositivos de gama baja o pantallas pequeñas sin errores de desbordamiento.

### Lógica de Negocio y Algoritmos

* **Generador de Tableros**: Un algoritmo personalizado que posiciona palabras en direcciones horizontales, verticales y diagonales, incluyendo validación de colisiones.
* **Control de Tiempo (Timer)**: Gestión de hilos para la cuenta regresiva, vinculada directamente al estado de la partida.
* **Sistema de Evaluación**: Una lógica de puntuación que otorga estrellas basándose en la resolución completa del tablero, inspirada en estándares de evaluación educativa para medir el éxito del usuario.

---

## 🚀 Instalación y Uso

1. **Clonar este repositorio:**
`git clone https://github.com/Zaeinmd/sopa_de_letras_flutter.git`
2. **Obtener dependencias:**
`flutter pub get`
3. **Ejecutar en un dispositivo/emulador:**
`flutter run`

---

## 🧑‍💻 Autor

**Zaeinmd Navarrete Marín**
*Ingeniería en Computación*
[namz040826@gs.utm.mx](mailto:namz040826@gs.utm.mx)
