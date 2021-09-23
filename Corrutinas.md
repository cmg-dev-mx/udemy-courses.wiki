# Corrutinas

## Conceptos

- **Scope**: Crea y corre corrutinas- proveé eventos del ciclo de vida.

- **Context**: El scope proveé un contexto en donde va a correr la corrutina.

- **Funciones suspendibles**: funciones que pueden correr en una corrutina (pueden suspenderse).

- **Job**: Es el que controla las corrutinas

- **Deferrer**: Es el resultado futuro de la corrutina. Le dice al programa que espere a que el resultado de la corrutina sea devuelta.

- **Dispatcher**: Administra en qué rama va a correr la corrutina.

- **Error handlers**: Manejadores de errores.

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


***


# Flujos asíncronos

Un flujo es una transmisión de valores que son computados asíncronamente.
 
Los flujos les permiten a las corrutinas emitir valores continuamente y tener otra corrutina que capture esa infomración emitida. Es un tipo de patrón Observador en el contexto de las corrutinas en forma asinrónica.

La forma en la que podemos crear un flujo de datos es con los siguientes elementos:

- ```flow { ... }``` Constructor de un flujo de datos, que recibe alguna funcionalidad y tiene la habilidad de transmitir los valores.

- ```emit(value)``` Cuando ya tenemos el dato que requiere ser enviado, usamos ésta función. Transmite el valor a quien se encuentre escuchando.

- ```collect { ... }```  Recibe los datos que se encuentran siendo transmitidos por el flujo de datos.

Algo importante a considerar es que el flujo no transite los datos hasta que llamamos a la función ```collect()``` en ese flujo de datos y empecemos a procesar esos valores.

## Implementación de un flujo de datos

Para la emisión de un flujo de datos, debemos de clarar la función como en éste ejemplo:

```kotlin
fun sendPrimes(): Flow<Int> = flow {
    val primesList = listOf(2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31)
    primesList.forEach {
        delay(it * 100L)
        emit(it)
    }
}
```

Para poder consumir éste flujo, debemos realizar la implementación como sigue:
```kotlin
runBlocking {
    println("Receiving primes numbers")
    sendPrimes().collect {
        println("Receiving prime number $it")
    }
    println("Finishing receiving numbers")
}
``` 

## Creando flujos de datos

Tenemos varias formas de crear un flujo de datos. El caso mas simple es ir emitiendo uno a uno los datos como se muestra a continuación:

```kotlin
fun sendNumbers() = flow {
    for (i in 1..10) {
        emit(i)
    }
}
```

Una colección puede ser convertida directamente en un flujo de datos:

```kotlin
fun sendNumbers() = listOf(1, 2, 3).asFlow()
```

También puede ser generado de un numero de parámetros de cualquier tipo:

```kotlin
fun sendNumbers() = flowOf("One", "Two", "Three")
```

## Propiedades

- Los flujos de datos son "fríos"
  - El código no se ejecuta hasta que la función ```collect``` es llamada.

    ```kotlin
    fun sendNumbers(): Flow<Int> = flow {
        val list = listOf(1, 2, 3)
        list.forEach { emit(it) }
    }

    runBlocking {
        val numbersFlow = sendNumbers()
        println("Flow hasn't started yet")
        println("Starting flow now:")
        numbersFlow.collect { println(it) }
    }
    ```

- Un flujo de datos no puede ser cancelado por si mismo
  - Será cancelado cuando la corrutina que lo acompaña es cancelado. Esto quiere decir que el flujo de datos es transparente por cancelación.

    ```kotlin
    fun sendNumbers(): Flow<Int> = flow {
        val list = listOf(1, 2, 3)
        list.forEach { 
            delay(400)
            emit(it) 
        }
    }

    runBlocking {
        val numbersFlow = sendNumbers()
        println("Flow hasn't started yet")
        println("Starting flow now:")
        withTimeoutOrNull(1000) {
            numbersFlow.collect { println(it) }
        }
    }
    ```

## Operadores

Los operadores ayudan a transformar los datos del flujo de datos de alguna manera. Los operadores toman el dato de entrada del flujo, lo transforma y lo devuelve al flujo de datos.

Los operadores son fríos. Al igual que los flujos de datos, los operadores no ejecutan su funcionalidad hasta que no se llame a la función ```collect``` de esa operación.

El flujo de datos retornados son **síncronos**. Los operadores no son funciones suspendidas, es una operación que cuando es registrada en el flujo, será aplicada cuando el flujo se active. El valor de retorno regresa inmediatamente.

- ```map { ... }``` Mapea un flujo de datos dentro de otro flujo

  ```kotlin
  (1..10).asFlow()
      .map {
          delay(500)
          "mapping $it"
      }
      .collect {
          println(it)
      }
  ```

- ```filter { ... }``` Filtra los valores de un flujo de datos de acuerdo a un predicado (regla)

  ```kotlin
  (1..10).asFlow()
      .filter {
          it % 2 == 0
      }
      .collect {
          println(it)
      }
  ```
- ```transform { ... }``` Puede eimit cualquier valor en cualquier punto.

  ```kotlin
  (1..10).asFlow()
      .transform {
          emit("Emmiting string value $it")
          emit(it)
      }
      .collect {
          println(it)
      }
  ```

- ```take()``` Toma solamente un número de valores, ignorando el resto.

  ```kotlin
  (1..10).asFlow()
      .take(2)
      .collect {
          println(it)
      }
  ```

## Operadores terminales

Los operadores terminales nos permiten convertir un flujo de datos en una colección.

- ```collect { ... }``` Nos permite usar los datos recibidos en un flujo y hacer algún proceso con los datos.
- ```toList()``` Nos permite transformar un flujo de datos en una lista.
- ```toSet()``` Nos permite convertir un flujo de datos en una lista *set*, el cual solamente puede tener valores únicos.
- ```reduce { ... }``` Nos permite realizar operaciones con la acumulación de datos proveidos por un flujo.

  ```kotlin
  val size = 10
  val factorial = (1..size).asFlow()
      .reduce { accumulator, value ->
          accumulator * value
      }
  println("Factorial of $size is $factorial")
  ```

- ```flowOn()``` Nos permite cambiar entre contextos en el cual se va emitir el flujo.

  ```kotlin
  (1..10).asFlow()
      .flowOn(Dispatchers.IO)
      .collect {
          println(it)
      }
  ```

### Buffering de datos

Los buffers de flujos se usan para acumular los valores, en caso que el procesamiento del flujo tarde mucho tiempo. Los datos pueden ser procesados después.

En el siguiente ejemplo se realiza el proceso sin el uso del buffer. En éste caso el tiempo real usado para el procesamiento de los datos es ~1200ms:

```kotlin
fun generate(): Flow<Int> = flow {
    for (i in 1..3) {
        delay(100)
        emit(i)
    }
}

val time = measureTimeMillis {
    generate().collect { value ->
        delay(300)
        print(value)
    }
}

println("Collected in $time ms")
```

Ahora, para resolver el mismo problema pero usando buffers de datos, se realiza lo siguiente:

```kotlin
val time = measureTimeMillis {
    generate()
        .buffer()
        .collect { value ->
            delay(300)
            print(value)
        }
}
```

Al final, el proceso final se tarda aproximadamente ~1000ms, correspondientes a la primera emisión del valor, y los 900 restantes de cada proceso de manipulación de los datos del flujo.

## Composición de flujos

Cuando se encuentran 2 flujos de datos separados y se requiere que se junten o se realicen procesos entre ellos, podemos usar los siguientes operadores:

- ```zip() { ... }``` Hace coincidir cada valor de 2 flujos.

  ```kotlin
  val english = flowOf("One", "Two", "Three")
  val french = flowOf("Un", "Deux", "Trois")
  english.zip(french) { a, b ->
      "'$a' in french is '$b'" 
  }
  .collect {
      println(it)
  }
  ```

- ```combine()``` Combina el último valor del primer flujo con el último valor del segundo flujo.

  ```kotlin
  val numbers = (1..5).asFlow()
      .onEach {
          delay(3000)
      }
  val values = flowOf("One", "Two", "Three", "Four", "Five")
      .onEach {
          delay(400)
      }
  
  numbers.combine(values) { a, b ->
      "$a -> $b"
  }.collect {
      println(it)
  }
  ```

## Manejo de excepciones

Para el manejo de exceptiones en flujos asíncronos, tenemos las siguientes operaciones:

- ```try { ... } catch (e: Exception) { ... }``` Podemos envolver la función que colecta todo el flujo de datos para mantener el contron en cuanto se presente un error.

  ```kotlin
  try {
      (1..3).asFlow()
          .onEach { 
              check(it != 2) 
          }
          .collect { 
              println(it) 
          }
  } catch (e: Exception) {
      println("Caught exception $e")
  }  ```

- ```catch { ... }``` Una excepción en flujos de datos puede ser capturado con éste operador.

  ```kotlin
    (1..3).asFlow()
      .onEach { 
        check(it != 2) 
      }
      .catch { e -> 
        println("Caught exception $e") 
      }
      .collect { 
        println(it) 
      }
  ```

  Nota importante: La función ```catch {}``` detecta cualquier excepción que se produzca por encima del operador, no por debajo.

- ```onCompletion()``` Cuando el flujo ha terminado, podemos recibir la causa si es que falló el flujo. Es el equivalente al operador ```finally {}```.

  ```kotlin
  (1..3).asFlow()
      .onEach {
          check(it != 2)
      }
      .onCompletion { cause ->
          if (cause != null) {
              println("Flow completed with $cause")
          } else {
              println("Flow completed successfully")
          }
      }
      .catch { e ->
          println("Caught exception $e")
      }
      .collect {
          println(it)
      }
  ```


***


# Canales

Los canales son colas de datos. Se usa cuando tienes un proceso que agrega los datos al canal y tienes otro que lo va consumiendo. Nos permite implementar una comunicación entre corrutinas a traves de ellos.

Una corrutina puede poner elementos a un canal asincrónicamente con el método ```send(data)```, de un modo no bloqueante. Para recibir esos datos se hace uso de la función bloqueante ```receive()```. Para cerrar el canal de datos cuando ya no hay más elementos se usa la función ```close()```.

```kotlin
val channel = Channel<Int>()
launch {
    for (x in 1..5) {
        channel.send(x * x)
    }
}

for (i in 1..5) {
    println(channel.receive())
}
```

En caso de que el canal se encuentre cerrado, nosotros podemos generar un ciclo dentro del canal hasta que la función ```close()``` se ejecute.

```kotlin
val channel = Channel<Int>()
launch {
    for (x in 1..5) {
        channel.send(x * x)
    }
    channel.close()
}

for (i in channel) {
    println(i)
}
```
## Productor de canales

En lugar de instanciar un bojeto de la clase Channel y enviar información hacia él, el productor de canales permite que una fuente de datos pueda crear y retornar un canal. Este productor requiere un scope de corrutinas.

```kotlin
CoroutineScope.produce { /*...*/ }
```

```kotlin
val channel = produce {
    for (x in 1..5) {
        channel.send(x * x)
    }
}

for (i in channel) {
    println(i)
}
```

Para escribir el código de una manera simplificada, podemos usar las funciones extendidas para devolver el mismo resultado.

```kotlin
fun CoroutineScope.produceSquares() = produce {
    for (x in 1..5) {
        send(x * x)
    }
}

for (i in produceSquares()) {
    println(i)
}
```

También podemos simplificar la manera en la que el canal está siendo consumido, dado que la función que crea el canal tiene un scope.

```kotlin
fun CoroutineScope.produceSquares() = produce {
    for (x in 1..5) {
        send(x * x)
    }
}

produceSquares().consumeEach {
    println(it)
}
```

## Pipelines

Un pipeline es un patrón de desarrollo en donde la salida de un canal de datos es dado como entrada de datos de otro canal. En algún ejemplo se puede dar que una corrutina esta produciendo (puede que infinitamente) una serie de datos y por otro lado podemos tener una o más corrutinas que consumen y transforman esos valores.

```kotlin
fun CoroutineScope.produceNumbers() = produce<Int> {
    var x = 1
    while (true) {
        send(x++)
    }
}

fun CoroutineScope.square(numbers: ReceiveChannel<Int>) = produce {
    for (x in numbers) {
        send(x * x)
    }
}

val numbers = produceNumbers()
val squares = square(numbers)
for (i in 1..5) {
    println(squares.receive())
}
println("Done!")
coroutineContext.cancelChildren()
```

## Fan-out

Si múltiples corrutinas reciben información de un mismo canal, los valores serán distribuidos entre ellos.

```kotlin
fun CoroutineScope.produceNumbers() = produce<Int> {
    var x = 1
    while (true) {
        send(x++)
        delay(100L)
    }
}

fun CoroutineScope.launchProcessor(id: Int, channel: ReceiveChannel<Int>) = launch {
    for (msg in channel) {
        println("Processor #$id received $msg")
    }
}

val producer = produceNumbers()
repeat(5) {
    launchProcessor(it, producer)
}
delay(500L)
producer.cancel()
```

## Fan-in

Mútliples corrutinas pueden enviar valores a un mismo canal.

```kotlin
suspend fun sendString(channel: SendChannel<String>, s: String, time: Long) {
    while (true) {
        delay(time)
        channel.send(s)
    }
}

val channel = Channel<String>()
launch {
    sendString(channel, "message1", 200L)
}
launch {
    sendString(channel, "message2", 500L)
}
repeat(6) {
    println(channel.receive())
}
coroutineContext.cancelChildren()
```

El orden en el que los datos son enviados al canal es el mismo orden en el que salen del canal. 

## Buffered Channels

Los canales tienen una capacidad ilimitada por defecto. Para limitar esa capacidad y controlar que no suceda un error inesperado por esta característica, se utilizan los canales con buffer. Cuando se llega a esa capacidad, la corrutina que envía los datos al canal se mantiene en espera, hasta que se le vuelve a generar espacio en el buffer.

```kotlin
val channel = Channel<Int>(4)
val sender = launch {
    repeat(10) {
        channel.send(it)
        println("Sent $it")
    }
}

repeat(3) {
    delay(1000L)
    println("Received ${channel.receive()}")
}
sender.cancel()
```

## Ticker Channels

Éste es un tipo especial de canal el cual produce periódicamente un valor después de un tiempo de espera dado. Este tiene un valor de espera inicial.

```kotlin
val tickerChannel = ticker(delayMillis = 100L, initialDelayMillis = 0)
launch {
    val startTime = System.currentTimeMillis()
    tickerChannel.consumeEach {
        val delta = System.currentTimeMillis() - startTime
        println("Received tick after $delta")
    }
}
delay(1000)
println("Done!")
tickerChannel.cancel()
```


***


# Concurrencia y estados compartidos

## Problemas de estados compartidos

Sabemos que las corrutinas pueden actualizar y compartir estados variables concurrentemente. El problema es que algunas actualizaciones pueden perderse en el caso de que 2 corrutinas actualizan la misma variable al mismo tiempo. Tenemos el siguiente ejemplo en donde se presenta éste problema:

```kotlin
suspend fun massiveRun(action: suspend() -> Unit) {
    val n = 100
    val k = 1000
    val time = measureTimeMillis {
        coroutineScope {
            repeat(n) {
                launch {
                    repeat(k) {
                        action()
                    }
                }
            }
        }
    }
    println("Completed ${n * k} actions in $time ms")
}

var counter = 0
withContext(Dispatchers.Default) {
    massiveRun { counter++ }
}
println("Counter = $counter")
```

## Solucíón 1: Variables atómicas

La forma más fácil de resolver este problema es con el uso de variables atómicas. Las variables atómicas permiten ser modificadas solamente por un hilo de proceso a la vez. En el código siguiente se muestra como poder implementar esta solución:

```kotlin
var counter = AtomicInteger()
withContext(Dispatchers.Default) {
    massiveRun { counter.incrementAndGet() }
}
println("Counter = $counter")
```

Esta solución trabaja bien con tipos de datos primitivos y colecciones. El problema recide para objetos de datos complejos sin las implementaciones adecuadas de aseguramiento de hilos (thread-safe).

## Solución 2: Confinamiento de hilos

Es básicamente la idea de que todos los accesos a los datos compartidos se encuentran confinados en un hilo simple. Existen 2 formas de implementar esta solución:

- **Fine-grained**: Cada individuo cambia de contexto para modificar el valor. En cuestión de rendimiento es mucho más lento que las demás implementaciones.

```kotlin
val counterContext = newSingleThreadContext("CounterContext")
var counter = 0
withContext(Dispatchers.Default) {
    massiveRun { 
        withContext(counterContext) {
            counter++
        }
    }
}
println("Counter = $counter")
```

- **Coarse-grained**: Significa que toda la función corre en un hilo de proceso simple. Es mucho más rápido que el anterior, y no se tiene que manejar el switch de contexto. El problema es que en realidad no tenemos una ejecución paralela de corrutinas que trabaje independientemente.

```kotlin
val counterContext = newSingleThreadContext("CounterContext")
var counter = 0
withContext(counterContext) {
    massiveRun { counter++ }
}
println("Counter = $counter")
```

## Solución 3: Bloqueos de exclusión mutua (**mutex**)

Esta solución bloquea el acceso de ejecución a una parte sensible del código. Una corrutina puede bloquear y desbloquear el mutex. La función `withLock { ... }` proveé la funcionalidad necesaria para realizar ésta operación.

```kotlin
val mutex = Mutex()
var counter = 0
withContext(Dispatchers.Default) {
    massiveRun { 
        mutex.withLock {
            counter++
        }
    }
}
println("Counter = $counter")
```

Esta solución tiene un rendimiento menor que el uso de variables atómicas, pero si que es mejor que estar cambiando de contexto cada ves que se quiere modificar el valor de la variable.