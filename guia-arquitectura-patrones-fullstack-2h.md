# Guía Práctica: Arquitectura y Patrones de Diseño (Nivel Básico)

> **Tiempo estimado:** 2 horas (30 min lectura + 90 min práctica)  
> **Stack:** JavaScript Vanilla, React y NestJS (TypeScript/JS)  
> **Objetivo:** Comprender cómo estructurar código limpio y aplicar patrones de diseño fundamentales tanto en el Frontend como en el Backend.

---

## Cronograma Sugerido (120 minutos)

| Bloque | Tema | Tiempo |
| :--- | :--- | :---: |
| **1. Teoría Express** | Arquitectura en Capas y Patrones Esenciales | 30 min |
| **2. Reto Frontend 1** | JS Vanilla: Patrón *Strategy* y *Observer* | 30 min |
| **3. Reto Frontend 2** | React: Patrón *Singleton* (Estado/Configuración Global) | 25 min |
| **4. Reto Backend** | NestJS: Inyección de Dependencias (*Singleton*) y *Factory* | 35 min |

---

## Parte 1: Conceptos Fundamentales (30 min)

### 1. Arquitectura en Capas: separar responsabilidades

La arquitectura en capas organiza el programa según el tipo de trabajo que realiza cada parte. La idea no es crear muchas carpetas, sino evitar que una misma función tenga que mostrar la interfaz, aplicar reglas del negocio y hablar directamente con una base de datos.

| Capa | Responsabilidad | Ejemplos |
| :--- | :--- | :--- |
| **Presentación** | Recibe acciones y muestra resultados. Traduce la interacción o petición a una operación de la aplicación. | Componentes React, una página web o un Controller de NestJS. |
| **Lógica de negocio / aplicación** | Coordina el caso de uso y aplica las reglas propias del problema, independientemente de cómo se muestre la interfaz. | Un Service de NestJS que coordina una notificación, validar una compra o calcular un envío. |
| **Datos / Infraestructura** | Obtiene o guarda información y se integra con sistemas externos. | Repositorio, API, base de datos, `localStorage` o servicio de correo. |

**Mapa del flujo entre capas:**

```text
┌──────────────────────────────┐
│ Presentación                 │ Recibe la acción y muestra el resultado
└──────────────┬───────────────┘
               │ solicita una operación
               ▼
┌──────────────────────────────┐
│ Lógica de negocio            │ Valida la compra y calcula el envío
└──────────────┬───────────────┘
               │ solicita guardar o consultar información
               ▼
┌──────────────────────────────┐
│ Datos / Infraestructura      │ API, base de datos o localStorage
└──────────────────────────────┘
               │ devuelve datos o resultado
               └──────────────────────────► Presentación
```

**Ejemplo: comprar un producto**

1. El componente de la interfaz recoge el clic y los datos de la compra.
2. La lógica de negocio valida la compra y calcula el envío.
3. La capa de datos guarda la orden mediante una API o base de datos.
4. El resultado vuelve a la interfaz, que informa si la compra se completó.

Si la interfaz calcula precios y además guarda datos directamente, cambiar el diseño o la forma de almacenamiento puede obligar a modificar también las reglas de compra. Al separar responsabilidades, cada parte se puede cambiar y probar con menos impacto en las demás.

Una dependencia útil de recordar es: **la presentación coordina, la lógica decide y los datos comunican con el exterior**. En una aplicación pequeña estas responsabilidades pueden estar en pocos archivos; la separación conceptual sigue siendo valiosa aunque no haya una carpeta por cada capa.

#### ¿Cómo se ve esto en NestJS?

En una API, el Controller no debería contener toda la lógica del caso de uso. Recibe la petición HTTP, llama a un Service y devuelve la respuesta. El Service coordina la operación; si necesita guardar o consultar información, utiliza una capa de datos, por ejemplo un repositorio.

```text
Petición HTTP
     ↓
Controller  ── recibe datos y delega; no contiene reglas del negocio
     ↓
Service     ── coordina el caso de uso y aplica reglas
     ↓
Repositorio / proveedor externo ── guarda, consulta o integra
```

La dirección de la llamada suele ir desde la presentación hacia la lógica y luego hacia los datos. La lógica no debería depender de detalles de la interfaz, como el formato de una respuesta HTTP. Esto permite, por ejemplo, reutilizar un Service desde otro Controller o probarlo sin iniciar un servidor HTTP.

**Pruebas más sencillas:** se puede probar un Service aislado dándole un repositorio simulado (*mock*) y comprobar sus decisiones sin conectarse a una base de datos real. Del mismo modo, el Controller se puede probar aparte para verificar que delega correctamente y convierte el resultado en una respuesta HTTP.

**Mantenerlo proporcionado:** no todo proyecto pequeño necesita una clase Repository, una interfaz por cada función ni múltiples capas. Empieza separando responsabilidades cuando haya una razón clara —reglas que probar, varias formas de guardar datos o lógica que se repite— y añade estructura conforme el proyecto la necesite.

### 2. ¿Qué es un patrón de diseño?

Un patrón de diseño es una solución general y reutilizable para un problema de diseño que aparece con frecuencia. No es una biblioteca ni una receta que haya que seguir literalmente: es una forma conocida de organizar las piezas del código. Se aplica cuando aclara el diseño; añadir patrones por costumbre puede hacerlo innecesariamente complejo.

Los patrones de esta guía pertenecen a categorías diferentes:

* **Creacionales:** se ocupan de cómo se crean los objetos (Singleton y Factory).
* **De comportamiento:** organizan cómo se seleccionan o colaboran los comportamientos (Strategy).

### 3. Panorama: familias de patrones de diseño

Existen muchos patrones, y distintas fuentes los agrupan de maneras algo diferentes. En los patrones clásicos conocidos como GoF (Gang of Four) se suelen estudiar 23, organizados en tres familias. No es necesario memorizar el catálogo: lo importante es reconocer el problema y elegir una solución proporcionada.

| Familia | Qué organiza | Algunos ejemplos conocidos |
| :--- | :--- | :--- |
| **Creacionales** | Cómo se crean y entregan los objetos. | Singleton, Factory Method, Abstract Factory, Builder y Prototype. |
| **Estructurales** | Cómo se componen objetos o clases para formar estructuras mayores. | Adapter, Decorator, Facade, Composite, Proxy, Bridge y Flyweight. |
| **De comportamiento** | Cómo colaboran los objetos y cómo se distribuyen las responsabilidades o decisiones. | Strategy, Observer, Command, Iterator, State, Mediator, Template Method, Chain of Responsibility, Visitor, Memento e Interpreter. |

**Ejemplos rápidos de los otros patrones:** Adapter hace compatibles dos interfaces distintas; Decorator añade responsabilidades envolviendo un objeto; Facade ofrece una interfaz sencilla para un sistema complejo; Observer avisa a varios suscriptores cuando cambia un estado; y Command representa una acción como un objeto para poder ejecutarla, encolarla o deshacerla. Son ejemplos para ubicar las familias, no forman parte de los ejercicios de esta guía.

### 4. Patrones que sí usaremos en esta guía

Nos centraremos en tres patrones. Singleton y Factory tratan aspectos de creación/compartición, mientras que Strategy permite variar un comportamiento. Cada uno responde a una pregunta diferente.

**Mapa para identificar el patrón según el problema:**

```text
¿Qué necesitas resolver?
│
├── Compartir la misma instancia y su estado
│   └── Singleton → logger compartido
│
├── Elegir qué objeto concreto crear
│   └── Factory → notificador de email o SMS
│
└── Intercambiar una regla o algoritmo
    └── Strategy → cálculo del costo de envío
```

El mapa ayuda a elegir por la necesidad, no por el nombre del patrón. A continuación se explica cada uno con más detalle.

#### Singleton: una instancia compartida

**Problema:** varios módulos necesitan acceder al mismo recurso con estado, como un registro de eventos o una configuración compartida. Si cada uno crea su propia instancia, cada cual puede terminar con datos distintos.

**Idea:** proporcionar un único objeto compartido en el ámbito definido por la aplicación. En JavaScript, un módulo que exporta una instancia puede servir para este propósito. En NestJS, los providers tienen alcance singleton por defecto dentro del contenedor y del módulo correspondiente; ese alcance se puede configurar, así que no significa necesariamente una única instancia global para todos los procesos o servidores.

**Cuándo usarlo:** para un recurso que realmente deba compartirse, como la configuración o un logger sencillo. Conviene evitarlo si dificulta las pruebas, oculta dependencias o acumula estado global difícil de controlar.

**En esta guía:** el logger compartido de React y el provider de NestJS. En React, compartir el objeto no actualiza automáticamente la interfaz: el componente necesita actualizar su estado para volver a mostrar los registros.

**Cómo reconocerlo:** varios consumidores acceden al mismo objeto y, por tanto, al mismo estado. En el ejemplo del logger, después de registrar una compra, el panel obtiene los logs de esa instancia y actualiza su estado de React para renderizarlos.

**Ventaja y coste:** evita instancias duplicadas cuando el estado debe compartirse; a cambio, introduce estado global y puede hacer que las dependencias sean menos visibles. En aplicaciones React grandes, Context, un store o un servicio inyectado pueden ser una forma más explícita y fácil de probar de compartir estado.

#### Factory: delegar la creación

**Problema:** el código que usa un objeto también conoce sus clases concretas y decide cómo instanciarlas. Si aparecen nuevos tipos, esa lógica de creación se repite o se dispersa.

**Idea:** centralizar la decisión de qué objeto crear y devolver un objeto que el código cliente pueda utilizar mediante una interfaz o contrato común. La Factory oculta los detalles de construcción; no implica por sí sola que exista una única instancia.

**Cuándo usarlo:** cuando la creación depende de una opción, cuando hay varias implementaciones compatibles o cuando construir el objeto requiere más pasos. Para un solo objeto simple, una Factory puede ser innecesaria.

**En esta guía:** `NotificadorFactory` decide si debe crear un notificador de email o de SMS.

**Flujo del ejercicio:** el Controller recibe el canal solicitado, pide a la Factory el notificador adecuado y llama a `enviar()` usando el contrato común `INotificador`. El Controller no necesita conocer los detalles internos de cada notificador.

**Ventaja y coste:** concentra la selección y facilita añadir o cambiar implementaciones; si solo hay una opción y la creación es trivial, agrega una capa que no aporta suficiente valor. En el ejemplo, la Factory crea un notificador nuevo cuando se la invoca; que la Factory sea un provider Singleton de NestJS no convierte automáticamente en Singleton a los notificadores que crea.

#### Strategy: intercambiar reglas

**Problema:** una función crece con muchos condicionales porque tiene que elegir entre varias formas de hacer un cálculo o realizar una tarea.

**Idea:** encapsular cada variante en una función u objeto con el mismo contrato y permitir que el contexto elija cuál usar. Así, la regla seleccionada puede cambiar sin reescribir el contexto.

**Cuándo usarlo:** cuando existen varias reglas alternativas que pueden crecer o cambiar con independencia. Para una decisión pequeña y estable, un `if` puede ser más claro.

**En esta guía:** cada tipo de envío es una estrategia de cálculo, y `CalculadoraEnvio` la ejecuta sin necesitar conocer cómo se calcula cada tarifa.

**Flujo del ejercicio:** `estrategiasEnvio` contiene funciones con el mismo contrato (`pesoKg` → costo). `CalculadoraEnvio` recibe una de esas funciones y delega en ella el cálculo. `setEstrategia()` permite seleccionar otra regla, por ejemplo pasar de envío estándar a express.

**Ventaja y coste:** las reglas quedan aisladas y se pueden ampliar sin llenar el contexto de condicionales; hay que identificar y seleccionar la estrategia, lo que puede ser excesivo si solo existe una regla que no va a cambiar. Agregar `internacional` consiste en añadir otra estrategia compatible, no en modificar la calculadora.

| Patrón | Pregunta que responde | Solución en esta guía | Tipo |
| :--- | :--- | :--- | :--- |
| **Singleton** | ¿Cómo compartimos una instancia? | Logger compartido y provider de NestJS. | Creacional |
| **Factory** | ¿Quién decide qué objeto concreto crear? | Fábrica de notificadores email/SMS. | Creacional |
| **Strategy** | ¿Cómo podemos intercambiar una regla? | Estrategias de cálculo de envío. | Comportamiento |

**Diferencia clave:** las capas organizan el sistema según responsabilidades; los patrones resuelven problemas concretos de diseño dentro de esas responsabilidades. Por ejemplo, una capa de lógica de negocio puede utilizar Strategy para elegir una tarifa.

**Cómo se combinan aquí:** NestJS gestiona `NotificadorFactory` como provider Singleton por defecto; esa Factory utiliza la elección de canal para crear un notificador concreto, y el Controller consume ese resultado. Son responsabilidades relacionadas, pero no son el mismo patrón. En el ejercicio de envíos, Strategy resuelve la elección de una regla de cálculo; en el logger, Singleton resuelve el acceso a una instancia compartida.

**Mapa de colaboración en NestJS:**

```text
POST /notifications
        │
        ▼
NotificationsController
        │ pide un notificador para el canal solicitado
        ▼
NotificadorFactory (provider Singleton por defecto)
        │ crea una implementación
        ├──────────────► EmailNotificador
        └──────────────► SmsNotificador
                              │
                              ▼
                 enviar(destinatario, mensaje)
```

La Factory centraliza cuál implementación crear; el Controller solo utiliza el método común `enviar()`. El alcance Singleton corresponde a la Factory administrada por NestJS, no a cada notificador que esta construye.

---

## Parte 2: Ejercicios prácticos (90 min)

Cada ejercicio tiene su propio archivo con requisitos, instrucciones para crear y ejecutar el proyecto desde cero, el reto y la solución comentada. Intenta completar el reto antes de abrir la sección desplegable de solución.

| Ejercicio | Patrón | Tiempo | Guía paso a paso |
| :--- | :--- | :---: | :--- |
| **1. JavaScript Vanilla** | Strategy para intercambiar reglas de cálculo de envío. | 30 min | [Abrir ejercicio 1](ejercicio-1-strategy-vanilla.md) |
| **2. React** | Singleton para compartir el logger entre componentes. | 25 min | [Abrir ejercicio 2](ejercicio-2-singleton-react.md) |
| **3. NestJS** | Factory para elegir notificadores e inyección de dependencias Singleton. | 35 min | [Abrir ejercicio 3](ejercicio-3-factory-nestjs.md) |

## Checklist de autoevaluación

- [ ] ¿Entiendo por qué separar controladores de servicios facilita las pruebas?
- [ ] ¿Puedo agregar una estrategia de envío en JS sin modificar la calculadora?
- [ ] ¿Comprendo cómo se comparte el logger y por qué React necesita actualizar su estado para mostrar los cambios?
- [ ] ¿Puedo explicar la diferencia entre la Factory Singleton de NestJS y los notificadores que crea?
