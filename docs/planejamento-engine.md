# Caju: planejamento da engine 3D em Swift (v2)

> **Status:** v2, integra o plano original, a discussão de arquitetura com o Argon e as decisões do dono (2026-11-14). Justificativas detalhadas ficam nos [ADRs](adr/README.md); este documento é a **visão atual**. O rascunho `engine-swift-especificacao.md` continua como **catálogo de requisitos**, não como contrato: qualquer restrição dele pode ser trocada por algo melhor.
> Estimativas marcadas com (?) não foram medidas. **M0 implementado** (pacote, CI, host, `CajuMath` primitivo, depois completo pela P-1; [ADR 0010](adr/0010-fundacao-m0.md)); os demais módulos são só declarados.
> Padrões e regras de documentação viva: [`CLAUDE.md`](../CLAUDE.md) e [`docs/standards/`](standards/README.md). **Este documento deve ser atualizado a cada mudança que altere escopo, ordem, marcos, riscos ou decisões.**
> Histórico: [discussao-arquitetura-argon.md](discussao-arquitetura-argon.md).

## 1. Resumo
- Engine 3D mobile-first em Swift (iOS, Android, macOS para desenvolvimento), ECS próprio, UI declarativa estilo SwiftUI, leve e medida desde o primeiro módulo.
- **Antes de tudo:** M-1 (qualidade e padrões: standards, skills, specs) e só depois M0 ([ADR 0009](adr/0009-qualidade-e-padroes.md)).
- **GPU:** RHI próprio (Metal + Vulkan), shaders Slang offline ([ADR 0001](adr/0001-rhi-proprio.md)).
- **UI:** DSL SwiftUI-like, reatividade em lote por View, núcleo retido próprio ([ADR 0002](adr/0002-ui-declarativa.md)).
- **ECS:** 100 % Swift, híbrido (arquétipos + sparse), agendador single-thread primeiro com grafo de acesso desde o início ([ADR 0003](adr/0003-ecs-e-agendador.md)).
- **Scripts:** só embarcados e só no futuro; Luau quando vier ([ADR 0004](adr/0004-scripts.md)).
- **Dependências:** livres com critério; Foundation completo fora do caminho quente ([ADR 0005](adr/0005-dependencias-e-foundation.md)).
- **Execução:** M-1 → M0 → tracer bullet + núcleos puros em paralelo → gate → trilhas por módulo ([ADR 0006](adr/0006-ordem-de-execucao.md)).
- **Aparelhos:** Galaxy S22 e iPhone 16 Pro; iOS 17 / Android API 29 ([ADR 0007](adr/0007-plataformas-e-aparelhos.md)). Android com Game Thread própria ([ADR 0008](adr/0008-android-game-thread.md)).

## 2. Princípios
1. Dados primeiro, sem alocação no caminho quente (arenas por quadro, `~Copyable`, `Span`).
2. Pague só pelo que usa: módulos opcionais por *package traits*; tamanho de binário medido em CI.
3. Núcleo puro e testável sem GPU/janela (Linux no CI).
4. Interfaces validadas por código real (tracer bullet) antes de abrir muitas trilhas.
5. Extensão por protocolo/plugin, nunca por *fork*.
6. Medir cedo: benchmarks de ECS, layout, draw calls e quadro em aparelho.
7. Dado externo é hostil: limites e *fuzz* nos parsers desde o primeiro commit.
8. Documentação viva: atualizada no mesmo PR que muda o que ela descreve.

## 3. Swift idiomático
- **Swift 6.2+**, concorrência estrita; Swift Testing; Swift SDK para Android desde o M0.
- **Parameter packs** para `Query`/`SystemParam`/`ViewBuilder` (com PoC e fallback de overloads, ADR 0003); **macros** (`@Component`, `@Message`, `@Resource`, `#shader`) para registro e reflexão estática; **`~Copyable`/`~Escapable`** para handles únicos, encoders e tokens; **`Span`/`MutableSpan`/`InlineArray`** em colunas e buffers; **typed throws** em loaders/parsers; **`sending`/`Sendable`** nas fronteiras.
- Evitar no caminho quente: `any Protocol`, `class` por entidade/componente, `Dictionary<String,_>` por quadro, `Codable` em assets pesados, `async/await` no laço.
- **Threads:** iOS/macOS laço por *display link*; **Android com Game Thread própria** (ADR 0008). O `World` é isolado por disciplina e tipos, não por ator.
- Estilo de sistema: função livre com parâmetros tipados (`Res`, `Query`, `Commands`), ordenação por `.before/.after/.runIf`.

## 4. Escopo
| Perfil | Conteúdo |
|---|---|
| **MVP** | Core/ECS/agendador, Math, Scene, Platform (iOS/Android/macOS), Input (toque + gestos básicos), RHI + Render (PBR simples, unlit, luz direcional, 1 sombra, skinning, instancing), Assets (glTF/KTX2, handles, hot reload local), Anim (clipes, player, crossfade, máscaras), UI (DSL + layout + texto latino + widgets básicos), Log/Diag, Testing, Tools (texture, validate-gltf, manifest básico), áudio via `miniaudio` |
| **v1.0** | + BVH/raycast/kinematic, rede, texto completo (RTL/CJK/emoji), acessibilidade nativa, i18n, ToonMaterial, LOD, quirks remotos, conteúdo remoto |
| **Opcional (traits)** | Camera rig/virtual cameras, máquina de estados de animação, Draco, `ViewportNode`, scripting (Luau), DoF, projeções avançadas, física dinâmica |

Adiados: camera rig completo (só `Follow`/`Orbit` sobre o protocolo `CameraBehavior`), Grid CSS, templates XML, `MeshMerge`/`AtlasMerge`, API dinâmica do `World`, WASM.

## 5. Módulos
```
Camada 0 (puros):   CajuMath   CajuCore(ECS, agendador, log)   CajuCollections
Camada 1 (puros):   CajuAssetsCore(parsers)  CajuText(shaping/medida)  CajuUILayout  CajuPhysicsSpatial(BVH)
Camada 2:           CajuPlatform  CajuRHI (+ Metal, + Vulkan)
Camada 3:           CajuScene CajuInput CajuRender CajuAssets CajuAnim CajuAudio CajuUI CajuPhysics
Camada 4:           CajuNet CajuTesting CajuTools CajuScripting(futuro)
```
Dependências só para baixo; cada módulo compila e testa isolado; sem conceitos de jogo específico nos módulos.

## 6. UI
Resumo (detalhes no ADR 0002): DSL → núcleo retido (`CajuUICore`) → layout puro → display list ([contrato U-1](briefs/u-1.md), [ADR 0026](adr/0026-ui-display-list-e-dsl.md), proposto) → RHI (SDF para retângulos/sombras, MSDF para texto, ≤ 40 draw calls). `@State` em slot table, tracking por View com `body` em lote no fim do quadro, propriedades de desenho ligadas direto ao nó. Quadro sem mudança custa só uma checagem de sujeira. Hot reload: *previews* offscreen no macOS (`ViewPreview`) e, no futuro, UI como dado. Equivalência Compose documentada (`Column`≈`VStack`, `remember`≈`@State`, `LaunchedEffect`≈`.task`). Acessibilidade: campos `role/label` no nó desde o início; espelho nativo na v1.0.

## 7. Leveza e performance
- Arquétipos SoA, *change ticks*, arenas por quadro, handles numéricos, propagação de transform por subárvore suja.
- Render: mundo de render separado com extração, *frame graph* com aliasing de memória, forward com MSAA e attachments transitórios, instancing/batching automáticos, ASTC/KTX2, geometria quantizada + meshopt, pipelines pré-compiladas e cache de PSO persistido, `UploadBudget`, modo reativo sem *submit* quando nada muda.
- Animação: amostragem SIMD, taxa reduzida, *cull* fora da tela, skinning na GPU.
- Build: traits, *dead stripping*, `-Osize` fora do caminho quente; medir tempo de compilação (packs/macros) no CI.
- Benchmarks em CI desde o primeiro módulo; regressão > 10 % bloqueia merge. Metas: NFR-008 (ECS), NFR-009 (layout), draw calls, p50/p95 de quadro nos aparelhos de referência (ver `docs/standards/performance.md`).

## 8. Plano de execução
### M-1: qualidade e padrões (antes de qualquer trabalho de engine)
Nenhuma sessão de engine começa antes de este passo ser aceito (merge). Entregas:
1. **`CLAUDE.md`** com regras fixas e mapa dos documentos.
2. **`docs/standards/`**: código Swift, testes, performance, PR e *definition of done*, documentação viva.
3. **Skills do projeto** em `.claude/skills/`: `caju-docs-sync` (manter docs, ADRs e standards atualizados a cada mudança), `caju-swift-quality`, `caju-testing`, `caju-new-module`.
4. **Avaliação de skills/specs de terceiros** (formatadores, linters, guias de Swift e concorrência, skills públicas): ler, checar licença e origem e adotar só o que for revisado, com versão fixada; nada é executado sem revisão (ADR 0009).
5. **Impor no CI no M0** o que for automatizável (swift-format, lint, `-warnings-as-errors`, TSan, tamanho, benchmarks).
Primeira versão de 1 a 4 já está no PR #1. Avaliação de terceiros concluída em 2026-11-14: adotadas `swift-concurrency-pro` e `swift-testing-expert` (versão fixada, ver `docs/standards/README.md`); falta o aceite do dono do M-1.

### M0: fundação (sequencial, 1 sessão) — **entregue**
Estado: ver [ADR 0010](adr/0010-fundacao-m0.md). Entregue: `Package.swift` com 22 targets de módulo (+ `CajuBenchmarks`), CI (lint, Linux, macOS/iOS; Android e host Apple experimentais), `Hosts/Apple`, `CajuMath` (`Vec2/3/4`, `Quat`, `Mat4`), `CajuTesting` (PRNG semeável, fuzz), `caju-bench`, `CODEOWNERS`, prefixo `Caju*`. Pendente após M0: tornar `android` e `apple-host` obrigatórios; linha de base de benchmark em aparelho; swift-format já imposto, SwiftLint avaliado e não adotado.

Escopo original:
`Package.swift` com todos os targets (trancado depois), CI Linux/macOS + build iOS/Android aplicando os padrões do M-1, host iOS/macOS, tipos primitivos de `CajuMath`, `CODEOWNERS`, template de PR com o *definition of done*, harness de benchmark e fuzz, renomear prefixo `Caju*`.

### Onda 0.5: em paralelo (≈ 8 sessões)
| Trilha | Módulo(s) | Entrega |
|---|---|---|
| **TB-1** | `CajuCore`, `CajuScene` | ECS mínimo híbrido, `Query` com PoC de packs + SIL, agendador single-thread com validação de acesso, mensagens, estados, tempo, `componentID` estático por protocolo (macro `@Component(id:)` entra em PR dedicado do `Package.swift` com `swift-syntax`; [ADR 0014](adr/0014-ecs-query-e-component.md), [ADR 0030](adr/0030-macro-component.md)), Transform/hierarquia |
| **TB-2** | `CajuPlatform`, `CajuRHI`, backend Metal | Janela iOS/macOS, RHI com render pass + transient + frame graph, Slang → MSL, cubo e botão com texto em aparelho real. **Fases 1 a 3 entregues no simulador: contrato, backend null, backend Metal, host Apple, demo cubo + botão, goldens e 50 ciclos (ΔRSS 0,14 MB no Mac) ([ADR 0015](adr/0015-contrato-rhi-e-platform.md), [brief](briefs/tb-2.md)); iPhone 16 Pro medido na S-0 (ΔRSS 0,016 MB, soak 5 min, toque; [ADR 0020](adr/0020-gate-da-onda-0-5.md)); falta aliasing por heap (vai para a R-1)** |
| **TB-Android** | Platform Android, backend Vulkan | NativeActivity em Swift, Game Thread, Vulkan próprio no S22+; **limite de 3 dias** ([ADR 0011](adr/0011-kill-criteria-tb-android.md)). **Estado (2026-11-13):** triângulo Vulkan em Swift rodando no S22+ com Game Thread própria ([ADR 0019](adr/0019-host-android-build-e-link.md), `Hosts/Android`); backend `CajuRHI` completo em Vulkan na **V-1** ([brief](briefs/v1-vulkan.md), [ADR 0024](adr/0024-vulkan-vma-e-sincronizacao.md)): conformidade 6/6 igual ao Metal no S22+ (2026-11-15), swapchain com rotação e Home/volta, camada de validação no APK de depuração; falta o CI do APK |
| **P-1** | `CajuMath` completo | SIMD, interseções, cor, easing, testes de propriedade (**entregue**: código, testes e benchmarks no `caju-bench`; medidas em M1 no README do módulo, falta linha de base em aparelho) |
| **P-2** | `CajuAssetsCore` | glTF (validação rigorosa), KTX2/Basis, meshopt, PNG/JPEG, *fuzz*. Feito em Swift puro, exceto transcodificação Basis/Zstd e pixels JPEG (pendentes; ADR 0017) |
| **P-3** | `CajuPhysicsSpatial` | BVH dinâmica e de triângulos, raycast/shapecast/sobreposição (**implementado**; testes em `CajuPhysicsSpatialTests`, benchmark no `caju-bench`, números pendentes `(?)`, [ADR 0018](adr/0018-bvh-e-primitivas-espaciais.md)) |
| **P-4** | `CajuUILayout` | Árvore retida, layout SwiftUI-like por faixas de tamanho ([ADR 0013](adr/0013-layout-de-ui-por-faixas.md)), stacks/ZStack/frame/padding/Spacer, hit-testing. **Implementado** (benchmark/testes dependem de PR de `Package.swift`) |
| **P-5** | `CajuText` | Shaping, medida, quebra de linha, atlas MSDF em bitmap de CPU, modelo do `TextEditor` (sem dependências C; HarfBuzz/FreeType por PR dedicado, ver [ADR 0012](adr/0012-texto-p5.md)) |

P-1 a P-5 não dependem de GPU nem de ECS e têm contrato estável (dados de entrada → dados de saída), por isso rodam em paralelo desde o início. Toda trilha segue as skills do M-1 e atualiza a documentação no mesmo PR.

Briefs propostos por trilha, com divisão Hydrogen/Argon/Claude: [briefs/onda-0.5.md](briefs/onda-0.5.md).

### Gate de saída da Onda 0.5
Ver ADR 0006 (ciclos de background/resume e recriação de superfície sem vazamento, soak por aparelho com p95, TSan limpo, SIL do `Query` sem alocação, `Observation` em Android real, compilação incremental ≤ 5 s, tamanho do `.apk` medido). Resultado da S-0 (2026-11-15) e calibração em [ADR 0020](adr/0020-gate-da-onda-0-5.md): gate fechado em iOS/macOS, Observation, compilação incremental e tamanho do `.apk`; pendentes V-1 (ciclos e soak no S22+), SIL do `Query` e aliasing por heap.

### Onda 1: integração por módulo (depende de TB-1, TB-2 e do gate)
Assets+ECS (`AssetServer`, handles, hot reload), Render completo, Input e gestos, UI integrada (DSL, widgets, batcher), Anim, Physics (ECS), Audio (`miniaudio`), Tools (texture, validate-gltf, manifest). Dentro da onda, módulos diferentes continuam paralelos (um diretório por dono).
Brief proposto (trilhas S-0, A-1, A-2, R-1, V-1, I-1, U-1, AN-1, PH-1, AU-1, T-1, dependências, ADRs 0020 a 0029 reservados e gate): [briefs/onda-1.md](briefs/onda-1.md).
**A-1 (Assets):** contrato e implementação entregues (`CajuAssetHandle`, `CajuAssetState`, `CajuAssetServing`, `CajuAssetServer`, *hot reload* local por `mtime`/polling e rastreador ECS; [ADR 0021](adr/0021-assets-handles-e-ciclo-de-vida.md) aceito); R-1 e AN-1 consomem só o contrato. Alvo `CajuAssetsTests` criado no PR único da integração da Onda 1.
**A-2 (Texturas, parte pura):** entrega em Swift puro em `CajuAssetsCore` a decodificação de pixels JPEG (`JPEGDecoder.decode`: baseline e progressivo Huffman 8 bits, cinza/YCbCr, subamostragem `4:4:4`/`4:2:2`/`4:2:0`, restart markers, EXIF reportada) e o descompressor Zstd (`ZstdDecoder.decompress` + `KTX2Container.decompressLevel`) ([ADR 0022](adr/0022-jpeg-e-zstd-em-swift-puro.md), que substitui Zstd/JPEG do ADR 0017). Transcodificação Basis (ETC1S/UASTC) continua pendente de dependência C em PR dedicado ao `Package.swift`.
**R-1 (Render), contrato em PR draft:** mundo de render separado com extração, *frame graph* de cena, draw list ordenada por chave de 64 bits, unlit/PBR simples e luz direcional; dividido em R-1a (extração, materiais, luz) e R-1b (sombra, instancing, skinning). O render é dono da residência na GPU e usa `CajuAssetHandle` do A-1 (mudança de pacote feita no PR único da integração: `CajuRender` → `CajuAssets`; `CajuAssets` não depende mais de `CajuRHI`); do AN-1 exige pose em espaço do modelo (`CajuSkinPose` em `CajuScene`) ([briefs/r-1-contrato.md](briefs/r-1-contrato.md), [ADR 0023](adr/0023-mundo-de-render-e-extracao.md), proposto).
**AN-1 (Animação):** clipes construíveis em código (`linear`/`step`, `slerp`), player (tempo, *loop*, velocidade), *crossfade*, máscaras de até 128 juntas `(?)`, amostragem SIMD sem alocação no quadro estável, *hook*/*flag* de *cull* fora da tela e escrita de pose em espaço do modelo (sem `inverseBind`) na `CajuPoseArena`/`CajuSkinPose` em `CajuScene` ([ADR 0027](adr/0027-formato-de-pose-e-fronteira-r1b.md), proposto; carga glTF entra com A-1).
**PH-1 (Physics no ECS, entregue):** `CajuCollider` (caixa/esfera, ID 24, camadas), `CajuKinematicBody` (ID 25) e `CajuPhysicsScene`, que indexa os colliders do `CajuWorld` na `CajuBVH` (`sync` ou `syncSystem(world:)` em `postUpdate`, depois da propagação de transform) e responde `raycast`/`raycastAll`, `overlapSphere`, `spherecast` e `pick` (raio a partir do ponteiro do `CajuInput`, `CajuPicking`). Fase estreita em espaço local (caixa orientada, esfera/elipsoide); sem alocação por consulta (teste de `malloc` no macOS); testada contra força bruta em mundo hierárquico. Física dinâmica segue na Onda 2. Sem ADR novo: IDs 24/25 estão na faixa de módulos do [ADR 0014](adr/0014-ecs-query-e-component.md). `CajuPhysics` passou a depender de `CajuInput` e `CajuMath` (mudança de `Package.swift` no PR único).
Brief proposto (trilhas S-0, A-1, A-2, R-1, V-1, I-1, U-1, AN-1, PH-1, AU-1, T-1, dependências, ADRs 0020 a 0029 reservados e gate): [briefs/onda-1.md](briefs/onda-1.md). Contrato da UI (U-1a núcleo e U-1b render, display list, DSL; só a U-1b-gpu depende da R-1a), em rascunho: [briefs/u-1.md](briefs/u-1.md) e [ADR 0026](adr/0026-ui-display-list-e-dsl.md).

### Depois
Plano do vertical slice (referência `resortclient` + `toon-characters-bevy`, fatias F0 a F9, dados locais, riscos e perguntas ao dono): [planejamento-vertical-slice.md](planejamento-vertical-slice.md).

**Vertical slice medido** (personagem animado com skinning, UI de loja, câmera, toque; NFR-001/002/003/008/009 nos aparelhos de referência) → v1.0 (texto completo, acessibilidade, i18n, LOD, quirks, conteúdo remoto, Toon) → opcionais (camera rig, Luau, física dinâmica, backend WebGPU).
**Onda 2 (futura, registrada para não ser esquecida):** física dinâmica (corpos rígidos, colisão com resposta, restrições) como módulo opcional por *trait*, depois do vertical slice; a Onda 1 entrega só consultas espaciais e kinematic (PH-1). Decidido em 2026-11-14; brief e ADR próprios ao iniciar.

### Regras de paralelismo
1. Um diretório = um dono por vez. 2. `Package.swift` e CI trancados (PR dedicado e curto para mudar). 3. Mudança de API entre módulos: PR de contrato antes do uso. 4. Sem `Utils.swift` compartilhado. 5. Gerados em `Generated/`, determinísticos. 6. PRs pequenos, *rebase* frequente, `CODEOWNERS`. 7. ADRs e docs de arquitetura só pela sessão coordenadora; trilhas propõem em PR separado.

### O que não começa antes
Qualquer trabalho de engine só depois do M-1. Render integrado, UI integrada, animação e input integrados dependem de TB-1/TB-2 e do gate. Scripting, camera rig e otimização fina só depois do vertical slice e com benchmark.

## 9. Marcos
| Marco | Critério |
|---|---|
| M-1 | `CLAUDE.md`, standards e skills do projeto aceitos; avaliação de terceiros registrada |
| M0 | Pacote compila em macOS/Linux; iOS e Android compilam; CI verde e aplicando os padrões. **Estado:** Linux verificado localmente (build, testes, TSan, lint); macOS/iOS/Android dependem do CI |
| M1 | Núcleos puros P-1..P-5 com testes e fuzz; benchmarks ECS/layout dentro da meta |
| M2 | Cubo texturizado e botão com texto em iPhone 16 Pro (Metal) e, se o timebox de 3 dias permitir, no S22 (Vulkan) |
| Gate | Critérios do ADR 0006 |
| M3 | Cena glTF com skinning e UI em demo |
| M4 | Vertical slice medido nos aparelhos de referência |
| M5 | v1.0 |
| M6 | Scripting Luau embarcado (opcional) |

## 10. Riscos
| Risco | Mitigação |
|---|---|
| Swift no Android tem arestas (SDK, build, depuração) | TB-Android com timebox e kill-criteria; iOS/macOS não esperam |
| Vulkan próprio é o maior risco de esforço | Validar no S22 cedo; reabrir ADR 0001 se estourar |
| Compilação lenta (packs/macros) | Medir no CI; fronteiras de módulo |
| Escopo do rascunho | Perfil MVP e módulos opcionais |
| ECS + concorrência estrita | PoC de `Query`/SIL antes de congelar API; TSan. **Feito (TB-1):** packs reprovaram no SIL (*witness* por linha, ~10× mais lentos); API usa overloads de aridade 1..8 ([ADR 0014](adr/0014-ecs-query-e-component.md)) |
| Dependências C/C++ | Targets SwiftPM, versões fixas, CI nos SOs |
| Texto internacional | Escalonar por script; IME de plataforma no início |
| Perda de superfície/dispositivo | Testes forçados desde M2 |
| Tamanho de binário (Foundation completo no Android) | Medir no gate antes de fixar teto |
| Documentação desatualizada com várias sessões em paralelo | Skill `caju-docs-sync`, definition of done e revisão de PR (M-1) |
| Skills/specs de terceiros não confiáveis | Revisar conteúdo, licença e origem antes de adotar (ADR 0009) |

## 11. Decisões
| ID | Decisão | Estado |
|---|---|---|
| D1 | RHI próprio Metal + Vulkan, sem spike wgpu | **Decidido** |
| D2 | Núcleo retido de UI | **Decidido** (ADR 0002) |
| D3 | Reatividade em lote por View | **Decidido** (ADR 0002) |
| D4 | Scripts embarcados, no futuro | **Decidido** |
| D5 | Prefixo `Caju*` | **Decidido** (ADR 0010) |
| D6 | Slang | **Decidido** |
| D7 | Galaxy S22 e iPhone 16 Pro | **Decidido**; aparelho de piso sugerido |
| D8 | iOS 17 / Android API 29 | **Decidido** |
| D9 | M-1 (qualidade e padrões) antes do M0 | **Decidido** (ADR 0009) |

Em aberto: validar os jobs experimentais de CI (Android, host Apple). Variante do S22 confirmada: S22+ Snapdragon.
