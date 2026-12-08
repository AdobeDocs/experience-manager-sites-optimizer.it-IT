---
title: Verifica preliminare dell'accesso alla tastiera
description: Scopri il controllo dell’accesso alla tastiera in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Verifica preliminare - Controllo dell’accesso alla tastiera

Il controllo di **Accesso alla tastiera** identifica le aree scorrevoli che gli utenti che utilizzano una tastiera non sono in grado di raggiungere o scorrere.

## Perché è importante

Molte persone navigano sul Web con una tastiera invece che con il mouse, compresi gli utenti con disabilità motorie, gli utenti che usano utilità per la lettura dello schermo e gli utenti che usano dispositivi di commutazione. Si spostano in una pagina con i tasti TAB e freccia, pertanto il contenuto che non può essere attivato dalla tastiera è contenuto che non possono utilizzare.

## Controlli dell’audit

L’audit segnala un’opportunità per il seguente problema:

* **Aree con scorrimento senza accesso da tastiera:** un&#39;area con una propria barra di scorrimento che non può ricevere lo stato attivo e non contiene elementi attivabili, pertanto gli utenti della tastiera non possono scorrerla.

Il controllo di audit soddisfa i seguenti criteri di successo WCAG: 2.1.1 Tastiera.

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo dell’accesso alla tastiera non genera suggerimenti di intelligenza artificiale.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Verifiche che necessitano di revisione:** alcuni problemi possono essere confermati solo da una persona e la verifica preliminare non li segnala attualmente: se la pagina offre un collegamento di salto, punti di riferimento o intestazioni per ignorare blocchi ripetuti e immagini che utilizzano una mappa immagine lato server (l&#39;attributo `ismap`), i cui collegamenti funzionano solo con il mouse.
* **Ordine di attivazione, stato attivo visibile e trap da tastiera:** questi non vengono controllati automaticamente. Per verificarli, sposta la pagina con il tasto TAB.
* **Frame:** il contenuto all&#39;interno dei frame (`<iframe>`) non è selezionato, pertanto non viene segnalato un frame con `tabindex="-1"` che mantiene il relativo contenuto attivabile fuori dall&#39;ordine di tabulazione.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accesso facilitato** e seleziona **Accesso da tastiera** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Area di scorrimento:** rendere l&#39;area di attivazione, ad esempio con `tabindex="0"` e un nome accessibile, oppure accertarsi che contenga contenuto di attivazione.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
