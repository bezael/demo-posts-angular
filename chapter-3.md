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
```

## Conclusión

Eligiendo entre Input/Output, servicios o ViewChild según la complejidad, tendrás componentes desacoplados. Siguiente: directivas.
