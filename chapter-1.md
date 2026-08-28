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

## Conclusión

En este primer capítulo configuramos nuestro entorno y entendemos el porqué de Angular. En el siguiente capítulo exploraremos los componentes.
