# Histórico de versões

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
