# Novedades de la 0.5 **0.5**

> **Atención**
>
> La 0.5 se probó en el ordenador y en el emulador, **aún no en un radio**. Si quieres lo que ya pasó en un radio, quédate en la 0.3.1. Puedes probarlo todo en el [simulador](https://mini.moretes.com/es/simulador.html).

Todo lo que añade la 0.5, con su camino en el menú. El bloqueo de transmisión, los canales y los ajustes de tu radio no cambian; un radio que viene de la 0.4 empieza con los valores por defecto, que se comportan como la 0.4.

## Lado C y vigilancia triple

**MENU 7 es VIGIA.** El lado C es un tercer VFO o canal solo para escuchar. En la vigilancia triple el radio mira **A, B, A, C** (250 ms en el lado activo, 120 ms en cada uno de los otros). Las teclas y el PTT actúan en A y B.

- **MENU 7 5** `C = ATIVO`: copia el lado activo al C.
- **MENU 7 6** `TROCA C`: intercambia el C con el lado activo. Así se edita el C o se transmite en él.
- Un lado puede quedar **mudo** (vigilado: una señal solo aparece como `C: SINAL`, sin detenerse) o apagado.
- Mantener <kbd>4</kbd> sigue encendiendo y apagando la escucha.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_vigia.png" alt="Menú VIGIA con los tres lados" width="200"><br><sub>MENU 7: VIGIA</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_principal_3_lados.png" alt="Pantalla principal con los lados A, B y C" width="200"><br><sub>Tres lados en pantalla</sub></td></tr></table>

## Canal prioritario

**MENU 7 7**: <kbd>MENU</kbd> ahí guarda el canal actual como prioritario; ◀ ▶ eligen otro. Durante la escucha o el barrido el radio mira ese canal cada **2, 3, 5, 10 o 15 s** (**MENU 7 8**) y se queda en él mientras haya señal. Cualquier tecla o el PTT lo terminan.

## Barrido por lista y hallazgos

**MENU 0 1 9** elige qué recorre el barrido: solo la **zona** del lado, solo los canales **marcados para el barrido**, o **todos**. Mientras barre, la otra tarjeta muestra las últimas cuatro paradas (`ACHADOS 2`, hallazgos): frecuencia o canal, y cuántas veces paró ahí.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_varredura_achados.png" alt="Barrido con la lista de hallazgos" width="200"><br><sub>ACHADOS (hallazgos)</sub></td></tr></table>

## Espectro mini

**MENU 0 7 1 7** (LAYOUT): 30 barras alrededor de la frecuencia en lugar de la otra tarjeta. Solo aparece sin escucha doble o triple, sin barrido y sin nada recibiéndose.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_espectro_mini.png" alt="Espectro mini en la pantalla principal" width="200"><br><sub>Espectro mini</sub></td></tr></table>

## Batería y pantalla eco

El porcentaje de batería ya no salta: solo cambia después de que la lectura se quede 2 puntos lejos durante **10 s** (30 s para subir, 10 s en el cargador).

**MENU 0 7 1 8** enciende la **pantalla eco**: marco ámbar y la pantalla principal redibujada como mucho dos veces por segundo. Se enciende sola por debajo del **20 %** de batería.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_tela_eco.png" alt="Pantalla eco con marco ámbar" width="200"><br><sub>Pantalla eco</sub></td></tr></table>

## CW ID

**MENU 0 8 9**: tu indicativo en Morse, a 20 palabras por minuto, después de soltar el PTT, cada **5 a 30 min**.

- Viene **vacío**: con el indicativo vacío **no se envía nada**.
- Solo sale **dentro de 144-148 y 430-440 MHz**, por el mismo camino y con el mismo bloqueo de transmisión del PTT.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_cw_id.png" alt="Página CW ID con el indicativo vacío" width="200"><br><sub>MENU 0 8 9</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_cw_id_intervalo.png" alt="Intervalo del CW ID" width="200"><br><sub>Intervalo</sub></td></tr></table>

## TAREFAS (tareas): CPU y ESPERA

**MENU 0 9 4**: la pantalla de tareas mostraba la CPU al 99 % porque contaba el tiempo esperando a los circuitos del radio. Ahora son dos números: `CPU x%` (trabajo real) y `ESPERA y%` (esperas). Los nombres de las apps salen en el idioma elegido.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_tarefas_execucao.png" alt="Pantalla TAREFAS con CPU y ESPERA" width="200"><br><sub>TAREFAS</sub></td></tr></table>

## Idioma

**MENU 0 9 7** (IDIOMA / LANGUAGE): **portugués** (por defecto, también para quien actualiza), **inglés** o **español**. Cambia menús, ayuda, pistas, avisos, los motivos por los que el PTT no transmitió, los ajustes rápidos, los grupos de MAIS y los nombres de las apps. La fuente ganó Ñ, ¡ y ¿.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_menu_english.png" alt="Menú en inglés" width="200"><br><sub>English</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_idioma_espanol.png" alt="Página de idioma en español" width="200"><br><sub>Español</sub></td></tr></table>

## Tabla de caminos

| Camino | Qué es |
| --- | --- |
| MENU 7 | VIGIA: un lado, dos en pantalla, escucha doble, escucha triple |
| MENU 7 5 | C = ATIVO (C = activo) |
| MENU 7 6 | TROCA C (intercambiar C) |
| MENU 7 7 | canal prioritario |
| MENU 7 8 | intervalo del prioritario (2 a 15 s) |
| MENU 0 1 9 | lista del barrido: zona, marcados, todos |
| MENU 0 7 1 7 | LAYOUT: espectro mini |
| MENU 0 7 1 8 | pantalla eco |
| MENU 0 8 9 | CW ID: indicativo e intervalo |
| MENU 0 9 4 | TAREFAS (tareas) |
| MENU 0 9 7 | idioma |

---

Anterior: [Doble escucha y monitor](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/ES-Manual-Escuta-dupla) · Siguiente: [Radio FM](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/ES-Manual-Radio-fm)
