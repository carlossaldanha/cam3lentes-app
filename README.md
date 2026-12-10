# cam3lentes — app Android

APK do painel das 3 lentes (`servidor.py`, porta 8090) em WebView nativo.

**Download:** https://github.com/carlossaldanha/cam3lentes-app/releases/latest/download/cam3lentes.apk
**Site:** https://carlossaldanha.github.io/cam3lentes-app/

Versao 1.1 (versionCode 101) · SHA-256 `06bea4683be818327761fb828c977df7322dd592e9587806f7e4a17e2f964fe7`

## Atualizacao dentro do app
O app consulta `/releases/latest` a cada 6 h, baixa o APK novo, **confere a assinatura**
contra a do app instalado e abre o instalador do sistema. A tela inicial tem o link
"Verificar atualizacao" para forcar a checagem.

Pacote: `br.cam3lentes.app` · minSdk 23 · targetSdk 35 · assinado (release, nao debug).
