---
title: Verifica preliminare delle tabelle dei dati
description: Scopri l’audit delle tabelle dati in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '602'
ht-degree: 0%
---
# Verifica preliminare - Audit delle tabelle dei dati

Il controllo di controllo **Tabelle dati** controlla che le celle della tabella con il nome delle intestazioni con l&#39;attributo `headers` puntino alle celle di intestazione nella stessa tabella.

## Perché è importante

Quando un utente di utilità di lettura dello schermo si sposta all’interno di una tabella di dati, l’utilità di lettura dello schermo annuncia le intestazioni di ciascuna cella, in modo che l’utente sappia cosa significa ogni valore. Quando le intestazioni e le celle non vengono associate correttamente, tali annunci sono errati o mancanti e i dati della tabella diventano difficili da comprendere.

## Controlli dell’audit

L’audit segnala un’opportunità per il seguente problema:

* **Intestazioni che fanno riferimento a celle errate:** celle il cui attributo `headers` fa riferimento a ID che non sono celle di intestazione (`<th>`) nella stessa tabella.

L’audit riguarda i seguenti criteri di successo WCAG: 1.3.1 Informazioni e relazioni.

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo delle tabelle dati non genera suggerimenti di IA.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Celle di intestazione senza celle di dati:** le celle di intestazione che non descrivono celle di dati possono essere confermate solo da un utente e la verifica preliminare non le segnala.
* **Tabelle senza intestazioni:** le tabelle dati prive di celle di intestazione e le didascalie scritte come celle di tabella non sono selezionate.
* **Tabelle layout:** se una tabella viene utilizzata per il layout o per i dati non è selezionata.
* **Frame:** il contenuto all&#39;interno dei frame (`<iframe>`) non è selezionato.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Tabelle dati** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Le intestazioni che fanno riferimento alle celle errate:** fanno riferimento agli ID delle celle di intestazione nella stessa tabella per ogni attributo `headers` oppure utilizzano `scope` nelle celle di intestazione.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
