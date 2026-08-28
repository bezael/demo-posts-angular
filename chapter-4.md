# Chapter 4 — Directivas en Angular

Las directivas permiten modificar el DOM y añadir comportamientos a los elementos. Se clasifican en estructurales y de atributo.

## Directivas estructurales

Modifican la estructura del DOM. Se identifican por el prefijo `*`.

- `*ngIf` — muestra u oculta según una condición.
- `*ngFor` — itera sobre una colección.
- `*ngSwitch` — conmutador de muchas ramas.

```html
<div *ngIf="cargando">Cargando…</div>

<ul>
  <li *ngFor="let item of items; trackBy: trackFn">{{ item }}</li>
</ul>
```

## Directivas de atributo

Afectan la apariencia o el comportamiento de un elemento.

- `ngClass` — añade clases dinámicas.
- `ngStyle` — aplica estilos en línea.
- `ngModel` — binding bidireccional en formularios.

```html
<div [ngClass]="{ activo: esActivo, error: tieneError }">Estado</div>
```

## Directivas personalizadas

Podemos crear nuestras propias directivas con `@Directive`:

```typescript
import { Directive, ElementRef, HostListener } from '@angular/core';

@Directive({ selector: '[appResaltar]' })
export class ResaltarDirective {
  constructor(private el: ElementRef) {}

  @HostListener('mouseenter') onEnter() {
    this.el.nativeElement.style.backgroundColor = 'yellow';
  }

  @HostListener('mouseleave') onLeave() {
    this.el.nativeElement.style.backgroundColor = null;
  }
}
```

## Conclusión

Las directivas dan gran flexibilidad al DOM. En el capítulo 5 hablaremos de los pipes.
