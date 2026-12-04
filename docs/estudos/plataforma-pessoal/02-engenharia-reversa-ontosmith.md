# 02. Engenharia reversa: OntoSmith

**Repositório:** [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) · **Análise:** 2026-12-04 · **Branch padrão observada:** `main` · **Snapshot auditado:** [v0.2.2, de 2026-11-20](https://github.com/Dongbumlee/ontosmith/releases/tag/v0.2.2), [commit `0a09c61c2b4340fda7836cfd670a38cb39f0644e`](https://github.com/Dongbumlee/ontosmith/commit/0a09c61c2b4340fda7836cfd670a38cb39f0644e). A página da release indicava commits subsequentes em `main`; eles não pertencem à auditoria. Escolheu-se o snapshot publicado para não misturar evoluções ainda não lançadas. **Método:** inspeção estática de código, teste, manifesto e configuração, sem executar serviços, modelos ou benchmarks. As linhas dos links GitHub começam em 1.

**Legenda:** [F-C] fato no código/configuração; [F-T] comportamento especificado em teste, sem execução; [F-D] fato no artefato de distribuição, política, licença ou documentação técnica; [D] declaração dos mantenedores; [I] inferência; [H] hipótese de reutilização; [?] não confirmado. As referências E02-x são estáveis dentro do dossiê e podem ser usadas pela matriz de rastreabilidade.

## A. Visão funcional

- **[F-C]** É um construtor e servidor de grafos extraídos de documentos textuais, operado por CLI, com autoria do contrato de extração, execução em lote, serviço de recuperação JSON e MCP. O fluxo deixa documentar entidades, relações e atributos por domínio, e possui um perfilador que pode operar sem chamada de modelo [E02-1, E02-2, E02-7].
- **[F-D]** A ontologia funcional é um vocabulário de extração plano: tipos com definições e exemplos de fronteira, não uma ontologia lógica. O README exclui explicitamente hierarquia de classes, herança, axiomas e raciocínio formal [E02-0]. A possibilidade documentada de importar e recortar um vocabulário externo não transforma o produto em editor OWL; equivalência lógica dos conceitos importados não foi verificada.
- **[I]** Serve a um operador que precisa transformar corpus em grafo auditável. A aplicação estática de demonstração ajuda a inspecionar a saída; não é evidência de editor livre de mapa mental, canvas autoral ou wiki [E02-8].

## B. Arquitetura

| Responsabilidade | Implementação observada |
|---|---|
| CLI e perfilamento | **[F-C]** `pipeline/__main__.py` despacha configuração, corpus, ontologia, lote, inspeção e consulta; `profiler.py` chama `setup_service` e materializa resumo do perfil [E02-1]. |
| Plano de domínio | **[F-C]** `ontology_builder.py` separa esboço, validação, aprovação e emissão; o manifesto de pack fixa o payload e declara regras e camadas; a configuração resolvida é preservada no lote [E02-2, E02-3]. |
| Plano de execução | **[F-C]** `batch.py` declara estado e checkpoints; `batch_run.py` governa o ciclo; registro em arquivos locais JSON/JSONL e fila de trabalho `queue.db` para julgamento [E02-3, E02-4, E02-6]. |
| Dados e projeção | **[F-C]** Interfaces distintas `EntityRegistry` e `GraphStore`; a escrita segue registry-first e a projeção gráfica usa Neo4j. A separação de interfaces não significa necessidade de bancos físicos distintos [E02-5]. |
| Leitura | **[F-C]** Leitura em arquivos de lote/registros ou Neo4j via abstração de serving; CLI, API/amostra e MCP reutilizam as superfícies de busca. A existência do leitor de arquivos não dispensa Neo4j na construção ao vivo [E02-7, E02-8, E02-9]. |

```mermaid
flowchart LR
    S["Corpus textual"] --> P["Perfil local"]
    P --> O["Rascunho de contrato / pack"]
    O --> H["Aprovação humana do rascunho"]
    H --> B["Lote com configuração resolvida"]
    S --> B
    B --> C["Candidatos ancorados"]
    C --> A["Adjudicação declarada no pack"]
    A --> G["Julgamento e regras de roteamento"]
    G -->|Faixa intermediária| R["Fila de revisão"]
    G -->|Tier 1| U["Auditoria de envio se declarada"]
    U --> W["Registro de identidade e projeção Neo4j"]
    W --> V["Indexação e verificação"]
    V --> X["Busca / API / MCP"]
    F["Arquivos de lote / registros"] --> X
```

O diagrama representa packs com as duas camadas adicionais, não uma obrigação para toda configuração. A aprovação do contrato e a revisão de casos controversos são intervenções distintas.

## C. Modelo de conhecimento

| Objeto | Estrutura e consequência |
|---|---|
| Documento do lote | **[F-C]** `texts.jsonl`: identificador derivado do hash SHA-256 (prefixo truncado), caminho, texto e contagem de caracteres. O manifesto reúne origens e tem hash próprio. Ingestão deduplica por conteúdo dentro do lote; caminhos duplicados pelo mesmo texto não viram fontes independentes por esse fluxo [E02-3]. |
| Entidade | **[F-C]** ID independente do nome, nome, aliases, rótulo/tipo, escopo do corpus e referências do lote/execução. Normalização de busca de nomes não é por si só autorização de fusão [E02-5]. |
| Afirmação relacional | **[F-C]** Relação sujeito–predicado–objeto resolvida para IDs. A função `attestation_id` pode distinguir evidências da mesma relação por documento, superfícies, citação e método, com escopo de lote/execução aplicado na chave da aresta; sem superfícies/citação passadas pelo escritor, reduz-se ao par fato–documento [E02-5]. |
| Atributo de valor | **[F-C]** O escritor Neo4j tem caminho distinto para gravar atributos aceitos como propriedades tipadas de nó; o caminho básico de entidade continua compatível quando não há atributos [E02-5]. |
| Achado negativo | **[F-C]** Ausência registrada por um detector de slots, retornada com `kind=negative_finding` e identificador. **[I]** É resultado de um procedimento em escopo, não ausência universal nem simples “0 resultados” [E02-9]. |
| Evidência e proveniência | **[F-C]** Resultados de auditoria associam afirmação a documento, citações atestadas e cadeia de proveniência; código do lote carimba versões de execução. O contrato de busca admite sinalizar conflitos. **[?]** Não se verificou semântica temporal geral de afirmações concorrentes, coordenadas de PDF ou histórico colaborativo do conhecimento [E02-4, E02-9]. |

## D. Pipeline de processamento

1. **[F-C]** Perfilamento anterior ao lote; `run_batch` faz preflight de bindings, limite de custo quando configurado e disponibilidade do store antes dos estágios [E02-1, E02-4].
2. **[F-C]** `INGEST` normaliza a representação do lote de textos e deduplica pelo ID; `NER` é nome histórico de checkpoint e escritor de linhas compatíveis com entidades vazias. Não atribuir GLiNER ativo ao v0.2.2 [E02-3].
3. **[F-C]** `CANDIDATES` produz candidatos de extração associados a trechos; `ADJUDICATE`, quando declarada, recebe interpretação separada e decide manter, reclassificar ou vetar. O processo examina uma janela maior que o contexto do proponente; registros de adjudicação e exclusão permitem inspeção posterior. Camada obrigatória no perfil sem função ligada falha fechada [E02-4, E02-6].
4. **[F-C]** `GATES` cria/retoma itens de trabalho, julga a resolução de referência quando necessária e depois avalia a afirmação. `ROUTE` aplica limiares/configuração e separa Tier 1, Tier 2 (revisão) e descartados. Resolução reprovada não é fato julgado falso; o registro diferencia o motivo mesmo quando o score recebe sentinela [E02-6].
5. **[F-C]** `SHIP_GATE`, quando configurado, reaudita toda a população Tier 1 antes da persistência; pode tentar reclassificação, reauditar e excluir. Antes de avançar, valida o invariante candidatos = vetados + revisão + descartados + enviados + excluídos. `WRITE` lê apenas Tier 1 e usa o conjunto auditado quando a etapa produziu esse artefato. `INDEX` gera índices e `VERIFY` inspeciona o resultado no lote [E02-4, E02-6, E02-7].
6. **[F-C]** No retry de falha tardia, remove artefatos/arestas da tentativa daquele lote em vez de acumular projeções parciais; retoma do checkpoint, tipicamente com outro `run_id`. **[I]** Não confundir essa compensação com uma transação ACID global ou com reversão de qualquer edição humana [E02-4].

## E. Uso de IA

- **[F-C]** Seats separam proposer, judge, escalonamento/identidade, embeddings e autoria; o preset em código usa, entre outros, `anthropic/claude-haiku-5.5`, `typesafe/jev-1.13`, `anthropic/claude-sonnet-5.5` e `openai/text-embedding-3-large` (3072 dimensões no preset). Reranking local opcional por cross-encoder `BAAI/bge-reranker-base`. São identificadores configurados naquele snapshot, não confirmação do acesso ou desempenho na data da análise [E02-7, E02-10].
- **[F-C/F-D]** Proposta é geração, adjudicação é outro passo de decisão e Jev usa saída de score para o roteador. O `p_true` é pontuação de ordenação/limiar, não probabilidade calibrada de que o fato seja verdadeiro no mundo [E02-0, E02-6]. A trilha de controle é procedural; não há evidência aqui de planejamento autônomo de escrita por agentes generalistas.
- **[I]** Funções acopladas a calibração não devem migrar com números copiados. Alterar encarregado, prompt, distribuição documental, modelo de embeddings ou dimensões muda o contrato de avaliação; medir novamente no corpus de destino e versionar o índice.

## F. Governança

| Nível | Constatação |
|---|---|
| Contrato e aprovação | **[F-C]** `emit_pack` recusa emissão sem registro de aprovação compatível com o hash do rascunho e com desfecho aprovado. Aprovação é ato do operador, não identidade organizacional/autorização distribuída [E02-2, E02-11]. |
| Estrutura e ligação à fonte | **[F-C]** Regras e atestação textual avaliam conformidade, citações e restrições separadas da chamada de decisão. Presença de trecho e estrutura válida não tornam o enunciado verdadeiro [E02-3, E02-6]. |
| Julgamento e revisão | **[F-C]** Adjudicação e auditoria deixam arquivos próprios; Tier 2 é separado. A resolução de entidades diferencia variantes no mesmo documento, limiar para variantes entre documentos, tipo proibido e casos não resolvidos para revisão. O runner registra status, versões, runs, custos e contagens. **[I]** A política de aceitação pode publicar Tier 1 sem aprovação humana de cada fato; não equivale a certificação factual individual [E02-4, E02-6]. |
| Versionamento | **[F-C]** Hash do documento, do manifesto e do draft/pack, configuração resolvida e IDs de lote e execução dão linhagem de build e replay. **[?]** Não se confirmou controle de versão editorial por operação, merge semântico arbitrário, histórico imutável ou auditoria de múltiplos autores. [E02-2, E02-3, E02-4]. |

## G. Interoperabilidade

- **[F-C]** Saídas de trabalho em JSON/JSONL e contratos de consulta; a API GET de amostra disponibiliza `/search`, `/entity`, `/neighborhood`, `/triple` e saúde; pode servir cliente estático. É read-only; não expor como API corporativa pronta [E02-8].
- **[F-C]** MCP local por stdio expõe cinco ferramentas: `search`, `entity`, `neighborhood`, `connect` e `triple`. Caminhos de `connect` são evidência de conectividade dentro do grafo e limite de saltos, não afirmação direta entre pontas. Ausência reportada por `search` é item adicional identificado, não substitui o ranking. [F-T] testes de envelope, paginação/limites e resolução no fixture especificam comportamento [E02-9].
- **[F-C]** `hybrid_search` combina evidências lexicais, vetoriais quando compatíveis e vizinhança/links do grafo; recuperação por sentenças acrescenta índice direto e canais graph pool/beam, com rerank opcional. [I] Isso sustenta recuperação para GraphRAG; não garante agente respondendo corretamente, inferência formal ou motor completo de geração [E02-7].
- **[?]** Não demonstrados: roundtrip de mapa free-form, GraphML, OPML, JSON Canvas ou Markdown autoral para o modelo e retorno sem perdas; nem exportação que reconstrua toda a governança em outro engine. Ler registros localmente não é garantia de paridade entre stores [E02-8, E02-9].

## H. Operação

- **[F-D/F-C]** Python ≥3.11, NumPy e Requests no núcleo; SDK MCP 1.x e reranker opcional são extras de instalação. A documentação propõe Linux (Windows via WSL2, não Windows nativo testado), Neo4j 5.x e bindings externos para live build. Uso padrão de HTTP para o writer, domínio em packs; modo de leitura em arquivo ou replay offline evita o servidor/credencial em cenários restritos [E02-0, E02-10].
- **[F-C]** O sample HTTP escuta localhost por padrão; não se observou nesse handler autenticação/autorização por usuário ou TLS integrado. Chaves ficam no ambiente pelas configurações e a política declara localidade do estado e ausência de telemetria; trechos podem ser enviados ao provedor escolhido. **[I]** Se um dia exposto, exigir autenticação, TLS, quotas, filtragem documental e revisão de termos do provedor [E02-8, E02-10, E02-11].
- **[F-C/F-T]** Distribuição PyPI marcada Alpha no manifesto; CI sobre Ubuntu/Python 3.12 executa compilação, Ruff e suite com piso configurado de cobertura. Testes de packaging e guards documentais verificam itens distribuídos e consistência dos exemplos; nenhum resultado foi recalculado neste estudo [E02-10, E02-12].
- **[F-C/I]** O custo é controlado por estimativas e contabilização, não por limite universal; o teto é configurável, e preflight pode rejeitar teto para binding sem medição de custo. Avaliar amostra e orçamento antes de acumular passes de proposta, adjudicação, julgamento, auditoria e embedding.

## I. Limitações

1. **[F-C/F-D]** Extração sobre texto no caminho auditado; não equivale a processamento de PDF por página/região, interpretação multimodal, ingestão nativa por RSS ou crawler de URL. [?] Não foi confirmado pipeline completo para essas entradas.
2. **[F-D/I]** O contrato plano é bom para classificar extrações sob definição explícita; não é gestão de axiomas formais, classificação transitiva ou modelagem aberta de ideias pessoais. A fonte principal de candidatos é o modelo, logo a perda por omissão é possível mesmo se todas as verificações posteriores funcionarem.
3. **[I]** Conter um span comprova localização, não veracidade; modelo e corpus podem compartilhar vieses. Nenhuma métrica divulgada deve ser transferida para português, PDFs, diagramas, curadoria pessoal ou outros provedores sem validação.
4. **[I]** IDs de fonte baseados em conteúdo ajudam idempotência mas não resolvem identidade estável quando o texto muda nem preservam todos os aliases de origem. O app e MCP são superfícies de leitura, não ambiente de edição, aprovação com RBAC ou autoria visual.
5. **[?]** Não se verificaram carga sustentada, multitenancy, operação concorrente de equipes, rotina de backup/restore ou roaming entre dispositivos. Sem telemetria e sem checkpoints testados ao vivo nesta auditoria, não se deve prometer SLO ou custo real.

## J. Reutilização na plataforma pessoal

| Evidência → hipótese | Decisão candidata → aceite a validar |
|---|---|
| **[H] E02-3/5/9:** fonte, afirmação, atestação e leitura têm identidades diferentes. | Usar `Claim`, `Evidence` e `SourceRevision` como registros distintos. Preservar proveniência, hipóteses autorais e alegações incompatíveis; testar duas evidências/duas fontes e edição de uma versão sem reatribuir a outra. |
| **[H] E02-2/6:** validação, julgamento e revisão podem ter contratos separados. | MVP inicia com estrutura determinística, ata de aprovação humana e fila; não exigir Jev nem copiar scores. Um candidato estruturalmente válido mas sem evidência deve continuar não publicado como fato. |
| **[H] E02-4/5:** persistência do registro antes de projeções e checkpoints de cada etapa. | Banco único como núcleo pessoal, sem Neo4j obrigatório; índices e grafo derivados sem apagarem hierarquia autoral. Rebuild em ambiente vazio preserva documentos, afirmações, IDs, spots e layout armazenado. |
| **[H] E02-7/9:** consulta em evidência e distinção de ausência. | Expor busca, inspeção e vizinhança read-only quando necessário. Testar origem citável por resultado, “sem cobertura” versus “ausência verificada” e autorização negada para tentativa de escrita. |
| **[H] E02-10/11:** bindings configuráveis e licenças separadas. | Reutilizar padrões e avaliar reutilização de código isolado só após contrato e dependências auditados; benchmark e modelo não herdam a licença do código. |

**Conclusão.** A contribuição de maior valor é a governança de extração antes da publicação, não a adoção do banco, provedor, prompts ou editor. A lógica de confiança não deve atravessar para autoria humana livre: uma ideia pode existir guardada como ideia sem fonte externa ou aprovação factual, e o layout de um mapa deve ser estado autoral próprio.

## K. Evidências primárias e licenciamento

- **E02-0** [README, contrato e pipeline](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/README.md#L40-L76) e [release v0.2.2](https://github.com/Dongbumlee/ontosmith/releases/tag/v0.2.2): escopo, dependências declaradas e novidade de achados negativos.
- **E02-1** [`pipeline/__main__.py`, `COMMANDS`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/__main__.py#L25-L64) e [`pipeline/profiler.py`, `profile_corpus`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/profiler.py#L27-L46).
- **E02-2** [`pipeline/ontology_builder.py`, aprovação e `emit_pack`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/ontology_builder.py#L1720-L1805) e [`packs/legal-contract/pack.json`, camadas/payload/versão](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/packs/legal-contract/pack.json#L1-L65).
- **E02-3** [`batch_run.py`, configuração, ingestão e NER](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L126-L235); [`batch.py`, identidade de fonte e manifesto](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch.py#L169-L245).
- **E02-4** [`batch_run.py`, `run_batch`, retomada e máquina de estágios](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L3718-L3917).
- **E02-5** [`pipeline/registry.py`, interfaces e `attestation_id`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/registry.py#L1-L38), [writer e atributos](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/neo4j_store.py#L589-L671).
- **E02-6** [`pipeline/adjudication.py`, envelope e ancoragem](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/adjudication.py#L1-L78), [`stage_gates`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L1895-L2001), [`stage_route` e `stage_ship_gate`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L2170-L2391), [`stage_write` e resolução de identidade](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L2393-L2480).
- **E02-7** [`pipeline/search.py`, hybrid e sentence retrieval](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/search.py#L1198-L1748), [`stage_index`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/batch_run.py#L2966-L3030) e [bindings/modelos](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/reference_profile.py#L31-L86).
- **E02-8** [`api/server.py`, transporte HTTP](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/api/server.py#L259-L394).
- **E02-9** [`pipeline/mcp_server.py`, achados negativos](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/mcp_server.py#L150-L223), [contratos MCP e CLI stdio](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/mcp_server.py#L640-L793) e [`tests/test_mcp_server.py`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/tests/test_mcp_server.py#L12-L90).
- **E02-10** [`pyproject.toml`, metadados e extras](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pyproject.toml#L18-L100) e [`pipeline/connections.py`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/pipeline/connections.py).
- **E02-11** [`LICENSE`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/LICENSE), [`NOTICE`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/NOTICE) e [`SECURITY.md`](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/SECURITY.md). **[F-D]** Código sob MIT com preservação dos avisos de copyright/permissão. O `NOTICE` discrimina corpus e derivados de terceiros: CUAD, FIBO, BioRED e textos/transcrições recuperados em execução. Antes de redistribuir, verificar termos do dataset, pack derivado, dependências, serviço e modelo; MIT não se estende automaticamente a eles.
- **E02-12** [CI](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/.github/workflows/ci.yml#L18-L42), [testes de embalagem](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/tests/test_packaging.py) e [guards documentais](https://github.com/Dongbumlee/ontosmith/blob/0a09c61c2b4340fda7836cfd670a38cb39f0644e/tests/test_doc_guards.py).

