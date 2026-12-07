---
name: roteiro-santiago-mapa
world: Caderno Cartográfico dos Andes
accent: "#8C2D2B"
accent_dark: "#E27A62"
fonts: ["Fraunces", "Plus Jakarta Sans", "JetBrains Mono"]
---

# DESIGN.md — Roteiro Santiago & Andes

## 1. O Mundo Visual
- **Material:** Papel mineral morno no modo claro (`#F6F3EC`) e ardósia vulcânica seca no modo escuro (`#141210`).
- **Luz e profundidade:** Bordas finas de `1px` (`--line`) no painel lateral, cabeçalho e extratos; sem sombras em cards de conteúdo. Apenas os controles flutuantes sobre o mapa Leaflet usam elevação funcional discreta.
- **Cor de ação única:** Carménère andino (`#8C2D2B` claro / `#E27A62` escuro), usada exclusivamente na aba ativa, no bloco principal de orçamento e nas ações primárias.

## 2. Tokens Principais (`index.html`)
- `--bg`: `#F6F3EC` (dark: `#141210`)
- `--surface`: `#FDFBF7` (dark: `#1D1A17`)
- `--sunken`: `#ECE7DC` (dark: `#27231E`)
- `--ink-1`: `#1F1C18` (dark: `#F5F1E8`)
- `--ink-2`: `#4B453D` (dark: `#D1C9BA`)
- `--ink-3`: `#5C554C` (dark: `#9C9384`)
- `--line`: `#DDD6C7` (dark: `#332D26`)
- `--accent`: `#8C2D2B` (dark: `#E27A62`)

## 3. Tipografia e Números
- **Títulos:** `Fraunces` (`letter-spacing: -0.02em`) com ponto final na moldura.
- **Corpo e controles:** `Plus Jakarta Sans`.
- **Valores monetários, horários e distâncias:** `JetBrains Mono` / `.num` (`font-variant-numeric: tabular-nums`).

## 4. Estrutura Dominante por Aba
- **`Todos os Dias`:** Lista contínua dividida por linhas de `1px` + bloco de resumo total.
- **`Dia 1` a `Dia 5`:** Faixa de métricas (distância + modal) + linha do tempo vertical clicável conectada aos pinos do mapa + extrato diário.
- **`Gastos`:** Um único bloco cheio na cor de ação (`--accent`) com o total do casal + extrato detalhado por dia sem cards aninhados.
- **`Horários & Feriado`:** Cronograma com coluna fixa de horários em `JetBrains Mono` à esquerda e detalhes à direita.

## 5. Regras de Manutenção
- Manter alvos de toque `>= 44px` (`min-h-11`), texto de leitura `>= 15px` (`text-[15px]`) e zero rolagem horizontal em `360px` / `390px`.
- Nunca colocar card dentro de card nem usar gradientes genéricos/glassmorphism (`backdrop-blur`).
- Preservar `:focus-visible` e `@media (prefers-reduced-motion: reduce)`.
- Sempre incrementar `CACHE_NAME` em `sw.js` ao publicar mudanças visuais ou de conteúdo em `index.html`.
