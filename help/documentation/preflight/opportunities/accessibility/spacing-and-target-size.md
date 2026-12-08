---
title: Verifica preliminare della spaziatura e delle dimensioni di destinazione
description: Scopri il controllo della spaziatura e delle dimensioni di destinazione in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '750'
ht-degree: 0%
---
# Verifica preliminare: controllo della spaziatura e delle dimensioni di destinazione

Il controllo di controllo **Spaziatura e dimensioni destinazione** verifica che gli utenti possano regolare la spaziatura del testo e ingrandire la pagina e che le destinazioni di contatto siano sufficientemente grandi o contengano spazio sufficiente intorno a esse.

## Perché è importante

Le persone con problemi di vista ingrandiscono o ingrandiscono il testo e le persone con dislessia spesso aumentano l’interlinea, la parola o la lettera per leggere più facilmente. Le persone con disabilità motorie, e chiunque utilizzi un touchscreen, hanno bisogno di controlli abbastanza grandi da poter essere attivati senza colpire un controllo vicino per errore.

## Controlli dell’audit

L’audit segnala un’opportunità per ciascuno dei seguenti problemi:

* **Spaziatura del testo bloccata dagli stili in linea:** `letter-spacing`, `word-spacing` o `line-height` impostata con `!important` nell&#39;attributo `style` di un elemento a un valore inferiore a quello indicato dalle linee WCAG per la spaziatura (la spaziatura delle lettere deve essere 0,12 volte superiore alla dimensione del carattere, la spaziatura delle parole 0,16 volte e l&#39;altezza delle righe 1,5 volte), impedendo agli utenti di aumentarla con il proprio foglio di stile. L&#39;altezza della riga è selezionata solo per il testo che occupa più righe.
* **Zoom disabilitato:** un elemento viewport `<meta>` con `user-scalable=no` o un elemento `maximum-scale` al di sotto di 2, che impedisce lo zoom.
* **Destinazioni touch di piccole dimensioni:** pulsanti, collegamenti e altri controlli di dimensioni inferiori a 24 x 24 pixel CSS che non dispongono di spazio sufficiente intorno a essi. Si applicano le eccezioni WCAG, ad esempio i collegamenti all’interno di una frase.

Il controllo di audit soddisfa i seguenti criteri di successo WCAG: 1.4.4 Ridimensionamento del testo; 1.4.12 Spaziatura testo; 2.5.8 Dimensione target (minima).

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.
* Le dimensioni di Target vengono misurate con le dimensioni della finestra del desktop di 1920 × 1080 pixel.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo della spaziatura e delle dimensioni di destinazione non genera suggerimenti di IA.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Solo dimensioni desktop:** i layout di dispositivi mobili e tablet non sono selezionati, pertanto i controlli più piccoli su schermi di piccole dimensioni non vengono segnalati.
* **Spaziatura nei fogli di stile:** la spaziatura bloccata con `!important` in un foglio di stile, anziché in un attributo `style` in linea, non viene segnalata.
* **Ridisposizione e ridimensionamento del testo:** non è selezionata la modalità di ridisposizione della pagina con livelli di zoom elevati o con testo ingrandito.
* **Frame:** il contenuto all&#39;interno dei frame (`<iframe>`) non è selezionato.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Spaziatura e dimensione di destinazione** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Spaziatura testo:** rimuovere `!important` dagli stili `letter-spacing`, `word-spacing` e `line-height` in linea o impostarli almeno sui valori WCAG.
   * **Zoom:** rimuovere `user-scalable=no` ed eventuali `maximum-scale` di seguito 2 dall&#39;elemento viewport `<meta>`.
   * **Destinazioni touch di piccole dimensioni:** rendere il controllo di almeno 24 x 24 pixel CSS o aggiungere spazio intorno ad esso in modo che la destinazione non si sovrapponga a quella vicina.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
