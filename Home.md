# Hilos Virtuales en Java

## Introducción

Con la llegada de Java 21, se introdujeron los **hilos virtuales**. Estos hilos son una implementación ligera de `java.lang.Thread`, gestionados por la JVM en lugar del sistema operativo, lo que permite una escalabilidad masiva en aplicaciones concurrentes.

---

## Hilos de Plataforma vs Hilos Virtuales

### Hilos de Plataforma

- Cada hilo de plataforma se asigna directamente a un hilo del sistema operativo.
- Tienen un alto costo en términos de recursos, lo que limita la cantidad de hilos que se pueden crear.
- Son adecuados para tareas intensivas en CPU.

### Hilos Virtuales

- Son gestionados por la JVM y no están ligados a un hilo específico del sistema operativo.
- Permiten la creación de millones de hilos con un consumo mínimo de recursos.
- Ideales para tareas que pasan la mayor parte del tiempo esperando, como operaciones de I/O.

---

## Creación y Gestión de Hilos Virtuales

### Usando la clase `Thread`

```java
Thread thread = Thread.ofVirtual().start(() -> System.out.println("Hola desde un hilo virtual"));
thread.join();
```

### Usando `Executors`

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> {
        // Tu tarea aquí
    });
}
```

Estas APIs facilitan la creación y gestión de hilos virtuales, integrándose con las herramientas existentes de concurrencia en Java.

---

## Bloqueo y Escalabilidad

Los hilos virtuales permiten que las operaciones bloqueantes, como I/O, no retengan un hilo del sistema operativo. Cuando un hilo virtual se bloquea, la JVM lo suspende y libera el hilo del sistema operativo para que pueda ser utilizado por otros hilos virtuales.

Esto mejora significativamente la escalabilidad en aplicaciones con muchas operaciones de espera.

---

## Concurrencia Estructurada

La **concurrencia estructurada** es un enfoque que trata grupos de tareas relacionadas como una única unidad de trabajo. Java introduce la clase `StructuredTaskScope` para facilitar este modelo, lo que mejora la gestión de errores y la cancelación de tareas.

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Future<String> user = scope.fork(() -> findUser());
    Future<Integer> order = scope.fork(() -> fetchOrder());
    scope.join();
    scope.throwIfFailed();
    System.out.println(user.resultNow() + " - " + order.resultNow());
}
```

---

## Ventajas y Desventajas

### Ventajas

- Permiten una alta concurrencia con un bajo consumo de recursos.
- Simplifican el modelo de programación concurrente.
- Integración con las APIs existentes de Java.

### Desventajas

- No son adecuados para tareas intensivas en CPU.
- Algunas herramientas y bibliotecas pueden no estar completamente adaptadas.
- Requieren Java 21 o superior.

---

## Casos de Uso Ideales

- Servidores web que manejan muchas conexiones simultáneas.
- Aplicaciones que realizan muchas operaciones de E/S bloqueantes.
- Procesamiento de flujos de datos donde las tareas son principalmente E/S-bound.

---

## Comparación con Otros Lenguajes

- **Go**: Utiliza *goroutines*, que son similares en concepto a los hilos virtuales.
- **Kotlin**: Ofrece *coroutines*, que permiten una concurrencia ligera y estructurada.
- **Python**: Usa `asyncio` para manejar concurrencia asíncrona.
- **Ruby**: Implementa *fibers* para concurrencia cooperativa.

---

## Bibliografia

- [Baeldung: Java Virtual Threads vs Platform Threads](https://www-baeldung-com.translate.goog/java-virtual-thread-vs-thread?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)
- [Oracle Documentation - Virtual Threads (Java 21)](https://docs-oracle-com.translate.goog/en/java/javase/21/core/virtual-threads.html?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc)
- [Oracle Structured Concurrency](https://docs.oracle.com/en/java/javase/21/core/structured-concurrency.html)

