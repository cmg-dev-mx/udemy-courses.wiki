La arquitectura limpia (clean architecture) es una manera de organizar un projecto para que sea más fácil de mantener y escalar. La idea principal es que cada componente solamente un asunto del cual ocuparse. El proyecto se encuentra estructurado en capas de dependencia, y la implementación de cada capa depende de capas abstractas.

![Diagrama de arquitectura CLEAN](https://xurxodev.com/content/images/2016/07/CleanArchitecture-8b00a9d7e2543fa9ca76b81b05066629.jpg "Arquitectura CLEAN")

# Ventajas

- Como tiene una arquitectura estrícta, es dificil cometer errores.
- La lógica de negocio está encapsulada, y se vuelve fácil de usar y probar.
- Cumplimiento de dependencias mediante encapsulación.
- Permite el desarrollo en paralelo.
- Altamente escalable.
- Fácil de entender y mantener.
- Se facilita las pruebas.

# Componentes

## Entidades

- Representa objetos del dominio básicos. No dependen de nada más.
- Lógica fundamental de la empresa.
- Uso de POJOs.

## Casos de usos

- Acciones que pueden ser tomados en las entidades.
- Dependen de las entidades.
- Lógica de negocio, código plano
- No tiene otras dependencias.
- Un caso de uso no sabe como el resultado va a ser utilizado.

## Controladores, presentadores, adaptadores

- Interfaces.
- Recupera los datos de varias fuentes.
- Presenta la información en un formato específico (por ejemplo XML, JSON).
- Depende de las capas de más bajo nivel.

## Infraestructura

- Como la información es interpretada y presentada.
- Capa más volatil, es decir que es más propensa a cambiar.
- Interactua con las interfaces para recuperar datos.
- UI, Frameworks, dispositivos, etc.

# Principios SOLID

## S: Single responsibility

- Una clase debería tener un solo trabajo.
- Una razón de cambiar.
- Si tiene 2 razones de cambiar, debe ser separado en 2 clases diferentes.

## O: Open-Closed

- Abierto a extenderse, pero cerrado para modificarse.
- Si se debe agregar nueva funcionalidad, debe ser agregado como una extensión de la clase.
- Poner funcionalidad estable en clases abstractas.
- Poner funcionalidad volatil en clases de extensión.

## L: Liskov substitution

- Las clases de bajo nivel pueden ser substituidas sin afectar los niveles más altos.
- Logrado usando clases abstractas e interfaces.

## I: Interface Segregation

- Usa interfaces para anunciar una funcionalidad.
- Muchas interfaces específicas son mejores que una interfaz genérica.
- La interfaz solamente expone los métodos que requiere la clase dependiente y no más.

## D: Dependency Injection

- Clases concretas dependen de clases abstractas, no al revés.
- La funcionalidad volatid depende de la funcionalidad estable.
- La funcionalidad específica de un framework depende de las reglas de negocio.

