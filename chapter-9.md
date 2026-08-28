# Chapter 9 — HttpClient y RXJS

Las aplicaciones modernas consumen APIs. Angular incluye `HttpClient` y aprovecha RXJS para manejar la asincronía.

## Configurar el módulo

```typescript
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [HttpClientModule]
})
export class AppModule {}
```

## Realizar peticiones

```typescript
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class ProductosService {
  constructor(private http: HttpClient) {}

  getProductos(categoria?: string): Observable<Producto[]> {
    let params = new HttpParams();
    if (categoria) params = params.set('cat', categoria);
    return this.http.get<Producto[]>('/api/productos', { params });
  }
}
```

## Interceptores

Los interceptores permiten modificar peticiones y respuestas a nivel global, ideal para añadir tokens:

```typescript
@Injectable()
export class TokenInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const clonada = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });
    return next.handle(clonada);
  }
}
```

Regístralo en `providers`:

```typescript
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: TokenInterceptor, multi: true }
]
```

## Manejo de errores

```typescript
this.http.get('/api/...')
  .pipe(
    catchError(err => {
      console.error('Error HTTP', err);
      return of([]);
    })
  )
  .subscribe();
```

Puedes tipar los errores según el código de estado para mostrar mensajes concretos al usuario.

## Peticiones en paralelo y secuenciales

```typescript
// Paralelas: todas a la vez
forkJoin({
  usuarios: this.api.getUsuarios(),
  permisos: this.api.getPermisos()
}).subscribe(res => console.log(res));

// Secuencial: cada una espera a la anterior
this.api.getUsuario(id).pipe(
  switchMap(user => this.api.getPosts(user.id))
).subscribe(posts => console.log(posts));
```

## RxJS y señales: cancelación automática

Con el pipe `async` o `takeUntilDestroyed` evitas que las peticiones sigan viviendo tras destruir el componente:

```typescript
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

ngOnInit() {
  this.productosService.getProductos()
    .pipe(takeUntilDestroyed())
    .subscribe(lista => (this.productos = lista));
}
```

## Tabla de operadores más usados

| Operador        | Función                          |
|-----------------|----------------------------------|
| `map`           | Transforma cada valor            |
| `switchMap`     | Cancela el flujo previo          |
| `mergeMap`      | Concatena flujos en paralelo     |
| `concatMap`     | Encadena en orden                |
| `tap`           | Efecto lateral (log/estado)      |
| `catchError`    | Captura y emite fallback         |
| `debounceTime`  | Espera un silencio               |
| `retry`         | Reintenta N veces                |

## Prácticas recomendadas

- Usa **interceptores** para auth y logging; no repitas ese código por servicio.
- Expone `Observable`s y suscríbete en la plantilla con `async`.
- Centraliza los *endpoints* en constantes o en cada servicio, no esparcidos.
- Para *uploads* usa `HttpEvent` y `progress` si necesitas barra de progreso.

## Conclusión

Con HttpClient, interceptores y RXJS la comunicación con el backend queda centralizada y reactiva. Este cierra la saga introductoria de los nueve capítulos sobre Angular. ¡Sigue practicando!
