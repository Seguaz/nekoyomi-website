---
title: Biblioteca
titleTemplate: Perguntas frequentes
description: Perguntas frequentes sobre a biblioteca.
---

# Biblioteca {#library}
Perguntas frequentes sobre a biblioteca.

## Porque é que a atualização global ignora algumas entradas? {#why-is-global-update-skipping-entries}
Por predefinição, a aplicação ignora as atualizações das entradas que cumpram os seguintes critérios:

* Têm episódios não vistos/capítulos não lidos
* Ainda não foram iniciadas
* Têm o estado "**Completo**"
* Ainda não se prevê que tenham novos capítulos

Estas regras só se aplicam às atualizações automáticas, e não a uma atualização que inicie manualmente.

Esta estratégia evita uma carga desnecessária, que poderia levar as fontes a implementar medidas contra o **Nekoyomi**.
Para gerir entradas com atualizações pouco frequentes ou inexistentes, considere usar categorias e excluí-las das atualizações.

Recomendamos que use as definições predefinidas e que dê prioridade aos episódios não vistos e aos capítulos não lidos.

Se quiser desativar a notificação sobre os itens ignorados, pode fazê-lo em <nav to="advanced"> e, depois, em **Gerir notificações** (requer o Android 8 ou superior).

## Porque recebo avisos sobre grandes atualizações e transferências em massa? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Uma carga excessiva nos servidores pode levar as fontes a tomar medidas contra o **Nekoyomi**. Consulte a pergunta anterior para mais contexto. As verificações de atualizações e as transferências muito longas também podem afetar a autonomia da bateria do seu dispositivo.

Para atenuar estes problemas:

* Use categorias para dividir a sua biblioteca ("A ver", "Para ver", "Concluídos", etc.).
* Atualize apenas a categoria "A ver": vá a <nav to="library"> e toque em **Categorias**, em **Atualização global** (ou em **Categorias de novels**, no caso das novels).
* Se o aviso persistir, crie uma nova categoria para entradas atualizadas com pouca frequência (como séries mensais ou em pausa) e defina as atualizações globais para abranger a categoria "A ver", atualizada com mais frequência.

## Porque é que as atualizações da biblioteca não funcionam? {#why-aren-t-library-updates-working}
Algumas interfaces do Android (por exemplo, a **MIUI**) poupam bateria de forma agressiva e podem encerrar aplicações em segundo plano.

Adicione o **Nekoyomi** à lista de exceções da poupança de bateria: vá a <nav to="advanced"> e toque em **Desativar otimização de bateria**.

Se não resultar, consulte o [Don't Kill My App](https://dontkillmyapp.com/) para saber como desativar opções específicas de poupança de bateria no seu dispositivo.

## Como posso ver o número de episódios/capítulos transferidos? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Pode ativar os emblemas em <nav to="main_library">: abra **Filtro** e toque no separador **Mostrar**.
Depois, na parte inferior, selecione **Emblemas de transferências**.

## Como agrupo várias entradas numa série? {#how-do-i-group-several-entries-into-one-series}
Mantenha premidas as entradas que quer agrupar, toque em **Agrupar numa série** e dê um nome à série.
A série passa a ser uma pasta com um emblema de contagem. Toque nela para ver as suas entradas.

No menu <nav to="overflow"> da pasta (ou mantendo-a premida), pode mudar-lhe o nome, definir uma capa personalizada ou uma colagem 2×2, ou desagrupá-la.

## Como agrupo a minha biblioteca por fonte, estado ou etiqueta? {#how-do-i-group-my-library-by-source-status-or-tag}
Vá a <nav to="main_library">, abra **Filtro** e selecione o separador **Agrupar**.
Pode agrupar por fonte, estado, idioma, etiqueta ou estado de acompanhamento. As suas categorias não são alteradas.

## Como filtro a minha biblioteca por etiquetas? {#how-do-i-filter-my-library-by-tags}
Vá a <nav to="main_library">, abra **Filtro** e expanda a secção **Etiquetas**.
Toque uma vez numa etiqueta para mostrar apenas as entradas que a têm e toque novamente para, em vez disso, ocultar essas entradas. Toque em **Reiniciar** para as limpar todas.

## Como mantenho entradas no topo de uma categoria? {#how-do-i-keep-entries-at-the-top-of-a-category}
Mantenha premidas as entradas e toque em **Fixar**.
As entradas fixadas ficam sempre acima das restantes da sua categoria e mostram um emblema de pionés.

## Como vejo quantas vezes vi ou li alguma coisa? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Sempre que termina um episódio ou capítulo, este é contabilizado, incluindo quando o volta a ver ou a ler.
Quando a contagem passa de um, aparece como `×N` na lista de episódios ou capítulos.

Também pode ordenar a sua biblioteca por **Vezes visto** ou **Vezes lido**.

## Posso mostrar os episódios ou capítulos numa grelha? {#can-i-show-episodes-or-chapters-as-a-grid}
Sim. Numa entrada, abra o menu **Filtro** da lista de episódios ou capítulos, vá ao separador **Mostrar** e ative **Vista em grelha (2 colunas)**.

## Com que frequência é que a biblioteca pode ser atualizada automaticamente? {#how-often-can-the-library-update-automatically}
Em <nav to="library">, defina **Atualizações automáticas**, em **Atualização global**.
O intervalo mais curto é de 12 em 12 horas, para não sobrecarregar as fontes.

## Posso escolher a que horas a biblioteca é atualizada? {#can-i-choose-what-time-the-library-updates}
Sim. Em <nav to="library">, defina **Atualizar a uma hora específica**, em **Atualização global**.
Está disponível para intervalos de atualização diários ou mais longos.

## Posso sincronizar entre vários dispositivos? {#can-i-sync-between-multiple-devices}
O **Nekoyomi** não consegue sincronizar entre dispositivos.
Use as funcionalidades de [cópia de segurança e restauro](/docs/guides/backups), incluindo as [cópias de segurança automáticas](/docs/guides/backups#enabling-automatic-backups), para migrar a base de dados das séries e o conteúdo para outro dispositivo.

## Como posso ignorar episódios duplicados? {#how-can-i-ignore-duplicate-episodes}
Tem séries traduzidas por vários grupos que resultam em episódios duplicados?

Adicione aos marcadores ou marque como vistos os episódios indesejados e, depois, abra o menu **Filtro**, certifique-se de que está no separador **Filtro** e toque duas vezes em **Marcado** ou uma vez em **Não visto**.

Isto oculta os episódios marcados ou vistos, permitindo-lhe ignorá-los enquanto vê.
Certifique-se de que a opção [Ignorar episódios filtrados](/docs/guides/reader-settings#skip-filtered-chapters) está ativada em <nav to="reader">, na secção **Assistindo**.

Em alternativa, migre para uma fonte sem duplicados.
Consulte o [guia de migração](/docs/guides/source-migration) para obter instruções detalhadas.

## Porque é que algumas miniaturas de capas estão corrompidas ou em branco? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Se as miniaturas das capas aparecerem corrompidas, em branco ou danificadas, a causa mais provável é uma transferência incompleta. Resolva isto atualizando as capas nas definições.

Atualize as suas capas em <nav to="advanced"> e toque em **Atualizar capas da biblioteca**.

## Porque é que alguns episódios foram marcados como não vistos? {#why-have-some-episodes-been-marked-as-unwatched}
Se alguns episódios de uma série forem marcados como não vistos sem qualquer ação da sua parte, a causa pode ser uma alteração dos URLs.
O **Nekoyomi** deteta estas alterações e interpreta os episódios como novos.

## Como pauso o histórico de visualização? {#how-do-i-pause-watching-history}
Ative o **Modo incógnito** através de <nav to="incognito-mode">.
Enquanto estiver ativo, é apresentada uma notificação. Toque em **Desativar o modo incógnito** nessa notificação para o desativar.

## Posso eliminar automaticamente o histórico antigo? {#can-i-delete-old-history-automatically}
Sim. Em <nav to="data-and-storage">, defina **Eliminar automaticamente o histórico com mais de** para o período que pretende.
O histórico de leitura e de visualização mais antigo do que isso é removido automaticamente.

## Como vejo apenas os episódios transferidos? {#how-do-i-only-read-downloaded-episodes}
Ative **Apenas transferidos** através de <nav to="downloaded-only">.

## Porque é que não consigo desativar o filtro de transferidos? {#why-can-t-i-disable-the-downloaded-filter}
Desative **Apenas transferidos** através de <nav to="downloaded-only">.
