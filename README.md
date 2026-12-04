# RAWBEAT

<p align="center">
  <img src="assets/rawbeat-cover.svg" alt="RAWBEAT — Your music. Your frequency." width="100%">
</p>

<p align="center"><strong>YOUR MUSIC. YOUR FREQUENCY.</strong><br>Reprodutor musical local para Android.</p>

<p align="center">
  <img alt="Versão" src="https://img.shields.io/badge/vers%C3%A3o-0.6.7-B9F544?style=flat">
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-pr%C3%A9--lan%C3%A7amento-orange">
</p>

O **RAWBEAT** é um aplicativo Android de reprodução e organização de músicas locais. Desenvolvido em Kotlin, Jetpack Compose e AndroidX Media3, mantém a biblioteca musical e os dados de organização no próprio dispositivo.

Esta é a página pública da versão **0.6.7**. O desenvolvimento continua.

## Download

<p align="center">
  <a href="https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.7/RAWBEAT.apk">
    <img src="https://img.shields.io/badge/BAIXAR-RAWBEAT%200.6.7-B9F544?style=for-the-badge&logo=android&logoColor=10120D" alt="Baixar RAWBEAT 0.6.7">
  </a>
</p>

- **[Baixar o APK diretamente](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/download/v0.6.7/RAWBEAT.apk)**
- **[Abrir a publicação da versão 0.6.7](https://github.com/Henrique-Oliveira-dos-Santos/RAWBEAT/releases/tag/v0.6.7)**
- **[Baixar o pacote completo do código-fonte](RAWBEAT-Android-0.6.7-SOURCE.zip)**

> **Atenção:** a publicação atual está marcada como pré-lançamento no GitHub. O APK distribuído nesta versão é um build de depuração (debug), não um pacote de lançamento assinado e preparado para a Play Store. O Android pode solicitar autorização para instalar aplicativos obtidos fora da loja.

## Identidade visual

A capa acima e o [ícone vetorial](assets/rawbeat-app-icon.svg) usam a identidade visual presente nos recursos Android do próprio RAWBEAT. Eles não são capturas de tela da interface.

O pacote de código-fonte recebido não inclui screenshots reais do aplicativo em execução. Para manter a documentação fiel, nenhuma tela ilustrativa foi apresentada como se fosse uma captura real.

## Funcionalidades da versão 0.6.7

- **Biblioteca local:** indexação de áudio pelo MediaStore e importação de arquivos pelo seletor de documentos do Android.
- **Organização musical:** músicas, artistas, álbuns, pastas, favoritas, histórico e playlists.
- **Playlists personalizadas:** criar, renomear, duplicar, excluir, reordenar faixas e escolher uma capa da galeria. Sem capa personalizada, o app pode usar a arte do álbum da primeira faixa.
- **Reprodução:** fila editável, player completo, mini player e controles de reprodução do Android.
- **Segundo plano e widgets:** reprodução por Media3 MediaSession e widgets de tela inicial em diferentes formatos.
- **Busca e RAWBEAT AI:** pesquisa local por metadados e seleção de faixas por título, artista, álbum e gênero. A RAWBEAT AI desta versão trabalha com metadados; não é um serviço de IA generativa.
- **Controles de áudio:** aleatório, repetição, velocidade, temporizador, equalizador e visualizador FFT, conforme os recursos disponíveis no dispositivo.
- **Backup leve:** exporta e restaura metadados, referências das músicas, playlists, ordem, favoritos, histórico e capas personalizadas, sem copiar os arquivos de áudio.

### Como funciona o backup leve

O backup foi pensado para não duplicar a biblioteca de áudio. O ZIP contém dados de organização e referências aos arquivos originais, não os MP3, FLAC, WAV ou outros arquivos musicais.

Depois da restauração, os arquivos de áudio originais ainda precisam estar disponíveis no aparelho. Se uma faixa não for localizada, sua referência pode permanecer na playlist, mas ela só poderá ser reproduzida quando o arquivo voltar a estar acessível.

## Tecnologias

| Área | Tecnologia |
|---|---|
| Linguagem | Kotlin |
| Interface | Jetpack Compose e Material 3 |
| Reprodução | AndroidX Media3 / ExoPlayer |
| Sessão e controles | MediaSessionService |
| Persistência local | Room |
| Preferências | DataStore Preferences |
| Processamento de banco | KSP |
| Build Android | Gradle e Android Gradle Plugin |

Versões de build declaradas: Android Gradle Plugin **9.0.1**, Kotlin Compose plugin **2.2.10**, KSP **2.2.10-2.0.2**, Gradle **9.1.0**, JDK **17** e Android SDK Platform **36**.

## Arquitetura

O projeto separa interface, estado, dados locais e reprodução:

- **ui/RawbeatApp.kt:** interface e navegação em Jetpack Compose.
- **AppViewModel.kt:** estado da aplicação e ações consumidas pela interface.
- **data/:** entidades Room, DAO, banco, repositório musical, preferências e backup.
- **player/PlaybackService.kt:** serviço de reprodução e integração Media3/MediaSession.
- **widget/:** providers e layouts dos widgets Android.
- **ai/AiPlaylistMatcher.kt:** correspondência local de músicas com base em metadados.

Veja [a documentação de arquitetura](docs/ARCHITECTURE.md).

## Compilar a partir do código-fonte

O código-fonte da versão 0.6.7 está disponível no arquivo ZIP deste repositório.

### Requisitos

- JDK 17.
- Gradle 9.1.0.
- Android SDK Platform 36.
- Android Build Tools 36.0.0.
- Conexão com a internet na primeira compilação para baixar plugins e dependências.

### Passos

1. Baixe e extraia [RAWBEAT-Android-0.6.7-SOURCE.zip](RAWBEAT-Android-0.6.7-SOURCE.zip).
2. Entre na pasta extraída RAWBEAT-Android.
3. Execute os testes unitários e monte o APK de depuração:

    gradle --no-daemon testDebugUnitTest assembleDebug

O APK de depuração será gerado em:

    app/build/outputs/apk/debug/app-debug.apk

O ZIP não inclui Gradle Wrapper (gradlew). Por isso, o Gradle 9.1.0 precisa estar instalado no ambiente.

## Requisitos do aplicativo

- Android 8.0 (API 26) ou superior, conforme minSdk = 26.
- Acesso à biblioteca de áudio para indexar músicas locais.
- Alguns efeitos e controles dependem do suporte oferecido pelo dispositivo Android.

## Qualidade e validação

A versão 0.6.7 inclui testes unitários e instrumentados no código-fonte. Na revisão deste pacote:

- O ZIP foi validado e pôde ser extraído.
- Os 19 arquivos XML foram analisados sem erros de sintaxe.
- Foram identificados 28 arquivos Kotlin, 19 XML, 14 documentos Markdown, 3 arquivos Gradle Kotlin DSL, 2 imagens PNG e 2 arquivos de configuração/workflow.
- Não foi possível executar Gradle, compilar o APK ou executar testes Android neste ambiente, pois não havia Gradle nem Android SDK configurados.

Consulte o [relatório da auditoria 0.6.7](docs/AUDIT-0.6.7.md).

## Segurança e privacidade

- A biblioteca é indexada localmente pelo MediaStore e por seletores de documentos do Android.
- A documentação do projeto informa que não há login, serviço próprio ou upload automático da biblioteca musical.
- O tráfego HTTP sem criptografia está desabilitado no Manifest (usesCleartextTraffic=false).
- Não foram encontrados arquivos .env, keystores ou diretório .git no ZIP recebido.
- A varredura estática inicial não encontrou padrões óbvios de chaves privadas ou atribuições de tokens/senhas. Isso não substitui auditoria especializada nem garante ausência de vulnerabilidades.

Consulte [SECURITY.md](SECURITY.md) para comunicação responsável de problemas.

## Estado do projeto

| Item | Estado |
|---|---|
| Versão | 0.6.7 |
| Identificador do aplicativo | com.rawbeat.app |
| versionCode | 16 |
| minSdk / targetSdk | 26 / 36 |
| Distribuição no GitHub | Pré-lançamento |
| Desenvolvimento | Em andamento |
| Licença de código | Ainda não definida |

**Licença:** ainda não foi incluído um arquivo LICENSE. A disponibilidade pública do repositório não concede, por si só, permissão para redistribuir, modificar ou utilizar o código fora dos direitos permitidos por lei. A licença deverá ser escolhida e adicionada pelo desenvolvedor.

## Histórico de versões

- **0.6.7:** correção da execução dos comandos dos widgets a partir do contexto global do aplicativo, com finalização segura da conexão MediaController.
- **0.6.6:** introdução do backup leve da biblioteca, sem cópia dos arquivos de áudio.
- **0.6.5:** melhorias de playlists, capas personalizadas, seleção por pastas e widgets independentes.

Veja [CHANGELOG.md](CHANGELOG.md) e os relatórios técnicos preservados no pacote de código-fonte.

## Créditos e contato

Desenvolvido por **Henrique Oliveira dos Santos**.

- **WhatsApp:** [+55 83 8762-7361](https://wa.me/558387627361)
- **GitHub:** [Henrique-Oliveira-dos-Santos](https://github.com/Henrique-Oliveira-dos-Santos)

---

<p align="center"><strong>RAWBEAT — YOUR MUSIC. YOUR FREQUENCY.</strong><br>Projeto em desenvolvimento.</p>
