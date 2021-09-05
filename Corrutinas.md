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
