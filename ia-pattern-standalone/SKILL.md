# ia-pattern-standalone — Gerador de patterns no standalone (Reborn 338)

Integra o motor `ia-patterns` no app standalone (orb-ui + orb-player).

## Onde entra

- No editor de pattern (Passo 6: `plugin_editor.rs`, `PluginNote`/`PluginPattern`/`App.plugin_patterns`).
- Botão "Gerar" no editor + controles: escala, densidade, seed, instrumento (303/808/909/sampler).
- O pattern gerado vai para `App.plugin_patterns` e toca pelo slot (`Command::ModuleMidi`); UNDO restaura o pattern anterior.

## Música completa

- "Gerar" tem dois modos: pattern avulso e MÚSICA COMPLETA — no modo completo, o motor gera os patterns + o arranjo (ordem, variação, fills) e monta a faixa no song mode, pronta para tocar do início ao fim.
- Controles do arranjo: estrutura, duração em compassos, frequência de fill, seed.

## Local vs online

- Gerador local em processo (Rust nativo) — é o padrão, sem rede.
- Sugestão online (Pollinations texto, sem chave) só atrás de uma opção desligada por padrão; sem rede, o botão gera local sem erro.

## Aceite

- "Gerar" funciona com a rede desligada e o pattern toca.
- Mesma seed, mesmo pattern que na web (para a mesma versão do motor).
- UNDO volta ao pattern anterior; nada é salvo sem o usuário confirmar.
