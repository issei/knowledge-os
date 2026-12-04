---
id: KOS-EST-PP-01
titulo: O estudo da plataforma pessoal de conhecimento comparado ao knowledge-os
data: 2026-12-04
leitor: Issei, dono do produto e decisor
padrao_de_redacao: ABNT NBR ISO 24495-1 (linguagem simples) e ASD-STE100 adaptado ao PT-BR
base: knowledge-os @ feefe4d (docs/fase-0, docs/fase-1, src/kos)
---

# O estudo da plataforma pessoal comparado ao knowledge-os

## Para quem é este documento e o que ele pede

Este documento é para você, Issei.
Em 2026-12-04, você enviou um estudo de arquitetura sobre uma plataforma pessoal de conhecimento.
O estudo está nesta pasta, sem alteração: [README](README.md), documentos 01 a 12 e a [visão geral v1.1](visao-geral-v1-1.md).

Este documento compara o estudo com a especificação e o código do knowledge-os.
Ele diz o que o estudo confirma, o que conflita e o que é novo.

Você precisa tomar **1 decisão agora** (seção 5).
As outras decisões dependem dela.
Tempo de leitura: cerca de 8 minutos.

## 1. Resumo

- **O estudo descreve outro produto, maior.** É uma plataforma para criar mapas, canvas e wiki, capturar URL, RSS, PDF e arquivos `.mm`, e revisar afirmações. O knowledge-os responde perguntas sobre um corpus Git, com citação verificável, e só lê.
- **Os princípios de arquitetura são quase iguais.** Os dois pedem estes pontos: instalação local única, índice derivado e reconstruível, busca lexical como linha de base, evolução só com medição, MCP só de leitura primeiro, LLM que propõe e não decide, e abstenção sem evidência.
- **Há 5 conflitos com ADRs aceitos.** Eles tratam de fonte de verdade, escrita, interface, tipos de fonte e modelo de dados (seção 3).
- **O knowledge-os já faz uma parte do estudo.** O estudo pede um adaptador Git, uma busca lexical B0 e uma âncora de evidência por linhas numa versão fixa. O knowledge-os já entrega essas três partes, medidas no relatório B0.
- **Recomendação:** manter o escopo do knowledge-os. Tratar a plataforma pessoal como produto separado, que pode usar o knowledge-os como módulo de recuperação e evidência para fontes Git. Não criar itens novos no backlog agora. Aplicar 3 refinamentos só quando o item correspondente for puxado (seção 4).

## 2. O que o estudo confirma

Cada linha liga uma recomendação do estudo a uma decisão que o knowledge-os já tomou.

| Recomendação do estudo | No knowledge-os |
|---|---|
| Índices são derivados. Trocar o modelo ou o processador recria o derivado e não muda IDs (08 §2). | ADR-kos-001: `index.sqlite` é descartável. BL-09: dois rebuilds dão o mesmo resultado. |
| Uma unidade de implantação, sem broker e sem serviços separados (08 D04, princípio 14 da visão). | RNF-03 e ADR-kos-002: SQLite num arquivo, sem serviço residente. |
| A busca lexical B0 é o controle. A busca híbrida B1 só entra se a busca lexical falhar em paráfrases de forma observável (08 §5, 10 P3). | ADR-kos-008: sem embeddings até B0 e análise de erros. O relatório B0 existe (`bench/reports/b0-c0-73570bb.md`). |
| A evidência aponta para uma versão fixa, nunca para o "último" documento (09 §2, EvidenceAnchor). | ADR-kos-004: commit, blob, localizador e releitura do blob. |
| A resposta sem evidência suficiente se abstém (R06, T08). | REQ-10 e CTR-09. |
| Afirmações conflitantes aparecem lado a lado, sem voto de maioria (08 §3, T08). | REQ-11 e Q-11. |
| O MCP começa só de leitura. Ele não expõe SQL bruto, captura de URL, aprovação nem publicação (09 §3). | ADR-kos-006 e BL-20: 3 ferramentas, todas de leitura. |
| O LLM é opcional e não é autoridade (08 §2, princípio 9 da visão). | ADR-kos-007: modo extrativo é o padrão. O adaptador de LLM vem desligado. |
| A auditoria é só de inclusão e fica fora dos derivados (09 §2, ReviewEvent). | ADR-kos-001: `audit.sqlite` separado. O rebuild não o toca. |
| Valores numéricos são alvos de ensaio, não promessas (09, nota inicial). | RNF-04: metas numéricas só depois da linha de base. |

## 3. O que conflita

Adotar o estudo dentro do knowledge-os exige mudar estes ADRs.

| ID | Tema | O estudo diz | O knowledge-os diz | Consequência |
|---|---|---|---|---|
| C1 | Fonte de verdade | Um núcleo canônico próprio guarda notas, afirmações, visões e decisões. Git é só um dos adaptadores. | O Git é a única fonte de verdade (ADR-kos-001). | Um novo ADR substitui o ADR-kos-001. O núcleo novo não é derivado e precisa de backup próprio. |
| C2 | Escrita | O autor edita. O agente envia propostas. O revisor aprova (09 §3: propostas, revisões, aplicação). | Só leitura. Escrita em repositório está fora do escopo (REQ-14, 01-requisitos). | ADR-kos-006 muda. É preciso controle de ator, escopo e concorrência. |
| C3 | Interface | Editor de mapa, canvas e wiki, operável por teclado (R01, NF06). | Só CLI. Interface web está fora do escopo (ADR-kos-005). | Um produto de interface novo, com acessibilidade como requisito. |
| C4 | Tipos de fonte | URL, RSS, PDF, `.mm`, Markdown local e canvas (R02). | Só objetos de commit Git. PDF só pelo perfil opcional Docling (BL-23, sem demanda medida). | O ADR-kos-001 já previa este limite: conteúdo fora do Git precisa de um conector que o grave em Git ou em armazenamento endereçável. |
| C5 | Modelo de dados | Afirmações com revisão, itens de conhecimento, visões, vocabulários e propostas (09 §2). | Artefatos, versões, fragmentos e citações. Não existe entidade "afirmação". | O modelo de dados muda muito. A retrospectiva de 2026-10-22 já apontou o estoque de especificação como o maior desperdício. |

Observação sobre o nome: o knowledge-os se chama "Enterprise", e o estudo é "pessoal".
Na prática, o corpus do knowledge-os também é pessoal: é o `mauricio-site` (Q-01).

## 4. O que é novo e cabe no knowledge-os sem mudar ADR

Estes 3 pontos melhoram itens que já existem.
Recomendo **não** mudar o backlog agora.
Cada ponto entra quando o item for puxado por dados, como pede a retrospectiva.

| ID | Ponto do estudo | Item do knowledge-os | O que muda |
|---|---|---|---|
| N1 | T09: pelo menos 30 perguntas em 3 classes (10 lexicais, 10 paráfrases, 10 desafios) e margem de ganho registrada antes do ensaio. Exemplo do estudo: ganho de 10 pontos percentuais no Recall@5 de paráfrases, sem perda maior que 5 pontos no conjunto lexical (11). | BL-19 (expansão do golden set) e a condição de revisão do ADR-kos-008. | O ADR-kos-008 pede "parcela relevante" de falhas de vocabulário, sem número. O T09 dá um critério verificável. O golden set C0 ainda não tem uma classe de paráfrases. O bench mede Recall@10; o T09 usa Recall@5. |
| N2 | O modelo recebe os trechos como dados não confiáveis, não como instruções (09 §4.2). | BL-21 (adaptador de LLM). | Acrescentar ao aceite do BL-21 um teste com um trecho que contém uma instrução. O ADR-kos-007 limita o que o LLM vê, mas não trata esse caso. |
| N3 | T12: com um registro privado no corpus, a saída de busca, MCP, cache, exportação e log não mostra conteúdo nem identificador dele (11). | Nenhum item agora. Q-08 (controle de acesso) está fora do MVP. | Usar o T12 como teste de aceite no dia em que um corpus tiver conteúdo privado. O `mauricio-site` é público. |

## 5. Decisões

### Decisão agora

**D-PP-1. Qual é a relação entre o estudo e o knowledge-os?**

**Decidido (Issei, 2026-12-04): opção A, produtos separados.** O knowledge-os mantém o escopo e os ADRs 001 a 008.

| Opção | O que acontece |
|---|---|
| **A. Produtos separados (recomendada)** | O knowledge-os mantém o escopo e os ADRs. A plataforma pessoal é outro produto. Ela pode usar o knowledge-os como módulo de recuperação e evidência para fontes Git. |
| B. Ampliar o knowledge-os | O knowledge-os vira a plataforma pessoal. Os ADRs 001, 005 e 006 e o modelo de dados mudam. |
| C. Só referência | O estudo fica arquivado nesta pasta, sem ligação com o produto. |

Motivo da recomendação: a opção A não desfaz o que está pronto e medido.
Ela também segue o próprio estudo: "começar simples" e "não adotar serviços sem justificativa" (princípios 13 e 14 da visão).

### Decisões depois de D-PP-1

- **D-PP-2.** Se A ou B: onde fica a plataforma pessoal (repositório novo, que você cria) e qual é o primeiro corte (o estudo propõe P0: contratos e corpus).
- **D-PP-3.** Aplicar o N1 ao golden set já no próximo ciclo do BL-19, ou esperar.

## 6. O que este documento não faz

- Não muda documentos, código nem backlog que já existem.
- Não confere de novo as afirmações do estudo sobre os 5 projetos de terceiros. O próprio estudo diz que a análise foi estática, sem execução.
- Não estima prazo.
