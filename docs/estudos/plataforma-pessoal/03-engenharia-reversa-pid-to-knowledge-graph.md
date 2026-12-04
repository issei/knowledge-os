# 03 · Engenharia reversa: P&ID to Knowledge Graph

**Escopo:** estudo arquitetural estático, 04/12/2026. Repositório [ScottDuncanAI/PID-to-Knowledge-Graph](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph); branch `main`; commit [`97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78`](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/commit/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78); versão declarada **0.1.0**, marcada **unreleased** no changelog (P20–P21). Foram lidos código, esquemas, procedimento, configuração, testes e licenças, sem executar pipeline ou suíte de testes e sem medir desempenho. A letra P remete às evidências fixadas no final.

**Legenda:** **F-código** = implementação inspecionada; **F-teste** = teste presente, não executado; **F-doc** = conteúdo do contrato/procedimento técnico verificado, sem presumir execução; **D** = declaração dos mantenedores; **I** = inferência; **H** = hipótese para a plataforma; **L** = lacuna não verificada ou comportamento ausente na área inspecionada.

## A. Visão funcional

- **F-doc:** skill de Claude para converter PDFs de diagramas de processo e instrumentação (P&ID) e fluxogramas de processo (PFD) em um grafo de fluxo, pontos medidos e malhas de controle. Não é editor visual, chatbot genérico ou pipeline desassistido de visão por computador. O agente inspeciona os desenhos, salva JSON por folha e pode consultar o grafo produzido (P01–P02).
- **F-código:** a consulta distingue o grafo de detalhe (`FLOWS_TO`, com segmentos, conectores e instrumentos) da projeção entre equipamentos (`FEEDS`); os comandos incluem descrição, caminho, montante, jusante, instrumentos, malhas e SQL. Há preferência por P&ID sobre atalhos de PFD na visão navegável, com opção de incluir PFD (P08, P12, P25, P27).
- **D:** o changelog relata teste em três plantas reais. Não foram confirmados corpus completo, protocolo de medição, taxa de erros ou generalização para outros documentos (P21).

## B. Arquitetura e fronteiras

**F-código/F-doc (P01, P03–P12):** sistema local orientado a arquivos, sem serviço obrigatório de banco. Separação em sonda de PDF, renderização em tiles, candidatos OCR/texto, extração multimodal feita pelo agente, validação/montagem do grafo, QA e saídas de consulta/exportação. O contrato entre agente e Python são documentos JSON, não chamadas internas a um SDK de LLM. As saídas podem ser consultadas sem Claude.

```mermaid
flowchart LR
    S["PDF original"] --> M["Sonda e manifesto"]
    M --> R["Visão geral, tiles e coordenadas"]
    R --> V["Agente multimodal: observa e propõe"]
    R --> H["Texto PDF e OCR: candidatos"]
    V --> X["JSON por folha"]
    X --> B["Modelo estrito e montagem determinística"]
    B --> Q["QA com divergências e regiões"]
    H --> Q
    Q --> V
    B --> J["Grafo JSON"]
    J --> D["DuckDB e consultas"]
    J --> E["GraphML, Neo4j e DEXPI"]
```

**I:** os arquivos por etapa são pontos de inspeção/reprocessamento úteis; o desenho não demonstra orquestração transacional entre fases nem reprodutibilidade byte a byte.

## C. Modelo de dados e de conhecimento

| Nível | Fato verificado | Evidência |
|---|---|---|
| Origem | Manifesto seleciona páginas e guarda características e rota por página. `tiles.json` guarda dimensão, rotação e tiles; hints guardam trechos, origem e posições. | P03–P06 |
| Extração | `PageExtraction` contém página 1-based, `SheetInfo`, equipamentos, componentes, instrumentos, linhas, sinais, conectores, fronteiras, tiles revisados e itens ilegíveis. `SheetInfo` modela número, revisão, PFD/P&ID e estado de emissão da folha. | P07, P29 |
| Identidade e posição | IDs locais são únicos dentro da folha; `ProcessRef` exige exatamente item ou linha, com `after` permitido só com linha. Uma `Line` liga dois extremos e lista itens inline ordenados; `Signal` é uma ligação distinta. `bbox` é opcional e a confiança é numérica. | P07 |
| Canônico do build | `KnowledgeGraph` tem versão de schema, gerador/data, planta, nós, arestas, estatísticas e issues. Nós têm tipo, atributos e lista de ocorrências de proveniência. Arestas têm origem/destino, tipo, confiança, `derived`, atributos e folha opcional, mas não lista de âncoras. | P07, P28 |
| Ontologia de aplicação | Tipos incluem equipamento, componente, instrumento, segmento, conector, fronteira, malha, folha e planta; relações incluem fluxo, alimentação, sinal, medição, membro, atuação e composição. O vocabulário de domínio não equivale a ontologia formal geral com inferência ou edição de restrições. | P07–P09, P27 |

**F-código:** o merge mantém proveniências e folhas dos nós, usa a maior confiança e preenche atributos faltantes; alguns conflitos são avisados e nomes alternativos retidos. A deduplicação de arestas usa (origem, destino, tipo, papel) e não agrega uma lista de observações em cada aresta. **I:** é material de referência para distinguir fato consolidado de observações, mas não resolve evidências contraditórias ou rastreabilidade completa de relações (P08).

## D. Pipeline e reconstrução topológica

1. **F-código:** `probe_page` conta caracteres e objetos PDF, avalia cobertura e resolução aproximada de imagem e classifica por heurísticas em vetorial com texto, contornado, raster, raster com texto, híbrido ou em branco. A sonda permite recortar logicamente o conjunto de folhas (P03–P04).
2. **F-código:** raster é renderizado com escala associada à resolução estimada, ampliação limitada e ajuste de contraste; vetor usa render PDF em resolução selecionada. OCR opcional pontua orientações e dimensão de texto, manualmente substituíveis; sem OCR, a rotação padrão fica não verificada. Tiles sobrepostos recebem coordenadas do recorte e conteúdo estimado por densidade de tinta. Os aparentemente vazios são marcados, não equivalentes a regiões comprovadamente sem informação (P04–P06).
3. **F-doc + F-código:** o agente lê vista geral, detalha regiões e salva um JSON estruturado por folha; usa recorte ampliado quando necessário. OCR/camada textual são canais independentes de pistas para QA e não confirmam relações. OCR é filtrado, deduplicado e projetado de volta ao referencial da página; texto embutido também recebe transformação de orientação (P01–P07, P30).
4. **F-código:** após validar o JSON, o builder cadastra nós antes de resolver referências, delimita reutilização de tags, separa segmentos via itens inline, resolve ramificações em posições topológicas e anexa medições; une folhas por heurística de conectores. Um conflito no número de desenho normalmente elimina um par, mas linha com número idêntico ainda pode permitir pareamento e aviso; não interpretar esse match como confirmação humana (P08, especialmente `add_connectivity`, `link_off_page`, `_opc_score`).
5. **F-código:** herança de medições, derivação das malhas e agregação de fluxo entre equipamentos vêm depois da topologia base. As malhas usam papéis e números de tags ISA, caminhos de sinais e regras; podem modelar relay, cascata, interlock e acionamento em exemplos testados; não determinam comportamento ausente do desenho (P08–P09, P18).
6. **F-código:** validações e avisos alimentam o relatório; existem JSON, DuckDB, resumo, QA e tentativa de exportação DEXPI. **I:** 'geometria' refere-se ao referencial para renderizar, revisar e apontar evidência. **A topologia nasce das relações visualmente registradas no JSON e de inferências de domínio**, não da vetorização automática de todos os traços PDF nem de cruzar caixas por proximidade (P01–P02, P07–P11).

## E. IA, processamento determinístico e confiança

- **F-doc:** Claude faz reconhecimento visual de símbolo, leitura do fluxo e transcrição semântica. `SKILL.md` e o procedimento detalham ordem, atributos, preenchimento, cobertura e revisão; não são mecanismo de enforcement externo. JSON por folha reduz contexto e permite paralelismo opcional de extração, descrito no procedimento, não provado como orquestrador embutido (P01–P02).
- **F-código:** PDFium, filtros/transformações de imagem, RapidOCR opcional, validações Pydantic, regras ISA, grafo, relatórios e consultas são Python. OCR é uma segunda fonte de candidatos, não objetivamente mais confiável (P04–P11, P20).
- **L/I:** não foi encontrado endpoint próprio de LLM, pinagem do modelo visual usado pelo host, embeddings, reranking, índice vetorial, retrieval semântico treinado ou GraphRAG como fluxo de geração completo. Travessia de grafo e resumo para LLM não equivalem a esse fluxo (P01, P12, P25). A confiança registrada/ajustada por regras não demonstra calibração estatística; guardar bruto e interpretação separadamente na plataforma.

## F. Proveniência, QA e autoridade

- **F-código:** bbox normalizado na página orientada, com origem superior esquerda (procedimento). O validador de item exige quatro coordenadas em faixa aproximada: tolera −0,01 a 1,01 e reordena extremos; a região é opcional, não uma anotação métrica. `crop.py` trabalha no mesmo referencial. `Provenance` do grafo pode carregar página/folha, método implícito `vision`, ID local e bbox (P02, P04, P06–P08, P30).
- **F-código:** QA aponta referências não resolvidas, itens desconectados, sensor sem localização, duplicações prováveis, pares ausentes, direção inferida, diferenças com as pistas e tiles não listados. O controle de cobertura depende da presença de `tiles.json` e da lista declarada pelo extrator; não demonstra leitura correta. Regras de comparação suprimem alguns candidatos para reduzir ruído, sem garantia de recall (P08, P10).
- **F-código:** erros de schema interrompem antes do grafo; com JSON válido, erros de QA fazem o comando terminar com código 1 **após** gravar os outputs. Eles não são quarentena transacional nem selo de aprovação. A exportação DEXPI ainda pode ser estruturalmente válida com QA de fonte pendente; os erros de QA são contabilizados no resultado da exportação (P11, P16–P19).
- **F-doc:** escolher revisão do desenho e reexaminar avisos é procedimento, e revisão de engenharia é exigência de uso, não certificação implementada. **L:** não foi encontrado trilho imutável de aprovações, verificação de identidade do revisor ou versões concorrentes de afirmações. Revisão de uma folha e versionamento do esquema são coisas distintas da história editorial. O checksum citado para a exportação é do grafo/XML; um nome de PDF no grafo não é identidade de versão imutável da fonte (P01, P07, P11, P16).
- **F-teste:** `test_pdf.py` cobre tipos de PDF sintético, render, cobertura e transformação de bbox. `test_build.py` cobre grafo sintético, propagação de relações e falhas de referência/schema. `test_dexpi.py` inclui limites de falha do adaptador, aceitação de referência, violações, cobertura de mapeamento e preservação parcial de fluxo/malhas. `eval_kg.py` calcula métricas comparando com um gabarito, mas não foi executado; não se reportam números de qualidade (P17–P19, P26).

## G. Formatos, interfaces e portabilidade

| Interface | Fato verificado | Limite |
|---|---|---|
| JSON intermediário e canônico | Schemas gerados a partir de Pydantic; grafo node-link mantém ocorrências nos nós e sinalização de issues (P07, P11, P28–P29). | JSON sozinho não inclui original, todas as evidências de arestas ou todos os assets da extração. |
| DuckDB | Projeção local recriada do modelo, nós/arestas e macros recursivas upstream/downstream; CLI abre SQL em modo read-only (P12, P25). | Não é editor nem cópia fiel dos detalhes de issues; a tabela de issues mantém apenas seis campos visíveis no writer. Modo read-only é do arquivo de banco, não sandbox de execução para SQL não confiável. |
| Markdown | Resumo derivado para leitura/LLM e relatório QA para inspeção (P01, P11). | Resumo não é fonte de verdade nem importação reversível. |
| GraphML / Neo4j | Exportador gera MultiDiGraph com propriedades serializadas ou CSV + Cypher, sem Neo4j obrigatório (P13). | O exportador não inclui a lista `Node.provenance` nas propriedades exportadas; não prometer round-trip de evidências. |
| DEXPI | Mapeamento Native XML 2.0.1; XSD e validação de modelo, checksum e publicação condicional; categorias de mapeado/transformado/derivado omitido/sem representação (P14–P16, P19). | Adaptador sem gráficos de desenho e com adições/perdas; conformidade validada pelo código não é certificação nem reimportação integral. |
| Agentes | Skill Claude + CLI são interfaces efetivas (P01, P25). | Não foi corroborado servidor MCP nem API HTTP próprios; não confundir uma skill com protocolo de integração. |

**F-código:** em falha de DEXPI o XML antigo é removido e não se publica cópia histórica como se fosse atual; o XML temporário é movido após validar e o relatório lista a condição. O resultado principal não falha **por causa** do DEXPI; a lógica do QA mantém o status do build (P11, P16, P19).

## H. Operação, dependências e licença

- **F-código/F-doc:** Python ≥3.10, `pypdfium2`, Pillow, Pydantic, DuckDB, NetworkX e lxml; extra `ocr` depende de RapidOCR/ONNX para Python abaixo de 3.13. O runtime visual sugerido é Claude Code, separado do build e da navegação local (P01, P20). Não foi verificado lockfile efetivo, dimensionamento, custo/modelo ou execução automatizada.
- **I:** o recorte em páginas reduz a unidade de revisão, mas multiplica imagens, chamadas/leituras e uso de disco. Arquivos do mesmo diretório são sobrescritos/recriados por etapas; não assumir concorrência segura entre builds no mesmo workdir, nem isolamento multitenant. Documentos privados exigem decisão explícita antes de expor imagens ao provedor multimodal.
- **F-doc:** MIT para código do projeto; arquivos de modelo/XSD DEXPI e fixture de referência têm atribuição separada, CC BY 4.0. Revisar avisos e preservar atribuições onde aplicável se redistribuir esses materiais. Não inferir licença permissiva para PDFs externos mencionados pelo projeto (P22–P24).

## I. Limitações e pontos de auditoria

1. **I:** baixa legibilidade, texto com outra rotação e sobreposições confundem visão/OCR. Zoom e pistas ajudam a revisão, mas upscale não recupera informação ausente. Hints não inferem linearidade, causalidade ou evidência de relação (P01–P06).
2. **I:** região de nó não é polilinha de rota nem comprovação de relação. Categorias de direta/inferida e fonte/derivada são úteis, mas o modelo não exige evidência por aresta nem registra precisão de bbox. Para a plataforma, uma ligação sem âncora própria deve ser identificada como inferida/sem suporte, não herdada como fato do nó (P07–P08).
3. **I:** seleção do `manifest.json` alimenta render e hints, mas o build lê todos os `extract/page_*.json` salvo filtro explícito no build. Sobras de extrações antigas podem entrar; diretório limpo ou manifest obrigatório por revisão é melhoria possível (P05–P06, P08, P11).
4. **I:** reconstruir a partir do JSON intermediário e preservar originais é distinto de obter bytes iguais: a build inclui horário de geração e IDs de arestas a partir da ordem. Não há prova de estabilidade de IDs perante reprocessamentos, nem de regeneração pelo PDF com o mesmo resultado visual (P07–P08).
5. **I:** `path(x,y)` da CLI tenta também a direção inversa; um chamador que tenha requisito direcional deve interpretar o primeiro e último elementos, ou usar uma interface explicitamente direcionada. Isso é diferença de contrato, não defeito confirmado de consulta (P25).
6. **L:** não há evidência suficiente de desempenho em corpus amplo, formatos não-PDF, consistência transacional, UX de edição ou execução offline da parte multimodal.

## J. Reutilização orientada a decisões

| ID / hipótese | Aplicação proposta | Validação antes de adotar |
|---|---|---|
| PID-H1 · Extrato versionável por página antes do grafo (P01, P07, P08) | Interface assíncrona e agnóstica de modelo; persistir observações de um documento antes de reconciliar entidades. | Reprocessar a página comprometida sem reextrair as outras; comparar resultados e expor divergências. |
| PID-H2 · Âncora relocável e QC multissinal (P02, P04–P06, P10, P30) | Documento/versão, página, região, rotação, dimensão, transformação, método e excerto; aplicar também a observações de relações, além de nós. | Testar rotação, tiles sobrepostos e documento refeito; clique leva à região correta; erro de OCR sinaliza revisão e não aprova automaticamente. |
| PID-H3 · Build determinístico a partir de extrato e contexto, não de desenho (P08, P11) | Regra versionada para ligar observações já extraídas, registrar premissas e reter afirmações concorrentes. Fixar fonte e escopo da build. | Mesmas entradas/versões produzem o mesmo conteúdo lógico; registro distingue observado, inferido, contestado e aprovado. |
| PID-H4 · Exportações como projeções, com relatório de perda (P13–P16) | JSON aberto para restauração; Markdown, GraphML e mapas como intercâmbio com perdas declaradas; hashes e teste no destino. | Reconstruir o núcleo da exportação canônica; omissão/conversão em cada adaptador aparece no relatório, sem sobrescrever artefato aprovado silenciosamente. |

**Não importar como núcleo:** ontologia ISA/DEXPI, heurística de tags, pareamento específico de plantas e dependência do host Claude. Tratar o processamento visual como módulo futuro; o MVP pode começar com manual/Markdown e âncoras simples sem depender de OCR. A ideia reutilizável é a divisão entre observar, registrar, validar, revisar e projetar, não a semântica de engenharia de processo.

## K. Evidências primárias fixadas

- **P01:** [Workflow, regras de seleção/revisão e procedimento visual](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/SKILL.md#L17-L149)
- **P02:** [Extração por folha, leitura visual, coordenadas, sinais e ramificações](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/references/extraction_procedure.md#L14-L174)
- **P03:** [Manifesto, classificação e metadados de entrada](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/probe_pdf.py#L27-L81)
- **P04:** [Classificação de página, render raster/vetorial e transformações de coordenadas](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/pdf.py#L55-L220)
- **P05:** [Rasterização, orientação e tiles](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/render_pages.py#L118-L179)
- **P06:** [Hints OCR/texto e parser posicional](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/make_hints.py#L53-L94)
- **P07:** [Modelos e validações Pydantic](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/models.py)
- **P08:** [Identidade, montagem topológica e derivação](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/build.py)
- **P09:** [Derivação de malhas ISA e rastreamento de sinais](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/loops.py#L73-L210)
- **P10:** [QA: conectividade, cobertura, hints e relatórios](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/qa.py)
- **P11:** [Build, persistência e códigos de retorno](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/build_kg.py#L71-L119)
- **P12:** [DuckDB, macros SQL e travessia no JSON](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/store.py#L79-L227)
- **P13:** [Contratos de exportação GraphML/Neo4j e DEXPI](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/export.py#L29-L129)
- **P14:** [Mapeamento DEXPI e categorias de perda](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/dexpi/mapping.py)
- **P15:** [Validação DEXPI XSD e metamodelo](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/dexpi/validate.py#L84-L197)
- **P16:** [Publicação condicional, limpeza e hashes DEXPI](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/pidkg/dexpi/__init__.py#L51-L109)
- **P17:** [Testes de PDF e coordenadas](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/tests/test_pdf.py#L68-L148)
- **P18:** [Testes de montagem, malhas e referências](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/tests/test_build.py#L17-L137)
- **P19:** [Testes de exportação DEXPI, round-trip parcial e falhas](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/tests/test_dexpi.py#L37-L245)
- **P20:** [Contrato e dependências](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/pyproject.toml#L1-L22)
- **P21:** [Changelog e validação reportada](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/CHANGELOG.md#L1-L43)
- **P22:** [Licença do projeto](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/LICENSE)
- **P23:** [Proveniência e licença do modelo DEXPI](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/references/dexpi/2.0.1/SOURCE.md)
- **P24:** [Proveniência e licença do fixture DEXPI](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/tests/fixtures/dexpi/SOURCE.md)
- **P25:** [CLI de consulta](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/kg_query.py#L52-L163)
- **P26:** [Avaliação com ground truth local](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/eval_kg.py#L37-L128)
- **P27:** [Ontologia de domínio e consultas exemplificadas](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/references/ontology.md)
- **P28:** [Schema canônico gerado](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/references/schema/graph.schema.json)
- **P29:** [Schema intermediário gerado](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/references/schema/extraction.schema.json)
- **P30:** [Recorte de evidência por região](https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph/blob/97e27f66ec3a4cfc62e5415b4b36d92ccb7d5b78/skills/pid-to-kg/scripts/crop.py#L19-L43)

