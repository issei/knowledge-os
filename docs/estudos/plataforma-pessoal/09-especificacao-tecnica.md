# 09 · Especificação técnica

**Contrato de projeto, não implementação.** Data: 04/12/2026. Leitura prévia: [08](08-arquitetura-proposta.md). Os valores quantitativos abaixo são alvos de um futuro ensaio, não benchmarks dos projetos estudados. “Certificado” é revisão atribuída a um ator e contexto; não é garantia ontológica de verdade.

## 1. Requisitos e casos de uso

| ID | Caso de uso e comportamento | Aceite |
|---|---|---|
| R01 | Como autor, crio e reordeno árvore com teclado ou arraste, anoto e conecto cartões, desfaço e exporto | T01, T06 |
| R02 | Capturo URL, Markdown, PDF, item RSS e snapshot de repositório; retenho o original, identidade e versão | T02, T07 |
| R03 | Extração propõe conceitos, relações e afirmações com âncora verificável; reprocessamento não sobrescreve autoria | T03, T04 |
| R04 | Como autor, escrevo perguntas, hipóteses e conclusões com ou sem fonte externa; conflito e temporalidade são preservados | T04, T08 |
| R05 | Revisor distingue validade estrutural, coerência semântica, suporte evidencial e aprovação humana, com trilha | T03, T04, T11 |
| R06 | Pesquiso conteúdo e consulto relações; a resposta aponta fontes e pode se abster | T08, T09 |
| R07 | Recupero fontes, autoria, eventos e visões editadas em software/instância independente; reconstruo índices | T06, T07, T10 |
| R08 | Agente lê e submete propostas com permissões distintas; aprovação permanece reservada ao usuário | T11, T12 |
| R09 | Altero conteúdo compartilhado com concorrência explícita; posição, ordem e estética continuam locais à visão | T01, T05 |
| R10 | Opero uma instalação pessoal com backup, diagnóstico, limites de processamento e isolamento dos segredos | T07, T12, T13 |
| R11 | Se eu optar por publicar, exporto somente conjuntos selecionados, fontes citáveis e licenças permitidas | T10, T12 |

**Não funcionais:** NF01 consistência transacional dos comandos de autoria, transições e auditoria. NF02 integridade referencial e checksum verificável. NF03 execução com recursos limitados e sem IA obrigatória para ler/editar. NF04 menor privilégio, separação do âmbito público, privacidade por padrão. NF05 estados recuperáveis e indicadores sem registrar conteúdo sensível por padrão. NF06 acessibilidade: árvore operável por teclado, foco previsível e alternativa textual ao canvas. NF07 compatibilidade versionada do pacote e das interfaces.

## 2. Modelo lógico

IDs opacos e estáveis; versão lógica monotonamente crescente por agregado; hashes SHA-256 vinculam bytes, não importam como identidade editorial. Datas de eventos UTC; a data declarada pela fonte e o período de validade de uma afirmação são campos separados.

| Registro | Campos e invariantes mínimas |
|---|---|
| Source | source_id, kind, locator, visibility, rights_note; uma fonte pode ter diversas versões |
| ArtifactVersion | artifact_id, source_id, version, content_hash, media_type, captured_at, external_revision, extractor_profile; conteúdo original imutável; para Git, commit e caminho, para RSS, feed, GUID e snapshot do item |
| EvidenceAnchor | id, artifact_id, selector_type, selector, quote_hash opcional, extracted_text_artifact_id opcional; página e caixa com base e origem explícitas, intervalo em texto com convenção de offsets explícita ou linhas Git; consulta resolvida na versão, nunca no “último” documento |
| KnowledgeItem + Revision | id, kind (note/concept/entity/question), rev, label/body, author_id, lifecycle; resolver identidade por revisão e mapeamento, jamais por nome apenas |
| ClaimRevision | claim_id, rev, subject_ref, predicate_ref, object_ref ou literal tipado, polarity, modality, scope, valid_from/to, language, author_id, authored_at; versões divergentes coexistem com identidade e referência próprias |
| EvidenceLink | claim_id/rev, evidence_id, stance (supports/refutes/context), review_state; origem própria é válida para autoria, mas não confere respaldo externo |
| VocabularyVersion | id/rev, termos e aliases, tipos, restrições, depreciação e equivalência com estado próprio; regras versionadas não reescrevem afirmações antigas |
| Run / Proposal | source_version, processor/model, prompt/template_version, config_hash, timestamps, proposed_changes, confidence nullable, warnings e idempotency_key; confiança de extração não equivale a certeza |
| ReviewEvent | target_id/revision/hash, layer, outcome, reason, actor, timestamp, vocabulary_version; append-only no fluxo normal |
| View / ViewNode / ViewEdge | tipo da visão e versão; nó tem rótulo local, ref global opcional, parent_id/ordinal no mapa ou geometry/z no canvas; aresta visual contextual pode referenciar, mas não implica, ClaimRevision |
| ProjectionManifest | source_watermark, index_kind, algorithm/model/config/version, schema_version, checksum; derivados descartáveis |
| DomainEvent / Tombstone | id, aggregate/revision, causation_id, actor/time, operação e escopo; permite reversão por operação compensatória, exclusões obedecem a política explícita |

Mapa: um pai por nó não raiz, mesma visão, sem ciclos, posição de irmão determinística; reordenação é uma transação. Canvas: posição e dimensões finitas, z-order definido, arestas com origem/destino presentes. Afirmações podem apontar à revisão de uma entidade ou a um literal, não a coordenadas do canvas. Exclusão de ocorrência não exclui entidade. Uma entidade arquivada fica resolvível em histórico, respeitando exclusão definitiva e retenção.

```mermaid
erDiagram
  SOURCE ||--o{ ARTIFACT_VERSION : possui
  ARTIFACT_VERSION ||--o{ EVIDENCE_ANCHOR : ancora
  CLAIM_REVISION ||--o{ EVIDENCE_LINK : sustenta
  EVIDENCE_ANCHOR ||--o{ EVIDENCE_LINK : referencia
  KNOWLEDGE_ITEM ||--o{ ITEM_REVISION : versiona
  VIEW ||--o{ VIEW_NODE : compoe
  VIEW ||--o{ VIEW_EDGE : conecta
  KNOWLEDGE_ITEM o|--o{ VIEW_NODE : referencia
  RUN ||--o{ PROPOSAL : gera
  PROPOSAL ||--o{ REVIEW_EVENT : registra
```

## 3. Contratos externos e internos

Rotas abaixo são nomes de referência; formatos estáveis independem de HTTP, UI ou linguagem. Toda escrita exige ator, request ID e escopo; alterações com dependência de estado exigem If-Match (versão) ou precondição equivalente. Falhas: 400 entrada inválida, 403 sem escopo, 404 não resolvível ao ator, 409 versão idempotente/conflito de domínio, 412 precondição de revisão incompatível, 422 restrição de domínio violada, 429 orçamento/limite. Retornos 202 de jobs trazem ID e status, não resultado imediato.

| Operação | Contrato / autorização |
|---|---|
| POST /v1/imports e GET /v1/jobs/{id} | authority import; captura imutável e dedup por identidade + hash; erros por item; mesmo token com entrada diferente é conflito |
| GET /v1/sources/{id}/versions/{v}/evidence/{id} | read; retorna mídia, seletor, versão/hash, excerto permitido e link resolvível |
| POST /v1/views/{id}/commands | author; move_node, add_occurrence, link_visual, edit_shared_content são comandos distintos; conflito devolve revisão atual e delta permitido |
| POST /v1/proposals | propose; autoria atribuída, mudanças tipadas e âncoras obrigatórias quando declarar extração; nenhuma publicação |
| POST /v1/proposals/{id}/reviews | review; atesta camada, motivo e hash alvo; pessoa autorizada decide promoção; mudança no hash invalida aprovações anteriores para publicação |
| POST /v1/proposals/{id}/apply | publish; operação interna ou ferramenta humana autenticada; escopo/política/revisão conferidos em transação e evento auditado |
| GET /v1/search e POST /v1/queries | read; termos, filtros, corpus/watermark e paginador estável; resposta com IDs, handles de citação, warnings e estado do derivado |
| POST /v1/exports | export; inventário, versões, visibilidade e direitos conferidos a priori; validação em área temporária antes de restaurar |

Callbacks externos e MCP não são autoridade. No modo local, identidade única configurada, porém identidade de processo, permissões e escopo ainda explícitos. Se MCP for adicionado, mapear search_knowledge, get_evidence e list_related a read; propose_changes somente a propose após validação; não expor executar SQL bruto, capturar URL arbitrária, aprovar ou publicar como ferramenta genérica. Versionar tipos das ferramentas e requerer prévia para escrita assistida.

## 4. Fluxos e estados

1. **Captura:** limitar mídia/tamanho; repetir request idempotente; gravar original, hash e proveniência; retentar falhas transitórias com orçamento. Redirecionamentos, HTML, feeds e bytes são dados não confiáveis; timeouts e quotas por etapa. Política de saída da rede impede acesso a destinos privados por importadores remotos.
2. **Interpretação:** parser decide pelo tipo validado, produz blocos/âncoras e versão de derivação; modelos recebem excertos como dados não confiáveis (não instruções), processadores não têm credenciais de revisão/publicação. Parser falho preserva o original e sinaliza lacuna; não transforma OCR em citação verificada.
3. **Validação:** capturado → processado → proposta → checagem estrutural/semântica/evidencial → aguardando revisão → aprovado/rejeitado → publicado, com retornos para corrigir em nova revisão. Gates estruturais são obrigatórios; evidência ambígua fica em revisão. Autoria pessoal sem fonte externa é permitida com modalidade e origem explícitas, não passa por uma falsa validação documental. “Autoria local” não significa “fato verificado”.
4. **Edição:** mover nó altera posição/ordem; editar rótulo local não altera o conceito; edição global é outro comando e lista ocorrências impactadas. Atualização ao vivo pode usar evento por versão; cliente antigo recarrega antes de confirmar.
5. **Recuperação:** pesquisar somente revisões autorizadas, filtro antes de recuperar, recuperar citações atuais e admissíveis na mesma consulta; derivado atrasado retorna aviso, recorre ao índice lexical/canônico quando possível. Caminhos de grafo têm limite de saltos, escopo e versões das arestas. Resposta sem evidência suficiente indica a lacuna.
6. **Atualização e reversão:** nova captura não altera hash antigo; sugerir reancoragem e marcar evidência obsoleta/deslocada até confirmação; restauração de conteúdo em nova revisão, sem apagar decisões antigas. Migração de schema não implica recertificação automática.
7. **Backup/rebuild:** exportar snapshot consistente com watermark/manifesto; verificar hash, chaves, versão e direitos; restaurar em instância vazia; reindexar; comparar entidades, ocorrências, vínculos e contagens; validar uma consulta amostral. Segredos e caches fora do pacote.

```mermaid
sequenceDiagram
  actor Pessoa
  participant App
  participant Worker
  participant Canonico
  participant Indice
  Pessoa->>App: Importar fonte
  App->>Canonico: Registrar original e job
  Worker->>Canonico: Guardar proposta ancorada
  Pessoa->>App: Revisar proposta e evidência
  App->>Canonico: Aplicar com hash e autorização
  Canonico-->>Indice: Evento com revisão e visibilidade
  Pessoa->>App: Consultar com fontes
  App->>Indice: Recuperar candidatos permitidos
  App->>Canonico: Resolver e validar evidências
  App-->>Pessoa: Resposta citada ou abstenção
```

## 5. Observabilidade, segurança e qualidade

Contadores: importações por resultado, duração p50/p95 por fase (quando houver amostra), fila/idade, falhas por tipo/mídia, proporção de âncoras resolvíveis, rejeições por camada, idade do índice, tokens/custo quando mensuráveis, tempo de reconstrução. IDs de correlação encadeiam job, proposta e aplicação. Logs metadados por padrão, sem tokens, segredos, textos completos ou URLs sensíveis. Ações de confirmação, exportação, concessão e revogação ficam auditáveis segundo política de retenção.

Fronteiras: origens não confiáveis não podem anexar permissões nem invocar ferramentas; visualização sanitiza conteúdo ativo; arquivos por whitelist e estágio isolado; tamanho/tempo/limites de decompression; ACL reavaliada ao resolver evidência e montar exportação; exposição pública por pacote ou índice dedicado, não filtro de interface. Chaves fora de logs/pacote. Credenciais externas e desenho multiusuário não fazem parte do MVP.

Critérios, fixtures, medidas e evidência de aceite: [11](11-plano-de-validacao.md). Rastreabilidade técnica: decisões D01–D09 no [08](08-arquitetura-proposta.md); refinamento por [12](12-backlog-mvp.md).

