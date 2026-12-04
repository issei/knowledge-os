# 05 · Engenharia reversa de Relate

**Repositório:** [relatedb/relate](https://github.com/relatedb/relate) · **Data:** 04/12/2026 · **Ramo de referência:** `main` (ramo padrão observado, HEAD não determinado) · **Recorte efetivamente auditado:** [v1.5.0](https://github.com/relatedb/relate/releases/tag/v1.5.0), publicada em 01/12/2026, commit [`2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68`](https://github.com/relatedb/relate/commit/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68). Análise estática do código, testes, manifestos e documentação dessa revisão; sem instalação, execução ou medição independente.

**Legenda:** **[F-código]** comportamento sustentado por implementação lida; **[F-teste]** cenário encontrado em teste (não executado); **[F-doc]** contrato ou escopo documentado; **[D]** declaração dos mantenedores sem confirmação independente; **[I]** inferência; **[H]** hipótese para a plataforma; **[L]** lacuna neste recorte.

## A. Visão funcional

- **[F-código; REL-01, REL-03, REL-05]** Motor Rust de *property graph* embarcado, com CLI e superfícies opcionais de rede. Aceita consultas Cypher parametrizadas para ler e alterar nós, propriedades, relações e schema. Uma aplicação pode abrir o motor no próprio processo; não precisa de servidor para usar o SDK.
- **[F-doc; REL-03]** O escopo é um grafo local cujo conjunto de trabalho cabe em RAM, com persistência opcional. Não é um warehouse, um SGBD relacional nem um serviço multi-inquilino.
- **[I]** O encaixe mais forte é uma projeção local pesquisável e/ou um vault Markdown com contrato explícito. Não há evidência neste recorte de editor hierárquico, canvas, captura RSS/PDF genérica, extração factual por LLM ou revisão humana editorial no núcleo.

## B. Arquitetura

**[F-código; REL-01, REL-03, REL-05]** O Cargo workspace separa `relate/*` (motor e fachada), `surfaces/*` (protocolos e clientes de entrada), `extensions/*` (importadores/ações fora do motor) e `testing/*`. `relate-front` normaliza e reduz a sintaxe ao IR; `relate-planner` resolve bindings, valida e produz plano; o executor usa o grafo vivo e a fachada coordena conexões, transações, planos e commit. O armazenamento abstrai o filesystem e pluga codecs. A separação abaixo é uma leitura arquitetural, não topologia obrigatória de implantação.

```mermaid
flowchart LR
    C["CLI / SDK / Bolt / HTTP / MCP"] --> F["Database e Connection"]
    F --> P["Parser → front/IR → planner"]
    P --> E["Executor e índices"]
    E --> G["Grafo vivo em memória"]
    F --> S["Commit, WAL e checkpoint"]
    S --> V["VFS: RAM / pasta / bundle .rl"]
    V --> M["Codec: Parquet / JSON / vault Markdown"]
```

A fronteira do índice não é a fronteira de durabilidade: o cache vetorial serve resultados a partir de dados comprometidos quando é elegível, mas não constitui uma segunda fonte de verdade.

## C. Modelo de conhecimento

- **[F-código; REL-01, REL-02]** Nó possui rótulos e propriedades; relação dirigida possui tipo, endpoints e propriedades. `CypherValue` tipa escalares, listas, mapas, datas/durações, pontos, vetores e valores de entidade/rota. IDs técnicos e identidade de negócio não são equivalentes.
- **[F-código; REL-02]** Em Markdown, `NodeDoc` representa rótulo primário, rótulos adicionais, propriedades como valores JSON tipados pelo motor e links de saída agrupados por tipo; links de entrada são derivados. A forma é `<Label>/<key>.md`. O frontmatter contém `type`, propriedades e links `[[Label/key]]`; o corpo materializa a lista configurada de propriedades textuais. O vocabulário do vault, que pode ser ampliado por evidência de wikilink no carregamento, classifica campos de relação; a forma da entrada não é um classificador arbitrário em `NodeDoc`.
- **[F-código/F-teste; REL-02]** O codec procura chaves por rótulo, controla colisões e reserva `index.md`/`log.md` para visões. Pode formar stubs para links não resolvidos; isso mantém uma referência, não valida o alvo. Há teste de estabilidade de IDs através de checkpoints e testes de colisão de nomes que só diferem em caixa. O resultado não equivale a IDs canônicos estáveis entre ferramentas ou conversões.
- **[F-doc; REL-07]** Ontologia e graph types são recursos de catálogo/schema com modalidades dependentes de opções de preview. **[L]** Não foi identificada equivalência entre esse schema e um workflow de extração, evidência, contestação ou certificação.
- **[H]** Na plataforma, modelar explicitamente `SourceVersion`, `EvidenceAnchor`, `Claim`, revisão e versão; um wikilink tipado registra uma relação de navegação ou organização, não prova a verdade de uma afirmação.

## D. Pipeline de processamento

1. **[F-código; REL-03]** Resolução da URI abre RAM, diretório ou bundle. Para durabilidade, uma imagem comprometida é carregada e o WAL após o checkpoint é reaplicado. O WAL persiste redo de operações físicas de grafo, não o texto Cypher original.
2. **[F-código; REL-02]** Para vault Markdown, `load_with_checkpoint_lsn` lê ou inicializa o sidecar, percorre notas admissíveis, resolve vocabulário/chaves, relacionamentos e stubs, restaura IDs e embeddings persistidos no sidecar e retorna a imagem com seu ponto no WAL.
3. **[F-código; REL-01, REL-03]** A conexão faz parsing/lowering, planejamento e execução; uma escrita passa pelo commit de redo e um checkpoint posterior consolida seu estado. Transações explícitas permitem iniciar, confirmar e descartar o overlay. A classificação de efeito do plano é reaproveitada nas fronteiras de acesso.
4. **[F-código/F-teste; REL-02]** No checkpoint Markdown são planejados os arquivos e links canônicos, detectadas mudanças externas, preparados backups das versões a sobrescrever no journal e materializados os arquivos alterados; o manifest é publicado antes de limpar o journal. Reabrir incorpora edições offline; não há merge online com outro editor.
5. **[F-código; REL-06]** Importadores `fs-to-graph` e `git-to-graph` são extensões, não codecs do vault. A primeira percorre diretórios sem seguir symlinks e grava pastas, arquivos e relações por lotes; a segunda projeta histórico de um checkout e compartilha chaves de caminho com a primeira. O processo filho gera linhas e o host executa Cypher/MCP parametrizado, com política de commit por lote e `MERGE` para completar reexecuções. Ingestão em lotes não implica atomicidade do import completo.

## E. Uso de IA e recuperação

- **[F-código; REL-04]** Busca textual usa implementação do analisador/tokenização e ranqueamento BM25 calibrado à compatibilidade pretendida pelo projeto. É busca do motor, não classificação por LLM.
- **[F-código; REL-04]** `vector_matrix.rs` guarda coordenadas `f32` exatas e contíguas para casos elegíveis de `SEARCH` por par rótulo–propriedade; mantém marcações de sujeira por commit, respeita a visão do leitor e recua para leitura genérica em casos inelegíveis. Não é evidência de ANN/HNSW. O teste estático de cache não mede latência no corpus da plataforma.
- **[F-doc; REL-04]** O README descreve `CREATE VECTOR INDEX`, `SEARCH`, similaridade e consultas híbridas. **[I]** É infraestrutura para um recuperador combinar filtros, percurso, ranking lexical e ranking vetorial. Não demonstra uma fusão única padronizada, GraphRAG com sumarização ou geração com citações. **[L]** Não se identificou geração de embeddings, reranker de modelos ou agente raciocinador no fluxo auditado; não presumir dimensões/modelos compatíveis entre consumidores.

## F. Governança

- **[F-código/F-teste; REL-02, REL-05]** Testes descrevem round-trip, chaves colidentes, recusas fail-closed, classificação de leitura/escrita e ocultação/rejeição da ferramenta de escrita no modo MCP somente leitura. A opção somente leitura de sessão é uma barreira técnica; não é gestão de papéis editoriais.
- **[F-doc; REL-08]** O motor não tem usuários, papéis, permissões por nó ou RBAC interno. O principal recebido é informativo. A superfície de rede pode exigir credencial compartilhada; stdio confia no processo chamador; o arquivo persistido não é criptografado pelo motor.
- **[I]** WAL e Git atendem a recuperação e histórico técnico/editorial de arquivos, não a prova da procedência de uma afirmação. Usar retrato estruturado de fonte, âncora, método, autoria e decisão humana fora do mecanismo interno de transação.

## G. Interoperabilidade

- **[F-código; REL-05]** Fachada Rust `Database`/`Connection`; Python via PyO3 com conversões de entidades, caminhos e vetores; WASM sobre `Database`, com RAM ou OPFS conforme superfície. **[F-doc]** README também referencia Node e C ABI e clientes Java, Go e Swift; não se verificou paridade integral das APIs entre linguagens.
- **[F-código/F-doc; REL-05]** CLI de consultas/scripts e servidor opcional. HTTP Query API v2 oferece rotas de consulta e transação, não toda a administração de Neo4j. MCP do produto em stdio e Streamable HTTP oferece `get_schema`, `read_cypher`, `write_cypher`; o mount de extensões tem contratos adicionais internos. `get_schema` pode inferir tipos por amostra, não substituir um schema autoritativo. Não confundir suporte de protocolo com disponibilidade em qualquer agente ou equivalência total com o Cypher de outro motor.
- **[F-doc; REL-03, REL-06]** Clone entre layouts, transcodificação conforme codec e superfícies `pull`/`push` para Neo4j/Aura conforme CLI. A versão 1.5.0 traz import por CSV/Parquet; importação desses formatos não atesta exportação lossless de layouts visuais, embeddings ou metadados editoriais.
- **[F-código/F-doc; REL-02, REL-06]** Markdown/YAML/wikilinks ficam legíveis e versionáveis por Git. O sidecar contém informações do motor que não cabem necessariamente nos arquivos de notas; para backup fiel, incluir os artefatos explicitamente necessários ou provar reconstrução pela alternativa canônica. O importador Git é projeção do histórico, não resolução de conflitos Git/Obsidian nem sincronização bidirecional automática.

## H. Operação

- **[F-código/F-doc; REL-03, REL-08]** RAM, diretório ou bundle `.rl`. Durabilidade padrão `full` usa a barreira do WAL no commit ordinário; `everysecond` ou `snapshot` relaxam a janela de perda; a documentação ressalva a resposta intermediária de lotes pipelined antes da barreira de fim do lote. Não usar o modo volátil para dados que precisam sobreviver. Não se constatou armazenamento S3 de motor ativo; o guia diz que essa opção foi retirada.
- **[F-código/F-doc; REL-03]** Um escritor por store nativo, com lease de arquivo; conexões do processo compartilham o motor. Diretório admite leitores congelados e seguidores do WAL conforme modo; `.rl` não admite follow e o leitor não abre junto a escritor. Snapshot por instrução/transação, overlay por transação e commit serializado no WAL são distintos de isolamento multi-inquilino ou garantia geral de serializabilidade.
- **[F-código/F-doc; REL-03, REL-08]** Limite lógico de tamanho não é teto de RSS; existe teste de pico de RSS em configuração específica de alocador, não uma capacidade garantida. O Dockerfile monta execução opcional em processo único, unificando Bolt, HTTP e MCP, sem TLS no comando padrão de serviço; para exposição autorizada, deixar loopback por padrão e delegar TLS/autorização a uma fronteira externa.
- **[F-doc; REL-08]** Licença do núcleo Apache-2.0: reutilização em princípio viável observadas suas condições de distribuição, avisos, atribuições e termos de patentes; verificar os avisos e licenças transitivas da combinação distribuída. Não é parecer jurídico. Release e CI de verdade não substituem avaliação de compatibilidade e performance no corpus real.

## I. Limitações

| Limite | Consequência para a solução |
|---|---|
| **[F-doc; REL-03]** conjunto de trabalho em RAM, sem spill geral | medir pico no corpus real, inclusive indexação/abertura, e não inferir limite a partir do tamanho do arquivo |
| **[F-código/F-doc; REL-02, REL-03]** escritor único; edição offline no vault | não usar como editor colaborativo ou sync live de múltiplas vistas independentes |
| **[F-código; REL-02]** normalização de nomes/conteúdo e stubs; sidecar próprio | testar Unicode, nomes homônimos, renomeação, IDs, multiarestas, reconstrução; distinguir igualdade semântica de igualdade byte a byte no import |
| **[F-doc; REL-07]** TCK/regressão com recorte e estados reportados | não fixar “100% Cypher”, compatibilidade Bolt total ou suportar consultas arbitrárias sem fixture contratual |
| **[F-doc; REL-08]** sem autorização do motor, sem criptografia dos arquivos | comparar custo de isolamento por vault/processo versus opção relacional com regras externas; excluir autenticação de usuários na camada gráfica |
| **[L]** editor visual, proveniência editorial, resumos de comunidades, validação de claims e recuperação semântica ponta a ponta não encontrados | manter essas responsabilidades no modelo e serviços da futura solução; não confundir uma rota Cypher de múltiplos saltos com GraphRAG |
| **[D]** ganhos de performance e números oficiais da versão | não comparar produtos por benchmarks heterogêneos; não foram reproduzidos nesta auditoria |

## J. Reutilização

| Padrão candidato | Evidência | Decisão e teste proposto |
|---|---|---|
| Formato local legível + renderização determinística | REL-02 | **[H]** adotar perfil Markdown interoperável como entrada/saída do canônico, não tornar o layout do motor obrigatório. Round-trip conserva ID explícito, relação tipada, ordem editorial e âncora de fonte; perdas declaradas. |
| Projeção de grafo reconstruível | REL-01, REL-03, REL-04 | **[H]** avaliar Relate nativo como adaptador opcional para traversal/busca local se superar um baseline relacional/textual. Portar fixture sem reescrever o corpus e comparar resultados, operação e RSS. |
| Ingestão incremental idempotente e parametrizada | REL-06 | **[H]** repetir import de uma versão sem duplificar registros; interromper entre dois lotes e retomar. Manter histórico de arquivo distinto da semântica. |
| Separar ferramentas de consulta de operações mutáveis | REL-05, REL-08 | **[H]** MCP público de domínio somente leitura; alterações primeiro produzem proposta revisionável; não expor Cypher arbitrário como API pública da base. Teste de negar mutações, com registro auditável. |

**Recomendação:** reaproveitar padrões de armazenamento legível, registro incremental e operação embarcada. Deixar a adoção do binário condicionada a uma prova de round-trip, memória, desempenho comparativo e isolamento. Não migrar o núcleo canônico para o modelo de outro produto só para obter Cypher.

## K. Registro das evidências

| ID | Evidências no commit auditado | Alcance |
|---|---|---|
| REL-01 | [Workspace Cargo](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/Cargo.toml#L1-L80), [fachada](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate/src/lib.rs#L1-L88), [lowering](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-front/src/lib.rs#L95-L183), [planner](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-planner/src/lib.rs#L1-L65), [executor](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-executor/src/exec/mod.rs#L345-L440), [tipo de valor](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-model/src/value.rs#L550-L600) | arquitetura, contrato interno, tipos |
| REL-02 | [gramática](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-markdown/src/doc.rs#L150-L179), [codec](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/codec/markdown.rs#L1-L42), [load](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/codec/markdown/load.rs#L648-L754), [checkpoint](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/codec/markdown/checkpoint.rs#L570-L804), [teste de round-trip](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/codec/markdown/tests.rs#L180-L245), [testes de guarda/IDs](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/codec/markdown/tests.rs#L390-L676), [guia do vault](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/docs/guides/obsidian-vault.md#L186-L226) | modelo texto/grafo, testes de compatibilidade, edição offline |
| REL-03 | [guia do storage](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/docs/guides/storage-engine.md#L175-L310), [WAL](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/wal.rs#L310-L569), [group commit](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate/src/commit.rs#L349-L404), [lease](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-storage/src/native_ownership.rs#L610-L655), [transações](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate/src/connection/txn.rs#L335-L590), [teste de RSS](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate/tests/open_peak_rss.rs) | durabilidade, concorrência, limitações de operação |
| REL-04 | [textual](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-executor/src/exec/fulltext/mod.rs#L1-L95), [vetorial](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-executor/src/graph/vector_matrix.rs#L1-L37), [vetorial: testes](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/relate/relate-executor/src/graph/vector_matrix.rs#L400-L482), [capacidade híbrida declarada](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/README.md#L207-L218) | recuperação, sem afirmar serviço RAG |
| REL-05 | [MCP](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-mcp/src/lib.rs), [gates e exposição](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-mcp/src/tools.rs#L605-L690), [testes MCP](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-mcp/src/tools/tests.rs#L359-L418), [HTTP](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-http/src/lib.rs), [Python](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-python/src/lib.rs#L1-L26), [WASM](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-wasm/src/lib.rs), [contrato MCP](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/docs/api/mcp/spec.md#L53-L87) | protocolos, bindings e controles somente leitura |
| REL-06 | [FS](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/extensions/relate-fs-to-graph/src/lib.rs#L1-L23), [Git](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/extensions/relate-git-to-graph/src/lib.rs#L1-L29), [CLI](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-cli/src/main.rs#L75-L110), [bulk import](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/surfaces/relate-import/src/lib.rs), [clone e sync](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/README.md#L213-L218) | separação do motor, ingestão incremental e portabilidade |
| REL-07 | [Recorte de TCK](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/docs/tck/compliance.md), [release/tag v1.5.0](https://github.com/relatedb/relate/releases/tag/v1.5.0) | recorte de versão/compatibilidade e declarações de release |
| REL-08 | [Política de segurança](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/SECURITY.md#L111-L148), [Dockerfile](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/Dockerfile#L1-L28), [workflow de release](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/.github/workflows/release.yml), [Apache-2.0](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/LICENSE), [avisos de terceiros](https://github.com/relatedb/relate/blob/2e1b4ad81adb06a7d248f861cfc788a4fb9dfc68/THIRDPARTY-NOTICES.md) | operação, controles, escopo e licenças |

