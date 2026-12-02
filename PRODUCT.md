# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Analistas de desempenho de futebol no Brasil, profissionais e estudantes, convidados para o programa beta. Usam principalmente no computador, em sessões longas, preenchendo formulários com dados vindos de vídeo, planilhas de scout e plataformas GPS (Catapult, STATSports, Polar), para depois entregar relatórios à comissão técnica, ao clube ou ao atleta.

## Product Purpose
Transformar dados estruturados de atleta, clube, adversário e prospecção em relatórios profissionais gerados por IA (métricas técnicas, físicas e táticas, pontos fortes e de atenção, recomendações, score e radar de performance), em minutos em vez de horas de planilha. Sucesso = o analista preenche rápido, confia no resultado e apresenta o relatório sem retrabalho.

## Positioning
A primeira ferramenta em português que une IA e análise de desempenho no futebol, com formulários pensados por e para analistas e ajuste automático por posição e perfil do atleta.

## Operating Context
- Módulos: Análise de Atleta, Análise de Clube, Prospecção (IA embutida), Histórico, Dashboard de elenco, Pré-jogo, Bola parada, Análise de vídeo, Risco de lesão, Planos, Feedback.
- Fluxo: login (Supabase) → escolher módulo → preencher seções (nem todos os campos são obrigatórios) → gerar análise → exportar PDF (com radar), TXT ou copiar.
- Relatórios ficam salvos no histórico da conta; avaliação de 1 a 5 estrelas após cada relatório.

## Capabilities and Constraints
- Single-file static app (index.html) publicado no GitHub Pages; Supabase para auth/dados; proxy de IA em Cloudflare Worker; Chart.js para radar e gráficos; Tabler Icons.
- Todo o comportamento existente (IDs, handlers, geração de prompts, exportação) deve ser preservado.
- Fase beta: acesso Pro liberado para testers.

## Brand Commitments
- Nome "Potencial Sports" e o logo atual (PNG embutido).
- Verde da marca #39d41a.
- Tagline: "Acelerando sua análise."
- Idioma: português do Brasil.

## Evidence on Hand
Manual v2 (Potencial_Sports_v2_Manual.pdf) no projeto. Não há depoimentos, clientes ou números de uso publicados: nada disso deve ser inventado.

## Product Principles
1. A experiência do analista vem primeiro: preencher rápido, sem atrito, com contexto onde ajuda.
2. Credibilidade profissional: o resultado precisa parecer pronto para apresentar a um clube.
3. Dados em destaque: scores, radar e métricas são o centro visual, não a decoração.
4. Tecnologia com equilíbrio: sofisticado sem exagero que atrapalhe o uso.
