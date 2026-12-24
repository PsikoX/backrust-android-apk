# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.1 (atual)

- Download direto: `backrust-0.2.1-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `73D2F679B7457C4B35175CE1103171C2CC66C5569FA13E96BFC0B550FB2387DB`

Novidades 0.2.1: feedback imediato "A ligar..." + timeout de ligacao de 6s no cliente.

## BackRust 0.2.0

- `backrust-0.2.0-release.apk` (mantido para consulta)
- SHA-256: `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`

## Utilizacao

- Backend Fly.io: Gateway `https://backrust-api.fly.dev`, Token `API_TOKEN`, TLS dir vazio.
- Emulador/local: gateway `http://10.0.2.2:50051` (emulador) ou `https://<IP-LAN-PC>:50051` com `TLS dir`.
- O APK so permite `http://` para `10.0.2.2`/loopback; hosts reais exigem `https://`.
- Sem backend acessivel, a app mostra "Falha a ligar ..." (o timeout de ligacao e 6s).
