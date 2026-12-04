# Arquitetura do RAWBEAT 0.6.7

## Visão geral

O RAWBEAT é um aplicativo Android local. A interface é construída em Jetpack Compose; o estado e as ações são coordenados pelo ViewModel; os dados estruturados são persistidos em Room; a reprodução usa AndroidX Media3.

## Componentes

| Componente | Responsabilidade |
|---|---|
| MainActivity.kt | Entrada da aplicação Android. |
| ui/RawbeatApp.kt | Interface Compose e navegação. |
| ui/RawbeatTheme.kt | Tema visual. |
| AppViewModel.kt | Estado da interface, operações e coordenação entre UI e repositório/serviço. |
| data/MusicRepository.kt | Consulta e indexação de áudio local, MediaStore e importação por SAF. |
| data/RawbeatDatabase.kt, RawbeatDao.kt | Banco Room e consultas persistentes. |
| data/TrackEntity.kt, PlaylistEntity.kt | Modelos persistidos de faixas e playlists. |
| data/SettingsStore.kt | Preferências locais via DataStore. |
| data/LibraryBackupManager.kt | Exportação e restauração do backup leve. |
| player/PlaybackService.kt | Reprodução em segundo plano e MediaSessionService. |
| player/AudioFftAnalyzer.kt | Cálculo usado pelo visualizador FFT. |
| widget/ | Providers, ações e layouts dos widgets de tela inicial. |
| ai/AiPlaylistMatcher.kt | Correspondência local por metadados musicais. |

## Fluxos de dados

### Biblioteca local

1. O repositório consulta o MediaStore e pode receber arquivos escolhidos pelo Storage Access Framework.
2. Os metadados são convertidos para as entidades da aplicação.
3. O Room mantém faixas, favoritos e estruturas de playlist.
4. A interface observa o estado e apresenta os resultados.

### Reprodução

1. A interface envia ações através do ViewModel.
2. O serviço Media3 mantém o ExoPlayer e a MediaSession.
3. O Android pode fornecer controles do sistema e reprodução em segundo plano.
4. Widgets conectam-se ao serviço para enviar comandos de reprodução.

### Backup leve

O gerenciador cria um arquivo ZIP com metadados, referências, playlists, ordem, favoritos, histórico e capas personalizadas. Os arquivos de áudio não são copiados. A restauração procura associar as referências aos arquivos locais disponíveis e preserva referências não localizadas para que a organização da playlist possa ser recuperada depois.

## Configuração Android

Valores declarados em app/build.gradle.kts:

- namespace/applicationId: com.rawbeat.app
- versionName: 0.6.7
- versionCode: 16
- minSdk: 26
- compileSdk: 36
- targetSdk: 36
- Java compatibility: 17

## Observações

- A RAWBEAT AI desta versão usa metadados locais, não análise acústica do sinal nem geração de texto.
- Alguns efeitos de áudio dependem da implementação do dispositivo.
- A arquitetura e os detalhes devem ser confirmados nos arquivos Kotlin incluídos no pacote da versão correspondente.
