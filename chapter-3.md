# Chapter 3 — Comunicación entre Componentes

En aplicaciones reales los componentes necesitan compartir información. Angular ofrece varios mecanismos para comunicarlos.

## Input y Output

El decorador `@Input` permite pasar datos de padre a hijo, y `@Output` permite emitir eventos del hijo al padre.

```typescript
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({ selector: 'app-hijo', template: `
  <p>{{ dato }}</p>
  <button (click)="emitir()">Enviar</button>
` })
export class HijoComponent {
  @Input() dato: string = '';
  @Output() cambio = new EventEmitter<string>();

  emitir() {
    this.cambio.emit('Nuevo valor');
  }
}
```

Uso desde el padre:

```html
<app-hijo [dato]="texto" (cambio)="recibir($event)"></app-hijo>
```

## Servicio compartido

Cuando la jerarquía es profunda, conviene usar un servicio con `BehaviorSubject`:

```typescript
@Injectable({ providedIn: 'root' })
export class CarritoService {
  private items = new BehaviorSubject<string[]>([]);
  items$ = this.items.asObservable();

  agregar(item: string) {
    this.items.next([...this.items.value, item]);
  }
}
```

## ViewChild y ViewChildren

Para acceder a un componente hijo de forma imperativa desde la clase del padre:

```typescript
@ViewChild(HijoComponent) hijo!: HijoComponent;
@ViewChildren(ListaComponent) lista!: QueryList<ListaComponent>;
```

Úsalo con moderación: la comunicación declarativa (Input/Output) es casi siempre preferible.

## Content projection

Permite insertar contenido desde el padre en un *slot* del componente hijo:

```typescript
@Component({ selector: 'app-tarjeta', template: `
  <div class="tarjeta">
    <ng-content select="[header]"></ng-content>
    <ng-content></ng-content>
  </div>
` })
export class TarjetaComponent {}
```

```html
<app-tarjeta>
  <h1 header>Título</h1>
  <p>Contenido de la tarjeta.</p>
</app-tarjeta>
```

## Momento óptimo para cada mecanismo

| Situación                        | Mecanismo sugerido        |
|----------------------------------|---------------------------|
| Padre → hijo simple              | `@Input`                  |
| Hijo → padre esporádico          | `@Output`                 |
| Jerarquía profunda o global      | Servicio con `BehaviorSubject` |
| Acceso imperativo al DOM/hijo    | `@ViewChild` / `TemplateRef` |
| Plantillas reutilizables         | Content projection        |

## Evitar fugas de memoria con la suscripción

Cuando uses `BehaviorSubject`, no olvides desuscribirte en `ngOnDestroy` o usar el operador `takeUntilDestroyed`:

```typescript
export class ListaComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit() {
    this.carrito.items$.pipe(takeUntil(this.destroy$)).subscribe(...);
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Señales versus Observables

Angular 16+ introduce **señales** (`signal`) como primer paso hacia el cambio de detección por grano fino. Para estado síncrono simple:

```typescript
import { signal, computed } from '@angular/core';

const items = signal<string[]>([]);
const total = computed(() => items().length);

queueMicrotask(() => items.update(l => [...l, 'item']));
```

Regla práctica: usa señales para estado síncrono en la UI y RXJS para flujos asíncronos y eventos.

## Conclusión

Eligiendo entre Input/Output, servicios o ViewChild según la complejidad, tendrás componentes desacoplados. Siguiente: directivas.
