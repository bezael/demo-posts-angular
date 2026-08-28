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

## Combinar flujos con RXJS

```typescript
this.productosService.getProductos().pipe(
  map(p => p.filter(x => x.stock > 0)),
  tap(lista => console.log('Productos disponibles', lista.length))
);
```

## Conclusión

Con HttpClient e interceptores la comunicación con el backend queda centralizada. Este cierra la saga introductoria de los nueve capítulos sobre Angular. ¡Sigue practicando!
