# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.3.3 (atual)

- Download direto: `backrust-0.3.3-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `7EE1247166E2D2DE3CE12422FD9AE1E64FCC02309D7EBBD0013D1C75630356A8`

Novidades 0.3.3:
- **Playbook no editor**: modo G1/G2/G3, passo, TP, N, recentragem G7 R/K, espacamento geometrico % ou ATR G8, TP por lote ou pela media G5, grelha infinita/trailing G6, piramide G9, time stop G10, filtro EMA G11, modo M1 "Ressalto" G15 marcado experimental/nao validado, fee/leverage/cash/slippage.
- **19 presets do catalogo** com defaults (sem parametros afinados pela amostra); o editor aplica todos os campos e faz reset da escala.
- **Replay animado no detalhe do job** (kind `grid_playbook`, journal ligado): Play/Pause, step, velocidades 5/20/60/300 b/s, seguir ultimo, slider (seek), proximo fill/recenter, painel (barra/tempo, close, posicao, media, equity, PnL, fees, fills, trades, recenters, ultima acao) e overlay no grafico (ordens working, TP reduce-only, stop, ancora, range G7, fills e recentragens).
- **Ecra inteiro 16:9**: no Android roda para paisagem (SENSOR_LANDSCAPE + immersive/insets controller, ecra ligado), esconde as barras do sistema e desenha o grafico em 16:9 centrado; sai por `Sair`, Escape ou fim do replay.
- Requer backend re-deployado em conjunto (o `WireReport` ganhou `journal_json` e o runner tem o novo `kind`); com backend antigo a Playbook nao aparece.
- Inclui tudo de 0.3.2 e anteriores.

Novidades 0.3.2:
- **Presets negociaveis no sintetico**: o `qty` por omissao dos presets passou de `1.0` para `0.01` — a preco ~42k e com cash inicial 10k, `qty 1.0` excedia a margem e todas as ordens eram rejeitadas (0 trades). O preset RSI passa a fazer trades e o E2E valida `trades > 0` e 0 ordens rejeitadas.
- **Sintetico com volatilidade realista**: 20 000 velas de 1 minuto com vol alvo ~0,09%/min (~3,4% por dia, ordem de grandeza de BTC/ETH), seed 27: 42k -> 52k, minimo ~37k, maximo ~57k (swing ~55%) ao longo dos 14 dias; mantem vol estocastica, regimes bull/bear/lateral, saltos raros, wicks e volumes variaveis.
- **Manual editor com qty 0.01 por omissao** (antes 1.0): o mesmo problema de margem dos presets apanhava estrategias manuais recem-criadas (0 trades no sintetico).
- **Grid sem ordens marketaveis**: a grelha so coloca limits do lado certo do mercado (compra abaixo do close, venda acima); antes, numa tendencia forte, re-colocava limites ja atravessados em cada barra (85 mil ordens, equity negativo). No sintetico seed 27 o grid default passa a fechar com equity positiva.
- Inclui tudo de 0.3.1 e 0.3.0.

Novidades 0.3.1:
- Correcao do alinhamento de equity e marcadores de trades em backtests com mais de 5000 velas (quando o backend envia apenas a cauda de candles): o relatorio e alinhado a cauda correta e trades fora da janela deixam de ser desenhados na primeira vela.
- Botao `100` disponivel a partir de 101 velas (antes so a partir de 201) e testes headless reais dos botoes do chart.
- Dados sinteticos realistas: em vez do zigzag de 600 velas com volume constante, o servidor gera 20 000 velas de 1 minuto com volatilidade estocastica, regimes bull/bear/lateral, saltos raros, wicks e volumes variaveis (grafico com aspeto de mercado real; o chart mostra a cauda de 5000 velas).

Novidades 0.3.0 (grafico completo):
- **Eixos de preco e tempo**: escala de preco a direita, eixo temporal em baixo com datas/horas (HH:MM:SS, HH:MM ou dd/MM conforme o intervalo), ticks redondos e grelha. Fuso **UTC** por omissao com botao para **Hora local** do telemovel (persistido).
- **Crosshair e legenda OHLCV**: tap fixa/move o crosshair; long-press ativa-o e arrastar move-o; duplo-toque repoe. Mostra linhas tracejadas, badge de preco no eixo, badge de data/hora e legenda com O/H/L/C, variacao % e volume (e o trade quando a vela tem trade).
- **Zoom e pan**: pinch com 2 dedos (ancorado no midpoint), drag horizontal, botoes `-` `+` `<` `>` `Ajustar` e atalhos `50`/`100` barras; duplo clique/toque repoe. No modo `Gestos: pagina` (omissao) o drag vertical no grafico continua a rolar a pagina; `Gestos: fixos` faz o grafico capturar todos os toques.
- **Volume**, **equity alinhada ao tempo** (baseline + preenchimento ganho/perda), **marcadores de trades** (setas de compra/venda nas velas) e **linha/badge da ultima cotacao**.
- Toggles `Volume`, `Trades` e `UTC`/`Hora local` persistem no `ui.json`.
- Inclui tudo o que veio em 0.2.9/0.2.8/0.2.7/0.2.6 (emparelhamento de dispositivo sem token, auto-connect a Fly, layout mobile, estrategias v2, grid, prompt deterministico, 19 presets).
- Requer backend 0.2.9+ em `https://backrust-api.fly.dev`.

## Utilizacao com Fly (0.3.x)

1. No PC, com `flyctl` autenticado, gerar um codigo de emparelhamento:
   `fly ssh console --app backrust-api -C "/usr/local/bin/backrust device code --state-dir /data"`
2. Abrir a app, inserir o codigo de 8 digitos em **Emparelhar dispositivo** e tocar em **Emparelhar**.
3. A app fica `Ligado` e liga-se sozinha a Fly nos arranques seguintes. Para revogar um dispositivo: `fly ssh console --app backrust-api -C "/usr/local/bin/backrust device list --state-dir /data"` e `... device revoke <id> --state-dir /data`.
4. Estrategia: separador **Estrateg.** para criar/editar/guardar (Manual/Grid/Prompt) ou escolher um preset no topo; CSV: `Sintetico (20 000 velas · 1m)` ou `import.csv` -> **Submeter** -> Jobs -> tocar no job -> Chart.

## Versoes anteriores

- `backrust-0.3.2-release.apk` - SHA-256 `38A5889847B973857535192CB85DFEA8B2B9C4A425DE46C13E83C00BEE52B3A1` (presets/manual qty 0.01, sintetico realista 20k, grid sem ordens marketaveis)
- `backrust-0.3.1-release.apk` - SHA-256 `15D50454CBE12D5EF6D7D69203152921A770738B3354E7F5B9D7E4AC94ABCCA0` (chart completo 0.3.0 + fix equity/trades >5000 velas, botao 100, sintetico realista 20k)
- `backrust-0.3.0-release.apk` - SHA-256 `A469018E6ACFDBE8EAF811568AC2F955362C2C06A925A6EE8A91C6BBDC60B6F6` (grafico completo: eixos preco/tempo, crosshair OHLCV, volume, equity, trades, zoom/pan)
- `backrust-0.2.9-release.apk` - SHA-256 `8976FB20808E50781DB3E44D1C39A2AAA803F893450DB1D6CF24E803B7BA1518` (emparelhamento de dispositivo + auto-connect sem token)
- `backrust-0.2.8-release.apk` - SHA-256 `D47B9A40C08BA49335CC93A6D52B5FDED40B1F9603A1695F205AE475C763C297` (layout mobile; ainda usa campo Token/Colar)
- `backrust-0.2.7-release.apk` - SHA-256 `F78D80F68747090167D3FC597B44C128BC03F69C40B350226037DA91A4FF2E17`
- `backrust-0.2.6-release.apk` - SHA-256 `28268A5D68E3688571BBE22CF4BE74162E6BC773B36594D2D0F533D7DACD06DC`
- `backrust-0.2.5-release.apk` - SHA-256 `0F51C25D9801B22152C98D4480653289A11A277CADE3930572DA22683E1927DE`
- `backrust-0.2.4-release.apk` - SHA-256 `C32B1372B6191BEE701A6B0B3CD2E4A26E82DCD868D37999236DA92F14CE61F5`
- `backrust-0.2.3-release.apk` - SHA-256 `6752F015717F5FF5EAB3E62BEED4420665FD6222699636D07A5CCB2CFAE5BAC0`
- `backrust-0.2.2-release.apk` - SHA-256 `0CB34079A5F84E0BE4F7D859356960364BED501C7DEE9759D12053988D103A0E`
- `backrust-0.2.1-release.apk` - SHA-256 `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`
- `backrust-0.2.0-release.apk` - SHA-256 `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`
