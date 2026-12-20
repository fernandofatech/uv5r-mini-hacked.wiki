# Radio FM

El UV-5R Mini tiene un receptor de FM comercial aparte, dentro del procesador. La Hacked Edition lo usa de dos maneras.

## En el VFO

Ingrese una frecuencia entre 87,5 y 108 MHz en el VFO (por ejemplo `101500`). El lado pasa al ancho **FM comercial** (`WFM`) y suena la estación. La tarjeta muestra la intensidad de la señal y, cuando llega, el nombre de la estación por RDS. Al salir de 64 a 108 MHz el radio vuelve al receptor normal. **Solo recepción**: el PTT se rechaza ahí.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/main_wfm.png" alt="Lado A en FM comercial en el VFO" width="200"><br><sub>FM comercial en el VFO</sub></td></tr></table>

## La app RADIO FM

**Mantenga 0** (o **MENU 0 3 3**).

| Tecla | Hace |
| --- | --- |
| <kbd>▲</kbd> <kbd>▼</kbd> | 100 kHz hacia arriba o hacia abajo |
| <kbd>0</kbd> a <kbd>9</kbd> | ingresa la frecuencia |
| <kbd>=</kbd> | busca la siguiente estación |
| <kbd>*</kbd> <kbd>#</kbd> | volumen |
| <kbd>A/B</kbd> | cambia la pantalla de RDS |
| <kbd>EXIT</kbd> | sale |

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/app_fm.png" alt="App RADIO FM en 101.5 MHz" width="200"><br><sub>RADIO FM</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/app_fm_rds.png" alt="App RADIO FM con el texto del RDS" width="200"><br><sub>Con RDS</sub></td></tr></table>

El RDS decodifica, pero es débil con la antena corta: cerca de la emisora funciona mejor.

---

Anterior: [Novedades de la 0.5](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/ES-Manual-Novidades-0-5) · Siguiente: [Apps](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/ES-Manual-Apps)
