# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.3 (atual)

- Download direto: `backrust-0.2.3-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `6752F015717F5FF5EAB3E62BEED4420665FD6222699636D07A5CCB2CFAE5BAC0`

Novidades 0.2.3:
- O botao **Ligar** valida o token logo com ListStudies: sem token/codigo errado na Fly mostra "Falha a ligar ... Unauthenticated (token ausente ou invalido no campo Token)" em vez de "Ligado" e erro so nos separadores.
- Erros gRPC no ecra resumidos (codigo + mensagem, sem metadata).
- Hint do Token: "obrigatorio na Fly".

## Utilizacao com Fly

1. Tocar no atalho **Fly** (Gateway `https://backrust-api.fly.dev`, TLS dir vazio).
2. Colar o `API_TOKEN` no campo Token (obrigatorio).
3. Tocar em **Ligar** -> verde `Ligado a https://backrust-api.fly.dev (gRPC puro - auth bearer)`.
4. Estudos (50) / Dados / Submeter / Jobs.

## Versoes anteriores

- `backrust-0.2.2-release.apk` — SHA-256 `0CB34079A5F84E0BE4F7D859356960364BED501C7DEE9759D12053988D103A0E`
- `backrust-0.2.1-release.apk` — SHA-256 `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`
- `backrust-0.2.0-release.apk` — SHA-256 `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`
