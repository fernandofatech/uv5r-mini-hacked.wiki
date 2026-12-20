# Qual é o meu rádio?

O UV-5R Mini existe em mais de um tipo por dentro, com a mesma cara por fora. O arquivo de um tipo **nunca** pode ir no outro. Leva um minuto para descobrir.

## Passo a passo

1. Desligue o rádio.
2. Segure a tecla **8** e ligue. Por cerca de um segundo a tela mostra **5RMINI NRF** ou **5RMINI NRFB**.
3. Ligue de novo normalmente e abra MENU › Radio Info (no firmware de fábrica): anote a linha **Hardware** (precisa ser **V1.7**) e a linha **Firmware** (por exemplo V0.05).

*Ilustração, não é foto. A tela mostra o tipo por um segundo.* ([ilustração no site](https://mini.moretes.com/meu-radio.html))

## O que cada resultado quer dizer

| A tela mostra | Firmware de fábrica | O que fazer |
| --- | --- | --- |
| 5RMINI NRFB, Hardware V1.7 | V0.05 | [assistente](https://mini.moretes.com/instalar-navegador.html) ou [Python](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/Instalar#pelo-computador-com-python) com o tipo **NRFB V0.05** (o tipo dos testes no rádio) |
| 5RMINI NRFB, Hardware V1.7 | V0.04 | o mesmo, com o tipo **NRFB V0.04** (suportado nesta versão; não testado num rádio aqui) |
| 5RMINI NRF, Hardware V1.7 | V0.27 | a [ferramenta completa](https://mini.moretes.com/ferramenta/) do projeto original, que cobre o NRF V0.27; não testado aqui |
| Hardware V1.0 ou outra coisa | | não é coberto aqui: veja o projeto original |

> **Perigo**
>
> Um NRFB V0.05 que recebe o arquivo da V0.04 apaga o próprio firmware e não liga mais. Confira duas vezes.

## Ajuda para decidir

A versão interativa está no [site](https://mini.moretes.com/meu-radio.html). Resposta para cada combinação:

- **5RMINI NRFB + V0.05**: Use o tipo **NRFB V0.05** no [assistente](https://mini.moretes.com/instalar-navegador.html). É o tipo em que a Hacked Edition foi testada num rádio.
- **5RMINI NRFB + V0.04**: Use o tipo **NRFB V0.04** no [assistente](https://mini.moretes.com/instalar-navegador.html). Funciona nesta versão, mas não foi testado num rádio aqui.
- **5RMINI NRF + V0.27**: Use a [ferramenta completa](https://mini.moretes.com/ferramenta/), que cobre o **NRF V0.27**. Não foi testado num rádio aqui.
- **Qualquer outra combinação**: Pare aqui: esta combinação não é coberta. Confira de novo (Hardware precisa ser V1.7) ou veja o projeto original antes de gravar qualquer coisa.
