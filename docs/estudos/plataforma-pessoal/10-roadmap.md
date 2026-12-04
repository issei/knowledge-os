# 10 · Roadmap e portas de decisão

Este roadmap organiza dependências, não estima calendário ou promete resultados. Nenhum projeto estudado é dependência obrigatória. O MVP é pessoal, sem publicação pública automática.

| Etapa | Entrega | Porta de saída | Não entra |
|---|---|---|---|
| P0 · Contratos e corpus | modelo v1, invariantes de autoria/proveniência, formatos e corpus dourado; ensaio de ida e volta com amostras .mm e MD | amostras autorizadas com critérios T01, T06 e T07 definidos; decisão de armazenamento registrada por ensaio, não preferência | infraestrutura distribuída, decisão final de banco vetorial |
| P1 · MVP de autoria e preservação | mapa editável, visões de árvore e documento, links de ocorrência, fontes Markdown/URL, revisão manual, busca lexical, backup aberto e histórico | T01/T04/T05/T06/T07/T12 passam no recorte P1; toda perda importada é avisada; funciona sem LLM | editor canvas completo, múltiplos usuários, grafo de recuperação |
| P2 · Interpretação com evidência | PDF textual e, se validado, OCR; RSS e repositório com captura seletiva; propostas assistidas, âncoras por região/linha; canvas com autoria própria | T02/T03/T06/T08; falsos positivos e OCR marcados; pacote reproduzível | execução de código vindo de fontes, texto→SQL genérico |
| P3 · Recuperação e agentes | baseline lexical observável, estudo cego A/B de vetorial/híbrido e caminhos tipados; MCP leitura e evidências, proposta somente após revisão de escopos | T09/T11/T12; só promover melhoria que passe métrica de recuperação, citações, abstenção e custo | banco dedicado sem gargalo demonstrado; agente com aprovação irrestrita |
| P4 · Evolução seletiva | export público autorizado, RAG público somente se houver demanda e direitos adequados; ontologias de domínio e GraphRAG se fixtures justificarem | T10 e regressão T07/T09; decisão separada por capacidade e corpus | corpus privado misturado ao público; reprodução integral de RAGFlow ou Auto Ontology |

## Sequência e decisões de investimento

- P0 → P1 → P2 para ingestão de maior risco. A modelagem de visões em P0 não exige toda UI em P1. A pesquisa lexical e restauração de P1 usam os dados canônicos do MVP.
- P3 começa medindo B0 lexical; só testar B1 híbrido quando houver consultas para as quais B0 falha, com conjunto separado de calibração. GraphRAG exige um corpus com relações suficientemente revisadas e uma ablação sem grafo.
- Aceitação de custos: repetir ensaios nas mesmas máquinas/perfis; registrar uso máximo, custo de chamada e latência. Cortar processamento paralelo/integrações antes de fragmentar a persistência.
- Ordem para hardware insuficiente: desativar IA ou OCR automático → limitar concorrência/tamanho → processador externo opcional e autorizado → só então avaliar serviço autônomo.
- Se RAG semântico, análise avançada ou publicação forem despriorizados, as funções de autoria e backup permanecem úteis e independentes.

Rastreio: [requisitos 09](09-especificacao-tecnica.md), [validação 11](11-plano-de-validacao.md) e [backlog 12](12-backlog-mvp.md).

