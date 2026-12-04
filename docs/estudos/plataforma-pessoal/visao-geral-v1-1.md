# Plataforma Pessoal de Conhecimento Visual, Semântico e Assistido por IA

**Documento técnico-conceitual**  
**Data de elaboração:** dezembro de 2026  
**Versão:** 1.1

---

## 1. Resumo executivo

Este documento apresenta a visão de uma plataforma pessoal de conhecimento que atende ao processo intelectual completo — **aprender, pensar, relacionar, construir, validar, produzir e compartilhar conhecimento** — integrando captura de fontes, autoria livre, estruturação semântica, múltiplas representações visuais e assistência por modelos de linguagem (LLMs) e agentes, sem retirar do usuário o controle sobre o que se torna conhecimento consolidado.

A proposta parte da experiência com mapas mentais hierárquicos (FreeMind/Freeplane) e reconhece suas limitações quando usados como ambiente central de conhecimento: estrutura predominantemente hierárquica, desconexão das fontes originais, manutenção manual de relações, reutilização limitada e ausência de consulta semântica nativa.

Ao mesmo tempo, ferramentas contemporâneas oferecem capacidades complementares — extração automatizada, grafos e ontologias, geração de múltiplas visualizações, recuperação híbrida (textual, vetorial, estruturada e em grafos), interpretação multimodal e exposição controlada a agentes. A oportunidade não é “integrar” esses projetos, mas conceber uma solução própria em que o conhecimento seja capturado ou construído pelo usuário, estruturado com rastreabilidade, relacionado continuamente e explorado por diferentes ambientes de representação e autoria (mapa mental, grafo, wiki, canvas, árvore, linha do tempo, evidências e contexto para agentes).

O princípio central é **um núcleo de conhecimento compartilhado, múltiplas representações e ambientes de autoria**. Existe um modelo canônico compartilhado — capaz de registrar conceitos, afirmações, hipóteses, evidências, autoria, contexto e temporalidade, permitindo a coexistência de visões divergentes — enquanto mapas mentais, canvas e wikis atuam como ambientes editáveis com organização própria, vinculados a esse núcleo, ao lado de projeções analíticas e índices. LLMs e agentes propõem, organizam e recuperam; a validação (estrutural, semântica, evidencial e humana) e a consolidação permanecem sob governança explícita.

A plataforma responde à pergunta: como transformar conhecimento disperso em documentos, artigos, links, notas, ideias próprias e mapas em um ambiente pessoal, visual, conectado, semântico e consultável, no qual a inteligência artificial ajuda a estruturar e evoluir o conhecimento sem retirar do usuário o controle sobre ele?

---

## 2. Contexto e motivação

### 2.1 Limitações do mapa mental como ambiente central

Ferramentas como FreeMind e Freeplane são eficazes para organização hierárquica, navegação visual e construção livre de estruturas. No entanto, quando se pretende um repositório pessoal de conhecimento de longo prazo, surgem restrições:

- A organização tende a permanecer restrita à hierarquia (pai–filho).
- O conteúdo frequentemente se desconecta das fontes originais.
- Relações entre conceitos exigem trabalho manual contínuo.
- A reutilização do mesmo conhecimento em contextos diferentes é limitada.
- Consulta semântica e recuperação contextual não são capacidades nativas.
- Integração com LLMs e agentes costuma depender de mecanismos externos.
- A evolução do conhecimento gera duplicidade, inconsistência e perda de contexto.

### 2.2 Capacidades complementares em ferramentas modernas

Projetos e ferramentas contemporâneas (open source e proprietários) demonstram capacidades que, isoladamente, resolvem partes do problema:

- Extração automatizada de conhecimento a partir de documentos.
- Construção de grafos orientados por ontologia e mecanismos de governança.
- Interpretação multimodal de documentos técnicos e diagramas.
- Ingestão de fontes heterogêneas, segmentação e geração de múltiplas visualizações (mapas, árvores, grafos, wikis).
- Recuperação por busca lexical, vetorial e em grafos, com citações.
- Persistência local de grafos e exposição a agentes (APIs, MCP).
- Construção de camadas semânticas sobre dados estruturados, com certificação humana.
- Formatos abertos para organização espacial (canvas).

### 2.3 A oportunidade

A oportunidade consiste em reunir essas ideias em uma plataforma na qual o **mapa mental seja uma das formas de interação e autoria com o conhecimento, e não o limite da sua organização**. O conhecimento — tanto o capturado de fontes externas quanto o construído diretamente pelo usuário — deve poder ser interpretado, estruturado, relacionado, validado, visualizado, consultado, produzido e evoluído de forma coerente, com rastreabilidade e controle do usuário.

---

## 3. Problema que queremos resolver

O problema central é a **dispersão e a fragilidade do conhecimento pessoal** quando ele permanece preso a formatos e ferramentas isoladas:

1. **Dispersão de fontes e ideias** — artigos, PDFs, páginas web, notas Markdown, repositórios, diagramas e reflexões autorais vivem em silos.
2. **Representação única ou pouco interoperável** — o usuário escolhe entre mapa mental, pasta de notas, canvas ou grafo, mas raramente consegue editar e navegar por esses ambientes compartilhando o mesmo núcleo de conhecimento.
3. **Relações manuais e frágeis** — conexões entre conceitos dependem de esforço contínuo e se degradam com o tempo.
4. **Falta de proveniência** — afirmações, hipóteses e relações perdem o vínculo com a evidência original ou com o histórico de autoria.
5. **Consulta limitada** — busca por palavra-chave ou navegação hierárquica não responde a perguntas do tipo “quais fontes sustentam essa conclusão?”, “quais hipóteses divergem sobre este tema?” ou “como este conceito evoluiu?”.
6. **IA sem governança** — o uso de LLMs para extrair ou resumir frequentemente transforma inferências em “fatos” sem validação evidencial ou humana, proveniência ou possibilidade de revisão.

A plataforma pretende resolver esse conjunto de problemas de forma integrada, sem exigir que o usuário abandone as formas de trabalho que já utiliza (mapas, notas, leitura de documentos e escrita livre).

---

## 4. Visão da plataforma

A plataforma atende ao **processo intelectual completo**:

**Aprender → Pensar → Relacionar → Construir → Validar → Produzir → Compartilhar conhecimento.**

Operacionalmente, esse processo se apoia em um ciclo contínuo de trabalho:

**Capturar / Criar → Interpretar → Estruturar → Relacionar → Validar → Visualizar e Editar → Consultar → Produzir e Evoluir.**

Ela permite que uma pessoa acumule conhecimento a partir de diferentes fontes e também desenvolva livremente suas próprias ideias, hipóteses, perguntas e conclusões, enquanto mecanismos assistidos por IA ajudam a transformar conteúdos dispersos em estruturas organizadas, relacionadas e reutilizáveis. O conhecimento **não fica preso a uma única representação**.

Uma mesma informação pode ser explorada ou trabalhada em:

- Documento original (preservado).
- Nota ou artigo autoral em Markdown.
- Mapa mental hierárquico (ambiente editável).
- Canvas espacial (ambiente editável).
- Wiki (ambiente editável de navegação por conceitos e documentos relacionados).
- Grafo de conhecimento (exploração semântica).
- Ontologia ou vocabulário de domínio.
- Árvore temática.
- Linha do tempo.
- Conjunto de evidências, afirmações e hipóteses.
- Contexto para consulta a um agente ou artefato para compartilhamento.

Essas representações compartilham referências ao mesmo núcleo de conhecimento, respeitando suas diferenças estruturais, organizacionais e semânticas.

### 4.1 Distinções fundamentais

| Camada | Definição |
|--------|-----------|
| **Conteúdo** | A informação original capturada (documento, página, arquivo) ou produzida diretamente pelo usuário (nota, rascunho, reflexão). |
| **Conhecimento estruturado** | Conceitos, entidades, atributos, afirmações (claims), hipóteses, perguntas, conclusões e relações extraídos de fontes ou construídos pelo usuário. |
| **Semântica** | O significado atribuído aos conceitos, afirmações e relações (tipos, restrições, contextos, temporalidade e vocabulários). |
| **Ambientes de autoria e projeções** | Formas de editar, organizar e explorar o conhecimento. Mapas mentais, canvas e wikis mantêm organização própria (hierárquica, espacial ou editorial) e são editáveis; grafos filtrados, árvores temáticas e linhas do tempo atuam primordialmente como projeções analíticas. |
| **Índices** | Estruturas auxiliares para localizar e recuperar informações (textual, vetorial, estruturada). |
| **Agentes** | Interfaces inteligentes que consultam e operam sobre o conhecimento mediante permissões. |

A plataforma trata o **modelo canônico** como a estrutura lógica compartilhada; ambientes de autoria preservam sua organização própria vinculada por referências a esse núcleo, enquanto projeções analíticas e índices são derivados e atualizados de forma controlada.

---

## 5. Princípios fundamentais

1. **O conhecimento pertence ao usuário.** Dados e estruturas devem permanecer sob seu controle e ser exportáveis.
2. **As fontes originais devem ser preservadas.** O documento ou a página capturada não é substituído por resumos ou extrações.
3. **A informação precisa manter sua proveniência.** Cada afirmação, hipótese e relação deve registrar evidência externa ou autoria e histórico próprio, além de método e estado de validação.
4. **A construção autoral é cidadã de primeira classe.** O usuário pode criar ideias, hipóteses, perguntas e conclusões livremente, sem exigir fontes externas.
5. **O modelo de conhecimento deve ser independente da interface.** O núcleo canônico não se confunde com o layout de um mapa, canvas ou wiki.
6. **Mapas mentais, canvas e wikis são ambientes de autoria com organização própria.** Relações hierárquicas, espaciais e organizacionais não devem ser confundidas com relações semânticas do núcleo.
7. **Diferentes representações devem compartilhar referências ao conhecimento.**
8. **Informações divergentes podem coexistir.** Afirmações e hipóteses conflitantes devem ser representadas com contexto, temporalidade e evidências, sem consolidação forçada.
9. **LLMs devem propor e auxiliar, não decidir irrestritamente.** Inferências não se tornam conhecimento consolidado sem validação adequada.
10. **A validação deve separar conformidade estrutural, coerência semântica, suporte evidencial e julgamento humano.** Validação determinística é usada onde aplicável, mas não substitui verificação factual ou revisão humana proporcional ao risco e à incerteza.
11. **Os dados devem ser exportáveis e reconstruíveis.**
12. **A arquitetura deve permitir substituição de modelos e componentes.**
13. **A solução deve começar simples e evoluir conforme necessidades comprovadas.**
14. **Não adotar múltiplos bancos, serviços ou agentes sem justificativa.**
15. **A complexidade operacional deve ser proporcional ao benefício entregue.**

---

## 6. Modelo de conhecimento

### 6.1 Modelo canônico

A plataforma não trata cada mapa, grafo, wiki ou índice como base isolada. Existe uma **estrutura lógica compartilhada**, independente da tecnologia de persistência, capaz de representar:

- **Identidade estável** para cada elemento do conhecimento.
- **Fontes e documentos** (externos ou produzidos pelo usuário).
- **Trechos e evidências** (incluindo região em página, quando aplicável).
- **Conceitos e entidades**.
- **Afirmações (claims) e hipóteses** — unidades proposicionais que podem ser sustentadas por evidências, contestadas ou permanecer em aberto.
- **Perguntas e conclusões autorais** — registros do raciocínio do usuário, sem obrigatoriedade de fonte externa.
- **Atributos e relações semânticas tipadas**.
- **Autoria, contexto e temporalidade** — quem afirmou ou propôs, em qual contexto/escopo e em qual marco temporal (data da fonte, validade ou momento da elaboração).
- **Ontologias / vocabulários de domínio**.
- **Metadados, proveniência e versões** — incluindo autoria e histórico como mecanismos de proveniência.
- **Estado de validação** — distinguindo conformidade estrutural, semântica, evidencial e revisão humana (proposto, em revisão, validado, contestado, rejeitado).

A separação entre **conceitos/entidades** e **afirmações/hipóteses** permite que **informações divergentes coexistam sem consolidação indevida**: duas fontes (ou uma fonte e uma hipótese do usuário) podem sustentar afirmações conflitantes sobre o mesmo conceito, cada qual preservando sua autoria, contexto, temporalidade e evidências.

### 6.2 Relações semânticas versus relações organizacionais, hierárquicas e espaciais

O modelo distingue explicitamente dois tipos de vínculo:

- **Relações semânticas** — pertencem ao modelo canônico e expressam significado no domínio (ex.: *causa*, *depende de*, *contradiz*, *sustenta*, *especializa*).
- **Relações organizacionais, hierárquicas e espaciais** — pertencem a um ambiente específico de autoria (ex.: ordem de ramos em um mapa mental, agrupamento visual ou coordenadas em um canvas, estrutura de seções em uma wiki).

Mapas mentais, canvas e wikis funcionam como **ambientes de autoria editáveis**, com estrutura própria preservada, que referenciam elementos do modelo canônico. Alterar a posição de um cartão no canvas ou reorganizar um ramo no mapa mental não altera indevidamente a semântica do núcleo, a menos que o usuário explicite uma relação semântica.

### 6.3 Exemplo ilustrativo

Um artigo sobre arquitetura de software é importado. A plataforma:

1. Preserva o artigo original e seus metadados.
2. Identifica (com assistência de LLM) conceitos (como arquitetura orientada a eventos, microsserviços e consistência eventual) e propõe afirmações vinculadas a trechos do artigo.
3. Associa evidências, contexto e temporalidade às afirmações propostas.
4. Identifica conceitos já existentes no modelo canônico para evitar duplicidade, sinalizando eventuais divergências com afirmações anteriores sem sobrescrevê-las.
5. Permite que o usuário incorpore os novos elementos em um mapa mental, canvas ou wiki existente, preservando a organização própria desses ambientes, ou crie novas estruturas.
6. Permite que o usuário registre suas próprias hipóteses, perguntas ou conclusões sobre o tema, com autoria e histórico como proveniência.
7. Disponibiliza o conteúdo para consultas por agentes, com rastreabilidade às fontes, evidências e estados de validação.

Se o usuário editar uma relação semântica ou incluir um conceito, a plataforma registra a alteração e avalia quais projeções analíticas e índices precisam ser atualizados, sem destruir edições manuais feitas em ambientes de autoria. **Não se pressupõe sincronização automática irrestrita** entre todas as visualizações.

### 6.4 Conflitos, versões e atualizações

- Alterações no modelo canônico geram eventos de invalidação seletiva para projeções analíticas e índices; ambientes de autoria editáveis recebem notificações de atualização sem perda de sua organização própria.
- Projeções analíticas podem ser regeneradas sob demanda ou em lotes controlados.
- Conflitos factuais (ex.: duas fontes com conclusões opostas) coexistem como afirmações distintas com suas respectivas evidências, contextos e temporalidades; conflitos de governança (ex.: relação rejeitada pelo usuário versus nova proposição da IA) são tratados com estados explícitos e fila de revisão.
- Versionamento permite reconstruir o estado do conhecimento e o histórico de autoria em um ponto no tempo.
- Mudanças nas fontes originais (re-ingestão) disparam reprocessamento e comparação com o conhecimento já validado, sem sobrescrever silenciosamente decisões humanas.

```mermaid
flowchart TB
    subgraph Canonico["Modelo canônico (núcleo compartilhado)"]
        Fontes[Fontes e documentos]
        Evidencias[Trechos e evidências]
        Conceitos[Conceitos e entidades]
        Claims[Afirmações, hipóteses, perguntas e conclusões]
        RelSem[Relações semânticas tipadas]
        Ontologias[Ontologias / vocabulários]
        Meta[Autoria, contexto, temporalidade, proveniência, versões e validação]
    end

    Fontes --> Evidencias
    Evidencias --> Claims
    Claims --> Conceitos
    Conceitos --> RelSem
    Ontologias --> Conceitos
    Ontologias --> RelSem
    Meta -.-> Fontes
    Meta -.-> Claims
    Meta -.-> RelSem

    subgraph Autoria["Ambientes de autoria editáveis (organização própria)"]
        MM[Mapa mental - hierárquico]
        Canvas[Canvas - espacial]
        Wiki[Wiki - editorial]
    end

    subgraph Projecoes["Projeções analíticas"]
        KG[Knowledge Graph]
        Arvore[Árvore temática]
        Timeline[Linha do tempo]
    end

    Canonico <-->|Referências + edições controladas| Autoria
    Canonico -->|Derivação seletiva| Projecoes
```

---

## 7. Experiência de uso

### 7.1 Captura e autoria livre

O usuário incorpora conteúdo de diferentes fontes externas e também produz conhecimento diretamente:

- **Fontes externas:** URLs e páginas web, RSS e feeds, artigos e PDFs, documentos (texto, planilhas, apresentações), arquivos Markdown, repositórios GitHub (ou equivalentes), imagens e diagramas, conteúdo estruturado (CSV, JSON etc.).
- **Autoria livre:** notas originais, ideias em desenvolvimento, hipóteses, perguntas em aberto, argumentos, sínteses e conclusões próprias, sem exigência de fonte externa.

A captura preserva referência à fonte original, data, contexto e demais metadados disponíveis; a autoria livre preserva identidade do autor, contexto, temporalidade e histórico de evolução como mecanismos de proveniência.

### 7.2 Interpretação assistida

LLMs e processadores especializados auxiliam na identificação de:

- Temas e categorias.
- Conceitos e entidades.
- Definições e afirmações (claims).
- Relações semânticas.
- Referências cruzadas.
- Contradições, divergências e lacunas.

O sistema **distingue conteúdo explícito, notas autorais e inferências** produzidas pelo modelo. Inferências são marcadas como proposições, com método, modelo e confiança estimada (quando disponível), e não entram como conhecimento consolidado sem validação adequada.

### 7.3 Organização, construção e produção

O usuário constrói conhecimento manualmente ou aceita/rejeita sugestões automatizadas. Exemplos de ações:

- Construir livremente um mapa mental ou canvas para pensar um problema e formular hipóteses.
- Incorporar conceitos e afirmações de um artigo a um mapa ou wiki existente.
- Relacionar dois assuntos semanticamente ou apenas organizá-los visualmente.
- Registrar posições divergentes de diferentes autores com seus contextos.
- Construir ou estender uma ontologia de domínio.
- Identificar e fundir conceitos duplicados.
- Revisar afirmações e relações propostas por IA.
- Produzir textos, sínteses ou mapas estruturados para compartilhamento.

### 7.4 Exploração e edição visual

| Interface | Natureza | Papel |
|-----------|----------|--------|
| **Mapa mental** | Ambiente de autoria editável | Organização hierárquica própria, construção livre de ideias, reorganização e edição manual vinculada ao núcleo. |
| **Canvas** | Ambiente de autoria editável | Organização espacial própria de ideias, documentos, cartões e conexões visuais. |
| **Wiki** | Ambiente de autoria editável | Escrita, síntese editorial e navegação por conceitos, notas e documentos relacionados. |
| **Knowledge Graph** | Projeção analítica | Exploração de entidades, afirmações e relações semânticas, incluindo caminhos indiretos. |
| **Árvore temática** | Projeção analítica | Visualização de categorias, subcategorias e dependências. |
| **Linha do tempo** | Projeção analítica | Acompanhamento da temporalidade de fontes, afirmações e evolução de ideias. |

A interface prioriza clareza, manipulação direta e continuidade entre representações (ex.: abrir o mesmo conceito no mapa, no canvas e no grafo sem perder contexto nem misturar layout com semântica).

### 7.5 Consulta inteligente

O usuário interroga o próprio conhecimento. Exemplos:

- Quais conceitos já estudei sobre arquitetura orientada a eventos?
- Quais artigos relacionam agentes de IA e governança?
- Quais afirmações divergem sobre este tema e em quais contextos?
- Quais hipóteses minhas ainda não têm evidências associadas?
- Quais relações ainda não foram validadas?
- Como determinado conceito evoluiu ao longo das minhas anotações?
- Quais fontes sustentam essa conclusão?

As respostas apontam para fontes, evidências ou notas autorais utilizadas.

```mermaid
flowchart LR
    Usuario[Usuário]
    Plataforma[Plataforma]
    Agentes[Agentes]

    Usuario -->|Captura, cria, edita, valida, consulta, produz| Plataforma
    Plataforma -->|Ambientes de autoria, projeções, respostas, sugestões| Usuario
    Agentes -->|Consulta / operação controlada| Plataforma
    Plataforma -->|Contexto + permissões| Agentes
    Usuario -->|Configura permissões e políticas| Agentes
```

---

## 8. Arquitetura conceitual

A arquitetura é organizada em **quatro dimensões conceituais de responsabilidade**, apoiadas por **persistência e portabilidade como fundamentos transversais**, sem impor tecnologias específicas nem introduzir complexidade operacional desnecessária.

### 8.1 Dimensões conceituais e fundamentos transversais

| Dimensão | Responsabilidades |
|----------|-------------------|
| **1. Experiência e autoria** | Interfaces de conhecimento e ambientes editáveis (mapas mentais, canvas, wikis), projeções analíticas (grafo, árvore, linha do tempo), consulta conversacional, produção e compartilhamento. |
| **2. Núcleo de conhecimento e governança** | Modelo canônico (identidade, conceitos, afirmações, hipóteses, relações semânticas, autoria, contexto, temporalidade), camada semântica e ontológica, governança e validação (estrutural, semântica, evidencial e humana), proveniência e versionamento. |
| **3. Aquisição e transformação** | Fontes e conectores (web, arquivos, feeds, repositórios), ingestão e processamento (parsing, OCR, extração multimodal, normalização, segmentação) e motor de interpretação assistida por IA. |
| **4. Recuperação e inteligência** | Motor de recuperação híbrida (textual, vetorial, semântica, estruturada e navegação em grafos), síntese com citações e exposição controlada por APIs e agentes (incl. interfaces tipo MCP). |
| **Fundamentos transversais: Persistência e portabilidade** | Armazenamento local ou portátil de documentos, núcleo canônico, layouts de autoria, versões e índices auxiliares, priorizando formatos abertos, exportação e reconstrução sem aprisionamento tecnológico. |

### 8.2 Diagrama de contexto

```mermaid
flowchart TB
    subgraph Externos["Externos"]
        FontesExt[Fontes: web, PDF, Markdown, Git, imagens...]
        UsuarioExt[Usuário]
        AgentesExt[Agentes e sistemas externos]
    end

    subgraph Plataforma["Plataforma"]
        subgraph DimExp["1. Experiência e autoria"]
            Interfaces[Mapas, Canvas, Wiki, Projeções, Consulta]
        end

        subgraph DimAquis["3. Aquisição e transformação"]
            Aquisicao[Conectores, Ingestão multimodal e Interpretação]
        end

        subgraph DimNucleo["2. Núcleo de conhecimento e governança"]
            Nucleo[Modelo canônico, Camada semântica e Governança]
        end

        subgraph DimRec["4. Recuperação e inteligência"]
            Recuperacao[Motor de recuperação, Síntese e APIs / Agentes]
        end

        Transversal[(Fundamentos transversais: Persistência, Índices e Portabilidade)]
    end

    FontesExt --> Aquisicao
    Aquisicao --> Nucleo
    UsuarioExt <--> Interfaces
    Interfaces <--> Nucleo
    Interfaces <--> Recuperacao
    Nucleo --> Recuperacao
    AgentesExt <--> Recuperacao
    DimExp -.-> Transversal
    DimNucleo -.-> Transversal
    DimAquis -.-> Transversal
    DimRec -.-> Transversal
```

### 8.3 Fluxo principal de captura, interpretação e governança

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as Aquisição e transformação
    participant N as Núcleo e governança
    participant E as Experiência e autoria
    participant R as Recuperação e índices

    U->>A: Importa fonte
    A->>A: Parse / OCR / segmentação / interpretação
    A->>N: Proposições (conceitos, afirmações, relações, evidências)
    N->>N: Validação estrutural e semântica
    N->>N: Verificação evidencial (vínculo com fonte/trecho)
    N->>U: Revisão humana (conforme risco, incerteza ou conflito)
    U->>N: Valida / contesta / rejeita / corrige
    N->>N: Registra versão e proveniência
    N->>E: Notifica ambientes de autoria e atualiza projeções
    N->>R: Atualização seletiva de índices
```

*Nota:* Em fluxos de **autoria livre**, o usuário cria ideias, hipóteses, perguntas ou conclusões diretamente em *Experiência e autoria*, registrando-as no *Núcleo e governança* com autoria e histórico como proveniência, sem passar pela etapa de aquisição de fontes externas.

---

## 9. Papel da inteligência artificial

LLMs e agentes participam em papéis bem delimitados:

1. **Proposição** — sugerir conceitos, entidades, afirmações, relações, resumos, mapas e estruturas a partir do conteúdo.
2. **Organização** — ajudar a identificar duplicatas, divergências, lacunas e sugerir agrupamentos ou categorias.
3. **Recuperação e síntese** — responder perguntas com base no conhecimento validado, nas notas autorais e nas fontes, com citações explícitas.
4. **Operação controlada** — agentes podem ler e, sob permissão, propor alterações; escrita consolidada passa por governança.

Princípios de uso da IA:

- Separar **proposição** de **julgamento** (o modelo que propõe não deve ser o único a decidir o que entra no conhecimento consolidado).
- Registrar método, modelo e, quando disponível, estimativa de confiança — sem tratar confiança estimada como verdade factual.
- Utilizar validação determinística para conformidade estrutural e regras semânticas, sem atribuir a ela poder de aprovação factual.
- Manter o usuário como decisor final em validações de alto impacto, conflitos ou alta incerteza.

---

## 10. Governança e confiabilidade

A governança é fundamento da plataforma. A IA **não tem autoridade irrestrita** para transformar inferência em conhecimento consolidado, e **conformidade estrutural nunca equivale a validação factual**.

### 10.1 Dimensões da validação

A plataforma separa quatro níveis distintos de validação:

1. **Validação estrutural (determinística):** verifica integridade de formato, campos obrigatórios, identificadores e esquema.
2. **Validação semântica (determinística / assistida):** verifica compatibilidade de tipos, restrições de vocabulário/ontologia e coerência formal das relações.
3. **Validação evidencial:** verifica a existência e a pertinência do vínculo com a evidência (trecho/região da fonte) ou, no caso de conteúdo autoral, o registro explícito de autoria e classificação como hipótese/opinião/conclusão própria.
4. **Validação humana:** julgamento do usuário quanto à relevância, veracidade, contexto, resolução de conflitos ou consolidação no núcleo.

### 10.2 Fluxo conceitual de validação

1. Captura da fonte (ou criação autoral pelo usuário).
2. Extração de conteúdo e proposição de conceitos, afirmações e relações (no caso de fontes externas).
3. Validação estrutural (regras de esquema e integridade).
4. Validação semântica (tipos, ontologia e coerência formal).
5. Validação evidencial (verificação de suporte em evidência ou registro de autoria).
6. Revisão humana obrigatória para consolidação factual de proposições de IA, itens com conflito/incerteza ou alto impacto (itens puramente estruturais ou autoria direta do usuário seguem regras próprias, mantendo estado explícito).
7. Aprovação, marcação como hipótese/contestado ou rejeição.
8. Persistência da versão com proveniência e histórico.
9. Atualização seletiva de projeções analíticas, índices e notificação a ambientes de autoria.
10. Disponibilização para consulta com indicação clara do estado de validação.

### 10.3 Metadados de rastreabilidade

Cada informação deve permitir identificar, quando aplicável:

- Origem (fonte externa ou autoria do usuário).
- Trecho ou região de evidência (quando derivada de fonte).
- Contexto e temporalidade.
- Método de extração ou criação.
- Modelo utilizado (quando assistido por IA).
- Data de processamento ou autoria.
- Confiança estimada (pelo modelo).
- Resultado de cada camada de validação (estrutural, semântica, evidencial e humana).
- Histórico de alterações e versões.

**Confiança estimada pelo modelo e conformidade estrutural não equivalem a verdade factual.**

```mermaid
stateDiagram-v2
    [*] --> Capturado: fonte externa
    [*] --> CriadoAutoral: autoria do usuário

    Capturado --> Extraido
    Extraido --> Proposto

    Proposto --> ValidacaoEstrutural
    CriadoAutoral --> ValidacaoEstrutural

    ValidacaoEstrutural --> Rejeitado: falha de esquema
    ValidacaoEstrutural --> ValidacaoSemantica: estrutura ok

    ValidacaoSemantica --> RevisaoHumana: conflito de tipo / ontologia
    ValidacaoSemantica --> ValidacaoEvidencial: semântica ok

    ValidacaoEvidencial --> RevisaoHumana: proposição de IA / sem evidência / divergência
    ValidacaoEvidencial --> ValidadoAutoral: autoria direta registrada

    RevisaoHumana --> Consolidado: aprovação humana
    RevisaoHumana --> HipoteseOuContestado: mantido em aberto
    RevisaoHumana --> Rejeitado: rejeição humana

    ValidadoAutoral --> Persistido
    Consolidado --> Persistido
    HipoteseOuContestado --> Persistido

    Persistido --> Indexado
    Indexado --> Consultavel
    Rejeitado --> [*]
```

---

## 11. Recuperação e consulta

Estratégias de recuperação coexistentes; a escolha depende da pergunta e do tipo de conhecimento:

| Estratégia | Uso típico |
|------------|------------|
| **Busca lexical** | Termos exatos, identificadores, citações literais. |
| **Busca vetorial** | Similaridade semântica, paráfrases. |
| **Busca estruturada** | Atributos, filtros, metadados, estado de validação, temporalidade. |
| **Consulta em grafos** | Relações semânticas, caminhos, vizinhanças, divergências entre afirmações. |
| **Recuperação híbrida** | Combinação de evidências de várias estratégias. |
| **RAG** | Respostas fundamentadas em trechos de documentos e notas autorais. |
| **GraphRAG** | Exploração de relações e contexto global no grafo. |
| **Consultas a dados estruturados** | Quando houver fontes tabulares ou SQL. |

Não se pressupõe que todo conteúdo precise ser transformado em embedding ou em grafo. O motor de recuperação seleciona a estratégia (ou combinação) adequada.

---

## 12. Interoperabilidade e portabilidade

A plataforma evita aprisionamento tecnológico prioritizando formatos abertos e legíveis, tratados como fundamento transversal.

### 12.1 Famílias de formatos (conceituais)

| Família | Exemplos | Papel |
|---------|----------|--------|
| **Conteúdo** | Markdown, texto, PDF (preservado) | Documentos e notas autorais. |
| **Mapas** | FreeMind/Freeplane `.mm`, OPML | Hierarquias e mapas mentais editáveis. |
| **Grafos** | GraphML, formatos de property graph | Estruturas de relações semânticas. |
| **Canvas** | JSON Canvas (`.canvas`) | Organização espacial editável. |
| **Intercâmbio semântico** | JSON, YAML, serializações de ontologia | Vocabulários, esquemas e metadados de proveniência. |

### 12.2 Princípios

- Exportação e importação devem permitir reconstruir o conhecimento essencial (fontes, evidências, conceitos, afirmações, hipóteses, relações, estados de validação e organização dos ambientes de autoria).
- Versionamento (ex.: Git sobre arquivos legíveis) favorece auditoria, histórico de autoria e portabilidade.
- Compatibilidade entre formatos específicos deve ser verificada caso a caso; não se declara interoperabilidade sem evidência de contratos e limitações.

---

## 13. Projetos de referência e contribuições

Os projetos a seguir são **fontes de inspiração arquitetural e funcional**. Não se afirma que sejam componentes diretamente integráveis entre si sem evidência. Para cada um: problema que resolve, capacidade que inspira, responsabilidade possível em arquitetura futura, o que não deve ser confundido com sua contribuição, e limitações.

*Data de consulta das fontes primárias: dezembro de 2026.*

### 13.1 FreeMind e Freeplane

- **URLs:** https://freemind.sourceforge.io/ · https://www.freeplane.org/ · https://github.com/freeplane/freeplane
- **Licenças (verificadas):** FreeMind sob GNU GPL v2+ (pacote completo sob GPL v3+); Freeplane sob GNU GPL-2.0.
- **Problema que resolvem:** edição e navegação de mapas mentais hierárquicos de forma leve e local.
- **Capacidade que inspira:** construção livre, organização hierárquica própria, navegação visual, exportação e interoperabilidade de mapas (XML, vários formatos de saída).
- **Responsabilidade possível:** referência para a interface editável de mapa mental e para formatos de intercâmbio hierárquico.
- **O que não confundir:** não são bases de conhecimento semântico nem motores de grafo ou RAG.
- **Limitações:** modelo predominantemente hierárquico; manutenção de relações e proveniência ficam a cargo do usuário; integração nativa com LLMs é externa.

### 13.2 Obsidian

- **URL:** https://obsidian.md/
- **Licença (verificada):** software proprietário (código fechado; gratuito para uso pessoal, licença comercial opcional); os arquivos do usuário permanecem em Markdown local.
- **Problema que resolve:** organização de conhecimento em arquivos Markdown locais, com links e navegação contextual.
- **Capacidade que inspira:** conteúdo legível por humanos, wikilinks, arquivos portáveis, relações entre documentos, organização versionável, canvas e grafo de notas.
- **Responsabilidade possível:** inspiração para a camada de conteúdo em Markdown e para a navegação e autoria tipo wiki.
- **O que não confundir:** não é um projeto open source; além disso, seu grafo de notas não é um knowledge graph ontológico nem um motor de extração/validação.
- **Limitações:** núcleo proprietário; relações e estrutura dependem fortemente do usuário; capacidades avançadas de IA e RAG vêm de plugins/ecossistema, não do núcleo.

### 13.3 OntoSmith

- **URL:** https://github.com/Dongbumlee/ontosmith  
- **Licença (verificada no repositório):** MIT  
- **Problema que resolve:** construção de knowledge graphs orientados por ontologia, com julgamento de fatos e rastreabilidade a evidências.
- **Capacidade que inspira:** definição de estrutura semântica (contrato de extração) antes da escrita; separação entre proposição e julgamento; validação de relações; proveniência; governança do conhecimento; exposição via API/MCP.
- **Responsabilidade possível:** inspiração para o motor de interpretação + governança (proposição vs. julgamento) e para o modelo de evidência por afirmação/triple.
- **O que não confundir:** não é editor formal de OWL com raciocínio axiomático; o “ontology” aqui é um contrato plano de tipos de entidade/relação.
- **Limitações:** dependência de Neo4j no fluxo de build descrito; foco em pipelines de extração governada, não em UI de mapas mentais pessoais.

### 13.4 PID-to-Knowledge-Graph

- **URL:** https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph  
- **Licença (verificada):** MIT  
- **Problema que resolve:** interpretação multimodal de P&IDs/PFDs (digitais ou escaneados) e extração de grafo de processo (fluxo, instrumentos, laços de controle).
- **Capacidade que inspira:** interpretação de documentos visuais; extração de entidades e relações; combinação de LLM (leitura visual) com processamento determinístico (montagem do grafo, QA); proveniência por página/região; relatórios de qualidade e incerteza.
- **Responsabilidade possível:** inspiração para o bloco de ingestão multimodal e para processadores especializados de domínio.
- **O que não confundir:** é um skill/pipeline orientado a diagramas de processo industrial, não uma plataforma geral de PKM.
- **Limitações:** qualidade depende da legibilidade dos desenhos; laços de controle derivados de tags ISA e linhas de sinal; saída exige revisão de engenharia antes de uso crítico.

### 13.5 RAGFlow

- **URL:** https://github.com/infiniflow/ragflow  
- **Licença (verificada no repositório):** Apache-2.0  
- **Problema que resolve:** ingestão documental heterogênea, compilação de conhecimento e recuperação assistida por IA (RAG + agentes).
- **Capacidade que inspira:** processamento de fontes diversas; parsing e segmentação; geração de artefatos (wikis, grafos, árvores, mind maps, timelines etc.) em nível de documento/dataset; RAG multi-etapas; citações; integração com agentes.
- **Responsabilidade possível:** inspiração para ingestão, knowledge compilation e motor de recuperação/RAG.
- **O que não confundir:** é um engine de RAG/contexto orientado a produção, não um modelo canônico pessoal com governança fina de cada relação.
- **Limitações:** complexidade operacional de deploy; a “compilação de conhecimento” gera artefatos úteis, mas a governança de cada proposição como na visão deste documento precisa ser desenhada à parte.

### 13.6 Relate

- **URL:** https://github.com/relatedb/relate  
- **Documentação:** https://relatedb.ai/  
- **Licença (verificada no repositório):** Apache-2.0  
- **Problema que resolve:** persistência e consulta de property graphs de forma embarcada (local), com Cypher e integração com ferramentas de agentes.
- **Capacidade que inspira:** property graph; consultas Cypher; representação associada a Markdown/wikilinks em alguns fluxos; persistência local; APIs, SDKs e MCP.
- **Responsabilidade possível:** inspiração para camada de persistência de grafo embarcada e exposição a agentes.
- **O que não confundir:** é um motor de grafo, não um sistema completo de captura, validação e múltiplas UIs de conhecimento.
- **Limitações:** maturidade e superfície de features devem ser avaliadas conforme a versão; não substitui sozinho o modelo canônico nem a governança.

### 13.7 NVIDIA Auto Ontology

- **URL:** https://github.com/NVIDIA/auto-ontology  
- **Licença (verificada em documentação pública):** Apache-2.0  
- **Problema que resolve:** construção de camada semântica/ontológica sobre metadados de dados estruturados, para grounding de agentes (ex.: text-to-SQL).
- **Capacidade que inspira:** geração de conceitos de negócio a partir de metadados; mapeamento conceito ↔ estrutura de dados; descoberta de relacionamentos; métricas; validação com dados; certificação humana; recuperação semântica; geração determinística de consultas.
- **Responsabilidade possível:** inspiração para a camada semântica quando houver fontes estruturadas e para o padrão de certificação humana de definições.
- **O que não confundir:** foco em dados empresariais e analytics agentic, não em PKM visual a partir de documentos livres.
- **Limitações:** stack orientada a metadados de bancos e fluxos de certificação de métricas; escopo diferente do mapa mental + documentos pessoais.

### 13.8 JSON Canvas

- **URL:** https://jsoncanvas.org/  
- **Especificação:** https://jsoncanvas.org/spec/1.0  
- **Repositório:** https://github.com/obsidianmd/jsoncanvas  
- **Licença (verificada no repositório):** MIT  
- **Problema que resolve:** formato aberto e portável para dados de canvas infinito (nós e arestas).
- **Capacidade que inspira:** representação de elementos visuais, organização espacial própria, conexões, interoperabilidade entre ferramentas.
- **Responsabilidade possível:** formato de intercâmbio e persistência para o ambiente de autoria “canvas”.
- **O que não confundir:** é um formato de layout espacial, não um modelo semântico de conhecimento.
- **Limitações:** especificação deliberadamente conservadora; não cobre todos os recursos de todas as ferramentas de canvas.

---

## 14. Cenários de utilização

### Cenário A — Estudo de um tema

| Aspecto | Descrição |
|---------|-----------|
| **Entrada** | Artigos, PDFs e páginas sobre um tema (ex.: arquitetura orientada a eventos). |
| **Processamento** | Ingestão, segmentação, proposição de conceitos, afirmações e relações semânticas, associação de evidências e validações estrutural, semântica e evidencial. |
| **Participação da IA** | Extração de conceitos e afirmações, sugestão de estrutura inicial de mapa mental e de ligações entre fontes. |
| **Participação humana** | Revisão de conceitos duplicados, validação humana de afirmações e relações, edição e organização própria no mapa mental ou wiki. |
| **Resultado** | Modelo canônico atualizado; ambientes de autoria (mapa, wiki) enriquecidos sem perda de organização própria; grafo projetado; fontes preservadas. |
| **Benefício** | Visão unificada do tema com rastreabilidade às fontes. |

### Cenário B — Evolução de um conhecimento e coexistência de divergências

| Aspecto | Descrição |
|---------|-----------|
| **Entrada** | Novas fontes sobre um tema já presente na plataforma, trazendo evidências ou conclusões divergentes. |
| **Processamento** | Matching com conceitos existentes; proposição de novas afirmações com contexto e temporalidade; detecção de divergências sem sobrescrita automática. |
| **Participação da IA** | Sugestão de merges de conceitos, novas arestas e alertas de contradição entre afirmações. |
| **Participação humana** | Validação das novas afirmações, decisão sobre manter posições divergentes em coexistência e atualização do estado de validação. |
| **Resultado** | Histórico de evolução do conceito preservado; afirmações conflitantes coexistem com suas respectivas evidências e contextos. |
| **Benefício** | Conhecimento vivo, sem consolidação indevida nem perda de contexto. |

### Cenário C — Construção autoral de ideias, hipóteses e produção

| Aspecto | Descrição |
|---------|-----------|
| **Entrada** | Reflexões, perguntas em aberto, hipóteses e conclusões criadas diretamente pelo usuário em um mapa mental, canvas ou nota Markdown, sem fonte externa. |
| **Processamento** | Registro no modelo canônico com identidade estável, autoria, contexto, temporalidade e histórico como proveniência; validação estrutural e semântica. |
| **Participação da IA** | Opcional: sugestão de conexões com conceitos já existentes, indicação de fontes relacionadas na base ou questionamentos críticos. |
| **Participação humana** | Criação livre, organização espacial/hierárquica, refinamento das hipóteses e eventual produção de um texto ou mapa para compartilhamento. |
| **Resultado** | Conhecimento autoral integrado ao núcleo compartilhado, claramente distinguido de extrações externas e pronto para evoluir ou ser compartilhado. |
| **Benefício** | Suporte ao ato de pensar, construir e produzir conhecimento original, não apenas consumir fontes. |

### Cenário D — Consulta ao conhecimento acumulado

| Aspecto | Descrição |
|---------|-----------|
| **Entrada** | Pergunta complexa do usuário (ex.: “quais fontes sustentam esta conclusão e quais hipóteses minhas ainda estão em aberto?”). |
| **Processamento** | Seleção de estratégia de recuperação (lexical, vetorial, estruturada, grafo, híbrida); filtragem por estado de validação e montagem de evidências. |
| **Participação da IA** | Síntese da resposta com citações a fontes, trechos e notas autorais. |
| **Participação humana** | Avaliação da resposta e, se desejado, atualização do modelo canônico. |
| **Resultado** | Resposta rastreável a fontes, evidências e histórico de autoria. |
| **Benefício** | Uso efetivo do conhecimento acumulado, não apenas busca por palavra-chave. |

### Cenário E — Conhecimento estruturado / multimodal

| Aspecto | Descrição |
|---------|-----------|
| **Entrada** | Documento técnico visual (ex.: diagrama) ou fonte estruturada. |
| **Processamento** | Processador especializado (inspirado em fluxos multimodais) extrai entidades, afirmações e relações; validação estrutural, semântica e evidencial por região. |
| **Participação da IA** | Leitura visual / interpretação; proposição de triples e afirmações. |
| **Participação humana** | Validação humana de itens de baixa confiança ou críticos. |
| **Resultado** | Incorporação ao modelo canônico compartilhado; grafo e demais representações disponíveis. |
| **Benefício** | Conhecimento de fontes “difíceis” entra no mesmo núcleo que artigos e notas. |

---

## 15. Evolução da plataforma

As fases abaixo são **hipóteses de evolução**, não cronograma nem compromisso de entrega. Fundamentos estruturantes — **identidade, relações, proveniência e versionamento** — são estabelecidos desde a primeira fase, evitando retrabalho arquitetural nas etapas seguintes.

### Fase 1 — Núcleo pessoal fundacional

- Identidade estável para fontes, notas, conceitos e afirmações/hipóteses.
- Captura de fontes externas e autoria livre (ideias, hipóteses, perguntas).
- Relações manuais (distinguindo relações semânticas de organização hierárquica/espacial).
- Proveniência (fonte ou autoria) e versionamento desde a origem.
- Ambientes editáveis iniciais (Markdown/wiki e mapas mentais).
- Busca textual e portabilidade básica.

### Fase 2 — Conhecimento assistido e governado

- Parsing e extração automatizada.
- Sugestão de conceitos, afirmações e relações com evidências.
- Validação separada (estrutural, semântica, evidencial e revisão humana).
- Busca semântica e apoio à organização de mapas, canvas e árvores.

### Fase 3 — Conhecimento conectado

- Knowledge graph completo com coexistência de afirmações divergentes.
- Ontologias / vocabulários de domínio.
- Recuperação híbrida e GraphRAG.
- Navegação contínua entre fontes, ambientes de autoria e projeções analíticas.

### Fase 4 — Plataforma agêntica

- Interfaces tipo MCP e APIs controladas.
- Agentes especializados com políticas explícitas de leitura e proposição.
- Consultas complexas e fluxos assistidos de atualização, validação e produção.

A evolução deve ser puxada por necessidades comprovadas, mantendo a complexidade operacional proporcional ao benefício.

---

## 16. Riscos e questões em aberto

- **Consistência entre núcleo canônico e ambientes de autoria** — custo e complexidade de preservar a organização própria de mapas, canvas e wikis mantendo referências válidas ao modelo canônico.
- **Duplicação de conceitos** — necessidade de resolução de identidade e merge cuidadoso.
- **Relações incorretas ou sem evidência** — risco de poluição do grafo se a separação entre validação estrutural, evidencial e humana for fraca.
- **Gestão de divergências** — como apresentar afirmações conflitantes de forma clara sem sobrecarregar a interface.
- **Mudanças nas fontes originais** — re-ingestão e diff semântico ainda pouco padronizados.
- **Evolução de ontologias** — versionamento e migração de vocabulários.
- **Custo de LLMs e embeddings** — especialmente em reprocessamentos frequentes.
- **Dependência de infraestrutura** — quanto mais serviços, maior o custo operacional.
- **Segurança de agentes com permissão de escrita** — necessidade de políticas e auditoria.
- **Portabilidade entre bancos e formatos** — contratos reais vs. compatibilidade anunciada.
- **Escalabilidade de grafos** — em bases pessoais grandes, mas não “enterprise”.
- **Avaliação de qualidade semântica** — métricas ainda limitadas e contexto-dependentes.
- **Experiência de edição e sincronização** entre mapa mental, canvas e grafo — área crítica de UX.

Esses riscos não invalidam a visão; orientam o desenho incremental e a priorização de validação empírica.

---

## 17. Considerações finais

A plataforma proposta não é “mais um gerador automático de mapas mentais”, nem “mais um RAG”, nem “mais um knowledge graph”. É um **ambiente pessoal** para o processo intelectual completo — aprender, pensar, relacionar, construir, validar, produzir e compartilhar conhecimento — no qual:

1. O conhecimento é **capturado ou construído livremente**, com preservação das fontes e da autoria.
2. É **estruturado com rastreabilidade** (evidências, contexto, temporalidade, método e validação em camadas).
3. Permite **coexistência de visões divergentes** e evolução contínua, com assistência de IA e controle humano.
4. É **trabalhado em ambientes de autoria editáveis e projeções analíticas** que compartilham o mesmo núcleo.
5. É **disponibilizado para pessoas e agentes** de forma controlada e portátil.

As referências estudadas — tanto projetos open source (FreeMind/Freeplane, OntoSmith, PID-to-Knowledge-Graph, RAGFlow, Relate, NVIDIA Auto Ontology, JSON Canvas) quanto ferramentas proprietárias de referência no ecossistema local-first (Obsidian) — contribuem com padrões, práticas e capacidades. A solução, contudo, é própria: um modelo canônico expressivo, governança explícita e múltiplas representações a serviço do usuário.

O que ainda precisa ser investigado ou validado inclui, entre outros: o desenho concreto do modelo canônico e de seus vínculos com ambientes de autoria; a UX de revisão de proposições da IA e de visualização de afirmações divergentes; estratégias de merge de conceitos; e o ponto de equilíbrio entre automação e revisão humana em bases pessoais de tamanho real.

---

## 18. Referências

### Projetos e especificações (fontes primárias)

| Projeto | Mantenedor / origem | URL | Licença (verificada) | Consulta |
|---------|---------------------|-----|----------------------|----------|
| FreeMind | Projeto FreeMind (SourceForge) | https://freemind.sourceforge.io/ · https://freemind.sourceforge.io/wiki/index.php/Licensing | Open source (GNU GPL v2+; pacote completo sob GPL v3+) | dez/2026 |
| Freeplane | Projeto Freeplane | https://www.freeplane.org/ · https://github.com/freeplane/freeplane | Open source (GNU GPL-2.0) | dez/2026 |
| Obsidian | Dynalist Inc. / Obsidian | https://obsidian.md/ | Proprietário (código fechado); arquivos do usuário em Markdown local | dez/2026 |
| OntoSmith | Dongbum Lee | https://github.com/Dongbumlee/ontosmith | Open source (MIT) | dez/2026 |
| PID-to-Knowledge-Graph | Scott Duncan | https://github.com/ScottDuncanAI/PID-to-Knowledge-Graph | Open source (MIT) | dez/2026 |
| RAGFlow | InfiniFlow | https://github.com/infiniflow/ragflow | Open source (Apache-2.0) | dez/2026 |
| Relate | relatedb / Neo4j, Inc. | https://github.com/relatedb/relate · https://relatedb.ai/ | Open source (Apache-2.0) | dez/2026 |
| NVIDIA Auto Ontology | NVIDIA | https://github.com/NVIDIA/auto-ontology | Open source (Apache-2.0) | dez/2026 |
| JSON Canvas | Spec aberta (origem Obsidian) | https://jsoncanvas.org/ · https://jsoncanvas.org/spec/1.0 · https://github.com/obsidianmd/jsoncanvas | Open source (MIT) | dez/2026 |

### Conceitos, especificações e literatura de apoio (referências primárias)

- **Proveniência de dados (W3C PROV-DM):** Moreau, L., & Missier, P. (eds.). *PROV-DM: The PROV Data Model*. W3C Recommendation, 30 abr. 2013. Disponível em: https://www.w3.org/TR/prov-dm/
- **Retrieval-Augmented Generation (RAG):** Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS 2020 (arXiv:2005.11401). Disponível em: https://arxiv.org/abs/2005.11401
- **GraphRAG:** Edge, D., Trinh, H., Cheng, N., Bradley, J., Chao, A., Mody, A., Truitt, S., & Larson, J. *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*. 2024 (arXiv:2404.16130). Disponível em: https://arxiv.org/abs/2404.16130
- **Model Context Protocol (MCP):** Especificação oficial do protocolo aberto para integração de modelos de linguagem com fontes de contexto e ferramentas. Disponível em: https://modelcontextprotocol.io/specification/
- **Ontologias formais (W3C OWL 2):** W3C OWL Working Group. *OWL 2 Web Ontology Language Document Overview (Second Edition)*. W3C Recommendation, 11 dez. 2012. Disponível em: https://www.w3.org/TR/owl2-overview/
- **Formatos abertos de intercâmbio:**
  - CommonMark (especificação de Markdown): https://commonmark.org/
  - OPML 2.0 (Outline Processor Markup Language): http://opml.org/spec2.opml
  - GraphML (formato XML para grafos): http://graphml.graphdrawing.org/
  - JSON Canvas 1.0: https://jsoncanvas.org/spec/1.0

---

*Fim do documento.*