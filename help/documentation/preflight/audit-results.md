---
title: Risultati dell’audit della verifica preliminare
description: Scopri come interpretare i risultati dell’audit della verifica preliminare, il contatore dei risultati e le categorie di audit, e come passare alle opportunità nell’anteprima.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: baa8fd421a1e8c13fe6a3ee1f3c825cc330d8aae
workflow-type: tm+mt
source-wordcount: '1849'
ht-degree: 1%
---

# Risultati dell’audit della verifica preliminare

Al termine dei controlli, Verifica preliminare visualizza i risultati nel dashboard dei risultati. Il dashboard mostra un misuratore dei risultati complessivi e le opportunità trovate, raggruppate per categoria di audit. All’interno di ciascuna categoria, i singoli audit identificano elementi specifici da esaminare o correggere.

## Barra degli strumenti

La barra degli strumenti nella parte superiore del dashboard dei risultati fornisce le azioni per l’esecuzione corrente:

* **Rianalizza** - Avvia una nuova esecuzione di controllo nella pagina corrente. La funzione Rianalizza elimina sempre i risultati visualizzati ed esegue di nuovo ogni controllo di audit, quindi utilizzala ogni volta che desideri ottenere nuovi risultati, ad esempio dopo aver modificato la pagina. Select **Rianalizza** nella barra degli strumenti.
* **Esporta** - Scarica l&#39;esecuzione corrente come file **CSV** (compatibile con fogli di calcolo) o **PDF** (formato documento). A seconda dell&#39;ambiente, seleziona **Esporta** dalla barra degli strumenti o da **Altre azioni** (**...**) menu.
* **Opzioni** - Utilizzare **Mostra collegamenti di spostamento al sito** per includere i collegamenti di spostamento al sito (attualmente solo collegamenti interni). Select **Opzioni** (icona dei cursori) oppure apri **Altre azioni** (**...**) e seleziona **Opzioni**. Le opzioni sono disponibili prima o dopo il completamento di un’esecuzione, ma non durante l’esecuzione dei controlli di audit. Vedi [Includi collegamenti di navigazione del sito](./opportunities/seo/internal-links.md#include-site-navigation-links).
* **Impostazioni** - Apri le [impostazioni di verifica preliminare](./audit-settings.md) del sito, ad esempio i collegamenti da ignorare, in AEM Sites Optimizer in una nuova scheda del browser. A differenza di **Opzioni**, queste impostazioni si applicano a tutti coloro che eseguono Verifica preliminare sul sito. Select **Settings** (icona ingranaggio) o apri **Altre azioni** (**...**) e selezionare **Impostazioni**.
* **Guida** - Apri la documentazione della verifica preliminare in una nuova scheda del browser. **Guida** di Select (icona del punto interrogativo) oppure apri **Altre azioni** (**...**) e selezionare **Guida**. Durante l’esecuzione dei controlli è disponibile anche la guida.

![Il menu Altre azioni nell&#39;intestazione Verifica preliminare, con Esporta, Opzioni, Impostazioni e Guida](./assets/audit-results/more-actions-menu.png){align="center"}

Se modifichi un&#39;impostazione dopo un&#39;esecuzione, un punto su **Rianalizza** e l&#39;etichetta **Rianalizza per applicare nuove impostazioni** indicano che i risultati visualizzati hanno utilizzato un&#39;impostazione diversa. Select **Rianalizza** per applicare l&#39;impostazione salvata a una nuova esecuzione.

Quando esegui l’esportazione, puoi anche scegliere cosa includere:

* **Includi tabella metadati** - Aggiungere una tabella di dettagli di esecuzione, ad esempio l&#39;host, il percorso del contenuto e i dettagli di generazione.
* **Includi gli audit superati** - Includi gli audit superati senza opportunità, non solo le opportunità trovate.

Gli audit che non hanno potuto essere completati sono sempre inclusi, qualunque sia la tua scelta. Per ulteriori informazioni, vedere [Audit non completati](#audits-that-could-not-be-completed).

>[!NOTE]
>
>Le esportazioni CSV e PDF utilizzano la lingua dell’interfaccia. Il testo della pagina, ad esempio il testo dell’elemento e gli URL, non viene tradotto. Alcuni dettagli dell’audit sono disponibili solo in inglese.

## Misuratore dei risultati

Nella parte superiore del dashboard, il contatore dei risultati riflette i risultati complessivi dell’audit. Mostra la percentuale di controlli di audit completati senza opportunità, etichettati **% superati**, insieme al numero totale di opportunità trovate in tutti i controlli di audit. Ad esempio, **85% ha superato** significa che l&#39;85% dei controlli di audit completati non ha trovato opportunità. Questa percentuale descrive i risultati del controllo di audit, non l’avanzamento durante l’esecuzione.

![Il contatore dei risultati e le categorie di controllo nel dashboard Verifica preliminare](./assets/overview/hero.png){align="center"}

Quando visualizzi un&#39;esecuzione ricaricata da una sessione precedente, l&#39;intestazione mostra quanto tempo è trascorso dall&#39;esecuzione, ad esempio *ieri*. Per ulteriori informazioni, vedere [Continuare una sessione precedente](./audits.md#continue-a-previous-session).

Mentre i controlli di audit sono ancora in esecuzione, il dashboard mostra **Analisi della pagina** con uno stato breve al di sotto. Prima dell’arrivo delle categorie di controllo denominate, viene visualizzata inizialmente una barra di avanzamento. Successivamente, un indicatore di elaborazione viene visualizzato solo accanto a ogni controllo ancora in esecuzione, non nella relativa categoria. Al termine di tutti gli audit, il contatore mostra la percentuale finale passata e il conteggio delle opportunità.

## Categorie di audit

Verifica preliminare raggruppa i controlli di audit correlati in categorie, ad esempio **SEO** e **Accessibilità**. Ogni categoria viene visualizzata come una scheda che mostra il numero di opportunità trovate o indica che tutti i controlli di audit sono stati superati senza opportunità.

Espandi una categoria per visualizzare i singoli controlli di audit. Ogni audit mostra se ha superato o trovato le opportunità, una breve descrizione e un conteggio delle opportunità trovate. Select: un controllo di audit ha rilevato opportunità per aprire la pagina dei dettagli.

Una categoria può mostrare i risultati mentre alcuni dei suoi controlli di audit sono ancora in esecuzione. Il relativo stato indica, ad esempio, **3/3 controlli di audit sono stati superati finora**. Questo conteggio include solo i controlli di audit che hanno restituito risultati, quindi può cambiare all’arrivo di più risultati. Espandi la categoria per vedere quali controlli di audit sono ancora in esecuzione. Una categoria senza opportunità mostra il relativo segno di spunta solo al termine del lavoro in sospeso.

### Audit che non è stato possibile completare

A volte non è possibile completare un controllo di audit per una pagina, ad esempio perché il controllo non è riuscito a valutare la pagina o ha riscontrato un errore. La verifica preliminare non mostra un controllo di audit passato. Invece:

* La riga del controllo di audit mostra un’icona neutra e il motivo per cui non è stato possibile completare il controllo di audit, al posto della descrizione usuale. Quando il motivo lo suggerisce, esegui nuovamente Verifica preliminare per riprovare.
* Il controllo di audit conta come non passato nel **% passato** e nel numero di controlli di categoria superato.
* La categoria non mostra il segno di spunta tutto chiaro.
* Il report esportato elenca sempre il controllo di audit e il relativo motivo, anche quando **Includi controlli di audit passati** non è selezionato. Il riassunto del rapporto non dice mai che tutti gli assegni sono passati.

Per l&#39;elenco completo delle categorie di controllo e dei controlli di audit in ognuna, vedere [Categorie di controllo verifica preliminare](./overview.md#preflight-audit-categories).

## Dettagli dell’opportunità

La pagina dei dettagli mostra le opportunità trovate dal controllo di audit selezionato. Quando lo stesso problema si verifica in più posizioni, ogni occorrenza viene definita istanza. Utilizza il Navigator (**Istanza precedente** e **Istanza successiva**) per esaminarle; mostra la tua posizione, ad esempio *1 di 5 istanze trovate*. Per tornare al dashboard dei risultati, seleziona la freccia indietro accanto al titolo del controllo di audit; il dashboard viene riaperto con la categoria del controllo di audit espansa.

Nelle pagine di dettaglio **Collegamenti interni** e **Collegamenti esterni**, un&#39;icona a forma di ingranaggio alla fine del titolo del controllo di audit apre le [impostazioni](./audit-settings.md) del controllo di audit in AEM Sites Optimizer, in una nuova scheda del browser. La descrizione comando indica il nome del controllo di audit, ad esempio **Impostazioni collegamenti interni**.

Per i controlli che identificano un URL specifico nella pagina, la sezione **Element** viene visualizzata nella parte superiore della scheda per introdurre l&#39;elemento e il resto dell&#39;opportunità viene visualizzato sotto di essa nella sezione corrispondente.

Se più di un&#39;opportunità influisce sullo stesso elemento, ad esempio diversi problemi con lo stesso collegamento, la verifica preliminare le mostra su una scheda, ciascuna nella propria sezione con il relativo numero di istanza, ad esempio **Istanza 3**. Il navigatore visualizza quindi un intervallo invece di una singola posizione, ad esempio *3-5 di 12 istanze trovate*.

![Pagina dei dettagli per il controllo dei collegamenti interni, che mostra l&#39;icona a forma di ingranaggio delle impostazioni dei collegamenti interni, il filtro dell&#39;istanza, un&#39;opportunità e la sezione URL corrente](./assets/audit-results/audit-detail.png){align="center"}

Ogni opportunità include:

* Dettagli sull’opportunità, ad esempio una descrizione del problema, un consiglio e, per l’accessibilità, la regola WCAG correlata e il livello di conformità.
* Sezione **Element** che identifica l&#39;elemento interessato. Il titolo mostra ciò che viene visualizzato:
  * **Elemento: testo**: il testo dell&#39;elemento o l&#39;indirizzo a cui è collegato.
  * **Elemento: immagine** - miniatura dell&#39;immagine, ad esempio in **Testo alternativo** e altre opportunità di **Accessibilità**.
  * **Elemento: Selettore** - Selettore CSS dell&#39;elemento, quando non è disponibile testo o immagine.

  Per copiare, passa il cursore del mouse sulla sezione o attivala. **Elemento: il testo** mostra **altre azioni** (**...**) menu con **Copia testo** e **Copia selettore**. **Elemento: Immagine** e **Elemento: Selettore** mostrano un&#39;icona di copia che copia il selettore CSS. Quando la copia viene eseguita correttamente, viene visualizzato un messaggio di conferma.
* Per **Collegamenti interni** e **Canonical** opportunità, una sezione **URL corrente** che mostra l&#39;URL interessato. Select **Copia URL** per copiarlo o **Apri in una nuova scheda** per aprirlo.
* Una sezione **Suggestion** con una correzione consigliata. Quando il suggerimento è generato dall’intelligenza artificiale, viene contrassegnato come suggerimento generato dall’intelligenza artificiale e può includere una breve motivazione che spiega la correzione suggerita.

### Filtra istanze

Alcuni controlli di audit forniscono un filtro che focalizza la pagina dei dettagli sulle istanze da rivedere. Quando un controllo di audit ne fornisce uno, accanto all&#39;intestazione **Istanze** viene visualizzata un&#39;icona di filtro. Select l’icona, quindi scegli un’opzione. La pagina per ogni controllo di audit descrive le opzioni filtro.

Quando selezioni un’opzione diversa da quella predefinita, il suo nome viene visualizzato accanto all’icona del filtro e il navigatore scorre solo le istanze corrispondenti. Se nessuna corrispondenza corrisponde, la verifica preliminare mostra **Nessuna istanza corrispondente a questo filtro.** Quando una scheda mostra più di un’opportunità per lo stesso elemento, il filtro può nasconderne alcune.

Il filtro non modifica i conteggi delle opportunità nel dashboard dei risultati o nel rapporto esportato.

## Evidenzia sulla pagina

Al termine dei controlli di audit, puoi individuare e comprendere rapidamente un’opportunità evidenziandola direttamente sulla pagina.

La verifica preliminare evidenzia l’elemento interessato nel contesto, collegando il risultato nel pannello alla sua posizione nel contenuto. Nell&#39;editor universale, Verifica preliminare utilizza il profilo di selezione dell&#39;editor. In altri ambienti di authoring, l’evidenziazione utilizza anelli di struttura a contrasto per rimanere visibile sullo sfondo della pagina.

1. Aprire il pannello Verifica preliminare nel contesto della pagina da controllare e selezionare **Analizza pagina** per eseguire i controlli di audit.
1. Select un controllo di audit dal dashboard dei risultati, quindi seleziona un’opportunità da rivedere.
1. Select **Evidenzia a pagina**. L’anteprima scorre automaticamente fino all’area rilevante ed evidenzia l’elemento corrispondente, in modo da poter identificare e ottimizzare facilmente l’opportunità nel contesto. Select **Evidenzia a pagina** di nuovo per rimuovere l&#39;evidenziazione senza uscire dall&#39;opportunità.

L’evidenziazione non è possibile per ogni opportunità: ad esempio, quando un’opportunità non è associata a un elemento specifico, l’elemento è nascosto o non è più presente nella pagina. In questi casi il pulsante **Evidenzia a pagina** è inattivo. Passare il puntatore del mouse su di esso per vedere il motivo.

Nell&#39;editor universale l&#39;evidenziazione è supportata per le opportunità **SEO** e **Alt text** nella categoria **Accessibilità**. Altre opportunità di **Accesso facilitato** non sono ancora supportate. In questi casi, il pulsante **Evidenzia a pagina** è inattivo. Passare il puntatore del mouse su di esso per vedere il motivo.

Nell’editor universale, la verifica preliminare può evidenziare solo il contenuto modificabile. Se l&#39;elemento interessato non fa parte del contenuto modificabile, il pulsante **Evidenzia nella pagina** è inattivo. Passare il puntatore del mouse su di esso per vedere il motivo. Se l’elemento stesso non è modificabile direttamente ma il blocco modificabile più vicino è, la verifica preliminare evidenzia tale blocco e aggiunge una nota che ne spiega il motivo.

Nell&#39;Editor pagina di AEM Sites e in Adobe Managed Services (AMS), l&#39;evidenziazione richiede anche la **modalità di modifica**. In modalità **Anteprima**, la verifica preliminare mostra un avviso di **Evidenziazione di problemi non disponibile**; passa alla modalità **Modifica** per evidenziare gli elementi nella pagina.

## ID processo

Ogni esecuzione di verifica preliminare ha un ID di processo univoco, visualizzato nella parte inferiore del pannello. Questa funzione è utile soprattutto quando un amministratore risolve un problema relativo a un’esecuzione specifica. Passa il puntatore del mouse sull’ID e seleziona l’icona Copia a destra; l’ID viene copiato negli Appunti e viene visualizzato un messaggio di conferma. Includi questo ID quando segnali un problema.

Quando si utilizza Verifica preliminare all&#39;esterno di Universal Editor, ad esempio tramite Sidekick o un bookmarklet, il piè di pagina del pannello mostra anche il nome dell&#39;organizzazione sopra l&#39;ID del processo. Nell’editor universale, l’organizzazione viene invece visualizzata nell’intestazione di AEM.
