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

## Conclusión

Con la DI tenemos código modular y testeable. En el capítulo 7 exploraremos el enrutado.
