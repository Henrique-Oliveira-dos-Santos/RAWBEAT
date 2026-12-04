# Auditoria de publicação — RAWBEAT 0.6.7

**Escopo:** arquivos anexados pelo desenvolvedor e release pública v0.6.7.  
**Data da revisão:** 4 de dezembro de 2026.

## 1. Inventário do código-fonte

O arquivo RAWBEAT-Android-0.6.7-SOURCE.zip foi aberto e validado.

| Tipo | Quantidade |
|---|---:|
| Arquivos Kotlin | 28 |
| Recursos XML | 19 |
| Documentos Markdown | 14 |
| Gradle Kotlin DSL | 3 |
| Imagens PNG | 2 |
| Arquivos de configuração/propriedades/workflow | 2 |
| **Total de arquivos** | **68** |

O ZIP contém 105 entradas, incluindo diretórios, e 503.194 bytes descompactados. O teste de integridade do arquivo ZIP foi concluído sem erro.

### Estrutura técnica identificada no pacote

- app/src/main/java/com/rawbeat/app/ui: interface e tema Compose.
- app/src/main/java/com/rawbeat/app/data: Room, repositório, preferências e backup.
- app/src/main/java/com/rawbeat/app/player: reprodução e análise FFT.
- app/src/main/java/com/rawbeat/app/widget: widgets Android.
- app/src/main/java/com/rawbeat/app/ai: correspondência local por metadados.
- app/src/test e app/src/androidTest: testes unitários e instrumentados.
- .github/workflows/android.yml: workflow de build/teste incluído no ZIP original.

**Nota de distribuição:** nesta publicação, o código-fonte completo permanece disponível no arquivo ZIP preservado na raiz do repositório; não foi extraído para diretórios de código na raiz do GitHub.

## 2. Configuração da versão

Valores verificados nos arquivos Gradle:

| Propriedade | Valor |
|---|---|
| applicationId / namespace | com.rawbeat.app |
| versionName | 0.6.7 |
| versionCode | 16 |
| minSdk | 26 |
| compileSdk | 36 |
| targetSdk | 36 |
| Android Gradle Plugin | 9.0.1 |
| Kotlin Compose plugin | 2.2.10 |
| KSP | 2.2.10-2.0.2 |
| Compatibilidade Java | 17 |

O ZIP não inclui Gradle Wrapper. O workflow original configura Gradle 9.1.0 e executa testDebugUnitTest assembleDebug.

## 3. Auditoria do APK

| Item | Resultado |
|---|---|
| Arquivo | RAWBEAT.apk |
| Tamanho | 21.754.336 bytes |
| Entradas ZIP | 272 |
| Arquivos DEX | 11 |
| SHA-256 | eb740bfe531a0296530fad3df8b5a3fab8f15fdb46bf860ba450c21447cb4062 |

O SHA-256 calculado no APK anexado corresponde ao digest do ativo RAWBEAT.apk publicado na release GitHub v0.6.7.

A release está publicada no GitHub como lançamento normal (draft=false e prerelease=false). A análise anterior dos metadados do APK identificou um build de depuração (debug); ele não deve ser descrito como pacote de produção assinado e preparado para a Play Store.

## 4. Segurança

### Informativo — sem evidência de segredo no pacote-fonte

A revisão estática dos arquivos de texto não encontrou padrões óbvios de chaves privadas, tokens ou atribuições de senhas. Também não foram encontrados no ZIP:

- Diretório .git.
- Arquivos .env.
- Keystores ou arquivos de certificado privado.
- Arquivos local.properties.

A varredura foi baseada em padrões e nomes de arquivos; não é uma prova de ausência de todos os tipos de segredo. O APK é binário e a análise realizada nesta etapa não equivale a uma engenharia reversa completa.

### Informativo — contato público autorizado

O README técnico original contém um contato de WhatsApp. O desenvolvedor autorizou expressamente sua publicação; o contato foi mantido no README principal.

### Informativo — backup Android habilitado

O Manifest contém android:allowBackup="true". Isso não demonstra, por si só, uma vulnerabilidade. Recomenda-se revisar os dados incluídos nas regras de backup do Android antes de uma distribuição de produção, considerando as expectativas de privacidade do usuário.

### Informativo — licença não definida

Não foi incluído LICENSE. O repositório é público, mas não deve ser anunciado como software com licença open source até que o desenvolvedor escolha e adicione uma licença.

## 5. Histórico Git

O ZIP fornecido não contém .git. Portanto, não foi possível auditar o histórico original do projeto, branches, tags antigas ou segredos removidos em commits anteriores.

A história do repositório público atual não substitui a história original da base de desenvolvimento.

## 6. Testes e limitações de execução

Verificações executadas nesta revisão:

- Integridade do ZIP: **PASSOU**.
- Parsing dos arquivos XML: **19/19 PASSARAM**.
- Busca estática inicial por padrões de credenciais: **nenhuma correspondência óbvia encontrada**.
- Gradle e Android SDK no ambiente desta revisão: **não disponíveis**.
- Compilação Android nesta revisão: **não executada**.
- Testes unitários Gradle: **não executados**.
- Testes instrumentados/aparelho físico: **não executados**.

A presença de arquivos de teste no pacote não significa que eles tenham sido executados. Para validar a versão, execute o workflow original ou siga as instruções de compilação após extrair o ZIP.

## 7. Capturas de tela e identidade visual

O ZIP contém os vetores e PNGs da identidade visual do aplicativo, mas não contém capturas reais das telas em execução. A capa em assets/rawbeat-cover.svg foi criada a partir da marca existente no recurso Android; ela é uma imagem de apresentação, não uma captura da interface. Nenhuma screenshot fictícia foi adicionada.

## 8. Classificação consolidada

| Gravidade | Resultado |
|---|---|
| Crítico | Nenhuma vulnerabilidade crítica confirmada nesta revisão limitada. |
| Alto | Nenhuma vulnerabilidade alta confirmada nesta revisão limitada. |
| Médio | Não foi possível concluir uma auditoria dinâmica ou engenharia reversa aprofundada do APK. |
| Baixo | Revisar a configuração de backup Android (allowBackup=true) antes de uma versão de produção. |
| Informativo | Sem .git no ZIP; sem Gradle Wrapper; licença ainda não definida; APK debug; código-fonte distribuído em ZIP; sem screenshots reais no material recebido. |

## 9. Conclusão

O pacote de código-fonte e o APK correspondem à versão indicada nos metadados de build e na release. A integridade do ZIP e a sintaxe dos recursos XML foram verificadas. Não foi realizada compilação nem execução da suíte Android neste ambiente; portanto, esta auditoria não declara o build aprovado nem certifica a segurança integral do aplicativo.
