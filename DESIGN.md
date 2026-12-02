# Design — Potencial Sports

Direção: **Relatório de scouting**. A interface fala a língua dos relatórios de dados do futebol: score, radar, completude e a ação de gerar leem primeiro; o resto fica calmo. Modo: Operate (ferramenta de trabalho para analistas, uso longo no computador).

## Cor
Tema escuro grafite azulado, sem brilho neon.

| Token | Valor | Uso |
|---|---|---|
| `--ground` | #0a0d11 | fundo do app |
| `--rail` | #0e1217 | header, barra de módulos, sidebar |
| `--surface` | #121820 | blocos de seção, cards |
| `--surface-2` | #171e28 | campos, blocos aninhados |
| `--surface-3` | #1d2531 | hover, segmento ativo |
| `--line` / `--line-2` / `--line-3` | #1f2833 / #2a3542 / #3a4757 | hairlines e bordas |
| `--ink` … `--ink-4` | #e8edf3 · #b3bdca · #94a0b0 · #7d8999 | texto (todos ≥ 4.5:1 nas superfícies) |
| `--brand` | #39d41a | **só** ação primária, seleção e estado positivo |
| `--danger` / `--warn` / `--info` | #f0525a / #f5a524 / #4ea4ff | estados |
| `--d1…--d6` | verde, azul, âmbar, violeta, ciano, rosa | séries de gráficos com várias categorias |

Barras de score de uma única medida usam cor por faixa (≥75 verde, 50–74 âmbar, <50 vermelho) com marcas de referência em 50 e 75. A paleta categórica fica para gráficos multi-série (comparativo, evolução).

## Tipografia
- Interface: **Barlow** 400/500/600/700, corpo 15px, campos 14.5px, rótulos 13px em sentence case.
- Números, scores e títulos de página: **Barlow Semi Condensed** 500–700, `tabular-nums`.
- Títulos de página 28px; títulos de seção 16px/600 com ícone Tabler em selo 30px.

## Forma e espaço
Raios 12 (blocos) / 10 / 7 (campos) / 5. Campos 40px de altura, botões 38px (grande 46px). Grade de formulário 2–3 colunas, gap 16×18. Conteúdo até 1080px. Sombra só em elementos flutuantes (modal, tooltip, toast).

## Ícones
Tabler Icons (webfont). Emoji não são usados como ícones de interface.

## Assinatura: completude de dados
- Sidebar: cada seção mostra `preenchidos/total` e uma barra fina estilo percentil que se atualiza ao digitar.
- Cabeçalho de cada módulo de formulário: medidor segmentado "Dados preenchidos" (um segmento por seção) + atalho **Gerar** que leva à seção de geração.
- Mobile: as mesmas seções viram uma faixa rolável de chips com as barras.
Implementação: script final em `index.html` (camada "Potencial Sports — camada de interface"); não altera IDs nem handlers existentes.

## Componentes-chave
Navegação de módulos agrupada (Análise · Acompanhamento · Conta) com sublinhado verde no ativo; segmentados (`.etab`, `.pj-input-tab`, `.bp-sit-tab`) em trilho com item ativo elevado; chips arredondados com seleção verde suave; faixa de estatísticas única dividida por hairlines no Dashboard; estados vazios com contorno tracejado.

## Movimento
Transições de 150–350ms em cor, borda e largura das barras; `prefers-reduced-motion` desliga tudo.
