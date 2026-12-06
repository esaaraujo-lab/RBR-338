# ia-master — Reborn AI: skill master (MEGA SKILL)

Roteia qualquer pedido da Reborn AI para a sub-skill certa — por link direto ou por slug — e permite criar QUALQUER TIMBRE NOVO a partir das sub-skills.

## Como criar um timbre novo

1. Escolha o **instrumento** (`instrumento:tb-303`, `instrumento:tr-808`, `instrumento:tr-909`, `instrumento:sampler`).
2. Escolha o **estilo** (`estilo:acid-house`, `estilo:techno`, ...) — ver `ia-estilos`.
3. Escolha a **receita de synth** (`synth:minimoog`, `synth:sh-101`, ...) — ver `ia-synth-*`: cada receita mapeia o timbre original para os knobs da 303 (waveform, cutoff, reso, env mod, decay, accent, slide) + FX.
4. Gere o pattern/arranjo com o motor (`ia-patterns`): notas na escala do estilo, variação e fills.
5. Consulte o **manual** certo (`manual:rebirth-rb338`, `manual:tb-303-roland`) quando o comportamento original estiver em dúvida.

## Sub-skills (link direto)

- Motor: `ia-patterns` (gerador local + arranjo), `ia-pattern-standalone`, `ia-pattern-web`.
- Arquitetura: `ia-arquitetura` (GitHub + jsDelivr + cache, motor Python silencioso, `.exe`), `ia-mcps`, `ia-apis-opcionais`.
- Conhecimento: `ia-estilos` (estilos eletrônicos), `ia-303-completa` (303 + notação), `ia-manual-rebirth` (manual ReBirth 2.0.1), `ia-tb303-roland` (TB-303 Roland Cloud).
- Synths (receitas de timbre na 303): `ia-synth-analog-mono`, `ia-synth-analog-poly`, `ia-synth-digital`, `ia-synth-303`.
- Pipeline: `ia-mp3-midi` (MP3 → MIDI → remix/inspirado).

## Slugs (índice em `index.json`)

Padrão: `<tipo>:<nome>` — `estilo:acid-house`, `artista:...`, `instrumento:tb-303`, `manual:rebirth-rb338`, `sample:...`, `synth:minimoog`, `skill:ia-patterns`. O `index.json` resolve cada slug para o arquivo da sub-skill (caminho no repo). Slugs novos entram no índice sem mudar o master.

## Regras

- Offline-first: o master e as sub-skills funcionam do cache local; o GitHub/jsDelivr só traz skills novas.
- VST não tem IA. O motor é standalone + web.
- Nenhuma chave obrigatória; APIs só opcionais (`ia-apis-opcionais`).
