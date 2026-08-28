# Chapter 8 — Formularios en Angular

Angular ofrece dos enfoques para formularios: **plantilla** (template-driven) y **reactivos** (reactive forms). Cada uno tiene su uso recomendado.

## Formularios reactivos

Son más escalables y fáciles de testear. Basados en `ReactiveFormsModule`.

```typescript
import { FormGroup, FormControl, Validators } from '@angular/forms';

export class LoginComponent {
  form = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(6)])
  });

  enviar() {
    if (this.form.valid) {
      console.log(this.form.value);
    }
  }
}
```

Plantilla:

```html
<form [formGroup]="form" (ngSubmit)="enviar()">
  <input formControlName="email" type="email" />
  <input formControlName="password" type="password" />
  <button type="submit" [disabled]="form.invalid">Enviar</button>
</form>
```

## Validación de estado

```html
<p *ngIf="form.get('email')?.invalid && form.get('email')?.touched">
  Email no válido
</p>
```

Usamos métodos como `touched`, `dirty` y `valid` para controlar el estado.

## FormBuilder

Una forma más concisa:

```typescript
constructor(private fb: FormBuilder) {
  this.form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', Validators.required]
  });
}
```

`FormBuilder` organiza el estado en un árbol de `FormControl`, `FormGroup` y `FormArray`, lo que facilita formularios dinámicos.

## FormArray: listas dinámicas

Cuando un campo se repite (por ejemplo, múltiples teléfonos):

```typescript
this.form = this.fb.group({
  contactos: this.fb.array([this.nuevoContacto()])
});

nuevoContacto() {
  return this.fb.group({ nombre: '', telefono: '' });
}

agregarContacto() {
  (this.form.get('contactos') as FormArray).push(this.nuevoContacto());
}
```

```html
<div formArrayName="contactos">
  <div *ngFor="let c of contactos.controls; let i = index" [formGroupName]="i">
    <input formControlName="nombre" />
    <input formControlName="telefono" />
  </div>
</div>
```

## Validadores personalizados

```typescript
export function passwordCoincide(g: FormGroup) {
  return g.get('pass')?.value === g.get('confirm')?.value
    ? null : { distinto: true };
}
```

Para validadores asíncronos (p. ej. comprobar si un email ya existe) se devuelve un `Observable` y se usa `asyncValidator` en el control.

## Formularios dirigidos por plantilla

Ideal para formularios sencillos: la plantilla define los controles con `ngModel`.

```html
<form #f="ngForm" (ngSubmit)="enviar(f.value)">
  <input name="email" ngModel required email />
  <button type="submit" [disabled]="f.invalid">Enviar</button>
</form>
```

| Criterio          | Reactivos      | Template-driven |
|-------------------|----------------|-----------------|
| Escalabilidad     | Alta           | Baja            |
| Testeabilidad     | Alta           | Media           |
| Sintaxis          | TypeScript     | HTML            |
| Formularios dinámicos | Sencillos  | Complejos       |

## Monitorear cambios con `valueChanges`

```typescript
this.form.valueChanges.subscribe(valor => {
  this.estadoGuardado = false;
});
```

Puedes debouncear con RXJS para autoguardar sin saturar:

```typescript
this.form.valueChanges.pipe(
  debounceTime(500),
  distinctUntilChanged()
).subscribe(...);
```

## Conclusión

Los formularios reactivos te dan control total. Combínalos con `FormBuilder` y `FormArray` para escenarios complejos. En el capítulo 9: HTTP client y RXJS.
