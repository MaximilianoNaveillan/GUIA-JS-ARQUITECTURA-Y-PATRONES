# Ejercicio 2 — Singleton con React

> **Tiempo estimado:** 25 minutos  
> **Objetivo:** compartir un logger entre componentes de React y mostrar los eventos registrados.  
> **Requisitos:** Node.js LTS con npm, editor de código y terminal.

> **Nota didáctica:** este ejercicio usa Singleton para aprender cómo compartir una instancia. En aplicaciones reales de React, el estado global mutable puede dificultar las pruebas y no provoca renderizados automáticamente; para estado de interfaz suelen preferirse Context o una biblioteca de estado. En aplicaciones renderizadas en servidor, una instancia global también puede compartir datos entre solicitudes si no se diseña con cuidado.

## 1. Comprobar los requisitos

```bash
node --version
npm --version
```

Si los comandos no se reconocen, instala Node.js LTS desde [nodejs.org](https://nodejs.org/) y vuelve a abrir la terminal.

## 2. Crear la aplicación React

Vite creará el proyecto y configurará las dependencias necesarias:

```bash
npm create vite@latest ejercicio-2-singleton-react -- --template react
cd ejercicio-2-singleton-react
npm install
```

Inicia el servidor para comprobar que el proyecto funciona:

```bash
npm run dev
```

Abre en el navegador la dirección que indique la terminal (normalmente `http://localhost:5173`). Detén el servidor con `Ctrl+C` antes de editar archivos si lo necesitas; también puedes dejarlo activo, ya que Vite recarga los cambios automáticamente.

## 3. Identificar los archivos

Dentro de `src/`, trabajaremos principalmente con:

```text
src/
├── App.jsx       # Componentes y estado de la pantalla
├── logger.js     # Instancia compartida
└── main.jsx      # Punto de entrada que ya crea Vite
```

Crea `src/logger.js` y reemplaza el contenido de `src/App.jsx`. No es necesario modificar `src/main.jsx`.

## 4. Reto: crear el logger Singleton

Antes de abrir la solución, intenta implementar estos requisitos:

1. El logger debe conservar un único array de registros.
2. `log(mensaje)` debe guardar el mensaje junto con la hora actual.
3. `getLogs()` debe devolver los registros sin exponer directamente el array interno.
4. `BotonCompra` debe registrar un evento al hacer clic.
5. `PanelAuditoria` debe mostrar los registros de la misma instancia.
6. Al registrar una compra, actualiza el estado de React para que el panel se renderice de nuevo.

## 5. Verificar la aplicación

Ejecuta (o vuelve a ejecutar) el servidor:

```bash
npm run dev
```

Pulsa varias veces el botón. Cada clic debe añadir una entrada con hora al panel, sin recargar la página.

## 6. Solución comentada

<details>
<summary><strong>Mostrar la solución</strong></summary>

En `src/logger.js`:

```javascript
class AppLogger {
  constructor() {
    if (AppLogger.instance) {
      return AppLogger.instance;
    }

    this.logs = [];
    AppLogger.instance = this;
  }

  log(mensaje) {
    const entrada = `[${new Date().toLocaleTimeString()}] ${mensaje}`;
    this.logs.push(entrada);
  }

  getLogs() {
    // Devolvemos una copia para que los consumidores no modifiquen
    // directamente el array guardado por el logger.
    return [...this.logs];
  }
}

// Todos los módulos que importen este valor comparten esta instancia.
export const logger = new AppLogger();
```

En `src/App.jsx`:

```jsx
import { useState } from 'react';
import { logger } from './logger';

function BotonCompra({ onAction }) {
  function handleCompra() {
    logger.log('Usuario realizó una compra');
    onAction();
  }

  return <button onClick={handleCompra}>Comprar producto</button>;
}

function PanelAuditoria({ logs }) {
  return (
    <section>
      <h2>Registro de auditoría</h2>
      {logs.length === 0 ? (
        <p>Aún no hay eventos registrados.</p>
      ) : (
        <ul>
          {logs.map((item, index) => (
            <li key={`${index}-${item}`}>{item}</li>
          ))}
        </ul>
      )}
    </section>
  );
}

export default function App() {
  const [logs, setLogs] = useState(() => logger.getLogs());

  function refrescarLogs() {
    setLogs(logger.getLogs());
  }

  return (
    <main>
      <h1>Ejemplo de Singleton en React</h1>
      <BotonCompra onAction={refrescarLogs} />
      <PanelAuditoria logs={logs} />
    </main>
  );
}
```

El módulo exporta una instancia compartida. Sin embargo, React no observa automáticamente los cambios del array: `setLogs()` actualiza el estado de la aplicación y provoca el nuevo renderizado del panel.
</details>

## 7. Qué aprendiste

- El módulo exporta un objeto compartido entre sus consumidores.
- El estado compartido de un Singleton no reemplaza el estado reactivo de React.
- El estado global puede complicar pruebas y dependencias; Context o una biblioteca de estado suelen ser mejores opciones para estado de interfaz en aplicaciones reales.

Anterior: [Ejercicio 1 — Strategy con JavaScript Vanilla](ejercicio-1-strategy-vanilla.md).  
Siguiente: [Ejercicio 3 — Factory y DI con NestJS](ejercicio-3-factory-nestjs.md).
