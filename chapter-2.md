# Chapter 2 — Componentes en Angular

Los componentes son el bloque de construcción fundamental de cualquier aplicación Angular. Cada componente controla una porción de la pantalla mediante una clase, una plantilla y unos estilos.

## Anatomía de un componente

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-saludo',
  templateUrl: './saludo.component.html',
  styleUrls: ['./saludo.component.css']
})
export class SaludoComponent {
  nombre = 'Mundo';
}
```

Y su plantilla:

```html
<p>¡Hola, {{ nombre }}!</p>
```

## Interpolación y binding

La interpolación `{{ }}` permite mostrar valores de la clase en la plantilla.

- **Property binding**: `[disabled]="campoInvalido"`
- **Event binding**: `(click)="guardar()"`
- **Two-way binding**: `[(ngModel)]="nombre"`

## Ciclo de vida

Angular ofrece hooks para intervenir en el ciclo de vida del componente:

| Hook          | Cuándo se ejecuta          |
|---------------|----------------------------|
| `ngOnInit`    | Tras inicializar el comp.  |
| `ngOnChanges` | Cuando cambian los `@Input`|
| `ngOnDestroy` | Antes de destruirlo        |

Orden de ejecución habitual:

1. `constructor`
2. `ngOnChanges` (solo si hay `@Input`)
3. `ngOnInit`
4. `ngDoCheck`, `ngAfterContentInit`, `ngAfterViewInit`
5. `ngOnDestroy`

## Componentes standalone

En Angular 14+ se introdujo el modo *standalone*, y desde Angular 17 es la opción por defecto en proyectos nuevos. Un componente standalone declara sus dependencias directamente:

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-boton',
  standalone: true,
  imports: [CommonModule],
  template: `<button>{{ etiqueta }}</button>`
})
export class BotonComponent {
  etiqueta = 'Pulsar';
}
```

Ventajas: menos ficheros de módulo, *tree-shaking* más fino y arranque más simple.

## Estilos en Angular

Los estilos de un componente están aislados por defecto (encapsulación emulated). Puedes cambiar la encapsulación:

```typescript
@Component({
  selector: 'app-tarjeta',
  encapsulation: ViewEncapsulation.None,
  styles: ['.card { padding: 1rem; }']
})
```

- `Emulated` (por defecto): atributos scoped.
- `ShadowDom`: usa Shadow DOM real.
- `None`: estilos globales.

## Anti-patrones comunes

- Componentes "gordos" con toda la lógica dentro: mejor delegar a **servicios**.
- Estilos repetidos: muévelos a variables o a un tema global.
- Suscripciones sin limpiar en `ngOnDestroy`: causan **memory leaks**.

## Buenas prácticas

- Un componente por fichero.
- Usar `standalone: true` en Angular moderno.
- Mantener plantillas pequeñas y delegar la lógica al servicio.

## Práctica rápida

Crea un componente `contador` con dos botones (`+` y `-`) y muestra el valor con interpolación. Añade un `@Input` con el valor inicial. Esto ejercita componentes, binding y ciclo de vida en un solo ejemplo.

## Conclusión

Ya sabes crear componentes y enlazar datos. En el capítulo 3 veremos cómo comunicar componentes entre sí.
