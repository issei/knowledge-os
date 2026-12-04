# 11 · Plano de validação

Plano a executar na futura implementação. A engenharia reversa neste pacote é leitura técnica; nenhum teste operacional abaixo foi executado. Fixar versões de artefato, parser, vocabulário e modelo; registrar máquina, corpus, critérios e saídas antes de comparar alternativas.

## Corpus, oráculos e métricas

Montar corpus pequeno, licenciado ou de autoria própria: 2 mapas de teste com no mínimo 3 níveis, IDs, links cruzados e estilo; 3 arquivos Markdown com wikilinks/frontmatter; 2 URLs capturadas com revisões; 1 feed com GUID repetido, itens com datas diferentes e uma atualização real; 2 PDFs (um textual com colunas/tabela, um digitalizado, com caixas anotadas); 1 repositório pequeno com pelo menos dois commits; 1 canvas com geometria, cards e arestas; afirmações em português e fontes contraditórias. Incluir caracteres multibyte, arquivo grande controlado, link quebrado, duplicata e um registro privado. Autor e revisor definem IDs, fatos/hipóteses, seletor, valores permitidos e respostas inconclusivas antes dos ensaios; divergências são registradas.

| ID | Experimento e oráculo de aceite |
|---|---|
| T01 | Importar .mm, criar mapa em branco, arrastar/reordenar e repetir por teclado. Verificar parent/ordinal, foco, rótulos, links, nós dobrados e recusa de ciclos; desfazer restaura forma lógica sem eliminar eventos. R01/R09 |
| T02 | Capturar Markdown/PDF/URL/RSS/repositório fixo e reimportar. Original bate checksum, fonte e versões distinguíveis, duplicação sem efeito, GUID não confunde data e commit liga a arquivo; parser indisponível deixa aviso e original, não simula sucesso. R02 |
| T03 | Extrair fato e relação, propor uma relação errada e uma caixa inválida. Resolver seletor na versão correta, abrir fonte, distinguir falha estrutural/evidencial; mudanças de hash exigem nova revisão. R03/R05 |
| T04 | Criar hipótese sem fonte e duas alegações incompatíveis; aceitar uma no contexto A, rejeitar a outra no B, reverter e auditar. Nenhuma fusão/supressão automática; afirmação de autoria claramente marcada, não confundida com fato com fonte. R03/R04/R05 |
| T05 | Abrir mesmo conceito em mapa/canvas/documento. Alterar posição e rótulo local: outras visões preservadas; editar título compartilhado por comando separado: aparece nas referências sem sobrescrever rótulos locais; revisão concorrente recusada. R09 |
| T06 | Round-trip do próprio pacote entre duas instalações e ida/volta separada em .mm/JSON Canvas/MD. Exigir 100% dos campos classificados como preservados nas amostras, sem prometer fidelidade de estilos de terceiros; toda perda/atributo desconhecido relatado. R01/R07 |
| T07 | Exportar snapshot, restaurar vazio, corromper um blob, mudar schema e repetir de forma segura. Hash divergente impede importação; após regenerar, comparar links e histórico e repetir consultas estáveis. R02/R07/R10 |
| T08 | Consultar perguntas diretas, sem resposta e com conflito. Cada alegação factual computada tem evidência da revisão admitida ou é apresentada como inconclusiva; perguntas de conflito mostram ambas as versões e datas. R04/R06 |
| T09 | Comparar busca lexical, híbrida e por relações num corpus congelado, usando pelo menos 30 perguntas, incluindo 10 lexicais, 10 paráfrases e 10 desafios (multi-hop, conflito ou sem resposta). Medir Recall@5 e MRR em consultas respondíveis; citação correta, abstenção e latência/custo separadamente. Não aprovar novo método sem ganho na sua classe de perguntas e sem vazamentos ou piora acima do limite pré-fixado. R06 |
| T10 | Simular export para corpus público em instância limpa, com origem pública, privada e licença indefinida. Apenas itens aprovados e anexos elegíveis saem; 100% dos IDs de arquivos privados/indefinidos e de suas evidências ficam excluídos, mesmo em citações transitivas. R07/R11 |
| T11 | Pela interface humana e MCP, comparar read/propose/apply com revisão desatualizada, ator indevido, input instrucional vindo de documento e duas chamadas idênticas. Agente nunca aprova/publica; log faz a cadeia e nenhuma proposta muda grafo público antes da promoção. R05/R08 |
| T12 | Inspecionar retorno da API, MCP, busca, cache, export e log com um registro privado. Zero conteúdo, contagens identificáveis ou identificadores privados não autorizados; bloqueio de destinos privados no conector remoto, renderização inerte e limites de jobs conferidos com entradas benignas de teste. R08/R10/R11 |
| T13 | Perfil de ensaio proposto: 2 vCPU/4 GiB, lote de 100 fontes/1.000 fragmentos, concorrência 1, edição simultânea. Medir pico de RSS, p95 pesquisa lexical e duração de reconstrução; candidatos iniciais: sem OOM, pico ≤3 GiB e p95 ≤1 s no workload, contabilizando falhas e aquecimento. R10 |

Porta T09 recomendada, não resultado: ajustar critérios em piloto separado; exemplo de margem a pré-registrar, ganho ≥10 pontos percentuais no Recall@5 de paráfrases sem perda >5 pp no conjunto lexical, mantendo a taxa de citação correta e a de abstenção fora de regressão. Reportar contagens e intervalos com amostra pequena; não extrapolar. Para T13, se a meta limiar não fizer sentido no hardware real, revisar antes do ensaio final.

## Evidência e relatório

Para cada execução: ID do teste, commit/schema, corpus/hash, passos, esperado/observado, diff e logs minimizados, status e responsável. Relatório separa inspeção estática, teste automatizado executado e aceite humano. Classificar divergências como perda de dados, segurança, recuperação, UX ou desempenho. Vazamento, corrupção silenciosa, autorização indevida ou afirmação promovida com gate inválido são bloqueadores de release. Casos reais por projeto de referência não substituem esses ensaios.

