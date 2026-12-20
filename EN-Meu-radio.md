# Which radio do I have?

The UV-5R Mini comes in more than one type inside, with the same look outside. The file for one type must **never** go into the other. It takes a minute to find out.

## Step by step

1. Switch the radio off.
2. Hold key **8** and switch it on. For about a second the screen shows **5RMINI NRF** or **5RMINI NRFB**.
3. Switch it on again normally and open MENU › Radio Info (on the stock firmware): note the **Hardware** line (it must be **V1.7**) and the **Firmware** line (for example V0.05).

*Illustration, not a photo. The screen shows the type for a second.* ([illustration on the site](https://mini.moretes.com/en/meu-radio.html))

## What each result means

| The screen shows | Stock firmware | What to do |
| --- | --- | --- |
| 5RMINI NRFB, Hardware V1.7 | V0.05 | [installer](https://mini.moretes.com/en/instalar-navegador.html) or [Python](https://github.com/fernandofatech/uv5r-mini-hacked/wiki/EN-Instalar#from-the-computer-with-python) with type **NRFB V0.05** (the type tested on a radio) |
| 5RMINI NRFB, Hardware V1.7 | V0.04 | the same, with type **NRFB V0.04** (supported in this release; not tested on a radio here) |
| 5RMINI NRF, Hardware V1.7 | V0.27 | the [full tool](https://mini.moretes.com/ferramenta/) of the original project, which covers NRF V0.27; not tested here |
| Hardware V1.0 or anything else | | not covered here: see the original project |

> **Danger**
>
> An NRFB V0.05 that gets the V0.04 file erases its own firmware and will not power on again. Check twice.

## Decision helper

The interactive version is on the [site](https://mini.moretes.com/en/meu-radio.html). Answer for each combination:

- **5RMINI NRFB + V0.05**: Use type **NRFB V0.05** in the [installer](https://mini.moretes.com/en/instalar-navegador.html). It is the type the Hacked Edition was tested on with a real radio.
- **5RMINI NRFB + V0.04**: Use type **NRFB V0.04** in the [installer](https://mini.moretes.com/en/instalar-navegador.html). It works in this release but was not tested on a radio here.
- **5RMINI NRF + V0.27**: Use the [full tool](https://mini.moretes.com/ferramenta/), which covers **NRF V0.27**. Not tested on a radio here.
- **Any other combination**: Stop here: this combination is not covered. Check again (Hardware must be V1.7) or see the original project before flashing anything.
