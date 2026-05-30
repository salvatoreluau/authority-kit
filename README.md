# AuthorityKit

[![CI](https://github.com/salvatoreluau/authority-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/salvatoreluau/authority-kit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

AuthorityKit e um toolkit open source para experiencias Roblox que precisam de progresso, moedas, inventario e quests com o servidor como fonte de verdade.

O objetivo do projeto e ajudar desenvolvedores Roblox Luau a comecar com uma arquitetura multiplayer segura, facil de estudar e pronta para evoluir em jogos reais.

## Por que este projeto existe

Muitos projetos Roblox pequenos comecam com RemoteEvents permitindo que o cliente envie moedas, itens ou progresso diretamente. Isso funciona em testes locais, mas cria exploracoes obvias quando o jogo cresce.

AuthorityKit entrega um exemplo limpo de:

- RemoteFunctions e RemoteEvents criados em um contrato unico.
- Rate limit por jogador em chamadas vindas do cliente.
- Validacao de payload antes de tocar em estado importante.
- Moedas, inventario e quests atualizados somente no servidor.
- Persistencia com DataStoreService usando retries e `UpdateAsync`.
- Estrutura Rojo organizada para GitHub e Roblox Studio.
- Templates de issue, PR, roadmap, release e seguranca para manutencao open source.

## Estrutura

```text
src/
  ReplicatedStorage/
    AuthorityKit/
      Shared/
  ServerScriptService/
    AuthorityKitServer/
      Config/
      Services/
      AuthorityServer.server.luau
  StarterPlayer/
    StarterPlayerScripts/
      AuthorityKitClient.client.luau
docs/
scripts/
```

## Comeco rapido

1. Instale o Rojo.
2. Abra a pasta no VS Code ou outro editor.
3. Rode `rojo serve default.project.json`.
4. No Roblox Studio, conecte o plugin do Rojo ao servidor local.
5. Ative **Game Settings > Security > Enable Studio Access to API Services** para testar DataStores no Studio.
6. Aperte Play e veja os logs do cliente recebendo o snapshot do servidor.

Sem Rojo, voce ainda pode estudar os arquivos `.luau` e copiar a estrutura para `ReplicatedStorage`, `ServerScriptService` e `StarterPlayerScripts` manualmente.

## Contrato cliente-servidor

O cliente pode:

- Pedir um snapshot de dados com `RequestSnapshot`.
- Solicitar claim de uma quest com `ClaimQuest`.
- Receber `SnapshotUpdated` quando o servidor mudar dados.

O cliente nao pode:

- Definir moedas.
- Definir inventario.
- Marcar quest como completa.
- Enviar recompensa para si mesmo.

Essas regras ficam concentradas nos services de servidor.

## Exemplo de uso no servidor

```luau
local ServerScriptService = game:GetService("ServerScriptService")
local AuthorityKitServer = require(ServerScriptService.AuthorityKitServer.Server)
local services = AuthorityKitServer.GetServices()

services.QuestService:AddProgress(player, "Collect", "Part", 1)
services.CurrencyService:Add(player, "Coins", 25, "DailyReward")
services.InventoryService:GrantItem(player, "TrainingSword", 1, "QuestReward")
services.RemoteService:PushSnapshot(player)
```

## Documentacao

- [API Reference](docs/API.md)
- [Testing](docs/TESTING.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security model](docs/SECURITY_MODEL.md)
- [Roblox Studio testing](docs/ROBLOX_STUDIO_TESTING.md)
- [Usage example](docs/USAGE_EXAMPLE.md)

## Verificacao local

Este repositorio inclui uma verificacao simples em PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/verify.ps1
```

Ela confere arquivos obrigatorios, JSON do Rojo, `--!strict` nos scripts Luau e alguns padroes inseguros comuns.

## Manutencao open source

O repositorio inclui:

- `.github/workflows/ci.yml` para rodar a verificacao em pushes e pull requests.
- Templates de issue e pull request para triagem consistente.
- `.github/CODEOWNERS` apontando para `@salvatoreluau`.
- `wally.toml` com metadados de pacote Roblox.
- `CODE_OF_CONDUCT.md` e `SUPPORT.md` para regras de comunidade e suporte.
- `docs/MAINTENANCE.md` com processo de revisao, triagem e release.
- `docs/ROADMAP.md` com proximas entregas planejadas.
- `docs/GITHUB_SETUP.md` com descricao, topicos, issues iniciais e release sugerido.
- `docs/SECURITY_MODEL.md` com ameacas, limites de confianca e mitigacoes.
- `SECURITY.md` com politica para falhas de remotes, rewards e DataStore.

## Referencias oficiais

O design segue conceitos documentados no Roblox Creator Hub:

- Remote events and callbacks: https://create.roblox.com/docs/scripting/events/remote
- DataStore best practices: https://create.roblox.com/docs/cloud-services/data-stores/best-practices
- Luau type checking: https://create.roblox.com/docs/luau/type-checking
- Engine API reference: https://create.roblox.com/docs/reference/engine

## Roadmap

- Adaptador para ProfileStore ou outra biblioteca de perfil.
- Testes com TestEZ.
- UI demo opcional usando um HUD existente do jogo.
- Middleware para analytics de quests.
- Documentacao em ingles para aumentar alcance da comunidade.

## Licenca

MIT. Veja [LICENSE](LICENSE).
