---
title: Cópias de segurança
titleTemplate: Guias
description: As cópias de segurança ajudam-no a não perder a sua biblioteca se algo acontecer.
---

# Cópias de segurança {#backups}

As cópias de segurança do **Nekoyomi** são compatíveis entre diferentes versões da aplicação.

::: tip Como criar uma cópia de segurança
1. Vá a <nav to="data-and-storage">.
1. Selecione **Criar cópia de segurança** e escolha um local onde a guardar.

![Cópia de segurança e restauro](/docs/guides/backups/backup.light.webp#light =414x194)

![Cópia de segurança e restauro](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Informações gerais sobre as cópias de segurança {#general-backup-details}

### O que está incluído numa cópia de segurança? {#what-s-included-in-a-backup}
- **Títulos** (anime, manga e novels)
- **Categorias**, incluindo as categorias de novels
- **Episódios vistos / capítulos lidos** dos títulos na biblioteca
- Contadores de **Vezes visto / Vezes lido**
- **Definições de acompanhamento**
- **Histórico de visualização/leitura**
- **Informações das séries**
  - Autor, artista, data de adição à biblioteca, visualizador selecionado, tempo de leitura, etc.
- **Extensões** utilizadas
- **Definições**, incluindo as definições da aplicação e as definições específicas de cada fonte

### O que NÃO está incluído numa cópia de segurança? {#what-s-not-included-in-a-backup}
- **Histórico de visualização/leitura** dos títulos que NÃO estão na biblioteca
- Episódios/capítulos **transferidos**, incluindo os episódios/capítulos da [fonte local](/docs/faq/browse/local-source.md)
- **Capas personalizadas**

## Restaurar uma cópia de segurança {#restoring-a-backup}
Pode restaurar uma cópia de segurança nas definições de "Dados e armazenamento".

Para garantir que o restauro decorre sem problemas, lembre-se de:

1. Iniciar sessão nos serviços de acompanhamento que usava anteriormente.
1. Transferir as extensões que usava na sua cópia de segurança.

Antes de começar a importar a cópia de segurança selecionada, a aplicação lembra o utilizador destes passos.

### Passar as transferências para uma nova instalação {#transferring-downloads-to-a-new-installation}
Pode passar os episódios/capítulos transferidos de uma versão do **Nekoyomi** para outra
indicando corretamente o local de transferência.

## Sugestões para as cópias de segurança {#suggestions-for-backups}

### Ativar as cópias de segurança automáticas {#enabling-automatic-backups}
Recomendamos vivamente que ative as cópias de segurança automáticas para garantir que consegue recuperar os seus dados em caso de problemas.

::: tip Como ativar as cópias de segurança automáticas
1. Vá a <nav to="data-and-storage">.
1. Defina uma **Frequência de cópia de segurança** para agendar cópias de segurança automáticas.
Desta forma, poderá recuperar de falhas graves.

![Cópias de segurança automáticas](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Cópias de segurança automáticas](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Sincronizar as cópias de segurança com serviços na nuvem externos {#syncing-backups-with-external-cloud-services}
De momento, o **Nekoyomi** não permite a sincronização entre dispositivos, mas pode usar
o [Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
para sincronizar automaticamente os ficheiros de cópia de segurança com o Drive, seguindo estes passos:

1. Instale a aplicação a partir da ligação acima
2. Ative as [cópias de segurança automáticas](/docs/guides/backups#enabling-automatic-backups) e defina a frequência e o local de armazenamento pretendidos.
3. Transfira a cópia de segurança mais recente do Google Drive e restaure-a em qualquer dispositivo que tenha

Os utilizadores que conhecem o [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
ou o [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) podem configurar a sincronização automática das suas cópias de segurança de forma semelhante.

## Informações adicionais para forks {#additional-information-for-forks}

::: warning
Esta secção aborda alguns detalhes adicionais sobre os forks (versões alternativas da aplicação).
:::

O **Nekoyomi**, o **Aniyomi**, o **Mihon** e a maioria dos seus forks suportam o formato `.tachibk`/`.proto.gz` para criar cópias de segurança e restaurar a sua biblioteca.

Além disso, alguns forks têm limitações específicas no que diz respeito ao restauro de cópias de segurança:

- Todos os forks têm definições e alterações próprias que podem ser guardadas nas cópias de segurança.
  Essas definições não são restauradas no **Nekoyomi** e perdem-se ao criar uma nova cópia de segurança.
- As novels e as categorias de novels são uma funcionalidade do **Nekoyomi**, por isso outras aplicações não as conseguem restaurar como novels.

Tenha em conta estas limitações quando lidar com cópias de segurança de diferentes forks do **Aniyomi** e do **Mihon**.
