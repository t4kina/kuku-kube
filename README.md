# Kuku Kube

Juego en Java (Swing): encuentra la casilla de un color ligeramente distinto al resto antes de que se acabe el tiempo. Cuanto más avanzas, más difícil es distinguirla.

Proyecto universitario (UIB).

[![PDF preview](preview.JPG)](enunciat_practica.pdf)

## Cómo ejecutarlo ⚙️

1. Abre la carpeta `Taller2` con **NetBeans** (es un proyecto NetBeans).
2. Ejecuta `src/taller2/KukuKube.java`.
3. Desde el menú, inicia una **nueva partida** y elige el tamaño del tablero y la dificultad.

## Estructura

| Fichero | Contenido |
|---|---|
| `KukuKube.java` | Ventana principal, menús y lógica de la partida |
| `Tablero.java` | Genera el tablero y los colores según la dificultad |
| `Casilla.java` | Cada casilla del tablero |
| `lecturaDatosJDialog.java` | Diálogo para introducir los datos de la partida |
| `InsercionDatosExcepcion.java` | Excepción para datos no válidos |
