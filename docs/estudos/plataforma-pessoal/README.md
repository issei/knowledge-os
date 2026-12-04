# Pesquisa arquitetural · Plataforma pessoal de conhecimento
04/12/2026 · Documentação técnica em português brasileiro. **Nenhuma solução foi implementada.**

## Como ler

Comece pela [proposta 08](08-arquitetura-proposta.md) se quiser decidir o que construir. Para auditar as decisões, siga em ordem: inventário → cinco dossiês → comparação → proposta → especificação → roadmap, validação e backlog.

| Documento | Finalidade | Depende de |
|---|---|---|
| [01 Inventário](01-inventario-projetos.md) | Panorama, versões, licenças e formatos complementares | fontes primárias/dossiês |
| [02 OntoSmith](02-engenharia-reversa-ontosmith.md) | Extração tipada, adjudicação, evidência e publicação | repositório fixado |
| [03 P&ID para grafo](03-engenharia-reversa-pid-to-knowledge-graph.md) | Leitura multimodal, topologia, QA e exportação | repositório fixado |
| [04 RAGFlow](04-engenharia-reversa-ragflow.md) | Parsing, compilação, busca e agentes | repositório fixado |
| [05 Relate](05-engenharia-reversa-relate.md) | Grafo local, modo Markdown e consultas | repositório fixado |
| [06 NVIDIA Auto Ontology](06-engenharia-reversa-nvidia-auto-ontology.md) | Metadados relacionais, compilação, certificação e consumo | repositório fixado |
| [07 Matriz comparativa](07-matriz-comparativa-capacidades.md) | Comparação por capacidade e limites de reaproveitamento | 01–06 |
| [08 Arquitetura proposta](08-arquitetura-proposta.md) | Sistema recomendado e rastreio de decisões | 01–07 |
| [09 Especificação técnica](09-especificacao-tecnica.md) | Contratos, invariantes, fluxos, segurança e aceite | 08 |
| [10 Roadmap](10-roadmap.md) | Fases e critérios de passagem | 08–09 |
| [11 Plano de validação](11-plano-de-validacao.md) | Experimentos, oráculos e critérios de aceite | 08–10 |
| [12 Backlog MVP](12-backlog-mvp.md) | Sequência das entregas e rastreio requisito/teste | 09–11 |

## Como interpretar as evidências

**Fato verificado** pode significar código inspecionado, intenção capturada em teste não executado ou um contrato confirmado em documentação técnica; os dossiês distinguem esses casos. **Declaração** é anúncio de capacidade ou resultado sem confirmação independente. **Inferência** decorre dessas fontes. **Hipótese** é transferência ou desenho a testar. Os rótulos locais dos dossiês explicitam a categoria e a origem de cada conclusão; os IDs remetem às evidências primárias, fixadas por commit quando disponíveis.

O escopo é uma amostra de fluxos centrais, não auditoria integral de produção, segurança, licenças transitivas ou conformidade. As análises são estáticas: não houve implantação, execução de testes nem medição de desempenho. A matriz descreve os recortes fixados e não prova a ausência de uma capacidade fora dos arquivos lidos. As datas e licenças dos recortes não garantem as de futuros manifests/dependências.

