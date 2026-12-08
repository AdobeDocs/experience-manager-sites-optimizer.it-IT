---
title: Verifica preliminare dei supporti e dei movimenti
description: Scopri il controllo di Media e movimento in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '635'
ht-degree: 0%
---
# Verifica preliminare: controllo dei contenuti multimediali e del movimento

Il controllo di **Media and motion** identifica i contenuti che vengono spostati, lampeggiano o aggiornati da soli.

## Perché è importante

I contenuti in movimento e lampeggianti distraggono le persone con attenzione e disabilità cognitive e possono essere difficili da leggere. Una pagina che aggiorna o reindirizza su un timer può allontanare le persone prima che finiscano di leggere e può far perdere il posto agli utenti di utilità di lettura dello schermo.

## Controlli dell’audit

L’audit segnala un’opportunità per ciascuno dei seguenti problemi:

* **Testo lampeggiante e scorrevole:** `<blink>` e `<marquee>` elementi.
* **Aggiornamento a tempo:** un elemento `<meta http-equiv="refresh">` che ricarica la pagina o reindirizza a un&#39;altra pagina dopo un ritardo.

Il controllo di audit descrive i seguenti criteri di successo WCAG: 2.2.1 Regolazione tempi di esecuzione; 2.2.2 Pausa, Arresta, Nascondi.

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo Media e movimento non genera suggerimenti di IA.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Sottotitoli:** per verificare se i video contengono sottotitoli è necessario che un utente lo riveda e la verifica preliminare non ne genera il report. Nemmeno le descrizioni audio e le trascrizioni sono controllate.
* **La riproduzione automatica dell&#39;audio:** `<video>` e `<audio>` elementi che riproducono automaticamente il suono possono essere confermati solo da una persona e la verifica preliminare non li segnala al momento. Assicurati che le persone possano interrompere o disattivare l’audio riprodotto per più di 3 secondi.
* **Le animazioni e i caroselli:** le animazioni CSS, le immagini animate, i caroselli a avanzamento automatico e altri contenuti in movimento non sono selezionati. Assicurati che le persone possano metterle in pausa, fermarsi o nasconderle.
* **I frame:** lettori multimediali incorporati nei frame (`<iframe>`), ad esempio i video incorporati, non sono selezionati.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **File multimediali e movimento** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Testo lampeggiante e scorrevole:** sostituisci `<blink>` e `<marquee>` con contenuto statico o con movimento che gli utenti possono mettere in pausa.
   * **Aggiornamento a tempo:** rimuovere l&#39;aggiornamento ritardato. Reindirizza invece sul server o lascia che gli utenti scelgano quando continuare.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
