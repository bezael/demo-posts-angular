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

## Las nuevas directivas de control flow (Angular 17+)

Desde Angular 17 se recomienda usar el nuevo *control flow* en lugar de las directivas estructurales clásicas:

```html
@if (cargando) {
  <div>Cargando…</div>
} @else {
  <div>Contenido listo</div>
}

<ul>
  @for (item of items; track item.id) {
    <li>{{ item.nombre }}</li>
  } @empty {
    <li>No hay elementos</li>
  }
</ul>

@switch (estado) {
  @case ('ok') { <p>Correcto</p> }
  @default { <p>Desconocido</p> }
}
```

Ventajas: mejor rendimiento, `@empty` integrado y sintaxis más legible. En Angular 18+ las directivas clásicas (`*ngIf`, `*ngFor`) quedan deprecadas para componentes standalone.

## Directivas con inputs (estilo moderno)

Las directivas también pueden recibir inputs como un componente:

```typescript
@Directive({ selector: '[appTema]' })
export class TemaDirective {
  @Input() appTema: 'rojo' | 'azul' = 'azul';
  @Input('appTemaColor') color = '';
}
```

## Buenas prácticas

- Convierte en directiva cualquier comportamiento reutilizable que no necesita plantilla propia.
- Prefiere `HostBinding` y `HostListener` antes de tocar `ElementRef` directamente.
- Documenta los inputs y selectores de la directiva.
- Evita directivas que muten el DOM de formas difíciles de rastrear.

## Ejemplo completo

Una directiva de validación visual:

```html
<input appValidacionInmediata />
```

```typescript
@Directive({ selector: '[appValidacionInmediata]' })
export class ValidacionDirective {
  @HostBinding('class.is-invalid') invalido = false;

  constructor(private el: ElementRef) {}

  @HostListener('blur') onBlur() {
    this.invalido = !this.el.nativeElement.value;
  }
}
```

## Conclusión

Las directivas dan gran flexibilidad al DOM. Con el *control flow* moderno y las directivas propias bien diseñadas tendrás plantillas expresivas y limpias. En el capítulo 5 hablaremos de los pipes.
