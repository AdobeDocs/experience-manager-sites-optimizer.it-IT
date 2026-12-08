---
title: Verifica preliminare controllo contrasto colore
description: Scopri il controllo del contrasto dei colori in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Verifica preliminare: controllo del contrasto dei colori

Il controllo **Contrasto colore** identifica il testo che non presenta un contrasto sufficiente rispetto allo sfondo e collega all&#39;interno del testo che solo un colore simile distingue il testo circostante.

## Perché è importante

Il testo a basso contrasto è difficile da leggere per chi ha problemi di vista o di cecità dei colori, per i lettori più anziani e per chiunque legga in presenza di luce intensa o su uno schermo di bassa qualità. I collegamenti che differiscono dal testo circostante solo per colore non possono essere trovati da persone che non riescono a distinguere i colori. Un contrasto sufficiente e un segnale visivo oltre al colore rendono il contenuto leggibile per tutti.

## Controlli dell’audit

L’audit segnala un’opportunità per ciascuno dei seguenti problemi:

* **Contrasto del testo insufficiente:** testo con un rapporto di contrasto sullo sfondo inferiore a 4,5:1 o inferiore a 3:1 per il testo di grandi dimensioni (almeno 24 pixel o almeno 18,7 pixel in grassetto). L&#39;elenco degli elementi da correggere mostra il rapporto di contrasto misurato, i colori di primo piano e di sfondo, la dimensione e lo spessore del carattere e il rapporto previsto.
* **Collegamenti distinti solo dal colore:** collegamenti all&#39;interno di un paragrafo o di un altro blocco di testo senza sottolineatura o altro segnale visivo e il cui colore presenta un rapporto di contrasto inferiore a 3:1 rispetto al testo circostante.

Il controllo di audit copre i seguenti criteri di successo WCAG: 1.4.1 Utilizzo del colore; 1.4.3 Contrasto (minimo).

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.
* Il contrasto viene misurato in base ai colori utilizzati per il rendering della pagina, dai fogli di stile e dagli stili in linea.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo del contrasto dei colori non genera suggerimenti di intelligenza artificiale.

## Se un elemento contrassegnato ti sembra corretto

Se un’opportunità non corrisponde a quanto previsto, in genere il motivo è uno dei seguenti:

* **Il colore proviene dal tema o da un componente condiviso.** I colori del testo e dei collegamenti sono spesso impostati nei fogli di stile del sito, pertanto lo stesso problema viene visualizzato in ogni pagina che li utilizza. La correzione dello stile risolve il problema ovunque.
* **Il testo fa parte di un logo o è puramente decorativo.** Le linee guida WCAG non richiedono contrasto per i loghi e i testi decorativi, ma il controllo di audit non è in grado di distinguerli dagli altri testi. Se il testo è un logo o una decorazione, è possibile lasciarlo invariato.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Testo su immagini, sfumature o elementi sovrapposti:** quando il colore di sfondo non può essere determinato automaticamente, il risultato deve essere rivisto e Verifica preliminare non lo segnala. Verifica manualmente il contrasto di tale testo.
* **Il testo nelle immagini:** il testo che fa parte di un&#39;immagine non è selezionato.
* **Altri stati:** è selezionato solo l&#39;aspetto della pagina al caricamento. I colori al passaggio del mouse, allo stato attivo e in altri stati non lo sono.
* **Frame:** il contenuto all&#39;interno dei frame (`<iframe>`) non è selezionato.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Contrasto colore** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Contrasto del testo insufficiente:** scurisce il testo o ne schiarisce lo sfondo o il contrario, fino a quando il rapporto di contrasto non soddisfa il rapporto previsto. Quando il colore proviene dal tema, modificalo qui.
   * **Collegamenti distinti solo dal colore:** sottolineano i collegamenti all&#39;interno del testo o aggiungono un altro segnale visivo che non si basa sul colore.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
