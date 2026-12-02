---
title: Verifica preliminare testo alternativo audit
description: Scopri il controllo del testo Alt in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: a5675957ff4ff7d7097d4c301c991a529fb43010
workflow-type: tm+mt
source-wordcount: '1423'
ht-degree: 0%
---
# Verifica preliminare - Audit con testo alternativo

Il controllo di **Testo alternativo** identifica le immagini nella pagina il cui testo alternativo è mancante o richiede attenzione, in modo da poterle risolvere prima di pubblicarle.

## Perché è importante

Il testo alternativo fornisce un equivalente testuale del contenuto e dello scopo di un’immagine, consentendo agli utenti che si affidano agli assistenti vocali di comprendere il contenuto visivo e navigare nella pagina in modo efficace. Senza di esso, le immagini informative possono creare significative barriere di accessibilità. Il testo alternativo aiuta inoltre i motori di ricerca a comprendere e indicizzare le immagini, migliorando la reperibilità dei contenuti e le prestazioni di ricerca.

## Controlli dell’audit

Il controllo di audit esamina le immagini con un attributo `alt` mancante o vuoto. Valuta il ruolo e la rilevanza di ogni immagine all&#39;interno della pagina per determinare se è necessario un testo alternativo descrittivo o se è necessario contrassegnarla come decorativa, in conformità alle [linee guida per l&#39;accessibilità dei contenuti Web (WCAG)](https://www.w3.org/TR/WCAG21/).

* **Immagini informative:** le immagini che trasmettono informazioni richiedono testo alternativo che ne descriva il contenuto e lo scopo nel contesto. È stata segnalata un&#39;immagine informativa con un attributo `alt` mancante o vuoto.
* **Immagini decorative:** le immagini che non trasmettono informazioni devono avere un attributo `alt` vuoto (`alt=""`) in modo che gli assistenti vocali le ignorino. Non viene segnalata un&#39;immagine decorativa che contiene già `alt=""` o che è nascosta agli assistenti vocali. Con il suggerimento `alt=""` viene segnalata un&#39;immagine decorativa senza alcun attributo `alt`, altrimenti il nome file potrebbe essere annunciato dagli assistenti vocali. Alcune immagini decorative senza un attributo `alt` non vengono segnalate. Vedere [Limitazioni note](#known-limitations).
* **Immagini che sono l&#39;unico contenuto di un collegamento:** il testo alternativo dell&#39;immagine riporta il nome del collegamento, pertanto la verifica preliminare non suggerisce mai `alt=""`. Se un&#39;immagine di questo tipo non ha un attributo `alt` e appare decorativa, la verifica preliminare la segnala senza suggerimento e richiede di descrivere la posizione del collegamento, ad esempio &quot;Home&quot;.

Ogni opportunità mostra una **Descrizione** del problema, la **regola WCAG** correlata, [1.1.1 Contenuto non testuale](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) e il relativo **livello WCAG**, A. Nella sezione **Element: Image** viene visualizzata una miniatura dell&#39;immagine interessata. Utilizza il Navigatore istanze per rivedere le immagini che richiedono attenzione.

## Controllo delle immagini

Il controllo di audit legge la pagina che stai modificando e controlla ogni elemento `<img>`. Un&#39;immagine contiene **testo alternativo mancante** se non contiene l&#39;attributo `alt` e **testo alternativo vuoto** se l&#39;attributo `alt` non contiene alcun valore (`alt=""`).

Un attributo `alt` vuoto da solo non contrassegna un&#39;immagine come decorativa. Per determinare se un’immagine è decorativa, il controllo di audit considera i seguenti segnali:

* **Markup di accessibilità:** `aria-hidden="true"`, `role="presentation"` o `role="none"` sull&#39;immagine o su un elemento che la contiene.
* **Immagini di layout e tracciamento:** pixel e beacon di tracciamento, sezioni di mappa e icone piccole all&#39;interno della navigazione.
* **Ridondanza con il testo adiacente:** un&#39;intestazione, una didascalia, un&#39;etichetta o un testo di collegamento che trasmette già il significato dell&#39;immagine. Ad esempio, una piccola icona all’interno di un collegamento il cui testo già nomina la destinazione non aggiunge nulla per gli utenti di utilità di lettura dello schermo.
* **Funzione immagine:** se l&#39;immagine è necessaria per comprendere o utilizzare la pagina, ad esempio come unico contenuto di un collegamento.
* **Contenuto visivo e contesto della pagina:** quando disponibile, l&#39;analisi visiva basata su IA esamina l&#39;immagine e il relativo contenuto circostante per verificare se trasmette informazioni o fornisce solo uno stile visivo, ad esempio un distanziatore o un motivo di sfondo.

## Suggerimenti

Per ogni problema identificato, la verifica preliminare può suggerire un testo descrittivo alternativo per l’immagine. Utilizza modelli di visione basati sull’intelligenza artificiale per analizzare l’immagine e generare una descrizione che ne rifletta il contenuto e il ruolo all’interno della pagina, oppure, se disponibile, riutilizza la descrizione esistente della risorsa da AEM Assets. Quando disponibile, la sezione **Suggestion** mostra questo testo alternativo suggerito e include una motivazione che spiega il consiglio.

Per un&#39;immagine decorativa senza attributo `alt`, il suggerimento è `alt=""`, con una breve spiegazione.

I consigli sono intesi come concisi, pertinenti e in linea con le best practice in materia di accessibilità. Rivedi ogni suggerimento e modifica il testo in base alle esigenze prima di applicarlo nell’ambiente di authoring. Assicurati che il testo descriva accuratamente lo scopo dell’immagine nel contesto della pagina. Includere le parole chiave rilevanti solo quando si adattano in modo naturale ed evitare l&#39;inserimento di parole chiave.

### Avanzamento suggerimento

Il controllo **Testo alt** viene visualizzato nel dashboard dei risultati non appena la verifica preliminare trova le immagini, mentre i suggerimenti sono ancora in fase di generazione. Fino a quando non sono pronti, il controllo di audit mostra **Verifica in corso...**; aprirlo per seguire l&#39;avanzamento. Ogni opportunità mostra **Generazione del suggerimento in corso...** fino a quando il suggerimento non è pronto.

La verifica preliminare genera suggerimenti entro un limite di tempo per la pagina. Quando un suggerimento non è disponibile, la sezione **Suggestion** ne spiega il motivo, ad esempio:

* Impossibile generare il suggerimento in tempo.
* Impossibile scaricare o accedere all&#39;immagine.
* L&#39;immagine è troppo grande o il suo formato non è supportato.
* Non è stato trovato alcun suggerimento appropriato, ad esempio perché il testo generato non soddisfa i controlli di qualità.
* Impossibile generare suggerimenti per qualsiasi immagine nella pagina.

Se l’analisi giudica un’immagine decorativa mentre la visualizzi, l’opportunità viene aggiornata. Un&#39;immagine con testo alternativo vuoto non è più un&#39;opportunità, perché `alt=""` è già corretto. Un&#39;immagine senza attributo `alt` mostra il suggerimento di aggiungere `alt=""`.

## Limitazioni note

* **Elementi immagine:** sono selezionati solo `<img>` elementi. Le immagini di sfondo CSS, `<svg>` elementi in linea e non `<img>` elementi con `role="img"` non sono selezionati.
* **I formati e i percorsi delle immagini:** vengono controllati solo i file JPEG, PNG, GIF, WebP, BMP, TIFF e SVG e gli URL delle immagini senza estensione. Le immagini in altri formati, ad esempio AVIF, le immagini incorporate come URI di dati e le immagini fornite dalle librerie client di AEM (`/etc.clientlibs/` o `/etc/designs/`) non sono selezionate.
* **File SVG:** i file immagine SVG a cui fanno riferimento gli elementi `<img>` vengono analizzati come altre immagini. Un riferimento sprite di SVG che punta a un simbolo in un file più grande, ad esempio `icons.svg#cart`, viene segnalato senza suggerimento.
* **Le immagini nascoste:** le immagini nascoste da stili CSS in linea riconosciuti o da classi nascoste supportate, sull&#39;immagine o su un elemento che la contiene, vengono ignorate. Le immagini nascoste in altri modi, ad esempio da una regola del foglio di stile o dall&#39;attributo `hidden`, possono comunque essere segnalate.
* **Le immagini decorative senza testo alternativo:** piccole icone all&#39;interno della navigazione e alcune immagini di icone, logo e miniature riconosciute dal nome del file sono considerate decorative e non vengono segnalate, anche se non dispongono dell&#39;attributo `alt`, a meno che l&#39;immagine non sia l&#39;unico contenuto di un collegamento. Assicurarsi che queste immagini abbiano `alt=""`.
* **Collegamenti la cui unica immagine contiene testo alternativo vuoto:** quando un&#39;immagine che è l&#39;unico contenuto di un collegamento ha `alt=""` ed è considerata decorativa, non viene segnalata, anche se il collegamento non ha quindi un nome per gli utenti di utilità di lettura dello schermo. Verifica che tali collegamenti contengano testo alternativo che descriva la loro destinazione.
* **Immagini ripetute:** lo stesso URL immagine viene segnalato non più di una volta per pagina, anche quando viene visualizzato in più posizioni. Rivedi il testo alternativo a ogni occorrenza per assicurarti che sia adatto a tale contesto.
* **Testo alt esistente:** le immagini che contengono già testo alternativo non vuoto non vengono controllate per verificarne la qualità o la precisione. Neppure il testo alternativo che contiene solo spazi viene segnalato. Rivedi il testo manualmente per assicurarti che trasmetta il contenuto e lo scopo dell’immagine.
* **GIF:** l&#39;analisi dell&#39;animazione non è attualmente supportata. Fino a quando non è supportato, il controllo di audit tratta le immagini con estensione .gif come decorative e le esclude dai risultati, indipendentemente dal loro contenuto, a meno che GIF non abbia un attributo `alt` e sia l&#39;unico contenuto di un collegamento. Le linee guida WCAG 1.1.1 si applicano a tutti i contenuti non testuali, animati o meno. Rivedi le GIF manualmente e fornisci un testo descrittivo alternativo per coloro che trasmettono informazioni. Utilizza `alt=""` solo per GIF puramente decorative.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Testo alternativo** per esaminarne le opportunità.
1. Rivedi il problema ed eventuali testi alternativi suggeriti. Utilizza **Evidenzia a pagina** per individuare l&#39;immagine interessata. Se l&#39;evidenziazione non è disponibile, utilizzare la miniatura nella sezione **Element: Image** per identificarla.
1. Aggiorna il testo alternativo dell’immagine nell’ambiente di authoring:
   * Per un’immagine informativa, aggiungi una descrizione concisa che trasmetta il contenuto e lo scopo dell’immagine nel contesto della pagina.
   * Per un&#39;immagine decorativa, aggiungere un attributo `alt` vuoto (`alt=""`).
   * Per un’immagine che è l’unico contenuto di un collegamento, descrivi dove va il collegamento.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Nell&#39;Editor pagina di AEM Sites e in Adobe Managed Services, l&#39;evidenziazione richiede la **modalità di modifica**. Nell&#39;Editor universale, l&#39;immagine deve far parte di contenuto modificabile; se l&#39;immagine stessa non è modificabile direttamente, Verifica preliminare evidenzia invece il blocco modificabile più vicino. Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md). Per informazioni sull&#39;opportunità a livello di sito Web in Sites Optimizer e sul relativo flusso di lavoro di ottimizzazione, vedere [Opportunità di testo alternativo mancante](/help/documentation/opportunities/missing-alt-text.md).
