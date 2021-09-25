# Test Driven Development

Es una metodología de desarrollo de software en el cual las pruebas conducen el desarrollo de la aplicación. Es una metodología que define como el desarrollador debe realizar la aplicación, siendo guiado por pruebas.

## Ventajas

1. Gran entendimiento de los requerimientos del producto.
2. Desarrollo más rápido.
3. Mejor diseño: Alta cohesión, bajo acoplamiento.
4. Menos defectos.
5. Promueve una cultura de alta calidad.
6. Suite de pruebas de regresión.
7. Documentación.

Un aspecto importante de TDD es que es independiente de la plataforma. Esto significa que puede ser aplicado sin importar el lenguaje de programación requerido, el dominio o el framework utilizado para el desarrollo del producto.

## Ciclo de vida del desarrollo con TDD

El desarrollo de un producto siendo guiado por TDD, puede separarse en 3 pasos principales:

1. Estado rojo. Primero tenemos que escribir el test que tiene la intensión de validar una nueva funcionalidad. En este caso el producto siempre va a fallar, hasta que no exista el código necesario, que cumpla el requerimiento.
2. Estado verde. Aqui tenemos que escribir el mínimo solución de software posible para hacer que la prueba pase lo más rápido posible. Debemos enfocarnos solamente en una pequeña parte de la funcionalidad.
3. Refactor. En este paso se realiza la eliminación del posible código duplicado u otro pequeño problema. Durante esta fase, la resolución que implementamos debe quedar feractorizada para corresponder perfectamente a la arquitectura que estamos implementando. Esta fase logra que el sistema sea leíble y mantenible, pero no cambia el comportamiento del sistema.

## Las 3 reglas del TDD

Pronunciadas por el tío Bob Martin (Clean Architecture):

1. No puedes escribir código productivo hasta que hayas escrito una prueba unitaria fallando.
2. No puedes escribir más de una prueba unitaria de la suficiente para fallar, y no compilar es fallar.
3. No puedes escribir más código productivo de la suficiente para pasar la prueba unitaria actual.

## Precondiciones para las pruebas

- Deben ser rápidas: Nos permite ejecutarlas frecuentemente
- Deben ser independientes: La ejecución de la prueba debe dejar el estado del sistema como se encontraba inicialmente.
- Debe ser repetible: Podrá probarse bajo cualquier ambiente.
- Se debe autovalidar: Debe validar si el resultado es falso o verdadero. No debe existir ambigüedad en el resultado de la prueba.
- Debe ser oportuna: Se debe escribir antes de que se implemente el código que debe validar.

## Tipos de pruebas automatizadas

- Unitarias: Pruebsa pequeñas que evaluan bloques de código, usualmente un método.
- Integración: Los módulos del programa son combinados y probados como un grupo.
- End to end: Prueban todo el flujo de trabajo de la aplicación de inicio a fin. Simula a un usuario.

## Piramide de pruebas de Google

```
Lento,   ^ 
más caro |                 /\                   - Difíciles de escribir
         |                /  \                  - Lentos para ejecutar
         |               /    \                 - No indican el problema exacto
         |              / E2E  \  10%           - Buenas para pruebas de regresión
         |             /        \
         |            /__________\
         |           /            \
         |          /              \
         |         /   Integración  \  20%
         |        /                  \
         |       /____________________\
         |      /                      \
         |     /                        \       - Fácil de escribir
         |    /         Unitarias        \  70% - Rapidos para ejecutar
Rápido,  |   /                            \     - Indican el error exactamente
más      |  /______________________________\
barato   v
```

## Tipos de TDD

### Clasisísta (Chicago school, inside out, black box)

- Kent Beck, Uncle Bobo, Ron Jeffries
- No se usan mocks
- Prueba solamente el resultado final (estado)
- Diseño emergente
- Black box testing

Pros:
- Refactorización rápida

Contras:
- El error puede ser difícil de identificar
- Cobertura reduntante

### Outside In (London school, mockist, white box)

- Steve Freeman, Sandi Metz, J.B. Rainsberger
- Vasto uso de mocks
- Prueba de interacciones
- Diseño por adelantado
- White box testing

Pros:
- Errores fáciles de localizar
- Diseño por adelantado
- Refuerza el diseño de la arquitectura

Contras:
- Refactorización del API de las clases públicas requiere trabajo extra en las pruebas
- Puede producir falsos positivos
