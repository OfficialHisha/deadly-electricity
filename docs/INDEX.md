# Deadly Electricity: AGENT INDEX

Mod de risco elétrico e chaveamento de geradores (`DeadlyElectricity`, **v1.0.3**, Workshop `3575959825`, fork mantido por `pch91`). Requer BepInEx + StationeersLaunchPad.

## Arquitetura (`src` na raiz)
- `BepinEx.cs`: entrypoint `[BepInPlugin("DeadlyElectricity", "Deadly Electricity", "1.0.3")]`, carrega config e aplica `harmony.PatchAll()`.
- `Configuration/`: `ModConfig.cs`, `ConfigurationHelper.cs` -> `BepInEx/config/DeadlyElectricity.cfg`.
- `Switching/`: `GeneratorSwitch.cs`, `GeneratorSwitchSync.cs` — adiciona `LogicType.On` a geradores avançados sem On/Off nativo (exclui modelos básicos sem porta de dados quando `RestrictBasicGenerators = true`).
- `Patches/`:
  - Rede/calor/dano: `CableNetworkOnPowerTickPatch.cs`, `AtmosphericsManagerThingAtmosphereTickPatch.cs`, `ItemOnUseItemPatch.cs`, `Util/CableHeatData.cs`, `Extensions/ThingExtensions.cs`.
  - Chave de gerador: `GeneratorLogicPatches.cs`, `GeneratorOutputPatches.cs`, `GeneratorPersistencePatches.cs`, `GeneratorSyncPatches.cs`, `GeneratorTooltipPatch.cs`.

## Invariantes (save e multiplayer)
- **Save removível:** estado desligado dos geradores é salvo apenas quando desligado em `ThingSaveData.States`; saves continuam abrindo sem o mod.
- **Multiplayer:** simulação de energia e IC10 rodam no host (clientes podem entrar sem o mod; clientes com o mod recebem feedback visual das pás/tooltips e leitura de `On`).

## Router e Build

| Tarefa | Ler |
|---|---|
| Mecânicas, tabela de geradores, todas as chaves do `.cfg` | [../README.md](../README.md) |
| Ferramentas horizontais (`ilspycmd`, LaunchPad, MCP host) | [../../MODDING-GUIDE.md](../../MODDING-GUIDE.md) |

```powershell
dotnet build DeadlyElectricity.csproj -c Release -p:StationeersDir="<pasta_do_jogo>"
```
