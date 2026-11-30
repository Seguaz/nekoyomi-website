---
title: Backups
titleTemplate: Guias
description: Os backups ajudam você a não perder sua biblioteca caso algo aconteça.
---

# Backups {#backups}

Os backups do **Nekoyomi** são compatíveis entre diferentes versões do app.

::: tip Como criar um backup
1. Vá até <nav to="data-and-storage">.
1. Selecione **Criar backup** e escolha um local para salvá-lo.

![Backup e restauração](/docs/guides/backups/backup.light.webp#light =414x194)

![Backup e restauração](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Informações gerais sobre backups {#general-backup-details}

### O que está incluído em um backup? {#what-s-included-in-a-backup}
- **Títulos** (anime, mangá e novels)
- **Categorias**, incluindo as categorias de novels
- **Episódios assistidos / capítulos lidos** dos títulos na biblioteca
- Contadores de **Vezes assistido / Vezes lido**
- **Configurações de monitoramento**
- **Histórico de visualização/leitura**
- **Informações das séries**
  - Autor, artista, data de adição à biblioteca, leitor selecionado, tempo de leitura etc.
- **Extensões** usadas
- **Configurações**, incluindo as configurações do app e as específicas de cada fonte

### O que NÃO está incluído em um backup? {#what-s-not-included-in-a-backup}
- **Histórico de visualização/leitura** dos títulos que NÃO estão na biblioteca
- Episódios/capítulos **baixados**, incluindo episódios/capítulos da [fonte local](/docs/faq/browse/local-source.md)
- **Capas personalizadas**

## Restaurando um backup {#restoring-a-backup}
Você pode restaurar um backup nas configurações de "Dados e armazenamento".

Para que a restauração aconteça sem problemas, lembre-se de:

1. Fazer login nos serviços de monitoramento que você usava.
1. Baixar todas as extensões que você usava no backup.

Antes de começar a importar o backup selecionado, o app vai lembrar você disso.

### Transferindo downloads para uma nova instalação {#transferring-downloads-to-a-new-installation}
Você pode transferir os episódios/capítulos baixados de uma versão do **Nekoyomi** para outra
definindo corretamente o local de download.

## Sugestões para backups {#suggestions-for-backups}

### Ativando backups automáticos {#enabling-automatic-backups}
É altamente recomendável ativar os backups automáticos para garantir que você consiga recuperar seus dados caso ocorra algum problema.

::: tip Como ativar backups automáticos
1. Vá até <nav to="data-and-storage">.
1. Defina uma **Frequência de backup automático** para agendar backups automáticos.
Assim, você consegue se recuperar de falhas graves.

![Backups automáticos](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Backups automáticos](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Sincronizando backups com serviços de nuvem externos {#syncing-backups-with-external-cloud-services}
A sincronização entre dispositivos não está disponível no **Nekoyomi** no momento, mas você pode usar o
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
para sincronizar os arquivos de backup com o Drive automaticamente, seguindo estes passos:

1. Instale o app pelo link acima
2. Ative os [backups automáticos](/docs/guides/backups#enabling-automatic-backups) e defina a frequência e o local de armazenamento desejados.
3. Baixe o backup mais recente do Google Drive e restaure-o em qualquer dispositivo que você tiver

Quem já conhece o [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
ou o [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) pode configurar a sincronização automática dos backups de forma parecida.

## Informações adicionais para forks {#additional-information-for-forks}

::: warning
Esta seção aborda alguns detalhes extras sobre forks (versões alternativas do app).
:::

O **Nekoyomi**, o **Aniyomi**, o **Mihon** e a maioria dos seus forks são compatíveis com o formato `.tachibk`/`.proto.gz` para fazer backup e restaurar a biblioteca.

Além disso, alguns forks têm limitações específicas na restauração de backups:

- Todos os forks têm configurações e alterações próprias que podem ser salvas nos backups.
  Essas configurações não são restauradas no **Nekoyomi** e serão perdidas ao criar um novo backup.
- As novels e as categorias de novels são um recurso do **Nekoyomi**, então outros apps não conseguem restaurá-las como novels.

Tenha essas limitações em mente ao lidar com backups em diferentes forks do **Aniyomi** e do **Mihon**.
