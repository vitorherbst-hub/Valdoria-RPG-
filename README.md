# Crônicas de Valdoria 6.0 — Android

RPG medieval HTML5 para celular, com joystick virtual, cidades, missões e interiores.

## APK Android
Ao enviar mudanças para a branch `main`, o GitHub Actions tentará compilar o APK Android e publicá-lo na seção [Releases](https://github.com/vitorherbst-hub/Valdoria-RPG-/releases).

**O link só estará disponível após uma compilação bem-sucedida.**
APK de testes (debug) e instalação manual; progresso de navegador não é transferido automaticamente.

## Jogo
O HTML completo está em `www/index.html`.

## Desenvolvimento
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
