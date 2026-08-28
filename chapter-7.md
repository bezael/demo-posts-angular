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

## Lazy loading

```typescript
const rutas: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  }
];
```

## Conclusión

Con rutas, guards y lazy loading tienes una SPA robusta. Capítulo 8: formularios.
