# Wheel Wise: plantilla de backend

Plantilla de un servidor en TypeScript que no llegó a desarrollarse. Tiene un solo commit, del 21 de marzo de 2024.

| | |
|---|---|
| Trabajo de grado | Prototipo web de un sistema de recomendación de compras de motocicletas |
| Autor | Robinson López Sanclemente |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--): prototipo final y versión más completa, con cliente y servidor<br>[C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master): extracción y carga del catálogo de motocicletas<br>[C39-wheelwiseDemo-backend](https://github.com/cardel-trabajos-de-grado/C39-wheelwiseDemo-backend): demostración inicial del backend<br>[C39-wheelwise](https://github.com/cardel-trabajos-de-grado/C39-wheelwise): primer frontend<br>[C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise): variante del primer frontend, con redirección tras el ingreso<br>[C39-wheel-whise-back](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-back): plantilla de backend sin desarrollar (este repositorio)<br>[C39-wheel-whise-](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-): interfaz alterna en Remix |
| Repositorio original | https://github.com/Verzach3/wheel-whise-back |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C39-wheelwise-web/ |

## De qué trata

El trabajo de grado construyó un prototipo web que recomienda motocicletas según las necesidades del comprador. La versión más completa es [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--), donde se describe el trabajo entero. El servidor del prototipo está en la carpeta `backend/` de ese repositorio.

## Cómo funciona

`src/index.ts` espera un segundo e imprime `Hello World`. No hay rutas, datos ni conexión con los demás repositorios.

## Tecnologías

TypeScript compilado con SWC, y nodemon para reiniciar el programa durante el desarrollo.

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hace falta Node.js.

```bash
npm install
npm run build
npm start
```

## Licencia

`package.json` declara MIT. No hay archivo de licencia.
