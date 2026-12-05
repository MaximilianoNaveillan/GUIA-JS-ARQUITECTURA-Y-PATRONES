# Ejercicio 1 — Strategy con JavaScript Vanilla

> **Tiempo estimado:** 30 minutos  
> **Objetivo:** separar las reglas de cálculo de envío y poder intercambiarlas usando Strategy.  
> **Requisitos:** Node.js LTS con npm, editor de código y terminal.

## 1. Comprobar los requisitos

Abre una terminal y ejecuta:

```bash
node --version
npm --version
```

Si alguno de los comandos no se reconoce, instala Node.js LTS desde [nodejs.org](https://nodejs.org/) y vuelve a abrir la terminal. Este ejercicio no requiere dependencias externas.

## 2. Crear el proyecto desde cero

Desde la carpeta donde guardas tus proyectos, ejecuta:

```bash
mkdir ejercicio-1-strategy-vanilla
cd ejercicio-1-strategy-vanilla
npm init -y
```

Crea un archivo llamado `index.js`. La estructura inicial será:

```text
ejercicio-1-strategy-vanilla/
├── package.json
└── index.js
```

## 3. Preparar el caso inicial

Escribe en `index.js` el cálculo con condicionales que queremos mejorar:

```javascript
function calcularEnvio(tipoEnvio, pesoKg) {
  if (tipoEnvio === 'estandar') {
    return pesoKg * 2;
  } else if (tipoEnvio === 'express') {
    return pesoKg * 5 + 10;
  } else if (tipoEnvio === 'retiro') {
    return 0;
  }
  throw new Error('Tipo de envío no válido');
}

console.log(calcularEnvio('express', 3)); // 25
```

Ejecuta el programa:

```bash
node index.js
```

Debe mostrar `25`. Observa que cada nuevo tipo de envío obliga a modificar la función.

## 4. Reto: refactorizar usando Strategy

Antes de abrir la solución, intenta implementar estos pasos:

1. Crea un objeto `estrategiasEnvio`; cada propiedad debe ser una función que reciba el peso y devuelva el costo.
2. Crea una clase `CalculadoraEnvio` que reciba una estrategia y la ejecute mediante `calcular(pesoKg)`.
3. Añade `setEstrategia(estrategia)` para poder cambiar la regla.
4. Agrega `internacional`, cuyo costo es `pesoKg * 12 + 25`, sin modificar `CalculadoraEnvio`.
5. Prueba las estrategias estándar, express e internacional con un peso de 3 kg.
6. Valida que el peso sea un número finito y no negativo; el peso `0` es válido.

## 5. Verificar el resultado

Cuando termines, vuelve a ejecutar:

```bash
node index.js
```

Los costos esperados para 3 kg son: estándar `6`, express `25`, retiro `0` e internacional `61`.

## 6. Solución comentada

<details>
<summary><strong>Mostrar la solución</strong></summary>

Reemplaza el contenido de `index.js` por lo siguiente:

```javascript
// Cada estrategia es independiente y sigue el mismo contrato:
// recibe el peso y devuelve el costo del envío.
const estrategiasEnvio = {
  estandar: (pesoKg) => pesoKg * 2,
  express: (pesoKg) => pesoKg * 5 + 10,
  retiro: () => 0,
  internacional: (pesoKg) => pesoKg * 12 + 25,
};

// La calculadora conoce cómo ejecutar una estrategia,
// pero no conoce los detalles de cada tarifa.
class CalculadoraEnvio {
  constructor(estrategiaInicial) {
    this.setEstrategia(estrategiaInicial);
  }

  setEstrategia(nuevaEstrategia) {
    if (typeof nuevaEstrategia !== 'function') {
      throw new Error('Estrategia inválida');
    }
    this.estrategia = nuevaEstrategia;
  }

  calcular(pesoKg) {
    if (!Number.isFinite(pesoKg) || pesoKg < 0) {
      throw new Error('El peso debe ser un número finito no negativo');
    }
    return this.estrategia(pesoKg);
  }
}

const calculadora = new CalculadoraEnvio(estrategiasEnvio.estandar);
console.log('Estándar:', calculadora.calcular(3)); // 6

calculadora.setEstrategia(estrategiasEnvio.express);
console.log('Express:', calculadora.calcular(3)); // 25

calculadora.setEstrategia(estrategiasEnvio.retiro);
console.log('Retiro:', calculadora.calcular(3)); // 0

calculadora.setEstrategia(estrategiasEnvio.internacional);
console.log('Internacional:', calculadora.calcular(3)); // 61

// También es válido calcular el envío para un paquete de 0 kg.
calculadora.setEstrategia(estrategiasEnvio.retiro);
console.log('Retiro de 0 kg:', calculadora.calcular(0)); // 0

// Los pesos negativos o que no sean números finitos se rechazan.
// calculadora.calcular(-1); // Error
```

`CalculadoraEnvio` delega el cálculo a la función que recibe. Por eso, se puede agregar una tarifa nueva sin cambiar la clase: basta con añadir una estrategia que respete el contrato.
</details>

## 7. Qué aprendiste

- Cada algoritmo de envío es una estrategia intercambiable.
- La calculadora depende de un contrato común, no de una tarifa concreta.
- La validación de datos de entrada es una responsabilidad distinta de la estrategia de cálculo.
- Strategy es útil cuando las reglas pueden variar o crecer; para una única regla estable, una función sencilla puede ser suficiente.

Siguiente: [Ejercicio 2 — Singleton con React](ejercicio-2-singleton-react.md).
