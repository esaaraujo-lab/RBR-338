# RBR-338

Projeto paralelo do [Reborn 338](https://github.com/esaaraujo-lab/Reborn-338) —
recriação modular do ReBirth RB-338: as máquinas fiéis às originais, num rack
do Rebirth.

## As 4 máquinas RBR

| Máquina | Origem |
|---|---|
| RBR 303 | TB-303 — interface e funções do plugin Roland, motor reconstruído dos circuitos |
| RBR 808 | TR-808 — interface e funções do plugin Roland, motor reconstruído dos circuitos |
| RBR 909 | TR-909 — interface e funções do plugin Roland, motor reconstruído dos circuitos |
| RBR 707 | TR-707 — visual e funções da 707 no sampler (kits por estilo, LAST STEP, variações A–H) |

Fases: **1** webapp novo numa rota paralela ao Reborn atual (máquinas montadas
com as imagens dos plugins + funções); **2** instrumento fiel (motor novo
reconstruído a partir da especificação dos circuitos — o DSP ACB dos plugins
não é extraível como código). O Reborn atual não é tocado.

## Skills

Todas as 42 skills do Reborn + o master (`skill-master-reborn`) — 43 pastas.
Ler o master primeiro: `skill-master-reborn/SKILL.md`.

- `ia-*` (16) — Reborn AI: motor de geração, synths, entrada/saída.
- `qc-reborn-338` — certificação de tarefa terminada contra roadmap + plano.
- Dev (25, incl. o master de desenvolvimento) — motor, UI/arte, deploy,
  Actions, mobile, VST3, MIDI, bitcrusher/medidores, sampler/kit,
  manuais Roland, as 7 skills dos plugins Roland (`plugin-*`) e
  `pedidos-admin` (todos os pedidos do Elton).

## Duplicação — ler antes de editar

Este repo é a **cópia de trabalho do projeto paralelo**. A casa das skills de
dev continua sendo
[`esaaraujo-lab/reborn-dev-skills`](https://github.com/esaaraujo-lab/reborn-dev-skills)
e as skills `ia-*` vivem também em
[`esaaraujo-lab/reborn-ai-skills`](https://github.com/esaaraujo-lab/reborn-ai-skills).
Toda mudança numa skill nasce lá e é espelhada aqui — nunca editar só aqui.
