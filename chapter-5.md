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

Uso:

```html
<p>{{ descripcion | truncar:100 }}</p>
```

## Pipes puros e impuros

Por defecto un pipe es **puro**: solo se recalcula cuando cambia la referencia del input. Para recomputar en cada detección de cambios usamos `pure: false`, aunque conviene evitarlo por rendimiento.

## Encadenar pipes

```html
<p>{{ fecha | date | uppercase }}</p>
```

## Conclusión

Los pipes mantienen la lógica de presentación fuera de los componentes. Capítulo 6: servicios e inyección de dependencias.
