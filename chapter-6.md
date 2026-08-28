# Chapter 6 — Servicios e Inyección de Dependencias

Los servicios encapsulan lógica reutilizable (acceso a datos, cálculo, estado) y se inyectan en los componentes. La inyección de dependencias (DI) desacopla las clases y facilita los tests.

## Crear un servicio

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class LibrosService {
  private api = 'https://api.ejemplo.com/libros';

  constructor(private http: HttpClient) {}

  obtenerLibros(): Observable<Libro[]> {
    return this.http.get<Libro[]>(this.api);
  }
}
```

## Inyectar el servicio

```typescript
export class CatalogoComponent {
  libros: Libro[] = [];

  constructor(private librosService: LibrosService) {}

  ngOnInit() {
    this.librosService.obtenerLibros().subscribe(l => (this.libros = l));
  }
}
```

## Proveedores en el módulo

Cuando un servicio debe ser único para un módulo concreto, se declara en `providers` de ese módulo en lugar de `providedIn: 'root'`.

## Inyección jerárquica

Angular mantiene una jerarquía de inyectores. Declarar el servicio a nivel de componente lo hace visible solo para ese componente y sus descendientes.

```
Inyector raíz
 └── Inyector AppModule
      └── Inyector LazyModule
           └── Inyector CatalogoComponent
                └── (hijos de CatalogoComponent)
```

Un servicio declarado en `providedIn: 'root'` es un **singleton** en toda la app. Declarado en un componente, crea una **instancia nueva por cada instancia** del componente.

## Scenarios según el ámbito deseado

| Necesidad                           | Dónde declararlo          |
|-------------------------------------|---------------------------|
| Estado global compartido            | `providedIn: 'root'`      |
| Único por módulo                    | `providers` del módulo    |
| Por instancia de componente         | `providers` del componente |
| Aislado para tests / páginas        | Inyectores `@EnvironmentInjector` |

## Inyección con `inject()`

Desde Angular 14 puedes sustituir el constructor por la función `inject`, lo que simplifica las clases:

```typescript
import { inject } from '@angular/core';

export class CatalogoComponent {
  private librosService = inject(LibrosService);
}
```

## Buenas prácticas en servicios

- Mantén los servicios **sin estado** salvo que representen un store.
- Devuelve `Observable`s y deja que la plantilla use el pipe `async`.
- Expon los medios de la API con la palabra *Service* y las capas de estado con *Store/State*.
- No inyectes componentes en servicios: invierte la dirección.

## Conclusión

Con la DI tenemos código modular y testeable. En el capítulo 7 exploraremos el enrutado.
