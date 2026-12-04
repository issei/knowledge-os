# 08 · Arquitetura proposta: plataforma pessoal de conhecimento

**Proposta, não sistema validado.** Data: 04/12/2026. Base: [inventário](01-inventario-projetos.md), [matriz de capacidades](07-matriz-comparativa-capacidades.md) e dossiês 02–06. A pergunta de arquitetura é como passar de “editar um mapa mental” a “usar vários modos de autoria e consulta sem perder o conhecimento ou a história”. Não é como integrar cinco produtos.

## 1. Decisão principal

**Um núcleo canônico portátil, em uma aplicação modular de instalação única, com duas famílias de estado durável:** conhecimento (fontes, identidade, afirmações, evidências e decisões) e autoria visual/documental (visões, posições, hierarquias, links editoriais, notas e histórico). Índices, vetores, trechos de recuperação e sugestões de mapa são derivados reconstruíveis. Um mapa criado automaticamente pode ser regenerado enquanto é sugestão; quando adotado/editado, ganha identidade, versão e estado autoral próprios. Regenerar não pode sobrescrever a autoria.

Fluxo de valor: **capturar → investigar → estruturar → confrontar → revisar → reutilizar ou compartilhar**. O autor pode criar perguntas, conceitos e conclusões antes de existir uma fonte externa. Fonte primária significa o original capturado para material importado, e a própria revisão autoral para material produzido na plataforma. O registro de autoria não torna uma conclusão verdadeira.

```mermaid
flowchart LR
  P[Autor e revisor] --> UX[Mapas, canvas, wiki, documentos e consulta]
  S[URLs, RSS, arquivos e repositórios] --> AQ[Aquisição e transformação]
  UX --> K[Núcleo de conhecimento e governança]
  AQ -->|originais, evidências e propostas| K
  K -->|revisões autorizadas| X[Recuperação e inteligência]
  X -->|resultados citados e sugestões| UX
  A[Agentes] --> Q[API e MCP com escopos]
  Q --> X
  Q -->|propor, sem aprovar| K
  K --- B[Transações, originais, exportação e backup]
  X --- I[Índices derivados]
```

## 2. Quatro responsabilidades

| Fronteira | Responsabilidade | O que não faz |
|---|---|---|
| Experiência e autoria | Mapa e árvore ordenados; canvas espacial; wiki com páginas e links editoriais; Markdown autoral; grafo para explorar relações; conversa que aponta fontes | Não deduz verdade de layout nem força todo vínculo visual a virar fato |
| Núcleo de conhecimento e governança | Identidade, versões, conceitos e termos, claims, estados, proveniência, autoria, soberania da revisão humana; comandos da visão | Não executa parsing pesado, reranking nem usa saída do LLM como autoridade |
| Aquisição e transformação | Adaptadores de URL/RSS/arquivos/Git, snapshots, parser, OCR se necessário, blocos e seletores, compilação declarativa, extração assistida | Não publica registros como verificados nem executa scripts de uma fonte |
| Recuperação e inteligência | Busca lexical, filtros, evidência de versão, caminhos tipados, consulta semântica opcional, geração de respostas e propostas | Não altera original, não dá garantia de precisão e não contorna ACL ou revisão |

Persistência e portabilidade são transversais: original imutável, transações pequenas e eventos de auditoria, cópias abertas e versão de esquema. Processadores podem operar com fila de jobs persistida no mesmo núcleo; a fila e o worker lógico não exigem broker ou microserviço no MVP. Manter importação e indexação idempotentes. Trocar o processador ou o modelo de embedding recria o derivado, não muda IDs de fonte, de visão ou de afirmação.

## 3. Separar os tipos de relação

- **Orgânica/editorial:** “subtópico de”, “leia depois” e “segue no roteiro” são arestas de visão; ordem, estilo, dobra e geometria não são ontologia.
- **Semântica:** ClaimRevision descreve algo sobre o mundo com predicado, polaridade, afirmação/hipótese, escopo, autoria, período de validade, evidências favoráveis/contrárias e decisão. O mesmo predicado pode ter valores incompatíveis para o mesmo recorte; a interface mostra divergência, não consolida por maioria.
- **Navegação:** wikilinks e referências ligam conteúdos de forma leve, com destino resolvido, ambíguo ou ausente, sem semântica factual implícita.
- **Mapeamento:** equivalência entre termos, correspondência a trechos ou colunas e regras de métrica são registros explícitos, versionados e revisáveis. Classificar equivalência não autoriza fundir identidades.

Exemplo: num mapa “Engenharia agêntica”, mover o cartão “Aprovação humana” sob “Governança” reorganiza só a sua árvore. Uma afirmação “a ação X exige aprovação humana na política V” é outro registro, com escopo, fonte e versão. Um canvas pode ordenar fontes visualmente sem alterar nem a árvore nem a afirmação.

## 4. Semântica em níveis

| Nível | Forma e entrada | Contrato |
|---|---|---|
| Geral | Poucos tipos (fonte, item, claim, evidência, visão, revisão) e predicados de base | Invariantes de identidade, versão e escopo; não requer inferência formal |
| Domínio | Vocabulário configurável com termos, sinônimos, restrições e exemplos; linguagens como SKOS/OWL só quando houver interop concreta | Versionar pacotes; novo termo e relação são propostas, mapeamento validado não muda significado de versões antigas |
| Empresarial | Conceitos, métricas, unidades, janela, filtros e responsável, se houver caso específico | Camada opcional; métrica não se confunde com entidade nem com apelido lexical |
| Conceito–fonte | Documento/bloco/seletores por padrão; coluna/consulta é um adaptador futuro delimitado | Sintaxe SQL válida ou uma junção viável não certifica significado nem autorização |

Quatro gates sobre a mesma revisão: **estrutural** (schema, tipos, chaves, ciclo de árvore), **semântico** (vocabulário, domínio/alcance e contextualização), **evidencial** (seletor resolve e excerto sustenta/contradiz o claim), **humano** (decisão contextual e atribuída). Aceitação estrutural nunca autoriza publicação factual. Revisão sem evidência externa mantém o objeto em classe autoral, não em classe documental certificada. Históricos de mudança humana e runs de extração não são a mesma coisa. Toda view pode filtrar por estado sem apagar itens não certificados.

## 5. Persistência e estratégia de recuperação

| Alternativa | Responsabilidade possível | Custo, lacuna e decisão |
|---|---|---|
| Armazenamento local transacional + blobs endereçados por conteúdo + índice lexical | Originais, versões, visões, claims, relações tipadas e manifesto; operação pessoal sem serviços separados | **Padrão arquitetural recomendado para P1**, motor a escolher em P0. Validar transação entre metadados e blobs com staging/commit/limpeza, restauração e travessia limitada |
| PostgreSQL + pgvector | Um único banco transacional com vetor opcional; pode ser candidato se operação centralizada/múltiplos escritores virarem requisito | Peso de serviço/backup e ajuste de índices; não assumir que pgvector substitui ranking lexical, citação ou travessia. Medir quando tiver corpus |
| Relate | Embutido, grafo de propriedades, Markdown com codec e busca; interessante como protótipo de projeção ou backend experimental | Sem assumir preservação integral de claims, eventos, ACL e transações; restrições de escrita concorrente, modo Markdown e conjunto de trabalho. Validar restauração concorrente antes de considerar como primário |
| Neo4j | Travessia e exploração especializadas; candidato a projeção para caminhos profundos | Serviço/backup duplicados e sincronização; não exigir no MVP. Validar ganho sobre arestas tipadas transacionais |
| Serviço vetorial separado | Escala/perfis de busca semântica se medidos | Ainda não justificado. Nunca usar como fonte primária ou como única forma de localizar evidência |

**B0 lexical + filtros e citação** resolve acervo inicial e serve de controle. **B1 híbrido** entra se o lexical errar paráfrases de forma observável; comparação com mesmo corpus e evidências; registrar modelo/dimensões/segmentação, versão e custos. **B2 recuperação por relações** explora arestas tipadas e escopo aceito; é possível sem banco de grafo dedicado. **GraphRAG** só entra se caminhos e evidências múltiplas melhorarem perguntas multi-hop comparadas a B0/B1; comunidades ou resumos são projeções, não autoridade. Consulta estruturada por atributos complementa respostas, não dá autorização genérica para executar SQL.

**Publicação futura**: seleção por documento e por evidência, regras de direitos/licença, export de manifesto e URLs canônicas, corpus isolado e opcionalmente busca pública. Se fizer sentido publicar vetores, incluir modelo e versão, normalização, segmentação, dimensionalidade e licença de origem; não expor originais, embeddings ou inferências do corpus privado. RSS ajuda a descobrir alterações; não é substituto de um pacote de reconstrução.

## 6. Portabilidade sem falsa equivalência

Formato de referência: pacote versionado com manifesto JSON, objetos e eventos JSON/JSONL, originais binários, metadados de direitos e checksums; Markdown para leitura/edição de conteúdo, visão em JSON/JSON Canvas, .mm e OPML para árvore e GraphML para grafo de intercâmbio, YAML para vocabulários ou conectores declarativos. Exportar relatórios com preservado/degradado/não representável. Formatos secundários não restauram sozinhos versões, gates e evidências. O pacote canônico preserva visões autorais, IDs e relações e permite reconstruir layouts vindos de sugestões somente quando apropriado. Importar arquivo desconhecido não executa HTML, scripts ou comandos.

## 7. Rastreabilidade das decisões

| Decisão | Necessidade → requisito | Evidência e funcionalidade de referência | Decisão → componente | Critério |
|---|---|---|---|---|
| D01 | Mapear e editar sem perder autoria → R01/R09 | [01, formatos](01-inventario-projetos.md): .mm e JSON Canvas separam hierarquia de espaço; [04](04-engenharia-reversa-ragflow.md) R8: geração não é autoria | Visão durável + projeções opcionais → módulo de comandos visuais | T01/T05/T06 |
| D02 | Saber onde uma alegação se apoia → R02/R03 | [03](03-engenharia-reversa-pid-to-knowledge-graph.md): folha, posição, QC; [04](04-engenharia-reversa-ragflow.md) R2–R4: parsing/fragmentos | Originais e seletores versionados → ingestão e evidências | T02/T03 |
| D03 | Usar IA sem delegar verdade → R04/R05 | [02](02-engenharia-reversa-ontosmith.md) E02-2/E02-6: adjudicação, gates e aprovação hash; [06](06-engenharia-reversa-nvidia-auto-ontology.md) AO-3/AO-5: certificação separada, não filtro automático | Gates separados + aprovação vinculada a hash e filtro explícito de recuperação → governança | T03/T04/T08 |
| D04 | Operação pessoal e recuperação de dados → R07/R10 | [05](05-engenharia-reversa-relate.md): armazenamento embutido e limites do writer; [04](04-engenharia-reversa-ragflow.md) R1/R14: múltiplas dependências | Uma unidade de implantação + storage canônico, sem assumir motor → plataforma | T07/T13 |
| D05 | Buscar por nome, ideia e conexão → R06 | [02](02-engenharia-reversa-ontosmith.md) E02-7 e [04](04-engenharia-reversa-ragflow.md) R5–R7: busca híbrida, expansão e ranking | Baseline lexical e evolução medida → recuperação | T08/T09 |
| D06 | Evitar lock-in → R07 | [03](03-engenharia-reversa-pid-to-knowledge-graph.md): modelo intermediário e perdas em export; [06](06-engenharia-reversa-nvidia-auto-ontology.md) AO-7: modelo declarativo sem prova de round-trip integral | Manifesto versionado, exportadores e testes de reconstrução → portabilidade | T06/T07 |
| D07 | Permitir agentes sem promover inadvertidamente → R08 | [02](02-engenharia-reversa-ontosmith.md) E02-9; [06](06-engenharia-reversa-nvidia-auto-ontology.md) AO-6: MCP leitura; [05](05-engenharia-reversa-relate.md): bloquear escrita no servidor | Escopos separados, MCP leitura primeiro → API de acesso | T11/T12 |
| D08 | Preservar termos, fonte e interpretações divergentes → R04/R05 | [02](02-engenharia-reversa-ontosmith.md) E02-5: identidade/atestações; [06](06-engenharia-reversa-nvidia-auto-ontology.md) AO-3: compilação e mapeamento | Vocabulário leve versionado e claims divergentes → semântica e autoria | T04/T08 |
| D09 | Compartilhar sem expor acervo pessoal → R11 | Isolamento/read-only observado em cenários dos projetos não demonstra publicação segura; **hipótese arquitetural** | Export opt-in com revisão e corpus separado → publicação | T10/T12 |

## 8. O que fica fora e quais hipóteses testar

Não embarcar pipelines de terceiros completos, desenho corporativo multi-tenant, sincronização simultânea por vários escritores, banco vetorial obrigatório, processador universal de diagramas ou texto→SQL. Não publicar o banco local. Validar H1: transações e busca lexical suficientes para P1 (T07/T13); H2: ida/volta do pacote próprio retém o que .mm e Canvas não representam (T06); H3: usuários interpretam evidência, conjectura e estado de revisão sem indução a erro (T04/T08); H4: recuperação híbrida/por grafo melhora consultas representativas (T09); H5: revisão assistida economiza tempo sem baixar qualidade, comparação manual × proposta com divergências registradas (T03/T04).

Detalhamento do contrato: [09](09-especificacao-tecnica.md). Escopo e prova: [10](10-roadmap.md), [11](11-plano-de-validacao.md), [12](12-backlog-mvp.md).

