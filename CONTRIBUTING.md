# Contributing

Obrigado por considerar contribuir com o AuthorityKit.

## Padroes de codigo

- Use Luau com `--!strict`.
- Mantenha o servidor autoritativo para dados importantes.
- Valide toda entrada recebida do cliente.
- Prefira `task.wait`, `task.spawn` e `task.delay`.
- Evite criar remotes fora de `RemoteService`.
- Atualize a documentacao quando alterar contratos publicos.

## Antes de abrir PR

Rode:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/verify.ps1
```

Se usar Rojo, tambem teste no Roblox Studio com pelo menos dois jogadores locais.

## Areas que mais precisam de ajuda

- TestEZ specs para services puros.
- Exemplos server-side de quests, combate e crafting.
- Documentacao em ingles.
- Revisoes de seguranca em RemoteEvents, DataStore e recompensas.
- Adaptadores para fluxos de perfil usados pela comunidade Roblox.
