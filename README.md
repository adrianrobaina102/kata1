# Kata 1 - Familiarización con IntelliJ IDEA y Flujo de Trabajo (Iteración 2: `Task`)

> **Nota de rama:** Esta rama (`iteration-2`) corresponde a la **segunda iteración** de práctica deliberada. Para ver el resumen general de todas las iteraciones, consulta la rama [`master`](../../tree/master).

## Objetivo de la Entrega
Automatizar el flujo de trabajo en el entorno de desarrollo IntelliJ IDEA, dominar el ciclo de ramas y control de versiones con Git/GitHub, afianzar el uso de atajos de teclado (*shortcuts*), utilizar el depurador (*debugger*) y aplicar la repetición deliberada reconstruyendo el microproyecto Java desde cero sobre un nuevo dominio: **gestión de tareas (`Task`)**.

## Vídeo Explicativo
- **Enlace al vídeo (YouTube):** https://youtu.be/SgEw87TbnJw
- **Duración aproximada:** 4:40

## Entorno y Requisitos
- **JDK:** Oracle OpenJDK 27 | **Gestor:** Maven | **IDE:** IntelliJ IDEA
- **Dependencias:** Ninguna externa. Uso exclusivo de la librería estándar (`java.time.LocalDate`).

## Qué se implementa en esta Iteración
En esta **Iteración 2** se replica desde cero la estructura de la Kata 1 cambiando el dominio de `Person` a **`Task`**:
- **Entidad de Dominio (`Task`):** `record` inmutable en `software.ulpgc.katas` con los atributos `String title` y `LocalDate deadline`.
- **Cálculo derivado (`weeksRemaining()`):** Calcula las semanas completas restantes desde la fecha actual (`LocalDate.now()`) hasta `deadline`, apoyándose en la constante `DAYS_PER_WEEK = 7.0` y el método privado auxiliar `toWeeks(long days)`.
- **Clase Principal (`Main`):** Instancia una tarea con su fecha límite, invoca `weeksRemaining()` y muestra el resultado por consola.

## Estructura del Proyecto
El código se organiza bajo el paquete `software.ulpgc.katas`, separando la entidad de dominio de la orquestación:
- `src/main/java/software/ulpgc/katas/Task.java` — Entidad inmutable (`record`) con el cálculo de semanas restantes.
- `src/main/java/software/ulpgc/katas/Main.java` — Punto de entrada encargado de instanciar `Task` e imprimir el resultado.

## Shortcuts de IntelliJ IDEA Practicados
Durante el desarrollo y las repeticiones se automatizó el uso de los siguientes atajos:
- **`Alt + Insert`:** Generación rápida de código (constructores, métodos y creación de clases).
- **`Shift + F6`:** Refactorización segura para renombrar clases, métodos o variables (*Rename*) actualizando todas sus referencias.
- **`Ctrl + Alt + L`:** Formateo y tabulación automática del código fuente.
- **`Shift + F10`:** Compilación y ejecución rápida de la configuración activa (`Main`).
- **`Shift + F9`:** Ejecución en modo depuración (*Debug*).
- **`Alt + Enter`:** Acciones de contexto y correcciones rápidas (como convertir una clase estándar a `record`).

## Flujo Git y Proceso de Desarrollo
- **Ramas base:** Rama principal `master` y rama de desarrollo `develop` (además de las ramas de iteración `iteration-2` e `iteration-3`).
- **Commits atómicos:** Se versionó paso a paso la evolución del código en esta iteración (creación de la clase `Task`, adición de atributos, conversión a *record*, método `weeksRemaining()` y orquestación en `Main`).
- **Integración:** El trabajo base de `develop` se integró hacia `master` mediante un *merge* limpio, manteniendo las iteraciones aisladas en sus propias ramas en GitHub.

## Evidencias de Verificación y Depuración
1. **Uso del Depurador (Breakpoints):** Se colocaron puntos de interrupción (*breakpoints*) tanto en la creación de la instancia `Task` como dentro del método `weeksRemaining()`, ejecutando el modo *Debug* para inspeccionar el estado de las variables y evaluar la transformación de días a semanas en tiempo de ejecución.
2. **Refactorización:** Se verificó el renombrado seguro de elementos mediante las herramientas de *Refactor* del IDE en lugar de edición manual.
3. **Clonado Limpio y Ejecución:**
   - Copiar la URL HTTPS del repositorio público (`https://github.com/adrianrobaina102/kata1.git`).
   - En IntelliJ IDEA, ir a *File > New > Project from Version Control...* y clonar en un directorio limpio.
   - Cambiar a esta rama (`git checkout iteration-2`).
   - Esperar la indexación de Maven, abrir `src/main/java/software/ulpgc/katas/Main.java` y pulsar `Shift + F10` para comprobar que compila y muestra el resultado por consola sin errores.