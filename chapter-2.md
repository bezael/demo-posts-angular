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

## Buenas prácticas

- Un componente por fichero.
- Usar `standalone: true` en Angular moderno.
- Mantener plantillas pequeñas y delegar la lógica al servicio.

## Conclusión

Ya sabes crear componentes y enlazar datos. En el capítulo 3 veremos cómo comunicar componentes entre sí.
