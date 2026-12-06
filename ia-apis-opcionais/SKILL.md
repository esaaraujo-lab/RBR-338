# ia-apis-opcionais — APIs free opcionais (Reborn AI)

Opção do usuário incluir APIs free no motor de IA. O motor continua offline-first e funciona sem nenhuma chave.

## Regras

- **Opcional, por chave do usuário:** o usuário pode cadastrar chaves de APIs free (ex.: OpenAI free tier, Pollinations texto sem chave) numa opção desligada por padrão.
- **Sem chave, funciona:** sem nenhuma chave cadastrada, o motor gera tudo local (`ia-patterns`) — nenhuma função some.
- **Chaves no cofre, nunca em arquivo:** chaves vão no cofre de credenciais do Muse, nunca em código, `SKILL.md`, log ou backup.
- **Só sugestão:** a API só dá sugestões (ideias de pattern/arranjo); o gerador local é quem escreve o pattern final. Sem rede ou com erro, cai para o local sem erro.
- **Nada de login obrigatório:** o motor nunca exige login; a API só é chamada se o usuário ligou e cadastrou a chave.

## Aceite

- Com a opção desligada (padrão), nenhuma chamada de rede acontece.
- Com chave cadastrada e rede, a sugestão chega e o pattern final continua local.
