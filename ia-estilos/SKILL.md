# ia-estilos — Estilos de música eletrônica (Reborn AI)

Estilos que o motor (`ia-patterns`) conhece para gerar linhas de baixo, bass drum e patterns. Formato por estilo: BPM, baixo, bumbo, 303.

## Acid House / Acid Techno

- BPM 120–135. Baixo: linha 303 com slides longos e acentos fora do tempo, cutoff subindo. Bumbo: 4 no chão. 303: protagonista, ressonância alta.

## House / Deep House

- BPM 120–126. Baixo: notas longas e redondas, poucas notas por compasso. Bumbo: 4 no chão + clap no 2 e 4. 303: apoio, linhas curtas e discretas.

## Tech House

- BPM 122–128. Baixo: groove repetitivo, notas curtas e sincopadas. Bumbo: 4 no chão, hats abertos no contratempo. 303: riffs curtos e percussivos.

## Techno / Minimal

- BPM 125–140. Baixo: nota única repetida (off-beat) ou linha mínima. Bumbo: 4 no chão, pesado. 303: textura/efeito, poucas notas, muito filtro.

## Trance / Goa

- BPM 135–150. Baixo: sequência corrida de semicolcheias (off-beat, "rolling bass"). Bumbo: 4 no chão. 303: linhas rápidas e hipnóticas, arpejo.

## Drum & Bass / Breakbeat

- BPM 170–180 (174). Baixo: sub grave longo, poucas notas, reese. Bumbo: break quebrado (não 4 no chão). 303: raro; quando entra, é linha curta e agressiva.

## Electro

- BPM 110–130. Baixo: linhas funk com slides e acentos marcados. Bumbo: padrão eletro sincopado. 303: linhas melódicas com slides.

## Hard Techno / Hardcore

- BPM 140–160. Baixo: distorcido, notas curtas e agressivas. Bumbo: 4 no chão distorcido. 303: linhas ácidas e rápidas por cima.

## Como o motor usa

- Cada estilo é um preset de (escala, densidade, swing, padrão de bumbo, papel da 303). O `.exe` cria o prompt com estilo + BPM + artistas do estilo (`ia-arquitetura`).
