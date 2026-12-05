# Ejercicio 3 — Factory y Singleton con NestJS

> **Tiempo estimado:** 35 minutos  
> **Objetivo:** crear notificadores mediante una Factory simple e inyectarla como provider de NestJS.  
> **Requisitos:** Node.js LTS con npm, editor de código, terminal y una herramienta para enviar peticiones HTTP (por ejemplo, `curl`).

## 1. Comprobar los requisitos

```bash
node --version
npm --version
```

Si los comandos no se reconocen, instala Node.js LTS desde [nodejs.org](https://nodejs.org/) y vuelve a abrir la terminal.

## 2. Crear el proyecto NestJS

El comando usa `npx` para ejecutar el CLI sin instalarlo globalmente. Puede preguntarte si deseas instalar el paquete del CLI: confirma para continuar.

```bash
npx @nestjs/cli new ejercicio-3-factory-nestjs --package-manager npm --skip-git
cd ejercicio-3-factory-nestjs
npm run start:dev
```

Cuando veas que NestJS inició correctamente, detén el servidor con `Ctrl+C`. La plantilla ya instala las dependencias necesarias, incluyendo `@nestjs/common`.

## 3. Crear la estructura del módulo

Crea estos directorios y archivos bajo `src/`:

```text
src/
├── app.module.ts
└── notifications/
    ├── interfaces/
    │   └── notificador.interface.ts
    ├── strategies/
    │   ├── email.notificador.ts
    │   └── sms.notificador.ts
    ├── notificador.factory.ts
    ├── notifications.controller.ts
    └── notifications.module.ts
```

## 4. Reto: crear la Factory y el endpoint

Antes de abrir la solución, intenta completar estos pasos:

1. Define `INotificador` con `enviar(destinatario, mensaje)`.
2. Implementa `EmailNotificador` y `SmsNotificador` con ese contrato.
3. Crea una `NotificadorFactory` (Factory simple) con un método que elija la implementación según el canal.
4. Responde con un error HTTP `400` si el canal no está soportado.
5. Crea un Controller para `POST /notifications` e inyecta la Factory.
6. Registra el Controller y el provider en un módulo e importa ese módulo desde `AppModule`.

## 5. Solución comentada

<details>
<summary><strong>Mostrar la solución</strong></summary>

En `src/notifications/interfaces/notificador.interface.ts`:

```typescript
export interface INotificador {
  enviar(destinatario: string, mensaje: string): string;
}
```

En `src/notifications/strategies/email.notificador.ts`:

```typescript
import type { INotificador } from '../interfaces/notificador.interface';

export class EmailNotificador implements INotificador {
  enviar(destinatario: string, mensaje: string): string {
    return `Email enviado a ${destinatario}: ${mensaje}`;
  }
}
```

En `src/notifications/strategies/sms.notificador.ts`:

```typescript
import type { INotificador } from '../interfaces/notificador.interface';

export class SmsNotificador implements INotificador {
  enviar(destinatario: string, mensaje: string): string {
    return `SMS enviado a ${destinatario}: ${mensaje}`;
  }
}
```

En `src/notifications/notificador.factory.ts`:

```typescript
import { BadRequestException, Injectable } from '@nestjs/common';
import type { INotificador } from './interfaces/notificador.interface';
import { EmailNotificador } from './strategies/email.notificador';
import { SmsNotificador } from './strategies/sms.notificador';

@Injectable()
export class NotificadorFactory {
  crearNotificador(canal: string): INotificador {
    switch (canal) {
      case 'email':
        return new EmailNotificador();
      case 'sms':
        return new SmsNotificador();
      default:
        throw new BadRequestException(`Canal ${canal} no soportado`);
    }
  }
}
```

Esta implementación es una **Factory simple**: concentra una decisión de creación en un método, pero no es necesariamente el patrón GoF *Factory Method*. La Factory devuelve objetos nuevos al llamarla. NestJS administra la instancia de `NotificadorFactory` como Singleton por defecto; esto no convierte automáticamente en Singleton a los notificadores que construye.

En `src/notifications/notifications.controller.ts`:

```typescript
import { Body, Controller, Post } from '@nestjs/common';
import { NotificadorFactory } from './notificador.factory';

type CrearNotificacionDto = {
  canal: string;
  destinatario: string;
  mensaje: string;
};

@Controller('notifications')
export class NotificationsController {
  constructor(private readonly notificadorFactory: NotificadorFactory) {}

  @Post()
  enviarNotificacion(@Body() body: CrearNotificacionDto) {
    const notificador = this.notificadorFactory.crearNotificador(body.canal);
    const detalle = notificador.enviar(body.destinatario, body.mensaje);

    return { status: 'ok', detalle };
  }
}
```

En `src/notifications/notifications.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { NotificadorFactory } from './notificador.factory';
import { NotificationsController } from './notifications.controller';

@Module({
  controllers: [NotificationsController],
  providers: [NotificadorFactory],
})
export class NotificationsModule {}
```

En `src/app.module.ts`, importa el módulo de notificaciones. Conserva cualquier otro controller o provider que haya generado el CLI:

```typescript
import { Module } from '@nestjs/common';
import { NotificationsModule } from './notifications/notifications.module';

@Module({
  imports: [NotificationsModule],
})
export class AppModule {}
```

Si el archivo generado ya contiene, por ejemplo, `AppController` y `AppService`, mantenlos dentro de las listas `controllers` y `providers` del decorador `@Module`.
</details>

## Ampliación opcional: agregar un Service

La solución básica hace que el Controller invoque directamente a la Factory para mantener el ejercicio enfocado en Factory y la inyección de dependencias. Para practicar arquitectura en capas, agrega un `NotificationsService` entre ambos:

```text
NotificationsController → NotificationsService → NotificadorFactory → Notificador
```

1. Crea `src/notifications/notifications.service.ts`.
2. Inyecta `NotificadorFactory` en `NotificationsService` y mueve allí la selección del notificador y la llamada a `enviar()`.
3. Inyecta `NotificationsService` en el Controller; el Controller debe delegar el caso de uso y devolver la respuesta HTTP.
4. Registra `NotificationsService` en `providers` de `NotificationsModule`.

Así, el Controller se ocupa de HTTP, el Service coordina el caso de uso y la Factory crea la implementación adecuada. Como paso adicional, podrías probar el Service con una Factory simulada, sin levantar el servidor.

## 6. Ejecutar y probar el endpoint

Inicia NestJS en modo desarrollo:

```bash
npm run start:dev
```

En otra terminal, envía una petición para email:

```bash
curl -X POST http://localhost:3000/notifications -H "Content-Type: application/json" -d '{"canal":"email","destinatario":"ana@example.com","mensaje":"Tu pedido está listo"}'
```

La respuesta debe incluir `Email enviado a ana@example.com: Tu pedido está listo`. Cambia `email` por `sms` para probar el otro notificador. Un canal desconocido debe responder con error HTTP `400`.

## 7. Qué aprendiste

- La Factory simple concentra la selección de una implementación concreta.
- Las implementaciones comparten el contrato `INotificador`, por lo que el Controller usa el método sin conocer los detalles del canal.
- NestJS gestiona providers como Singleton por defecto en su contenedor; la Factory y los objetos que crea tienen ciclos de vida distintos.

Anterior: [Ejercicio 2 — Singleton con React](ejercicio-2-singleton-react.md).
