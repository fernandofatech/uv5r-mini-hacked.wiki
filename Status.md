# Status dos testes

O que cada versão já passou. "Num rádio" quer dizer um UV-5R Mini **NRFB V0.05, Hardware V1.7**, gravado pelo cabo K1 com o Python. Os outros tipos não foram testados aqui.

| Versão | Como foi testada |
| --- | --- |
| 0.6 | testada no computador e no emulador; ainda não num rádio |
| 0.1, 0.2, 0.2.1, 0.3, 0.3.1, 0.5 | **sim, num rádio** |
| 0.2.2, 0.4, 0.4.1 | **testado num rádio** |

## Ferramentas do site

| Ferramenta | Estado |
| --- | --- |
| Assistente pelo navegador (backup, instalar, voltar) | **testado num rádio** |
| Editor de canais: ler, editar, exportar | testado no computador (testes em Node) |
| Editor de canais: gravar no rádio | **testado num rádio** (usa o mesmo código do assistente) |
| Simulador | o firmware 0.5 de verdade, sem rádio |

## CI

Cada envio para o ramo `hacked-br` compila o firmware e roda os testes de computador (trava de transmissão em cada região de radioamador, teclas, textos nos três idiomas). Os selos abaixo vêm direto do GitHub Actions.

[![HX CI](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/hx-ci.yml) [![Build](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/build.yml) [![Guard](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/guard.yml) [![Pages](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml/badge.svg?branch=hacked-br)](https://github.com/fernandofatech/uv5r-mini-hacked/actions/workflows/pages.yml)

Achou um problema num rádio de verdade? Abra uma [issue](https://github.com/fernandofatech/uv5r-mini-hacked/issues) com o tipo do rádio (segure 8 ao ligar) e a versão.
