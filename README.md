# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.4 (atual)

- Download direto: `backrust-0.2.4-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `C32B1372B6191BEE701A6B0B3CD2E4A26E82DCD868D37999236DA92F14CE61F5`

Novidades 0.2.4:
- Botao **Colar** ao lado do Token (le o clipboard Android via JNI; sem depender do teclado).
- Timeout por RPC: 15s (upload de ficheiro: 180s) para o worker nao ficar pendurado.
- Separadores mostram "A carregar estudos/dados/jobs..." e o reply limpa o erro anterior; Submit/Cancel tambem mostram estado imediato.
- Erros gRPC concisos; Ligar continua a validar o token (ListStudies).

## Utilizacao com Fly

1. Tocar no atalho **Fly** (Gateway `https://backrust-api.fly.dev`, TLS dir vazio).
2. Copiar o `API_TOKEN` para o clipboard e tocar em **Colar** no campo Token (ou colar/typed).
3. Tocar em **Ligar** -> verde `Ligado a https://backrust-api.fly.dev (gRPC puro - auth bearer)`.
4. Estudos (50) / Dados / Submeter / Jobs.

## Versoes anteriores

- `backrust-0.2.3-release.apk` — SHA-256 `6752F015717F5FF5EAB3E62BEED4420665FD6222699636D07A5CCB2CFAE5BAC0`
- `backrust-0.2.2-release.apk` — SHA-256 `0CB34079A5F84E0BE4F7D859356960364BED501C7DEE9759D12053988D103A0E`
- `backrust-0.2.1-release.apk` — SHA-256 `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`
- `backrust-0.2.0-release.apk` — SHA-256 `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`
