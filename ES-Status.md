# Estado de las pruebas

Lo que cada versión ya pasó. "En un radio" quiere decir un UV-5R Mini **NRFB V0.05, Hardware V1.7**, grabado por el cable K1 con Python. Los otros tipos no se probaron aquí.

| Versión | Cómo se probó |
| --- | --- |
| 0.6 | probada en el ordenador y en el emulador; aún no en un radio |
| 0.1, 0.2, 0.2.1, 0.3, 0.3.1, 0.5 | **sí, en un radio** |
| 0.2.2, 0.4, 0.4.1 | **probado en un radio** |

## Herramientas del sitio

| Herramienta | Estado |
| --- | --- |
| Asistente desde el navegador (copia, instalar, volver) | **probado en un radio** |
| Editor de canales: leer, editar, exportar | probado en el ordenador (pruebas en Node) |
| Editor de canales: grabar en el radio | **probado en un radio** (el mismo código del asistente) |
| Simulador | el firmware 0.5 de verdad, sin radio |

## CI

Cada envío a la rama `hacked-br` compila el firmware y ejecuta las pruebas de ordenador (bloqueo de transmisión, teclas, textos en los tres idiomas). Los sellos de abajo vienen directo de GitHub Actions.

[![HX CI](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml) [![Build](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml) [![Guard](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml) [![Pages](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml)

¿Encontraste un problema en un radio de verdad? Abre un [issue](https://github.com/fernandofatech/uv5r-mini-hacked/issues) con el tipo del radio (mantén 8 al encender) y la versión.
