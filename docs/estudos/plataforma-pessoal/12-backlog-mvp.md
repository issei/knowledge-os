# 12 · Backlog do MVP

MVP = saída de P1. P0 precede implementação; P2+ está aqui apenas como limite de escopo. Fatiamento vertical: primeiro escrever, capturar, revisar e reconstruir de ponta a ponta; depois ampliar a matriz de formatos. Estimativas não feitas.

| Ordem / ID | História e entregável | Requisitos | Dependências | Aceite |
|---|---|---|---|---|
| P0 / B00 | Congelar corpus de ensaio, decisões de identidade e classificação de perdas por formato | R01/R02/R07 | nenhuma | manifesto com hashes e casos T01/T06/T07 prontos; nenhum formato secundário promete fidelidade total |
| P0 / B01 | Especificar schema e escolher uma persistência por ensaio técnico documentado | R03/R05/R07/R10 | B00 | integridade referencial, transações, export legível, revisão monotônica; D04 registrada |
| P1 / B02 | Criar e editar árvore em branco, mover nós, navegação por teclado e desfazer | R01/R09 | B01 | T01 e T05, sem IA e sem criar relações semânticas ao mover |
| P1 / B03 | Ligar ocorrências a notas e conceitos, editar local/global explicitamente | R04/R09 | B02 | T04/T05, aliases e revisão de conflito; duas ocorrências podem apontar para a mesma identidade |
| P1 / B04 | Importar/exportar subconjunto .mm útil, preservando original e relatório | R01/R07 | B00/B02 | T01/T06; nenhum campo descartado sem registro; arquivo pode ser reaberto no leitor alvo do ensaio |
| P1 / B05 | Capturar URL pública explicitamente indicada e Markdown local | R02/R03 | B01 | recorte T02/T03: hash, versão, duplicatas, seletor textual simples; erro não remove original |
| P1 / B06 | Registrar autoria, afirmações, vínculos, revisão manual e evento de promoção | R03/R04/R05 | B03/B05 | T03/T04; ausência de fonte externa aceita para autoria e explicitada; gate não concede aprovação |
| P1 / B07 | Busca lexical e tela para abrir evidência com revisão e fonte | R06 | B05/B06 | recorte T08; resultado com origem clicável, estado da revisão e abstenção quando inexistente |
| P1 / B08 | Exportar e restaurar pacote canônico (originais, aliases, revisões, visões, decisões) | R07/R10 | B03/B04/B06 | T06/T07; comparação após reimportar, checksum e rollback do lote inválido |
| P1 / B09 | Isolar leitura/autoria/revisão, aplicar limites a entrada, gerar recibos e runbook de backup | R05/R10 | B05–B08 | recorte T12/T13; sem vazamento em export/log e leitura/edição offline do corpus local |
| P1 / B10 | Aceitar MVP com jornada única “capturo → estruturo → evidencio → restauro” | R01–R07/R09/R10 | B02–B09 | testes de release sem bloqueadores; relatório de lacunas, exemplos e instruções de recuperação |

**Não MVP:** OCR avançado, RSS incremental, ingestão de repositórios, canvas completo, geração automática, embeddings, GraphRAG, SQL semântico, MCP público e publicação. R08/R11 e esses recortes de R02/R06 têm entradas no [roadmap](10-roadmap.md), sem bloquear P1. O contrato do núcleo prevê evolução e não depende de tais entregas.

