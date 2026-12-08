---
title: Verifica preliminare lingua e titolo della pagina
description: Scopri il controllo del linguaggio e del titolo della pagina in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '747'
ht-degree: 0%
---
# Verifica preliminare: controllo della lingua e del titolo della pagina

Il controllo di audit **Lingua pagina e titolo** verifica che la pagina abbia un titolo e che la lingua della pagina e di tutte le parti in un&#39;altra lingua sia identificata correttamente.

## Perché è importante

Gli assistenti vocali utilizzano la lingua di una pagina per scegliere come pronunciare il testo. Una lingua mancante o errata può rendere il contenuto letto con un accento errato o diventare impossibile da comprendere. Il titolo della pagina è la prima cosa che un assistente vocale annuncia e identifica la pagina nelle schede del browser, nei segnalibri e nei risultati della ricerca.

## Controlli dell’audit

L’audit segnala un’opportunità per ciascuno dei seguenti problemi:

* **Titolo pagina mancante:** la pagina non contiene alcun elemento `<title>` oppure è vuota.
* **Lingua pagina mancante:** l&#39;elemento `<html>` non ha un attributo `lang`.
* **Lingua non valida:** un attributo `lang` nell&#39;elemento `<html>` o in un altro elemento non è un codice lingua valido, ad esempio `lang="english"` anziché `lang="en"`.
* **Lingue in conflitto:** gli attributi `lang` e `xml:lang` dell&#39;elemento `<html>` indicano lingue diverse.

Il controllo di audit descrive i seguenti criteri di successo WCAG: 2.4.2 Pagina con titolo; 3.1.1 Lingua della pagina; 3.1.2 Lingua delle parti.

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. La verifica del titolo e della lingua della pagina non genera suggerimenti di intelligenza artificiale.

## Se un valore contrassegnato ti sembra corretto

Il titolo della pagina e l&#39;elemento `<html>` provengono dalle proprietà o dai metadati della pagina e dal modello di pagina del sito, non dal contenuto della pagina. Se il valore è corretto nelle proprietà della pagina, controlla come il modello lo scrive nella pagina.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Qualità del titolo:** il controllo di audit verifica che la pagina abbia un titolo, non che sia descrittivo o univoco. L&#39;audit [Metatags](../seo/metatags.md) controlla la lunghezza del titolo.
* **Precisione lingua:** non viene rilevato un codice lingua valido che non corrisponde al contenuto, ad esempio `lang="en"` in una pagina scritta in francese.
* **Parti in un&#39;altra lingua:** vengono controllati solo gli attributi `lang` presenti. Non viene rilevato testo in un&#39;altra lingua senza attributo `lang`.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Lingua pagina e titolo** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Titolo pagina:** assegna alla pagina un titolo che ne descrive il contenuto, nelle proprietà della pagina.
   * **Lingua della pagina:** ha impostato la lingua della pagina in modo che l&#39;elemento `<html>` abbia un attributo `lang` valido, ad esempio `en` o `fr-CA`.
   * **Le parti in un&#39;altra lingua:** utilizzano un codice di lingua valido nell&#39;attributo `lang` dell&#39;elemento che le contiene.
   * **Lingue in conflitto:** rendere il nome degli attributi `lang` e `xml:lang` uguale o rimuovere `xml:lang`.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
