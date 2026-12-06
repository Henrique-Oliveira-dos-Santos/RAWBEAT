# RAWBEAT — Player de música para Android

<p align="center">
  <img src="assets/rawbeat-cover.svg" alt="RAWBEAT — Your music. Your frequency." width="100%">
</p>

<p align="center">
  <strong>SUA MÚSICA. SEU RITMO. SEU CONTROLE.</strong><br>
  Um player Android para quem quer organizar e ouvir a própria biblioteca musical.
</p>

<p align="center">
  <img alt="Versão" src="https://img.shields.io/badge/vers%C3%A3o-0.6.8-B9F544?style=flat">
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Release" src="https://img.shields.io/badge/release-publicada-success">
</p>

**Conheça o RAWBEAT:** um reprodutor musical local para Android, desenvolvido em Kotlin, Jetpack Compose e AndroidX Media3. Biblioteca, playlists, reprodução e preferências foram pensadas para manter a experiência musical no próprio dispositivo.

> **Quer instalar agora?** [Toque aqui para baixar o APK diretamente (21,8 MB)](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/latest/download/RAWBEAT.apk). Não precisa procurar o arquivo na página de Releases.

**Sem precisar enviar sua biblioteca musical para um serviço de nuvem. Sem duplicar seus arquivos de áudio no backup.** O RAWBEAT coloca o foco na sua coleção local e no controle da reprodução.

<p align="center">
  <a href="https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/latest/download/RAWBEAT.apk">
    <img src="https://img.shields.io/badge/BAIXAR%20AGORA-RAWBEAT%200.6.8-B9F544?style=for-the-badge&logo=android&logoColor=10120D" alt="Baixar RAWBEAT 0.6.8">
  </a>
  <a href="https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT">
    <img src="https://img.shields.io/badge/VER%20NO-GITHUB-20232A?style=for-the-badge&logo=github&logoColor=white" alt="Ver RAWBEAT no GitHub">
  </a>
</p>

## Veja o RAWBEAT em ação

As imagens abaixo são **capturas reais do aplicativo** no Android: início, player, playlists e configurações.

<p align="center">
  <img src="assets/screenshots/file_00000000dea8820e86b3c53a7d30a47a.webp" alt="Galeria real do RAWBEAT: tela inicial, player musical, playlists e configurações" width="100%">
</p>

[Ver a galeria e as descrições das telas](docs/SCREENSHOTS.md).

## Por que conhecer o RAWBEAT?

- **Sua biblioteca local em primeiro lugar:** encontre músicas, álbuns, artistas, pastas e playlists no dispositivo.
- **Playlists com identidade própria:** organize coleções, reordene faixas e personalize capas.
- **Player completo:** fila de reprodução, mini player, controles em segundo plano e integração MediaSession.
- **Som sob seu controle:** equalizador, visualizador FFT, temporizador, velocidade, repetição e reprodução aleatória.
- **Backup leve e inteligente:** guarde playlists, metadados, favoritos, histórico e capas sem copiar novamente seus arquivos MP3, FLAC ou WAV.
- **Projeto Android de verdade:** conheça uma base em Kotlin com Jetpack Compose, Room, DataStore e Media3.

## O diferencial: backup leve, sem duplicar músicas

O backup do RAWBEAT foi pensado para preservar a organização da sua biblioteca sem criar outra cópia de todos os áudios.

Ele salva metadados, referências aos arquivos originais, playlists, ordem das faixas, favoritos, histórico e capas personalizadas. Os arquivos de música não são incluídos no ZIP.

Isso significa que o backup ocupa menos espaço. Depois da restauração, os arquivos de áudio originais precisam continuar disponíveis no aparelho; caso tenham sido movidos ou apagados, será necessário localizá-los novamente.

## Funcionalidades da versão 0.6.8

| Recurso | O que oferece |
|---|---|
| Biblioteca musical | Indexação local via MediaStore e importação de arquivos |
| Playlists | Criação, edição, duplicação, exclusão, reordenação e capas |
| Reprodução | Player completo, mini player, fila e controles do sistema |
| Segundo plano | Serviço Media3 e MediaSession |
| Equalizador | Controles de áudio disponíveis no dispositivo |
| Visualizador FFT | Visualização em tempo real do sinal de áudio |
| Timer | Temporizador de reprodução |
| Widgets | Controles na tela inicial do Android |
| RAWBEAT AI | Seleção local de faixas por metadados musicais |
| Backup e restauração | Backup leve da organização, sem copiar os áudios |

A RAWBEAT AI desta versão trabalha com metadados locais; não é um serviço de IA generativa.

### Novidades da versão 0.6.8

- **Smart Shuffle:** embaralhamento inteligente local que distribui faixas menos, medianamente e mais ouvidas; tanto as categorias quanto as faixas são sorteadas, evitando começar sempre pela mesma faixa ou categoria.
- **Histórico de reprodução mais fiel:** a contagem só é registrada após tempo efetivo de reprodução (metade da duração, limitada entre 3 e 30 segundos; faixas sem duração conhecida usam 30 segundos). Pausas não contam como tempo ouvido.
- **Controles Bluetooth e MediaSession:** tratamento explícito de avançar, voltar, reproduzir, pausar e play/pause para botões de mídia.
- **Edição de playlists sob demanda:** controles de capa, renomear, adicionar, reordenar e remover ficam ocultos até entrar em “Editar playlist”.
- **Compatibilidade de dados:** sem nova tabela ou coluna Room; o formato de backup existente é mantido.

**Validação 0.6.8:** o APK desta versão foi publicado na release e testado em aparelho físico pelo desenvolvedor. O pacote de código-fonte também está disponível. A compilação Gradle completa não foi executada nesta revisão independente; a validação específica dos controles Bluetooth com periférico real permanece documentada como pendente.

## Tecnologias

| Área | Tecnologia |
|---|---|
| Linguagem | Kotlin |
| Interface | Jetpack Compose e Material 3 |
| Reprodução | AndroidX Media3 / ExoPlayer |
| Sessão e controles | MediaSessionService |
| Banco local | Room |
| Preferências | DataStore Preferences |
| Processamento de banco | KSP |
| Build Android | Gradle e Android Gradle Plugin |

Versões declaradas na base 0.6.8: Android Gradle Plugin **9.0.1**, Kotlin Compose plugin **2.2.10**, KSP **2.2.10-2.0.2**, Gradle **9.1.0**, JDK **17** e Android SDK Platform **36**.

## Para desenvolvedores Android

Quer conhecer um projeto real de **Android music player**? Explore como o RAWBEAT organiza a interface, os dados locais e a reprodução:

- [Arquitetura do projeto](docs/ARCHITECTURE.md)
- [Histórico de versões](CHANGELOG.md)
- [Relatório da auditoria 0.6.7](docs/AUDIT-0.6.7.md)
- [Como contribuir](CONTRIBUTING.md)
- [Política de segurança](SECURITY.md)

### Código-fonte

O pacote de código-fonte 0.6.7 permanece preservado como histórico. A versão atual é a 0.6.8; seu pacote-fonte e APK estão anexados à [release v0.6.8](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/tag/v0.6.8).

[Baixar RAWBEAT-Android-0.6.8-SOURCE.zip](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.8/RAWBEAT-Android-0.6.8-SOURCE.zip)

O pacote 0.6.8 é distribuído como ativo da release para manter o histórico e evitar confusão com o pacote 0.6.7 preservado na raiz. Ele não inclui o diretório Git nem o Gradle Wrapper.

### Como compilar

**Requisitos:** JDK 17, Gradle 9.1.0, Android SDK Platform 36 e Android Build Tools 36.0.0.

1. Baixe e extraia o pacote-fonte.
2. Entre na pasta `RAWBEAT-Android`.
3. Execute:

```bash
gradle --no-daemon testDebugUnitTest assembleDebug
```

O APK de depuração será criado em `app/build/outputs/apk/debug/app-debug.apk`.

## Download e instalação

<p align="center">
  <a href="https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/latest/download/RAWBEAT.apk">
    <img src="https://img.shields.io/badge/⬇%20DOWNLOAD%20DIRETO-APK%20ANDROID%20%7C%2021%2C8%20MB-B9F544?style=for-the-badge&logo=android&logoColor=10120D" alt="Baixar APK do RAWBEAT">
  </a>
</p>

**Para instalar no Android:** toque no botão acima, aguarde o download do arquivo `RAWBEAT.apk`, abra o arquivo baixado e autorize a instalação pelo navegador/gerenciador de arquivos se o Android solicitar. O link usa a release mais recente, então continuará válido quando uma nova versão for publicada com o mesmo nome de arquivo.

- **Versão:** 0.6.8
- **Pacote Android:** `com.rawbeat.app`
- **versionCode:** 17
- **Android mínimo:** 8.0 (API 26)
- **targetSdk:** 36

[**Baixar RAWBEAT.apk**](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/latest/download/RAWBEAT.apk) · [Ver release 0.6.8](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/tag/v0.6.8)

> **Importante:** o APK publicado é um build de depuração (*debug*). Ele pode ser instalado manualmente em dispositivos compatíveis, mas não é um pacote de produção preparado para publicação na Google Play.

### Verificação do APK

SHA-256:

```
aa1745d766882253f2db2d7f119b9169843088238150d3ccd5cc72fc48ff84c6
```

## Estado do projeto

O RAWBEAT continua em desenvolvimento. A versão atual publicada é **0.6.8**. O APK e o pacote-fonte estão disponíveis na [release v0.6.8](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/tag/v0.6.8). O desenvolvedor informou ter instalado e testado o aplicativo em aparelho físico. A compilação Gradle independente e a validação específica com periférico Bluetooth não foram executadas nesta revisão. Consulte o [relatório de implementação 0.6.8](docs/RAWBEAT-0.6.8-IMPLEMENTATION-REPORT.md) e a [auditoria 0.6.7](docs/AUDIT-0.6.7.md).

**Licença:** ainda não foi definida nem adicionada ao repositório. A disponibilidade pública do código não significa que ele tenha sido publicado sob uma licença open source.

## Todas as versões disponíveis para baixar

Aqui você encontra as versões publicadas do RAWBEAT. Cada versão mantém seus próprios arquivos; escolha a que deseja instalar ou consultar.

| Versão | Aplicativo (APK) | Código-fonte |
|---|---|---|
| **0.6.8 — Atual** | [Baixar RAWBEAT 0.6.8.apk](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.8/RAWBEAT.apk) | [Baixar código-fonte 0.6.8 (ZIP)](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.8/RAWBEAT-Android-0.6.8-SOURCE.zip) |
| **0.6.7** | [Baixar RAWBEAT 0.6.7.apk](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.7/RAWBEAT.apk) | [Baixar código-fonte 0.6.7 (ZIP)](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/archive/refs/tags/v0.6.7.zip) |

[Ver todas as publicações e versões na página de Releases](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases).

## Ajude o RAWBEAT a chegar a mais pessoas

Gostou da proposta?

- **Experimente:** baixe a versão 0.6.8 e conheça o aplicativo.
- **Acompanhe:** adicione o repositório aos favoritos do GitHub e veja as próximas atualizações.
- **Compartilhe:** envie o projeto para quem procura um player de música local para Android.
- **Sugira melhorias:** abra uma Issue com ideias, dúvidas ou problemas encontrados.

Uma ⭐ no GitHub ajuda outras pessoas a descobrir o projeto e mostra que existe interesse em sua evolução.

## Palavras-chave

Android music player · offline music player · local music player · Kotlin Android app · Jetpack Compose · AndroidX Media3 · ExoPlayer · Room Database · music library · playlist manager · audio player · equalizer · music backup.

## Créditos

Desenvolvido por **Henrique Oliveira dos Santos**.

- **GitHub:** [Henrique-Oliveira-dos-Santos](https://github.com/Henrique-Oliveira-dos-Santos)
- **WhatsApp:** [+55 83 8762-7361](https://wa.me/558387627361)

---

<p align="center"><strong>RAWBEAT — SUA MÚSICA. SEU RITMO. SEU CONTROLE.</strong><br>Um projeto independente em constante evolução.</p>
