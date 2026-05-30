# AGENTS.md

Instrucoes para agentes que mantiverem este repositorio.

## Contexto

AuthorityKit e um projeto Roblox Luau. Priorize compatibilidade com Roblox Studio, Rojo, multiplayer seguro e codigo simples de manter.

## Regras principais

- Antes de alterar algo, entenda a estrutura atual do projeto.
- Consulte a documentacao oficial do Roblox quando houver duvida sobre APIs.
- O servidor deve ser autoritativo para moedas, inventario, progresso, recompensas e dados persistentes.
- O cliente deve cuidar de UI, input e feedback visual.
- Nunca aceite dados importantes enviados pelo cliente sem validacao no servidor.
- Nao crie RemoteEvents, RemoteFunctions, services ou UIs duplicadas sem verificar o que ja existe.
- Use `task.wait`, `task.spawn` e `task.delay` em vez de APIs antigas.
- Mantenha `--!strict` em scripts Luau.
- Evite refatoracoes grandes sem necessidade.

## Antes de finalizar mudancas

- Rode `powershell -ExecutionPolicy Bypass -File scripts/verify.ps1`.
- Teste no Roblox Studio quando a mudanca afetar runtime.
- Atualize README, docs ou changelog quando o contrato publico mudar.
