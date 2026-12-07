# Bedrock Launcher — Android 0.2.0

Projeto nativo em Kotlin + Jetpack Compose, com visual inspirado no Minecraft clássico.

## Recursos implementados
- Navegação: Início, Mundos, Add-ons e Configurações.
- Abre o Minecraft Bedrock oficial instalado (`com.mojang.minecraftpe`).
- Se o jogo não estiver instalado, encaminha para a página oficial da Play Store.
- Seletor de arquivos para escolher pacotes `.mcpack`, `.mcaddon` e `.mcworld`.
- Interface leve, sem bibliotecas de navegação ou imagens pesadas.
- Build de release configurado com R8 e redução de recursos.

## Gerar APK na nuvem (sem computador)
1. Baixe o ZIP e extraia.
2. Crie um repositório no GitHub e envie todos os arquivos extraídos para ele.
3. Abra a aba **Actions** do repositório.
4. Execute **Build Android APK** (ou aguarde o build após enviar para `main`).
5. Abra a execução concluída e baixe o artefato **BedrockLauncher-debug**.
6. Dentro do ZIP do artefato estará `app-debug.apk`.

O workflow usa JDK 17 e Gradle 8.9 e compila o APK de depuração.

## Versão do Minecraft
O launcher não incorpora nem atualiza o Minecraft. Para obter a versão mais recente disponível para seu aparelho, atualize o app Minecraft pela Google Play Store. A versão disponibilizada pode variar por região e por liberação gradual.

## Limites
Este aplicativo é um painel auxiliar, não um launcher alternativo capaz de executar uma cópia própria do Bedrock. Não inclui arquivos do jogo, não contorna licença ou login e não altera o desempenho interno do Minecraft. O Android restringe o acesso de outros apps aos dados privados do jogo. A importação real de pacotes depende do suporte de compartilhamento/abertura do Minecraft e das permissões do Android.
