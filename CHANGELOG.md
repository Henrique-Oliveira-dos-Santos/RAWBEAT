# Histórico de versões

## [0.6.8] — 2026-12-06

- Adicionado Smart Shuffle local, equilibrando faixas de menor, média e maior frequência de reprodução com sorteio das categorias e das faixas a cada execução.
- A contagem de reprodução agora exige tempo efetivo tocando; pausas não contam como tempo ouvido.
- A MediaSession trata explicitamente comandos Bluetooth de próxima, anterior, play, pause e play/pause.
- A edição de playlists passou a ser ativada sob demanda; controles de edição ficam ocultos fora do modo “Editar playlist”.
- Mantido o esquema Room e o formato de backup existentes, sem migração de banco.
- Adicionado teste unitário para o Smart Shuffle.
- O APK 0.6.8 foi publicado na release e testado em aparelho físico pelo desenvolvedor.
- Validação pendente nesta revisão: build Gradle completo e teste específico dos controles com periférico Bluetooth real.


As notas abaixo resumem alterações documentadas na base recebida. Não representam uma lista de recursos planejados.

## [0.6.7] — 2026-12-04

- Corrigido o contexto usado pelos comandos dos widgets ao conectar ao MediaController.
- Os comandos usam o contexto global do aplicativo para evitar a tentativa de vinculação a serviços usando o contexto restrito de um BroadcastReceiver.
- O receiver mantém a operação assíncrona com goAsync() e finaliza o resultado após a conexão ou falha.
- A liberação do MediaController ocorre em finally.
- Adicionado teste instrumentado de regressão para o contexto do widget.

## [0.6.6]

- Adicionado backup e restauração leve da biblioteca.
- Inclui metadados das faixas, referências aos arquivos originais, playlists e ordem, favoritos, histórico e capas personalizadas.
- Não copia arquivos de áudio para o ZIP de backup.
- A restauração mescla dados e preserva playlists locais não relacionadas.

## [0.6.5]

- Playlists com capa escolhida pela galeria ou arte automática do álbum da primeira faixa.
- Seletor de músicas com navegação por pastas e pesquisa.
- Providers de widgets Android separados para diferentes tamanhos.

Consulte os relatórios técnicos preservados no pacote de código-fonte para os detalhes de cada evolução.
