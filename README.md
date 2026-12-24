# BackRust Android APK (releases publicos)

APK Android do BackRust (100% Rust, sem Java/DEX). O codigo-fonte esta num repositorio privado.

## BackRust 0.2.0

- Download direto: `backrust-0.2.0-release.apk` (neste repositorio)
- ABIs: arm64-v8a + x86_64 (`libmain.so`)
- minSdk 26 (Android 8.0+), targetSdk 36
- Assinado com keystore de desenvolvimento (APK Signature Scheme v2)
- SHA-256: `96816E68BF8B69DD14273346A23A45BB9B872B321443DCEAAF02C2941B997FC0`

## Utilizacao

- Emulador: gateway em `http://10.0.2.2:50051`; backend no PC com `cargo run -p cli -- up --dev`.
- Dispositivo fisico: o APK so permite `http://` para `10.0.2.2`/loopback; para o PC na LAN usar HTTPS/TLS (campo Gateway + TLS dir/certs) e Token se o backend usar `API_TOKEN`.
- Sem backend a correr, a app abre mas mostra "Falha a ligar" ao Ligar.
