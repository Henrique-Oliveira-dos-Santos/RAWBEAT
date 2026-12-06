# RAWBEAT 0.6.8 — relatório de implementação

## Alterações

### Smart Shuffle local
- A biblioteca é dividida dinamicamente em grupos de menor, média e maior frequência de reprodução, usando `playCount` já armazenado no Room.
- A ordem dos grupos e das faixas é sorteada a cada execução; faixas muito ou pouco ouvidas podem aparecer cedo sem fixar sempre a mais tocada no início.
- O shuffle nativo do ExoPlayer fica desligado quando o Smart Shuffle está ativo, para que a fila exibida corresponda à ordem real.
- Ao ativar/desativar o modo durante uma fila, a faixa atual é preservada; ao desativar, a ordem original é restaurada quando disponível.

### Histórico de reprodução
- A contagem só é incrementada após tempo efetivo tocando: metade da duração, limitada entre 3 e 30 segundos; faixas sem duração conhecida usam 30 segundos.
- Pausas não contam como tempo ouvido. São usados os campos existentes `playCount` e `lastPlayed`, sem migração Room.

### Bluetooth e MediaSession
- A sessão Media3 anuncia explicitamente comandos de avançar e voltar para controladores confiáveis.
- Eventos de próxima, anterior, play, pause e play/pause são tratados explicitamente.

### Edição de playlists
- Os controles de edição ficam ocultos por padrão.
- O menu oferece “Editar playlist” e “Concluir edição”.
- Capa, renomear, adicionar faixas, reordenar e remover ficam disponíveis no modo de edição.
- Reproduzir e aleatório continuam disponíveis fora do modo de edição.

## Compatibilidade
- Versão: 0.6.8; `versionCode 17`.
- Nenhuma tabela ou coluna Room foi adicionada.
- O formato de backup permanece compatível.

## Validação
- Foram adicionados testes unitários para distribuição e variação do Smart Shuffle.
- O smoke test isolado compilado com `kotlinc` passou.
- O APK 0.6.8 fornecido pelo desenvolvedor foi publicado na release `v0.6.8`; o desenvolvedor informou que instalou e testou o aplicativo em aparelho físico.
- A compilação Gradle completa não foi executada nesta revisão: o pacote não inclui Gradle Wrapper e o ambiente não tinha Gradle instalado. O APK publicado não foi recompilado nesta revisão.
- A validação específica dos controles Bluetooth com um periférico real não foi confirmada de forma independente nesta revisão.
- Portanto, este relatório não declara que o APK foi compilado neste ambiente. O teste físico reportado pelo desenvolvedor não substitui a validação independente de build Gradle nem o teste específico com periférico Bluetooth.
