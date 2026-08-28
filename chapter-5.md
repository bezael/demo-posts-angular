# Chapter 5 — Pipes en Angular

Los pipes transforman datos para mostrarlos en la plantilla. Son como filtros que reciben un valor y devuelven uno formateado.

## Pipes integrados

```html
<p>{{ fecha | date:'dd/MM/yyyy' }}</p>
<p>{{ importe | currency:'EUR' }}</p>
<p>{{ nombre | uppercase }}</p>
<p>{{ texto | slice:0:10 }}...</p>
<p>{{ porcentaje | percent }}</p>
<p>{{ objeto | json }}</p>
```

## Pipes con parámetros y argumentos opcionales

A muchos pipes se les pueden pasar configuraciones:

```html
<p>{{ precio | number:'1.2-2' }}</p>
<p>{{ fecha | date:'medium' }}</p>
<p>{{ descuento | percent:'2.1-1' }}</p>
```

| Pipe          | Uso habitual                          |
|---------------|---------------------------------------|
| `date`        | Formato de fechas e i18n              |
| `currency`    | Formato monetario con símbolo         |
| `number`      | Millares y decimales                  |
| `percent`     | Porcentajes                           |
| `slice`       | Recortar cadenas y arrays             |
| `json`        | Serializar (debug)                    |
| `async`       | Desempaqueta Observables y Promesas   |

## Crear un pipe personalizado

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'truncar' })
export class TruncarPipe implements PipeTransform {
  transform(valor: string, limite: number = 20): string {
    return valor.length > limite ? valor.slice(0, limite) + '…' : valor;
  }
}
```

Uso en plantilla:

```html
<p>{{ descripcion | truncar:100 }}</p>
```

## El pipe async

Uno de los más potentes: consume un `Observable` y lo resuelve automáticamente en la plantilla, dándose de baja solo cuando el componente se destruye:

```typescript
export class UsuarioComponent {
  usuario$ = this.api.obtenerUsuario();
}
```

```html
@if (usuario$ | async; as usuario) {
  <p>{{ usuario.nombre }}</p>
}
```

## Pipes puros e impuros

Por defecto un pipe es **puro**: solo se recalcula cuando cambia la referencia del input. Para recomputar en cada detección de cambios usamos `pure: false`, aunque conviene evitarlo por rendimiento.

## Encadenar pipes

```html
<p>{{ fecha | date | uppercase }}</p>
```

El orden importa: el pipe de la izquierda se aplica primero.

## Casos de uso reales

Formatear una API con *snake_case* a etiquetas legibles, ocultar email, capitalizar nombres propios o traducir claves de estado (`0 → Pendiente`). Un ejemplo de pipe para ocultar datos sensibles:

```typescript
@Pipe({ name: 'ocultarEmail' })
export class OcultarEmailPipe implements PipeTransform {
  transform(email: string): string {
    const [usuario, dominio] = email.split('@');
    return `${usuario.slice(0, 2)}***@${dominio}`;
  }
}
```

## Conclusión

Los pipes mantienen la lógica de presentación fuera de los componentes. Capítulo 6: servicios e inyección de dependencias.
