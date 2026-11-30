---
title: Diagnóstico
titleTemplate: Resolução de problemas - Guias
description: Está com problemas numa fonte ou na aplicação? Siga estes passos para diagnosticar o problema e encontrar soluções.
---

# Diagnóstico {#diagnosis}

Está com problemas numa fonte ou na aplicação?
Siga estes passos para diagnosticar o problema e encontrar soluções.

## Diagnóstico inicial {#primary-diagnosis}

1. **Atualizar as extensões**: verifique se há atualizações em <nav to="extensions">; não deve haver nenhuma atualização pendente.
1. **Atualizar a aplicação**: vá a <nav to="about"> e toque em **Verificar por atualizações**.
1. **Atualizar a série manualmente**: arraste para baixo para atualizar manualmente as séries com problemas.
1. **Testar outras séries**: experimente outras séries da mesma fonte.
1. **Atualizar o WebView**: certifique-se de que o seu WebView está atualizado.
1. **WebView público**: experimente abrir a série no WebView público. Aguarde pelo CAPTCHA ou pela proteção Cloudflare, se for necessário.
1. **Mudar de ligação**: mude de rede (Wi-Fi, dados móveis, VPN) e confirme que o IP mudou.
1. **Verificação em conjunto**: peça a outras pessoas que tentem reproduzir o erro.
1. **Estado da fonte**: verifique o estado da fonte num navegador.
1. **Botão Tentar novamente**: procure um botão para tentar novamente na página da série.
1. **Definições avançadas**: em <nav to="advanced">, experimente estas opções:
   - Limpar cache
   - Limpar cookies
   - Limpar base de dados
   - DNS por HTTPS
1. **Problemas nas transferências**: elimine a fila e tente transferir novamente.
1. **Reiniciar o Nekoyomi**: force o fecho da aplicação e volte a abri-la.

Se alguma destas soluções ajudar, vá a [Problema pessoal](#personalized-issue).
Se não acontecer só consigo, vá a [Problema generalizado](#widespread-issue).

Se nenhuma destas soluções ajudar, experimente perguntar no nosso [servidor de Discord](https://discord.gg/ZAUadQD5EM).

Consulte primeiro os canais do Discord para ver se o seu problema já é conhecido.
Se não estiver na lista, indique a versão da aplicação, bem como a fonte, o anime e o episódio com o problema.

::: tip Uma atualização da extensão pode resolver o seu problema
Aguarde ou verifique se há uma atualização da extensão, se ainda não o fez.
Não há datas previstas para as atualizações.
:::

## Problema pessoal {#personalized-issue}
Se for o único com um problema, pode estar a deparar-se com a proteção [Cloudflare](/docs/guides/troubleshooting/#cloudflare), um bloqueio de IP ou outras contramedidas definidas pelos proprietários dos sites contra programas como o **Nekoyomi**.

**Para minimizar problemas futuros:**
- Evite usar transferências com essa fonte.
- Reduza o número de séries dessa fonte na sua biblioteca.

::: warning
Estas são orientações gerais, pois cada site tem os seus próprios limites e critérios, que não são divulgados.
:::

## Problema generalizado {#widespread-issue}
Quando toda a gente tem um problema, este pode estar na extensão ou na aplicação:

1. Consulte os [problemas abertos](https://github.com/Seguaz/Nekoyomi/issues)
2. Consulte os [problemas fechados](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed), caso já esteja resolvido mas ainda não tenha sido lançado.
3. Se não o encontrar, crie um novo problema.

::: warning
Se o problema for do próprio site, a única solução é ter paciência até que volte a funcionar.
:::
