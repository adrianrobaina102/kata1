# Kata 1 - Familiarización con IntelliJ IDEA y Flujo de Trabajo (Iteración 3: `Student`)

> **Nota de rama:** Esta rama (`iteration-3`) corresponde a la **tercera iteración** de práctica deliberada. Para ver el resumen general de todas las iteraciones, consulta la rama [`master`](../../tree/master).

## Objetivo de la Entrega
Automatizar el flujo de trabajo en el entorno de desarrollo IntelliJ IDEA, dominar el ciclo de ramas y control de versiones con Git/GitHub, afianzar el uso de atajos de teclado (*shortcuts*), utilizar el depurador (*debugger*) y aplicar la repetición deliberada reconstruyendo el microproyecto Java desde cero sobre un nuevo dominio: **gestión de estudiantes (`Student`)**.

## Vídeo Explicativo
- **Enlace al vídeo (YouTube):** https://youtu.be/SgEw87TbnJw
- **Duración aproximada:** 4:40

## Entorno y Requisitos
- **JDK:** Oracle OpenJDK 27 | **Gestor:** Maven | **IDE:** IntelliJ IDEA
- **Dependencias:** Ninguna externa. Uso exclusivo de la librería estándar (`java.time.LocalDate`).

## Qué se implementa en esta Iteración
En esta **Iteración 3** se replica desde cero la estructura de la Kata 1 cambiando el dominio a **`Student`**:
- **Entidad de Dominio (`Student`):** `record` inmutable en `software.ulpgc.katas` con los atributos `String name` y `LocalDate enrollmentDate`.
- **Cálculo derivado (`seniority()`):** Calcula los años completos de antigüedad desde `enrollmentDate` hasta la fecha actual (`LocalDate.now()`), apoyándose en la constante `DAYS_PER_YEAR = 365.25` y el método privado auxiliar `toYear(long days)`.
- **Clase Principal (`Main`):** Instancia un estudiante con su fecha de matriculación, invoca `seniority()` y muestra el resultado por consola.

## Estructura del Proyecto
El código se organiza bajo el paquete `software.ulpgc.katas`, separando la entidad de dominio de la orquestación:
- `src/main/java/software/ulpgc/katas/Student.java` — Entidad inmutable (`record`) con el cálculo de antigüedad.
- `src/main/java/software/ulpgc/katas/Main.java` — Punto de entrada encargado de instanciar `Student` e imprimir el resultado.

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
- **Commits atómicos:** Se versionó paso a paso la evolución del código en esta iteración (creación de la clase `Student`, adición de atributos, conversión a *record*, método `seniority()` y orquestación en `Main`).
- **Integración:** El trabajo base de `develop` se integró hacia `master` mediante un *merge* limpio, manteniendo las iteraciones aisladas en sus propias ramas en GitHub.

## Evidencias de Verificación y Depuración
1. **Uso del Depurador (Breakpoints):** Se colocaron puntos de interrupción (*breakpoints*) tanto en la creación de la instancia `Student` como dentro del método `seniority()`, ejecutando el modo *Debug* para inspeccionar el estado de las variables y evaluar la transformación de días a años en tiempo de ejecución.
2. **Refactorización:** Se verificó el renombrado seguro de elementos mediante las herramientas de *Refactor* del IDE en lugar de edición manual.
3. **Clonado Limpio y Ejecución:**
   - Copiar la URL HTTPS del repositorio público (`https://github.com/adrianrobaina102/kata1.git`).
   - En IntelliJ IDEA, ir a *File > New > Project from Version Control...* y clonar en un directorio limpio.
   - Cambiar a esta rama (`git checkout iteration-3`).
   - Esperar la indexación de Maven, abrir `src/main/java/software/ulpgc/katas/Main.java` y pulsar `Shift + F10` para comprobar que compila y muestra el resultado por consola sin errores.