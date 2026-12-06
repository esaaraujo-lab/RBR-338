# ia-pattern-web — Gerador de patterns na web (Reborn 338)

Integra o motor `ia-patterns` no app web (orb-web, wasm).

## Onde entra

- Mesmo núcleo Rust do standalone, compilado para wasm — mesmo botão "Gerar" no editor de pattern, mesmos controles (escala, densidade, seed).
- Roda no navegador, sem servidor próprio.

## Música completa

- "Gerar" tem dois modos: pattern avulso e MÚSICA COMPLETA — no modo completo, o motor gera os patterns + o arranjo (ordem, variação, fills) e monta a faixa no song mode, pronta para tocar do início ao fim.
- Controles do arranjo: estrutura, duração em compassos, frequência de fill, seed.

## Local vs online

- Offline-first: gera local no wasm, sem rede. Funciona com a rede desligada (testar com o navegador offline).
- Sugestão online (Pollinations texto, sem chave) só com a opção ligada e com rede; sem rede, cai para o local sem erro.
- Cuidar do tamanho do wasm: o motor não pode inflar o bundle além do orçamento do build web.

## Aceite

- "Gerar" funciona com o navegador offline.
- Mesma seed, mesmo pattern que no standalone.
- Sem regressão no tempo de carregamento do app web.
