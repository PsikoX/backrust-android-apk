# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.8 (atual)

- Download direto: `backrust-0.2.8-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `D47B9A40C08BA49335CC93A6D52B5FDED40B1F9603A1695F205AE475C763C297`

Novidades 0.2.8:
- Fix layout mobile em ecras de 320–411 pt: o separador **Estrateg.**, o botao **Colar** do token, o botao **Enviar** (upload por caminho) e os botoes Upload CSV/stream/Atualizar deixam de ficar cortados no bordo direito; botoes e campos passam a usar a largura real do ecra.
- Inclui tudo o que veio em 0.2.7 e 0.2.6 (ver abaixo).

Novidades 0.2.7:
- Fix: barra de 5 separadores cabe no ecra — o separador **Estrateg.** fica visivel e clicavel em telemoveis de 411 pt.

Novidades 0.2.6:
- Novo separador **Estrateg.** com sub-separadores **Guardadas / Manual / Grid / Presets / Prompt**.
- Editor manual v2: modos `todas (E)`/`qualquer (OU)`, short explicito (`allow_short`), comparacao entre dois indicadores (`compare`), parametros e outputs do catalogo, condicoes contra nivel.
- Grid: qty por nivel, passo %, niveis abaixo/acima, take-profit e limite de posicao.
- Estrategias guardadas no servidor (`SaveStrategy`/`ListStrategies`/`DeleteStrategy`): sincronizacao automatica ao Ligar, Guardar/Atualizar/Carregar/Apagar, confirmacao antes de descartar alteracoes.
- Prompt deterministico PT/EN (local, sem rede) com botao **Colar texto**: ex. `RSI 14 abaixo de 30 compra; acima de 70 vende`, `compra quando EMA 9 cruza acima de EMA 21 e vende quando EMA 9 cruza abaixo de EMA 21`, `grid passo 1% 3 niveis abaixo 2 niveis acima qty 0.1 TP 1`. Mostra avisos e carrega o rascunho no editor.
- Os 19 presets continuam disponiveis e carregam editaveis no editor manual.
- Requer backend 0.2.6+ (RPCs de estrategias e motor v2) em `https://backrust-api.fly.dev`.

## Utilizacao com Fly

1. Tocar no atalho **Fly** (Gateway `https://backrust-api.fly.dev`, TLS dir vazio).
2. Copiar o `API_TOKEN` para o clipboard e tocar em **Colar** no campo Token.
3. Tocar em **Ligar** -> verde `Ligado a https://backrust-api.fly.dev (gRPC puro - auth bearer)`.
4. Estrategia: separador **Estrateg.** para criar/editar/guardar (Manual/Grid/Prompt) ou escolher um preset no topo; CSV: `Sintetico (600 velas)` ou `import.csv` -> **Submeter** -> Jobs.

Nota: o botao **Colar** le o clipboard do Android; copiar texto de outra app (ex.: gestor de passwords/email) para o clipboard e tocar em Colar.

## Versoes anteriores

- `backrust-0.2.7-release.apk` - SHA-256 `F78D80F68747090167D3FC597B44C128BC03F69C40B350226037DA91A4FF2E17`
- `backrust-0.2.6-release.apk` - SHA-256 `28268A5D68E3688571BBE22CF4BE74162E6BC773B36594D2D0F533D7DACD06DC`
- `backrust-0.2.5-release.apk` - SHA-256 `0F51C25D9801B22152C98D4480653289A11A277CADE3930572DA22683E1927DE`
- `backrust-0.2.4-release.apk` - SHA-256 `C32B1372B6191BEE701A6B0B3CD2E4A26E82DCD868D37999236DA92F14CE61F5`
- `backrust-0.2.3-release.apk` - SHA-256 `6752F015717F5FF5EAB3E62BEED4420665FD6222699636D07A5CCB2CFAE5BAC0`
- `backrust-0.2.2-release.apk` - SHA-256 `0CB34079A5F84E0BE4F7D859356960364BED501C7DEE9759D12053988D103A0E`
- `backrust-0.2.1-release.apk` - SHA-256 `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`
- `backrust-0.2.0-release.apk` - SHA-256 `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`
