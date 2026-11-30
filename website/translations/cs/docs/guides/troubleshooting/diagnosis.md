---
title: Diagnostika
titleTemplate: Řešení problémů - Návody
description: Máte potíže se zdrojem nebo aplikací? Postupujte podle těchto kroků, abyste problém odhalili a našli řešení.
---

# Diagnostika {#diagnosis}

Máte potíže se zdrojem nebo aplikací?
Postupujte podle těchto kroků, abyste problém odhalili a našli řešení.

## Základní diagnostika {#primary-diagnosis}

1. **Aktualizujte rozšíření**: Zkontrolujte aktualizace v <nav to="extensions">, nemělo by čekat žádné nevyřízené.
1. **Aktualizujte aplikaci**: Přejděte do <nav to="about"> a klepněte na **Zkontrolovat aktualizace**.
1. **Ruční obnovení série**: Problematickou sérii ručně obnovíte stažením dolů.
1. **Vyzkoušejte jiné série**: Zkuste jiné série ze stejného zdroje.
1. **Aktualizujte WebView**: Ujistěte se, že máte aktuální WebView.
1. **Veřejné WebView**: Zkuste sérii otevřít ve veřejném WebView. V případě potřeby počkejte na CAPTCHA nebo ochranu Cloudflare.
1. **Změňte připojení**: Přepněte síť (Wi-Fi, mobilní data, VPN) a ověřte, že se změnila IP adresa.
1. **Ověření s ostatními**: Požádejte ostatní, aby zkusili chybu zopakovat.
1. **Stav zdroje**: Ověřte stav zdroje v prohlížeči.
1. **Tlačítko pro opakování**: Na stránce série hledejte tlačítko pro opakování.
1. **Pokročilá nastavení**: V <nav to="advanced"> vyzkoušejte tyto možnosti:
   - Vymazat mezipaměť
   - Vymazat cookies
   - Vyčistit databázi
   - DNS přes HTTPS
1. **Problémy se stahováním**: Smažte frontu a spusťte stahování znovu.
1. **Restartujte Nekoyomi**: Vynuceně aplikaci ukončete a znovu ji otevřete.

Pokud vám některé z těchto řešení pomůže, přejděte na [Individuální problém](#personalized-issue).
Pokud problém nemáte jen vy, přejděte na [Rozšířený problém](#widespread-issue).

Pokud žádné z těchto řešení nepomůže, zkuste se zeptat na našem [serveru Discord](https://discord.gg/ZAUadQD5EM).

Nejdříve projděte kanály na Discordu, zda už váš problém není známý.
Pokud v nich uvedený není, napište verzi aplikace a zdroj, anime a epizodu, se kterými máte problém.

::: tip Problém může vyřešit aktualizace rozšíření
Pokud jste to ještě neudělali, počkejte na aktualizaci rozšíření nebo ji zkontrolujte.
Pro aktualizace neexistují žádné odhadované termíny.
:::

## Individuální problém {#personalized-issue}
Pokud problém máte jen vy, možná narážíte na ochranu [Cloudflare](/docs/guides/troubleshooting/#cloudflare), zablokování IP nebo jiná protiopatření, která majitelé webů nastavují proti programům, jako je **Nekoyomi**.

**Jak předejít problémům v budoucnu:**
- Nepoužívejte u tohoto zdroje stahování.
- Snižte počet sérií z tohoto zdroje ve své knihovně.

::: warning
Jde o obecná doporučení, protože každý web má vlastní nezveřejněné limity a spouštěče.
:::

## Rozšířený problém {#widespread-issue}
Když problém mají všichni, může být v rozšíření nebo v aplikaci:

1. Zkontrolujte [otevřená hlášení](https://github.com/Seguaz/Nekoyomi/issues)
2. Zkontrolujte [uzavřená hlášení](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) pro případ, že je problém už vyřešený, ale ještě nevydaný.
3. Pokud ho nenajdete, vytvořte nové hlášení.

::: warning
Pokud je problém přímo na webu, jediným řešením je trpělivost, dokud znovu nezačne fungovat.
:::
