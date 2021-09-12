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

## Propiedades

## Operadores

## Buffering de datos

## Composición de flujos

## Manejo de excepciones
