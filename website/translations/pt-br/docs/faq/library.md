---
title: Biblioteca
titleTemplate: Perguntas frequentes
description: Perguntas frequentes sobre a biblioteca.
---

# Biblioteca {#library}
Perguntas frequentes sobre a biblioteca.

## Por que a atualização global está pulando entradas? {#why-is-global-update-skipping-entries}
Por padrão, o app pula a atualização das entradas que atendem aos seguintes critérios:

* Têm episódios não vistos/capítulos não lidos
* Ainda não foram iniciadas
* Têm o status "**Concluído**"
* Ainda não devem ter novos capítulos

Essas regras se aplicam apenas às atualizações automáticas, não a uma atualização que você inicia por conta própria.

Essa estratégia evita carga desnecessária, que pode levar as fontes a adotar medidas contra o **Nekoyomi**.
Para gerenciar entradas com atualizações raras ou inexistentes, considere usar categorias e excluí-las das atualizações.

Recomendamos usar as configurações padrão e dar prioridade aos episódios não vistos ao assistir e aos capítulos não lidos ao ler.

Se quiser desativar a notificação sobre os itens pulados, você pode fazer isso em <nav to="advanced"> e depois em **Gerenciar notificações** (é preciso ter o Android 8 ou superior).

## Por que recebo avisos sobre grandes atualizações e downloads em massa? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Uma carga excessiva nos servidores pode fazer as fontes adotarem medidas contra o **Nekoyomi**. Veja a pergunta anterior para mais contexto. Verificações de atualização e downloads muito longos também podem afetar a bateria do seu dispositivo.

Para reduzir esses problemas:

* Use categorias para dividir sua biblioteca ("Assistindo", "Planejo assistir", "Concluído" etc.).
* Atualize apenas a categoria "Assistindo" acessando <nav to="library"> e tocando em **Categorias** em **Atualização global** (ou em **Categorias de novels**, no caso das novels).
* Se o aviso continuar, crie uma nova categoria para as entradas atualizadas com pouca frequência (como séries mensais ou em hiato) e configure a atualização global para incluir a categoria "Assistindo", que é atualizada com mais frequência.

## Por que as atualizações da biblioteca não estão funcionando? {#why-aren-t-library-updates-working}
Algumas interfaces do Android (por exemplo, a **MIUI**) economizam bateria de forma agressiva e podem encerrar apps em segundo plano.

Coloque o **Nekoyomi** na lista de exceções da economia de bateria acessando <nav to="advanced"> e tocando em **Desativar a otimização de bateria**.

Se isso não resolver, consulte o [Don't Kill My App](https://dontkillmyapp.com/) para saber como desativar opções específicas de economia de bateria do seu dispositivo.

## Como posso ver o número de episódios/capítulos baixados? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Você pode ativar os indicadores acessando <nav to="main_library">, abrindo **Filtrar** e tocando na aba **Visualizar**.
Depois, na parte inferior, selecione **Indicadores de download**.

## Como agrupo várias entradas em uma série? {#how-do-i-group-several-entries-into-one-series}
Mantenha pressionadas as entradas que quer agrupar, toque em **Agrupar em série** e dê um nome à série.
A série vira uma pasta com um indicador de contagem. Toque nela para ver as entradas.

No menu <nav to="overflow"> da pasta (ou mantendo-a pressionada), você pode renomeá-la, definir uma capa personalizada ou uma colagem 2×2, ou desagrupá-la.

## Como agrupo minha biblioteca por fonte, status ou tag? {#how-do-i-group-my-library-by-source-status-or-tag}
Vá até <nav to="main_library">, abra **Filtrar** e selecione a aba **Agrupar**.
Você pode agrupar por fonte, status, idioma, tag ou status de monitoramento. Suas categorias não são alteradas.

## Como filtro minha biblioteca por tags? {#how-do-i-filter-my-library-by-tags}
Vá até <nav to="main_library">, abra **Filtrar** e expanda a seção **Tags**.
Toque em uma tag uma vez para mostrar somente as entradas que a têm e toque de novo para ocultar essas entradas. Toque em **Redefinir** para limpar todas.

## Como mantenho entradas no topo de uma categoria? {#how-do-i-keep-entries-at-the-top-of-a-category}
Mantenha as entradas pressionadas e toque em **Fixar**.
As entradas fixadas ficam sempre acima do resto da categoria e exibem um indicador de alfinete.

## Como vejo quantas vezes assisti ou li algo? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Cada vez que você termina um episódio ou capítulo, isso é contado, incluindo quando você assiste ou lê de novo.
Quando a contagem passa de um, ela aparece como `×N` na lista de episódios ou capítulos.

Você também pode ordenar sua biblioteca por **Vezes assistido** ou **Vezes lido**.

## Posso mostrar episódios ou capítulos em grade? {#can-i-show-episodes-or-chapters-as-a-grid}
Sim. Em uma entrada, abra o menu **Filtrar** da lista de episódios ou capítulos, vá até a aba **Visualizar** e ative **Visualização em grade (2 colunas)**.

## Com que frequência a biblioteca pode ser atualizada automaticamente? {#how-often-can-the-library-update-automatically}
Em <nav to="library">, defina **Atualizações automáticas** em **Atualização global**.
O intervalo mais curto é a cada 12 horas, para não sobrecarregar as fontes.

## Posso escolher o horário em que a biblioteca é atualizada? {#can-i-choose-what-time-the-library-updates}
Sim. Em <nav to="library">, defina **Atualizar em um horário específico** em **Atualização global**.
A opção está disponível para intervalos de atualização diários ou maiores.

## Posso sincronizar entre vários dispositivos? {#can-i-sync-between-multiple-devices}
O **Nekoyomi** não sincroniza entre dispositivos.
Use os recursos de [backup e restauração](/docs/guides/backups), incluindo os [backups automáticos](/docs/guides/backups#enabling-automatic-backups), para migrar o banco de dados das séries e o conteúdo para outro dispositivo.

## Como posso ignorar episódios duplicados? {#how-can-i-ignore-duplicate-episodes}
Está lidando com séries traduzidas por vários grupos que geram episódios duplicados?

Marque como favorito ou como visto os episódios que não quer, abra o menu **Filtrar**, confira se está na aba **Filtrar** e toque duas vezes em **Favorito** ou uma vez em **Não visto**.

Isso oculta os episódios marcados como favoritos ou vistos, permitindo que você os pule enquanto assiste.
Confira se a opção [Pular os episódios filtrados](/docs/guides/reader-settings#skip-filtered-chapters) está ativada em <nav to="reader">, na seção **Assistindo**.

Outra opção é migrar para uma fonte sem duplicados.
Consulte o [guia de migração](/docs/guides/source-migration) para ver instruções detalhadas.

## Por que algumas miniaturas de capa estão corrompidas ou em branco? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Se as miniaturas de capa aparecem corrompidas, em branco ou quebradas, provavelmente o download delas ficou incompleto. Para corrigir, atualize as capas nas configurações.

Atualize suas capas em <nav to="advanced"> e toque em **Atualizar as capas da biblioteca**.

## Por que alguns episódios foram marcados como não vistos? {#why-have-some-episodes-been-marked-as-unwatched}
Se alguns episódios de uma série forem marcados como não vistos sem que você tenha feito nada, isso pode ter acontecido porque as URLs mudaram.
O **Nekoyomi** detecta essas mudanças e interpreta os episódios como novos.

## Como pauso o histórico de visualização? {#how-do-i-pause-watching-history}
Ative o **Modo anônimo** em <nav to="incognito-mode">.
Enquanto ele estiver ativo, uma notificação é exibida. Toque em **Desabilitar o modo anônimo** nela para desativá-lo.

## Posso excluir o histórico antigo automaticamente? {#can-i-delete-old-history-automatically}
Sim. Em <nav to="data-and-storage">, defina **Excluir automaticamente o histórico com mais de** para o período que você quiser.
O histórico de leitura e de visualização mais antigo que isso é removido automaticamente.

## Como vejo somente os episódios baixados? {#how-do-i-only-read-downloaded-episodes}
Ative **Somente disponíveis offline** em <nav to="downloaded-only">.

## Por que não consigo desativar o filtro Disponíveis offline? {#why-can-t-i-disable-the-downloaded-filter}
Desative **Somente disponíveis offline** em <nav to="downloaded-only">.
