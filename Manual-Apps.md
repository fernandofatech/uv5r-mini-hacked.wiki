# Apps

Os apps ficam em **MENU 0 6** (APPS), em cinco grupos. A etiqueta à direita de cada linha diz o grupo: `RAD`, `VAR`, `ESC`, `FER`, `SIS`. Os apps de escuta também aparecem em **MENU 0 4** e os de Bluetooth em **MENU 0 5**.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v031_apps.png" alt="Lista de apps com as etiquetas dos grupos" width="200"><br><sub>A lista de apps</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v031_titulo_espectro.png" alt="Barra de título do app ESPECTRO+" width="200"><br><sub>Títulos em português</sub></td></tr></table>

Dentro de qualquer app, segure <kbd>LAMP</kbd> para ver as teclas dele. <kbd>EXIT</kbd> sai. Um toque em <kbd>#</kbd> é o <kbd>#</kbd> do app; segurar <kbd>#</kbd> liga a F do app.

## Rádio (RAD)

| App | O que faz |
| --- | --- |
| RADIO FM | FM comercial com RDS ([detalhes](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Manual-Radio-fm)) |
| CANAIS | a lista de canais; MENU escolhe um |
| COPIA FREQ | lê a frequência e o tom de um rádio transmitindo perto e põe no VFO |
| MARITIMO | os canais marítimos, só recepção |
| ZONAS | escolhe e monta zonas de canais |

## Varredura (VAR)

| App | O que faz |
| --- | --- |
| ESPECTRO | 64 passos em volta do VFO. Dígitos mudam o centro, <kbd>*</kbd> <kbd>#</kbd> o passo, <kbd>▲</kbd> <kbd>▼</kbd> andam, <kbd>=</kbd> ouve o centro, MENU vai para o pico |
| ESPECTRO+ | espectro com mais recursos |
| CASCATA | o espectro ao longo do tempo |
| LISTA FREQ | lista de frequências para varrer |

## Escuta (ESC)

| App | O que faz |
| --- | --- |
| MEDIDOR | medidor de sinal grande: dBm, unidades S, pico (<kbd>#</kbd> limpa), histórico e som de tique |
| OUVIDOS | o que foi ouvido por último, com há quanto tempo e por quanto tempo |
| METEOROLOGIA | os canais de tempo, com o mais forte destacado |
| MORSE | lê e treina CW |
| APRS | recebe pacotes e manda o seu farol (só dentro das faixas de TX) |
| SUB-GHZ | recebe controles remotos de 433 MHz (só recepção) |
| SAT, MPT 1327, MDC ID | satélites, sistemas troncalizados e identificação MDC, quando instalados |

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/app_spectrum.png" alt="App ESPECTRO" width="200"><br><sub>ESPECTRO</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/app_meter.png" alt="App MEDIDOR com -87 dBm" width="200"><br><sub>MEDIDOR</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/app_heard.png" alt="App OUVIDOS com a lista do que foi ouvido" width="200"><br><sub>OUVIDOS</sub></td></tr><tr><td align="center"><img src="https://mini.moretes.com/img/telas/app_weather.png" alt="App METEOROLOGIA" width="200"><br><sub>METEOROLOGIA</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/app_morse.png" alt="App MORSE" width="200"><br><sub>MORSE</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/app_channels.png" alt="App CANAIS" width="200"><br><sub>CANAIS</sub></td></tr></table>

## Ferramentas (FER)

Calculadora, cronômetro, metrônomo, referência de radioamador, nível, antena e jogos (Snake e outros). Apps sem grupo próprio caem aqui.

## Sistema (SIS)

| App | O que faz |
| --- | --- |
| INFO SISTEMA | bateria, calibração (`CALIB OK`), memória, canais usados, trava, tempo ligado, versão e build. Também em SOBRE e <kbd>1</kbd> |
| TAREFAS | apps abertos em segundo plano |
| FIND HUB | experimental, desligado por padrão |

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/app_sysinfo.png" alt="Tela INFO SISTEMA" width="200"><br><sub>INFO SISTEMA</sub></td></tr></table>

## Instalar outros apps (a prateleira)

Além dos que vêm no firmware, a comunidade do projeto original mantém dezenas de apps no repositório [UV-5R-Mini-Apps](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps). Eles entram na memória externa do rádio, sem regravar o firmware:

1. Rádio ligado na tela principal, cabo encaixado (ou Bluetooth pareado).
2. Abra a [página de apps](https://mini.moretes.com/ferramenta/remote.html#apps) no Chrome ou no Edge.
3. Conecte, escolha os apps e mande instalar.
4. Aperte **MENU no rádio** quando ele pedir.

Pelo terminal, `tools/radio_update.py shelf` faz o mesmo. Todo app passa pela mesma trava de transmissão: nenhum consegue transmitir fora das faixas de radioamador da região escolhida, e nenhum app pode trocar a região.

## App inicial

**MENU 0 9 3** escolhe um app para ser a tela de entrada do rádio (por exemplo, o MEDIDOR para quem caça raposa).

---

Anterior: [Rádio FM](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Manual-Radio-fm) · Próxima: [Tela, temas e energia](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Manual-Temas)
