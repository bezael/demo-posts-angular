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

## Validadores personalizados

```typescript
export function passwordCoincide(g: FormGroup) {
  return g.get('pass')?.value === g.get('confirm')?.value
    ? null : { distinto: true };
}
```

## Conclusión

Los formularios reactivos te dan control total. En el capítulo 9: HTTP client y RXJS.
