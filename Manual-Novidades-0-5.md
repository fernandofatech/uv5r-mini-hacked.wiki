# Novidades da 0.5 **0.5**

> **Atenção**
>
> A 0.5 foi testada no computador e no emulador, **ainda não num rádio**. Se você quer o que já passou num rádio, fique na 0.3.1. Dá para experimentar tudo no [simulador](https://mini.moretes.com/simulador.html).

Tudo o que a 0.5 acrescenta, com o caminho no menu. A trava de transmissão, os canais e os ajustes do seu rádio não mudam; um rádio que vem da 0.4 começa com o padrão, que se comporta como a 0.4.

## Lado C e vigia tripla

**MENU 7 é a VIGIA.** O lado C é um terceiro VFO ou canal só para escutar. Na escuta tripla o rádio olha **A, B, A, C** (250 ms no lado ativo, 120 ms em cada um dos outros). As teclas e o PTT agem em A e B.

- **MENU 7 5** `C = ATIVO`: copia o lado ativo para o C.
- **MENU 7 6** `TROCA C`: troca o C com o lado ativo. É assim que se edita o C ou se transmite nele.
- Um lado pode ficar **mudo** (vigiado: um sinal só aparece como `C: SINAL`, sem parar nele) ou desligado.
- Segurar <kbd>4</kbd> continua ligando e desligando a escuta.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_vigia.png" alt="Menu VIGIA com os três lados" width="200"><br><sub>MENU 7: VIGIA</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_principal_3_lados.png" alt="Tela principal com os lados A, B e C" width="200"><br><sub>Três lados na tela</sub></td></tr></table>

## Canal prioritário

**MENU 7 7**: <kbd>MENU</kbd> nele grava o canal atual como prioritário; ◀ ▶ escolhem outro. Durante a escuta ou a varredura o rádio olha esse canal a cada **2, 3, 5, 10 ou 15 s** (**MENU 7 8**) e fica nele enquanto houver sinal. Qualquer tecla ou o PTT encerram.

## Varredura por lista e achados

**MENU 0 1 9** escolhe o que a varredura percorre: só a **zona** do lado, só os canais **marcados para a varredura**, ou **todos**. Enquanto varre, o lugar do outro cartão mostra os últimos quatro achados (`ACHADOS 2`): frequência ou canal, e quantas vezes parou ali.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_varredura_achados.png" alt="Varredura com a lista de achados" width="200"><br><sub>ACHADOS</sub></td></tr></table>

## Espectro mini

**MENU 0 7 1 7** (LAYOUT): 30 barras em volta da frequência no lugar do outro cartão. Só aparece sem escuta dupla ou tripla, sem varredura e sem nada sendo recebido.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_espectro_mini.png" alt="Espectro mini na tela principal" width="200"><br><sub>Espectro mini</sub></td></tr></table>

## Bateria e tela eco

A porcentagem da bateria não pula mais: ela só muda depois de a leitura ficar 2 pontos longe por **10 s** (30 s para subir, 10 s no carregador).

**MENU 0 7 1 8** liga a **tela eco**: moldura âmbar e a tela principal redesenhada no máximo duas vezes por segundo. Ela liga sozinha abaixo de **20 %** de bateria.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_tela_eco.png" alt="Tela eco com moldura âmbar" width="200"><br><sub>Tela eco</sub></td></tr></table>

## CW ID

**MENU 0 8 9**: o seu indicativo em Morse, a 20 palavras por minuto, depois de soltar o PTT, a cada **5 a 30 min**.

- Vem **vazio**: com o indicativo vazio **nada é enviado**.
- Só sai **dentro de 144-148 e 430-440 MHz**, pelo mesmo caminho e com a mesma trava de transmissão do PTT.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_cw_id.png" alt="Página CW ID com o indicativo vazio" width="200"><br><sub>MENU 0 8 9</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_cw_id_intervalo.png" alt="Intervalo do CW ID" width="200"><br><sub>Intervalo</sub></td></tr></table>

## TAREFAS: CPU e ESPERA

**MENU 0 9 4**: a tela de tarefas mostrava a CPU em 99 % porque contava o tempo parado esperando os circuitos do rádio. Agora são dois números: `CPU x%` (trabalho de verdade) e `ESPERA y%` (esperas). Os nomes dos apps saem no idioma escolhido.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_tarefas_execucao.png" alt="Tela TAREFAS com CPU e ESPERA" width="200"><br><sub>TAREFAS</sub></td></tr></table>

## Idioma

**MENU 0 9 7** (IDIOMA / LANGUAGE): **português** (o padrão, também para quem atualiza), **inglês** ou **espanhol**. Muda menus, ajuda, dicas, avisos, os motivos de o PTT não transmitir, os ajustes rápidos, os grupos do MAIS e os nomes dos apps. A fonte ganhou Ñ, ¡ e ¿.

<table><tr><td align="center"><img src="https://mini.moretes.com/img/telas/v05_menu_english.png" alt="Menu em inglês" width="200"><br><sub>English</sub></td><td align="center"><img src="https://mini.moretes.com/img/telas/v05_idioma_espanol.png" alt="Página de idioma em espanhol" width="200"><br><sub>Español</sub></td></tr></table>

## Tabela de caminhos

| Caminho | O que é |
| --- | --- |
| MENU 7 | VIGIA: um lado, dois na tela, escuta dupla, escuta tripla |
| MENU 7 5 | C = ATIVO |
| MENU 7 6 | TROCA C |
| MENU 7 7 | canal prioritário |
| MENU 7 8 | intervalo do prioritário (2 a 15 s) |
| MENU 0 1 9 | lista da varredura: zona, marcados, todos |
| MENU 0 7 1 7 | LAYOUT: espectro mini |
| MENU 0 7 1 8 | tela eco |
| MENU 0 8 9 | CW ID: indicativo e intervalo |
| MENU 0 9 4 | TAREFAS |
| MENU 0 9 7 | idioma |

---

Anterior: [Escuta dupla e monitor](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Manual-Escuta-dupla) · Próxima: [Rádio FM](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Manual-Radio-fm)
