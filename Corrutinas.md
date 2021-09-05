# Corrutinas

## Descripción

En esta página se definen algunos conceptos de corrutinas

## Conceptos

- **Scope**: Crea y corre corrutinas- proveé eventos del ciclo de vida.

- **Context**: El scope proveé un contexto en donde va a correr la corrutina.

- **Funciones suspendibles**: funciones que pueden correr en una corrutina (pueden suspenderse).

- **Job**: Es el que controla las corrutinas

- **Deferrer**: Es el resultado futuro de la corrutina. Le dice al programa que espere a que el resultado de la corrutina sea devuelta.

- **Dispatcher**: Administra en qué rama va a correr la corrutina.

- **Error handlers**: Manejadores de errores.

***

### Scope

  Proveen métodos del ciclo de vida para las corrutinas. Nos permite empezar y detener corrutinas.

#### Tipos de scopes

- **GlobalScope.launch {}**: el scope de la corrutina es el ciclo de vida de toda la aplicación. La ejecución de la corrutina no se detendrá hasta que toda la aplicación se detenga. No es usualmente usado.

    ```kotlin
    GlobalScope.launch {
        delay(1000L)
        println("Global scope")
    }
    ```

- **runBlocking**: Crea un scope y corre la corrutina de un modo en bloque. Solamente debe ser usado cuando quieres detener la ejecución del código y corres el código de la corrutina.

    ```kotlin
    runBlocking {
        launch {
            delay(1000L)
            println("Blocking task")
        }
    }
    ```

- **coroutineScope**: Crea un nuevo scope. No termina su ejecución hasta que todas las corutinas hijas se hayan completado.

    ```kotlin
    coroutineScope {
        delay(1000L)
        println("Custom coroutine scope")
    }
    ```
### Context

Es un conjunto de datos relacionados con la corrutina. Todas las corrutinas tienen un contexto asociado. Las partes más importantes del contexto son:

- **Dispatcher**: Es el hilo de ejecución en donde esta corriendo la corrutina.
- **Job**: Manejador en el ciclo de vida de la corrutina.

### Suspending functions

Las funciones suspendibles son funciones que pueden correr dentro de una corrutina. Hacen que los callbacks sean innecesarias. 

```kotlin
suspend fun sayHello() {
    println("Hello!")
}

GlobalScope.launch {
    sayHello()
}
```

### Jobs

Un Job es el manejador en donde la corrutina está corriendo en segundo plano. Nos permite manipular el ciclo de vida de una corrutina. La llamada ```.launch()``` retorna un Job. Además, los jobs viven en la jerarquía de otros Jobs, tanto padres como hijos.

```kotlin
Job {
    Job {}
    Job {
        Job {}
    }
}
```

```kotlin
val job1 = GlobalScope.launch() {
    coroutineScope {
        val job2 = launch {
            // processing
        }
    }
}
```

Usando la variable job, podepos acceder a las variables del ciclo de vida de la corrutina y sus métodos:

- ```cancel()```: Nos permite cancelar el job. **Importante saber que cuando el job es cancelado, todos sus padres e hijos también se cancelan**.
- ```join()```: Nos permite unir el job de la corrutina al hilo de ejecución actual, usualmente al MainThread.

### Dispatchers

Un dispatcher determina en que proceso o grupo de subproceso se va a ejecutar la corrutina. Diferentes dispatchers se encuentran disponibles en la especificación de la tarea.

```kotlin
launch(Dispatchers.Default) {
    // do some CPU intensive processing task here
}
```

#### Tipos de dispatchers

- Main
  - Proceso principal en aplicaciones manejadas por UI (por ejemplo Android).
  - Tienen que ser definidas en gradle.
- Default
  - Útil en trabajo que requiera el uso intensivo del CPU.
- IO
  - Útil en la comunicación en redes o en la lectura/escritura de archivos.
- Uncofined
  - Empieza la corrutina en el dispatcher heredado que lo llamó. El sistema decide por nosotros.
- ```newSingleThreadContext("myThread")```
  - Forza la creación de un nuevo subproceso.
  - Costoso en tiempo de ejecución.

### Async

Es otra manera de ejecutar corrutinas. Es igual a ```launch {}```, excepto que retorna un resultado. El resultado regresa en forma de un _Deferred_, es decir como una promesa de lo que va a retornar en el futuro.

Cuando necesitamos conocer el valor debemos de llamar a la función ```await()``` (función bloqueante)

- Si el resultado está disponible, entonces regresa el valor inmediatamente.
- Si el valor no está disponible, entonces detiene el hilo de proceso hasta que lo obtenga.

```kotlin
suspend fun getRandom() = Random.nextInt(1000)

val valueDeferred = GlobalScope.async {
    getRandom()
}

val finalValue = valueDeferred.await()
```

### WithContext

Nos permite cambiar fácilmente entre contextos de la aplicación. Nos permite cambiar fácilmente entre dispatchers. Es muy ligero en peso de procesamiento.

```kotlin
launch(Dispatchers.Default) {
   // Default context
   withContext(Dispatchers.IO) {
       // IO Context
   }
   // Back to default context
}
```

### Exception Handling

El comportamiento de la excepción depende del constructor de la corrutina.

#### launch

- Propaga el error a través de ña herarquía entre padres e hijos de proceso.
- La excepción puede ser arrojada inmediatamente y los jobs fallarán.
- Usa _try-catch_ o un manejador de excepciones.

#### async

- Excepciones son diferidas hasta que el resultado es consumido.
- Si el resultado no es consumido, el error nunca es arrojado.
- _try-catch_ en la corrutina o en la llamada de la función ```await()```.

```kotlin
val myHandler = CoroutineExceptionHandler { coroutineContext, throwable ->
    // handlerException
}

launch(myHandler) {
    // Do some task here
    throw IndexOutOfBoundsException()
}

launch(Dispatchers.Default + myHandler) {
    // Do some task here
    throw IndexOutOfBoundsException()
}
```