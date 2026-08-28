# Chapter 1 — Introducción a Angular

Angular es un framework de desarrollo de aplicaciones web mantenido por Google. A diferencia de otras librerías, Angular es una plataforma completa que incluye enrutado, formularios, HTTP client y herramientas de construcción en un solo paquete.

## ¿Por qué Angular?

- **TypeScript por defecto**: tipado estático desde el inicio.
- **Inyección de dependencias**: arquitectura limpia y testeable.
- **RXJS integrado**: programación reactiva para manejar flujos asíncronos.
- **CLI potente**: scaffolding, build y tests con un solo comando.

## Primeros pasos

Para instalar el CLI:

```bash
npm install -g @angular/cli
ng new mi-app
cd mi-app
ng serve
```

Esto levanta el servidor de desarrollo en `http://localhost:4200`.

## La estructura de un proyecto

```
mi-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.module.ts
│   │   └── ...
│   ├── index.html
│   └── main.ts
└── angular.json
```

## Angular vs. otras opciones

Para tomar perspectiva conviene comparar con el resto del ecosistema:

| Aspecto          | Angular        | React         | Vue          |
|------------------|----------------|---------------|--------------|
| Lenguaje         | TypeScript     | JS/TS         | JS/TS        |
| Enrutado         | Integrado      | Librería      | Librería     |
| DI / RXJS        | Integrado      | Exteriores    | Exteriores   |
| Rendimiento      | Bueno          | Muy bueno     | Muy bueno    |
| Curva de aprendizaje | Alta      | Media         | Baja         |

> **Nota**: Angular apuesta por una batería completa de soluciones "todo en uno". Si prefieres elegir piezas sueltas, React o Vue serán más flexibles.

## Comandos útiles del CLI

| Comando                        | Descripción                          |
|--------------------------------|--------------------------------------|
| `ng serve`                     | Lanza el servidor de desarrollo      |
| `ng generate component x`      | Crea un componente con scaffolding   |
| `ng generate service x`        | Crea un servicio                     |
| `ng build`                     | Compila para producción              |
| `ng test`                      | Ejecuta los tests unitarios (Karma)  |
| `ng e2e`                       | Ejecuta los tests end-to-end         |
| `ng add @angular/material`     | Añade una librería y su configuración|

## Recomendaciones de configuración

Para empezar con buen pie:

```bash
ng new mi-app --style=scss --routing --strict
```

- `--style=scss` aprovecha variables y anidamiento de Sass.
- `--routing` genera el módulo de rutas (`AppRoutingModule`).
- `--strict` activa el tipo de modo estricto (recomendado por el equipo de Angular).

Activa además el tipo de Angular ESLint para detectar malas prácticas en el editor:

```bash
ng add @angular-eslint/schematics
```

## Errores frecuentes al empezar

- **Olvidar importar `BrowserModule`** en el módulo raíz: la app no arranca.
- **No cerrar el `AppComponent`**: si falta el selector en `index.html`, la pantalla aparece en blanco.
- **Puerto ocupado**: `ng serve` usa el 4200; cámbialo con `ng serve --port 4300`.

## Conclusión

En este primer capítulo configuramos nuestro entorno y entendemos el porqué de Angular. En el siguiente capítulo exploraremos los componentes.
