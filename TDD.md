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

### Ciclo de vida del desarrollo con TDD

El desarrollo de un producto siendo guiado por TDD, puede separarse en 3 pasos principales:

1. Estado rojo. Primero tenemos que escribir el test que tiene la intensión de validar una nueva funcionalidad. En este caso el producto siempre va a fallar, hasta que no exista el código necesario, que cumpla el requerimiento.
2. Estado verde. Aqui tenemos que escribir el mínimo solución de software posible para hacer que la prueba pase lo más rápido posible. Debemos enfocarnos solamente en una pequeña parte de la funcionalidad.
3. Refactor. En este paso se realiza la eliminación del posible código duplicado u otro pequeño problema. Durante esta fase, la resolución que implementamos debe quedar feractorizada para corresponder perfectamente a la arquitectura que estamos implementando. Esta fase logra que el sistema sea leíble y mantenible, pero no cambia el comportamiento del sistema.

