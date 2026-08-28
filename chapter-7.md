# Chapter 7 — Enrutado en Angular

El módulo de enrutado (`RouterModule`) permite construir aplicaciones de una sola página (SPA) con múltiples vistas.

## Configurar las rutas

```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { InicioComponent } from './inicio.component';
import { DetalleComponent } from './detalle.component';

const rutas: Routes = [
  { path: '', component: InicioComponent },
  { path: 'libro/:id', component: DetalleComponent },
  { path: '**', redirectTo: '' }
];

@NgModule({
  imports: [RouterModule.forRoot(rutas)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

## Router outlet y navegación

```html
<nav>
  <a routerLink="/">Inicio</a>
  <a [routerLink]="['/libro', 42]">Detalle</a>
</nav>

<router-outlet></router-outlet>
```

Navegación programática:

```typescript
this.router.navigate(['/libro', id]);
```

## Parámetros de ruta

```typescript
this.route.paramMap.subscribe(params => {
  const id = params.get('id');
});
```

## Guards

Protegen las rutas: `CanActivate`, `CanDeactivate`, `Resolve`, etc.

```typescript
export class AuthGuard implements CanActivate {
  canActivate(): boolean {
    return this.auth.estaLogeado();
  }
}
```

Aplicación en la ruta:

```typescript
{ path: 'panel', component: PanelComponent, canActivate: [AuthGuard] }
```

Desde Angular 15 los guards pueden ser funciones:

```typescript
export const authGuard: CanActivateFn = (_route, _state) =>
  inject(AuthService).estaLogeado();
```

## Lazy loading

```typescript
const rutas: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  }
];
```

El *lazy loading* divide el bundle: el módulo `admin` solo se descarga al navegar hasta él. Mídelo con el reporte de `ng build --source-map` o el análisis de bundle del Angular CLI.

## Rutas con parámetros y query params

```typescript
// Parámetros de ruta: /libro/42
this.route.paramMap.subscribe(params => {
  const id = params.get('id');
});

// Query params: /libro/42?vista=grid
this.route.queryParams.subscribe(q => {
  console.log(q['vista']);
});
```

Al navegar de una ruta a otra con el **mismo componente**, Angular reutiliza la instancia: por eso se usa `paramMap` (un `Observable`) en vez de `snapshot`.

## Resolvers

Carga datos **antes** de activar la ruta:

```typescript
{ path: 'libro/:id', component: DetalleComponent, resolve: { libro: libroResolver } }
```

## Estrategias de navegación

- `RouterModule.forRoot(rutas)` → historial HTML5.
- `RouterModule.forRoot(rutas, { useHash: true })` → rutas con `#` (útil en hosting estático).
- `RouterModule.forRoot(rutas, { preloadingStrategy: PreloadAllModules })` → carga los módulos perezosos en segundo plano.

## Conclusión

Con rutas, guards, resolvers y lazy loading tienes una SPA robusta. Capítulo 8: formularios.
