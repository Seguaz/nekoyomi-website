---
title: Diagnóstico
titleTemplate: Solução de problemas - Guias
description: Está com problemas em uma fonte ou no app? Siga estes passos para investigar e encontrar soluções.
---

# Diagnóstico {#diagnosis}

Está com problemas em uma fonte ou no app?
Siga estes passos para investigar e encontrar soluções.

## Diagnóstico inicial {#primary-diagnosis}

1. **Atualize as extensões**: verifique se há atualizações em <nav to="extensions">; não deve haver nenhuma atualização pendente.
1. **Atualize o app**: vá para <nav to="about"> e toque em **Procurar por atualizações**.
1. **Atualize a série manualmente**: arraste para baixo para atualizar manualmente as séries com problema.
1. **Teste outras séries**: experimente outras séries da mesma fonte.
1. **Atualize a WebView**: confira se a sua WebView está atualizada.
1. **WebView pública**: tente abrir a série na WebView pública. Espere pelo CAPTCHA ou pela proteção do Cloudflare, se necessário.
1. **Mude de conexão**: troque de rede (Wi-Fi, dados móveis, VPN) e confirme que o IP mudou.
1. **Verificação em conjunto**: peça para outras pessoas tentarem reproduzir o erro.
1. **Status da fonte**: verifique o status da fonte em um navegador.
1. **Botão de tentar novamente**: procure um botão de tentar novamente na página da série.
1. **Configurações avançadas**: em <nav to="advanced">, tente estas opções:
   - Limpar o cache
   - Limpar os cookies
   - Limpar o banco de dados
   - DNS sobre HTTPS
1. **Problemas com downloads**: apague a fila e tente baixar de novo.
1. **Reinicie o Nekoyomi**: force o fechamento do app e abra-o novamente.

Se alguma dessas soluções ajudar, vá para [Problema individual](#personalized-issue).
Se o problema não for só com você, vá para [Problema generalizado](#widespread-issue).

Se nenhuma dessas soluções ajudar, tente perguntar no nosso [servidor do Discord](https://discord.gg/ZAUadQD5EM).

Antes, confira os canais do Discord para ver se o seu problema já é conhecido.
Se não estiver listado, informe a versão do app e a fonte, o anime e o episódio com o problema.

::: tip Uma atualização da extensão pode resolver o seu problema
Espere ou procure uma atualização da extensão, se ainda não tiver feito isso.
Não há previsão para as atualizações.
:::

## Problema individual {#personalized-issue}
Se só você está enfrentando um problema, talvez esteja esbarrando na proteção do [Cloudflare](/docs/guides/troubleshooting/#cloudflare), em um bloqueio de IP ou em outras contramedidas que os donos dos sites usam contra programas como o **Nekoyomi**.

**Para reduzir problemas no futuro:**
- Evite fazer downloads dessa fonte.
- Diminua a quantidade de séries dessa fonte na sua biblioteca.

::: warning
Estas são orientações gerais, já que cada site tem os seus próprios limites e gatilhos, que não são divulgados.
:::

## Problema generalizado {#widespread-issue}
Quando todo mundo tem o mesmo problema, ele pode estar na extensão ou no app:

1. Confira as [issues abertas](https://github.com/Seguaz/Nekoyomi/issues)
2. Confira as [issues fechadas](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed), caso o problema já tenha sido resolvido, mas a correção ainda não tenha sido lançada.
3. Se não encontrar nada, crie uma nova issue.

::: warning
Se o problema for no próprio site, a única solução é ter paciência até que ele volte a funcionar.
:::
