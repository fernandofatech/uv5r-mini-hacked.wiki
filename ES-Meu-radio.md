# ¿Cuál es mi radio?

El UV-5R Mini existe en más de un tipo por dentro, con el mismo aspecto por fuera. El archivo de un tipo **nunca** puede ir en el otro. Lleva un minuto descubrirlo.

## Paso a paso

1. Apaga el radio.
2. Mantén la tecla **8** y enciéndelo. Durante un segundo la pantalla muestra **5RMINI NRF** o **5RMINI NRFB**.
3. Enciéndelo de nuevo normalmente y abre MENU › Radio Info (en el firmware de fábrica): anota la línea **Hardware** (tiene que ser **V1.7**) y la línea **Firmware** (por ejemplo V0.05).

*Ilustración, no es foto. La pantalla muestra el tipo durante un segundo.* ([ilustración en el sitio](https://mini.moretes.com/es/meu-radio.html))

## Qué quiere decir cada resultado

| La pantalla muestra | Firmware de fábrica | Qué hacer |
| --- | --- | --- |
| 5RMINI NRFB, Hardware V1.7 | V0.05 | [asistente](https://mini.moretes.com/es/instalar-navegador.html) o [Python](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/ES-Instalar#desde-la-computadora-con-python) con el tipo **NRFB V0.05** (el tipo de las pruebas en el radio) |
| 5RMINI NRFB, Hardware V1.7 | V0.04 | lo mismo, con el tipo **NRFB V0.04** (soportado en esta versión; no probado en un radio aquí) |
| 5RMINI NRF, Hardware V1.7 | V0.27 | la [herramienta completa](https://mini.moretes.com/ferramenta/) del proyecto original, que cubre el NRF V0.27; no probado aquí |
| Hardware V1.0 u otra cosa | | no se cubre aquí: mira el proyecto original |

> **Peligro**
>
> Un NRFB V0.05 que recibe el archivo de la V0.04 borra su propio firmware y no enciende más. Compruébalo dos veces.

## Ayuda para decidir

La versión interactiva está en el [sitio](https://mini.moretes.com/es/meu-radio.html). Respuesta para cada combinación:

- **5RMINI NRFB + V0.05**: Usa el tipo **NRFB V0.05** en el [asistente](https://mini.moretes.com/es/instalar-navegador.html). Es el tipo en que la Hacked Edition se probó en un radio.
- **5RMINI NRFB + V0.04**: Usa el tipo **NRFB V0.04** en el [asistente](https://mini.moretes.com/es/instalar-navegador.html). Funciona en esta versión, pero no se probó en un radio aquí.
- **5RMINI NRF + V0.27**: Usa la [herramienta completa](https://mini.moretes.com/ferramenta/), que cubre el **NRF V0.27**. No se probó en un radio aquí.
- **Cualquier otra combinación**: Detente aquí: esta combinación no está cubierta. Compruébalo de nuevo (Hardware tiene que ser V1.7) o mira el proyecto original antes de grabar nada.
