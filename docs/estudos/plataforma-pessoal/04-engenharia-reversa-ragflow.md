# 04 — Engenharia reversa do RAGFlow

**Recorte:** [infiniflow/ragflow](https://github.com/infiniflow/ragflow), análise em 04/12/2026. Base reproduzível: [release v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0), [commit `db1cd5929a7885a3074547791f5ecc4d2f891739`](https://github.com/infiniflow/ragflow/commit/db1cd5929a7885a3074547791f5ecc4d2f891739), referência de código `v1.0.0` da linha de desenvolvimento `main`; o HEAD flutuante de `main` foi excluído. Revisão estática de uma amostra de código Go, testes, configuração, contrato MCP e documentação oficial no mesmo commit. Não executei o sistema, os testes, parsers, endpoints ou benchmarks.

**Legenda:** **[V-C]** fato verificado em código/configuração; **[V-T]** fato observado em teste existente, não executado; **[V-D]** comportamento documentado no recorte, sem verificação em execução; **[D]** declaração dos mantenedores não validada; **[I]** inferência; **[H]** hipótese de reutilização; **[?]** lacuna ou capacidade não demonstrada. Os IDs R1–R14 na seção K são referências primárias e devem ser mantidos em comparações.

## A. Visão funcional

**[V-D]** A unidade de trabalho é um dataset com documentos, pipeline, chunks recuperáveis e, se configurado, produtos resultantes de Knowledge Compilation. Serve a quem precisa converter um acervo em contexto para busca, conversas e agentes: não é simplesmente um banco vetorial. A documentação distingue artefatos ao nível do documento e do dataset, e descreve Graph, Mindmap, PageIndex, Timeline, Tree e Wiki; Skills aparece no histórico da linha 0.27, mas não é assumido no fluxo de artefatos de 1.0 analisado (R8, R14).

**[I]** Para a plataforma pessoal, é referência para *ingestão e recuperação*, não para o sistema inteiro. Compilar um Mindmap e apresentá-lo em Artifacts não demonstra autoria hierárquica livre, arraste/reparenting persistente, ordenação manual, round-trip FreeMind ou um canvas livre persistido. A documentação mostra seleção e inspeção dos artefatos compilados. **[?]** Não foi confirmado editor equivalente a FreeMind nem exportação nativa desse mapa em `.mm`.

## B. Arquitetura

**[V-C]** API/runtime Go e UI web; as responsabilidades observadas são parser normalizador, chunker, execução de agentes, consumidor de compilação agregada, engine de documentos e exportação de recuperação via MCP. O consumidor trabalha com claim de tarefa, escopo por dataset e bloqueio na escrita (R1–R7, R11–R12). **[V-D]** O pipeline documentado prevê Parser → Chunker → Compiler → Indexer, conforme configuração; compilação não é pré-requisito de toda ingestão (R8). **[V-C]** No Compose, os perfis de engine são alternativas, não uma exigência de subir todos (R1). O desenho abaixo é uma síntese, não uma topologia de deploy universal.

```mermaid
flowchart LR
  F[Arquivo ou fonte] --> P[Parser por formato]
  P --> C[Chunker]
  C --> IDX[Indexer]
  C --> K[Compiler opcional]
  K --> IDX
  K --> B[Agregação assíncrona por dataset]
  B --> IDX
  IDX --> E[Engine de documentos]
  E --> S[Busca e reranking]
  S --> A[Chat e ferramentas de agente]
  S --> M[MCP de recuperação]
```

**[D]** A release fala em reescrita Go com ganhos de desempenho e prontidão produtiva. Não uso esses resultados como tamanho/custo comprovado para o produto pessoal (R14).

## C. Modelo de conhecimento

| Unidade | Estrutura e papel observados |
|---|---|
| Documento/dataset | **[V-C/V-D]** IDs e contexto com escopo de tenant e dataset; governam o processamento e a recuperação (R2, R5, R8). |
| Item de parser | **[V-C]** Payload estruturado de itens, `file_type` e formato JSON; entrada pode ser bytes ou referência para resolver o arquivo (R2). |
| Chunk | **[V-C]** Texto e posições transportadas separadamente (incluindo `PDFPositions`/`Positions` no caminho de merge); o texto final pode remover marcações sem perder esse canal de localização. Chunker também trata mídia e contexto textual quando aplicável (R3). |
| Produtos de estrutura | **[V-C]** O consumidor agrega produtos por estrutura/template, consolida origens de documento/chunk e vetor, e diferencia tipos como entidade de mindmap. Isso é esquema interno de projeção; não é ontologia ou contrato público estável (R4). |
| Claim compilada | **[V-C]** O agente contempla claims acompanhadas de trechos literais da fonte para composição de contexto. A observação não garante essa granularidade em todos os templates nem equivale a validação humana (R6). |

**[?]** Não foi demonstrado modelo de afirmações contraditórias com autoria temporal e aprovação revogável, nem equivalência entre a posição extraída e âncora durável através de várias revisões/parsers.

## D. Pipeline de processamento

1. **[V-C] Resolver e interpretar.** `ParserComponent.Invoke` lê os bytes, determina o parser e devolve estrutura normalizada. O código trata divergência entre formato solicitado e detectado com aviso. A configuração expõe DeepDoc para PDF e opções para formatos Office, Markdown, HTML, imagem e outros; dados heterogêneos não implicam que todas as combinações de parser, engine e build tenham paridade (R2).
2. **[V-C] Segmentar.** `TokenChunkerComponent` tem caminhos para texto e payload JSON, delimitadores, orçamento de tokens, sobreposição, caso pai/filho e contexto de mídia; pode recortar mídias de PDF usando posições, além de separar marcações de layout do texto indexável (R3).
3. **[V-D/V-C] Compilar quando configurado.** Seleciona template e configura modelo; por exemplo, artefatos de estrutura de documentos e fusão da Wiki no dataset. Há compilação assíncrona e reconstrução de dataset em `Consumer.RebuildDataset`. Alterar template **não recompila, por si só, documentos já concluídos**: a documentação indica reparse ou rerun (R4, R8).
4. **[V-D/V-C] Indexar e recuperar.** A documentação relaciona índices a chunks, vetores e metadados. No adaptador Go a requisição leva configuração de similaridade, pesos/reranking e janelas de candidatos; pode filtrar por dataset, documento e metadados. Os limites do adaptador e o tratamento de produtos compilados dependem do modo de consulta, portanto não generalizar a um índice monolítico (R5, R9).
5. **[V-T] Cobertura existente.** `token_test.go` contém testes de contexto de mídia e contagem de tokens, incluindo `TestTokenChunkerDropsMediaChunkWithTagOnlyContext`, `TestTokenChunkerDelimiterWindowUsesChildTokenCounts` e `TestTokenChunkerWindowTruncatesOnSentenceBoundary`. Nenhum foi executado; não é comprovação de fidelidade para todos os layouts (R10).

## E. Uso de IA e recuperação

**[V-D/V-C] Recuperação lexical, densa e híbrida.** O glossário descreve integração de texto e vetores; o adaptador Go monta requisições e separa parâmetros de recall por KNN, pontuação e reranking. O agente tem ferramentas direcionadas incluindo busca lexical, semântica e leitura localizada. Modelos de embeddings, chat e reranking podem ser escolhidos de acordo com suporte/configuração; não se deve assumir que todas as combinações permitam o mesmo recurso ou qualidade (R5–R7, R9).

**[V-C] Agentic Chat.** `Run` prepara ferramentas e modelo; dependendo da configuração, sondagem prévia pode recuperar evidência híbrida e testar se claims compiladas já bastam; caso contrário segue um loop com ferramentas e iterações limitadas. `tool_search_semantic_chunks.go` implementa busca semântica com parâmetros de restrição de documentos. O runtime mede duração de ferramentas (R6–R7). **[D]** A release aponta integração de Jev no loop de decisão para suficiência e substituição dos antigos quatro modos de raciocínio pelo modo Agentic. Suficiência julgada pelo modelo não é validação factual independente (R14).

**[V-D/V-C] GraphRAG é um nome histórico, não um sinônimo de Graph.** O glossário diz que desde 0.27 GraphRAG deixou de ser funcionalidade independente; RAPTOR foi substituído por capacidades de compilação. O compilador atual agrega entidades/relações e o Agentic Chat usa ferramentas e produtos compilados. **[?]** No recorte não foi demonstrado contrato público geral de consultas multi-hop por arestas com semântica equivalente à funcionalidade antiga. Classificar separadamente **grafo compilado: verificado**; **GraphRAG legado independente: não aplicável à versão**; **recuperação sobre relações/multi-hop: parcial**, sem confundir com múltiplas chamadas de busca textual (R4, R6–R9, R14).

## F. Governança

- **[V-C] Proveniência operacional:** posição no documento e IDs de origem em produtos compilados oferecem base para débito à fonte. O consumidor agrega fontes de documentos/chunks, e citações/trechos não garantem correção semântica (R3–R4, R6).
- **[V-C/V-D] Estado e rastreabilidade de execução:** API/worker e UI distinguem agendamento/execução/conclusão/falha; o guia expõe logs por etapa. `Consumer.withWriteLock` coordena escrita de compilação; isso protege integridade operacional, não certifica fatos (R4, R8, R13).
- **[V-D] Temas de avaliação sugeridos:** verificar foco, duplicação e clareza em mindmaps, coesão e completude de outros artefatos (R8). **[?]** Não se localizou, no recorte, workflow editorial de adjudicação, aprovação por afirmação, histórico de decisão e reconciliação de fontes conflitantes como contrato principal.
- **[I]** Separar na proposta (1) execução técnica e versionamento da configuração, (2) conformidade do schema, (3) correspondência evidencial e (4) validação editorial. Chunks com âncora só participam do quarto passo como insumo.

## G. Interoperabilidade

**[V-C]** O servidor MCP Go expõe `ragflow_retrieval`, `ragflow_list_datasets` e `ragflow_list_chats`, por meio de schema embutido e callbacks aos serviços; não expõe mutação geral do acervo. O handler diferencia identidade autenticada no transporte da API e possibilidade de chave de host no listener standalone (R11–R12).

**[V-D]** O transporte principal é Streamable HTTP no `POST /api/v1/mcp`; listener adicional é opcional e requer decisão operacional explícita. Agentes também podem consumir ferramentas MCP externas, operação conceitualmente separada da exposição do RAGFlow (R12). Há HTTP API, SDK Python e CLI Go; a release deixa claro que aliases antigos da API não são suportados, então versionar integração. Pipeline tem DSL; compartilhar configuração do pipeline não empacota credenciais, modelos ou corpus (R8, R14).

**[?]** Não se confirmou um dump neutro que preserve conjuntamente originais, revisões, revisão humana, evidências, ordenação e layout editável de artefatos. Não confundir reexecutar compilação com reconstruir de forma determinística produto gerado pelo modelo; preservar saída e receita, além da fonte, se o replay exato importar.

## H. Operação

**[V-C]** Compose oferece Elasticsearch, OpenSearch e Infinity como engines condicionados por perfil; configuração declara persistência/volumes e serviços como base de metadados, armazenamento de objetos, NATS e Kvrocks conforme os perfis. MinIO aparece como opção de storage; não extrapolar que todos os serviços definidos sejam obrigatórios em toda instalação (R1). **[V-D]** O README indica 4 cores, 16 GB de RAM e 50 GB como ponto de partida, não garantia de capacidade nem mínimo universal. A release anuncia go-live Go, DeepDoc CPU-only em 1.0, migração dos estados Redis → NATS/Kvrocks e migração irreversível de 0.27.2 sem restore de backup anterior (R1, R14).

**[I]** Calcular operação em três linhas: recursos fixos do engine/DB/worker; custo de ingestão por páginas, OCR, vetorização e compilação; custo de consulta por rerank e chamadas de agente. Medir em corpus próprio é mais informativo que importar benchmark de release. Tratar múltiplos provedores e documentos de terceiros como limites de confiança separados; não expor portas internas e chave compartilhada como padrão público.

**[V-C] Licença:** raiz Apache 2.0; examinar §4, preservar avisos aplicáveis e auditar licença de dependências, imagens, pesos e modelos usados antes de redistribuir componentes (R14). Não há evidência de custo fixo por documento.

## I. Limitações

- **[?]** Edição livre de mapa/canvas e importação/exportação com fidelidade `.mm`/OPML/JSON Canvas não demonstradas.
- **[I]** Posições e contexto dependem do parser, do PDF e da forma de chunking; precisam de teste de alinhamento com a versão original, especialmente PDF de múltiplas colunas, OCR, figuras e tabelas.
- **[I]** Produto compilado e chunk ordinário podem coexistir com filtros distintos. Testar se a busca não mascara o trecho primário ou duplica evidência na resposta.
- **[V-D/I]** Alterar template exige reexecução explícita das fontes finalizadas; mudar modelo de embedding pode exigir reindexação. Mudança de versão não substitui backup e restauração testados.
- **[?]** Não há nesta análise resultados de segurança operacional, isolamento de ponta a ponta, benchmark, qualidade editorial ou confiabilidade de todas as rotas.
- **[I]** A implantação completa tem mais componentes do que uma ferramenta pessoal precisa para validar autoria visual, ingestão simples e citações.

## J. Reutilização na plataforma pessoal

| Evidência | Aplicação proposta | Limite e teste decisivo |
|---|---|---|
| Pipeline com payloads intermediários (R2, R3, R8) | **[H]** Usar adaptadores de entrada que emitam itens normalizados e âncoras, com chunking desacoplado e versionado. | Converter URL/Markdown/PDF sem perda observável das âncoras de amostras e sem reescrever o original. |
| Compilação por tipo e agregação (R4, R8) | **[H]** Artefatos de IA são projeções ou propostas; conectá-los a uma revisão específica, sem sobrescrever mapa autoral. | Recompilar com proposta antiga e edições manuais coexistentes; nenhuma hierarquia editorial perdida. |
| Busca híbrida limitada, evidência antes do loop (R5–R7) | **[H]** Comparar busca lexical inicial com variante híbrida; só adicionar agente/graph após ganho em casos avaliados. | Mesmo conjunto de perguntas com contexto faltante e gold citations. Medir acerto de fonte, cobertura, latência e custo. |
| MCP autenticado para leitura (R11–R12) | **[H]** Quando houver demandas reais, interface somente leitura para localizar fonte/chunk e referências. | Cliente externo sem credencial não acessa acervo privado; ferramenta não aprova nem grava conhecimento. |

**Decisão sugerida:** reutilizar padrões antes de reutilizar runtime. RAGFlow inteiro tem mérito como bancada comparativa ou adaptador opcional, não como persistência autoritativa de mapas/afirmações. A extração especializada de layouts merece teste independente antes de selecionar componente.

## K. Evidências e limites de rastreabilidade

Links fixos no commit estudado, exceto página da release, que documenta o marco.

- **R1:** [Compose principal](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docker/docker-compose.yml), [perfis dos serviços](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docker/docker-compose-base.yml#L1-L85), [serviços de storage/cache/fila](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docker/docker-compose-base.yml#L300-L425), [Go modules](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/go.mod).
- **R2:** [`ParserComponent.Invoke`, entradas, saídas e detecção de formato](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/component/parser.go#L378-L505).
- **R3:** [`TokenChunkerComponent`, entrada e despacho](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/component/chunker/token.go#L120-L232), [payload JSON/materialização](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/component/chunker/token.go#L553-L677), [posições separadas no merge](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/component/chunker/token.go#L971-L988).
- **R4:** [`Consumer`: claim, lock e reconstrução](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/knowledge_compile/consumer.go#L149-L439), [`mergeStructureDataset`](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/knowledge_compile/consumer.go#L1545-L1655), [`appendBucket`: documentação e chunks de origem](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/knowledge_compile/consumer.go#L1685-L1747).
- **R5:** [`nlpRequestFromRetrieval` e escopo de datasets](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/agent/tool/retrieval_nlp.go#L334-L436).
- **R6:** [`Run` e sondagem de evidência](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/agentic_rag/agent.go#L315-L485).
- **R7:** [Busca semântica do agente](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/agentic_rag/tool_search_semantic_chunks.go).
- **R8:** [Visão da Compilation](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/guides/knowledge_compilation/overview.md), [como aplicar, reexecutar e revisar artefatos](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/guides/knowledge_compilation/apply_knowledge_compilation_template.md#L21-L55).
- **R9:** [Glossário: Fusion, GraphRAG, Hybrid Search e Index](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/references/glossary.mdx#L145-L175), [RAPTOR](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/references/glossary.mdx#L330-L335).
- **R10:** [Testes de contagem e mídia do TokenChunker](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/ingestion/component/chunker/token_test.go#L473-L592).
- **R11:** [Servidor Go e três ferramentas](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/mcp/server.go#L31-L108), [schemas](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/mcp/tools.json).
- **R12:** [Handler e identidade](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/internal/handler/mcp_server.go#L34-L104), [MCP servidor](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/develop/mcp/use_ragflow_as_mcp_server.md), [consumo de MCP externo](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/docs/develop/mcp/connect_an_external_mcp_to_ragflow.md).
- **R13:** [Constantes da UI: status e artefatos](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/web/src/constants/knowledge.ts).
- **R14:** [Release v1.0.0, compatibilidade e operação](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0), [README fixado](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/README.md#L123-L155), [licença Apache 2.0](https://github.com/infiniflow/ragflow/blob/db1cd5929a7885a3074547791f5ecc4d2f891739/LICENSE), [release histórica v0.27.0](https://github.com/infiniflow/ragflow/releases/tag/v0.27.0).

