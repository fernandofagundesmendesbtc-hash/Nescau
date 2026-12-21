# Tela Fosca — APK Android para Motorola Moto G20

Aplicativo Android nativo em Kotlin que coloca **barras laterais foscas** (com textura suave anti-reflexo) por cima das faixas pretas causadas pela tela 20:9 (**720 × 1600**) do Moto G20.

## Configuração pré-carregada neste projeto
- Cor fosca inicial: `#252B31`
- Largura de cada barra: `160 px` (use `160 px` para vídeos 16:9 e `320 px` para 4:3)
- Opacidade: `100%`
- Textura fosca (granulação): `12%`
- Somente na horizontal (paisagem): `Sim`
- Cobrir entalhe em gota: `Sim`

## Como gerar o arquivo .APK

### Opção 1 — Sem precisar de computador / Android Studio (GitHub grátis)
1. Crie um repositório vazio no GitHub.
2. Envie todos os arquivos deste ZIP para o repositório (incluindo a pasta oculta `.github/workflows/build-apk.yml`).
3. Abra a aba **Actions** no GitHub e execute **Compilar APK Tela Fosca**.
4. Em cerca de 2 minutos, baixe o arquivo **TelaFosca-MotoG20-APK** (`app-debug.apk`) e instale no Moto G20.

### Opção 2 — No PC com Android Studio
1. Extraia este ZIP e abra a pasta no **Android Studio**.
2. Aguarde a sincronização automática do Gradle.
3. Clique em **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Transfira `app/build/outputs/apk/debug/app-debug.apk` para o Moto G20 e instale.

## Uso no Moto G20 (Android 11)
1. Abra o app **Tela Fosca** e toque em **Autorizar sobreposição sobre outros apps**.
2. Ajuste a cor, largura (`160 px` para 16:9 ou `320 px` para 4:3) e granulação.
3. Toque em **Ativar barras foscas** — elas não bloqueiam seus toques nos vídeos ou jogos.
4. Opcional: adicione o botão **Barras Foscas** no painel rápido do Moto G20 para ligar e desligar com 1 toque.
