# ia-mcps — MCPs integradas no motor de IA (Reborn AI)

Quais MCPs o motor usa e como. O motor é offline-first (`ia-patterns`); as MCPs ampliam o que ele alcança, nunca são obrigatórias.

## O motor como servidor MCP (a construir)

- O motor expõe ferramentas MCP: `generate_pattern`, `generate_arrangement`, `alter_pattern`, `shift_pattern`, `list_styles`.
- O host (Muse) chama o motor por MCP; o motor responde com patterns/arranjos válidos (mesmo formato do `ia-patterns`).

## O motor como cliente MCP (as que existem)

- **GitHub MCP (existe):** buscar skills no repo de skills (`ia-arquitetura`) e código de referência (ORB-338X, Acid-Recall, upstream) — só leitura, só com rede.
- **Arquivos (existe):** ler a biblioteca de songs (`.rbs`/`.rbse`) para treinar o Markov e escrever os patterns gerados.
- **Memória (existe):** preferências do usuário (estilos, BPM, artistas) para os prompts do `.exe`.

## Regras

- Sem MCP, o motor funciona: o gerador local + o cache de skills bastam.
- MCPs novas (ex.: um servidor MCP de patterns da coleção) entram como ferramentas novas, sem mudar o motor.
- Nenhuma MCP recebe chave de API; chaves ficam no cofre (`ia-apis-opcionais`).
