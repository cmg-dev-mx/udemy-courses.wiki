# Flujos asíncronos

Un flujo es una transmisión de valores que son computados asíncronamente.
 
Los flujos les permiten a las corrutinas emitir valores continuamente y tener otra corrutina que capture esa infomración emitida. Es un tipo de patrón Observador en el contexto de las corrutinas en forma asinrónica.

La forma en la que podemos crear un flujo de datos es con los siguientes elementos:

- ```flow { ... }``` Constructor de un flujo de datos, que recibe alguna funcionalidad y tiene la habilidad de transmitir los valores.

- ```emit(value)``` Cuando ya tenemos el dato que requiere ser enviado, usamos ésta función. Transmite el valor a quien se encuentre escuchando.

- ```collect { ... }```  Recibe los datos que se encuentran siendo transmitidos por el flujo de datos.

Algo importante a considerar es que el flujo no transite los datos hasta que llamamos a la función ```collect()``` en ese flujo de datos y empecemos a procesar esos valores.

### Implementación de un flujo de datos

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

Tambiñen puede ser generado de un numero de parámetros de cualquier tipo:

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

## Buffering de datos

## Composición de flujos

## Manejo de excepciones
