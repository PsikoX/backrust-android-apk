# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.9 (atual)

- Download direto: `backrust-0.2.9-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `8976FB20808E50781DB3E44D1C39A2AAA803F893450DB1D6CF24E803B7BA1518`

Novidades 0.2.9:
- **Sem token na app**: a release liga-se sozinha a `https://backrust-api.fly.dev` e nao tem campos de Gateway/Token/TLS/Atalhos.
- **Emparelhamento unico por dispositivo**: no 1.º arranque aparece o ecra `Emparelhar dispositivo`; inserir o codigo de 8 digitos gerado no servidor (admin, `backrust device code --state-dir /data`, uso unico, expira em 5 min). A app recebe um token de dispositivo (guardado so como hash no servidor e em `files/auth.json` privado da app) e liga-se automaticamente nos arranques seguintes.
- **Auto-connect e revogacao**: liga sozinha em cold start, com retry/backoff (2-15 s) quando offline; se o dispositivo for revogado no servidor (`backrust device revoke`), volta ao ecra de pareamento em ~2 s.
- Inclui tudo o que veio em 0.2.8/0.2.7/0.2.6 (layout mobile, estrategias v2, grid, prompt deterministico, 19 presets).
- Requer backend 0.2.9+ em `https://backrust-api.fly.dev` (o APK 0.2.8 continua a funcionar com `API_TOKEN` no campo Token).

## Utilizacao com Fly (0.2.9)

1. No PC, com `flyctl` autenticado, gerar um codigo de emparelhamento:
   `fly ssh console --app backrust-api -C "/usr/local/bin/backrust device code --state-dir /data"`
2. Abrir a app, inserir o codigo de 8 digitos em **Emparelhar dispositivo** e tocar em **Emparelhar**.
3. A app fica `Ligado` e liga-se sozinha a Fly nos arranques seguintes. Para revogar um dispositivo: `fly ssh console --app backrust-api -C "/usr/local/bin/backrust device list --state-dir /data"` e `... device revoke <id> --state-dir /data`.
4. Estrategia: separador **Estrateg.** para criar/editar/guardar (Manual/Grid/Prompt) ou escolher um preset no topo; CSV: `Sintetico (600 velas)` ou `import.csv` -> **Submeter** -> Jobs.

## Versoes anteriores

- `backrust-0.2.8-release.apk` - SHA-256 `D47B9A40C08BA49335CC93A6D52B5FDED40B1F9603A1695F205AE475C763C297` (layout mobile; ainda usa campo Token/Colar)
- `backrust-0.2.7-release.apk` - SHA-256 `F78D80F68747090167D3FC597B44C128BC03F69C40B350226037DA91A4FF2E17`
- `backrust-0.2.6-release.apk` - SHA-256 `28268A5D68E3688571BBE22CF4BE74162E6BC773B36594D2D0F533D7DACD06DC`
- `backrust-0.2.5-release.apk` - SHA-256 `0F51C25D9801B22152C98D4480653289A11A277CADE3930572DA22683E1927DE`
- `backrust-0.2.4-release.apk` - SHA-256 `C32B1372B6191BEE701A6B0B3CD2E4A26E82DCD868D37999236DA92F14CE61F5`
- `backrust-0.2.3-release.apk` - SHA-256 `6752F015717F5FF5EAB3E62BEED4420665FD6222699636D07A5CCB2CFAE5BAC0`
- `backrust-0.2.2-release.apk` - SHA-256 `0CB34079A5F84E0BE4F7D859356960364BED501C7DEE9759D12053988D103A0E`
- `backrust-0.2.1-release.apk` - SHA-256 `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`
- `backrust-0.2.0-release.apk` - SHA-256 `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`
