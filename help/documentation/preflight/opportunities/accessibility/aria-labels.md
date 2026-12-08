---
title: Verifica preliminare delle etichette ARIA
description: Scopri l’audit delle etichette ARIA in Verifica preliminare per AEM Sites Optimizer.
badgePreflightAccessibility: label="Verifica preliminare - Accessibilità" type="Caution" url="../accessibility.md" tooltip="Verifica preliminare - Accessibilità"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '999'
ht-degree: 0%
---
# Verifica preliminare: audit delle etichette ARIA

L&#39;audit **ARIA labels** identifica elementi che le tecnologie per l&#39;accessibilità non sono in grado di identificare o annunciare correttamente: controlli e collegamenti senza un nome accessibile, campi modulo senza etichetta, markup ARIA non valido ed elenchi non strutturati correttamente.

## Perché è importante

Gli assistenti vocali e altre tecnologie per l’accessibilità annunciano ogni elemento in base al suo nome, ruolo e stato. Un pulsante che mostra solo un’icona, un collegamento senza testo o un campo modulo senza etichetta viene annunciato semplicemente come &quot;pulsante&quot;, &quot;collegamento&quot; o &quot;modifica testo&quot;, in modo che gli utenti non possano sapere cosa fa. Un markup ARIA non valido può essere peggiore di nessuno: può annunciare il ruolo sbagliato o nascondere completamente il contenuto dalle tecnologie per l’accessibilità. I nomi e la struttura corretti consentono a tutti di comprendere e gestire la pagina.

## Controlli dell’audit

L’audit segnala un’opportunità per ciascuno dei seguenti tipi di problemi:

* **Nomi accessibili mancanti:** pulsanti, collegamenti, pulsanti immagine, elenchi di selezione, elementi `<summary>`, frame, elementi `<object>`, aree mappa immagine e widget ARIA quali schede, descrizioni comandi, interruttori, contatori e barre di avanzamento prive di tecnologie per l&#39;accessibilità dei nomi possono essere annunciati.
* **Campi modulo:** campi senza etichetta e `autocomplete` valori non validi.
* **Markup ARIA non valido:** ruoli inesistenti o obsoleti; attributi errati, con valori non validi, non consentiti per l&#39;elemento o il relativo ruolo o mancanti quando il ruolo li richiede; ruoli utilizzati senza i ruoli padre o figlio necessari.
* **Contenuto nascosto dalle tecnologie per l&#39;accessibilità:** `aria-hidden="true"` nel corpo della pagina ed elementi nascosti che possono ancora ricevere lo stato attivo sulla tastiera.
* **Struttura elenco e controllo:** elenchi (`<ul>`, `<ol>` e `<dl>`) che contengono elementi non consentiti, voci di elenco esterne a un elenco e controlli interattivi nidificati all&#39;interno di altri controlli interattivi.

L’audit riguarda i seguenti criteri di successo WCAG: 1.1.1 Contenuto non testuale; 1.3.1 Informazioni e relazioni; 1.3.5 Identificare lo scopo dell’input; 2.4.4 Scopo del collegamento (nel contesto); 4.1.2 Nome, ruolo, valore.

## Controllo della pagina

* Il controllo di audit controlla la pagina durante il rendering senza l’editor, in una finestra del browser di dimensioni desktop (1920 × 1080 pixel).
* Viene controllata l’intera pagina, incluso il contenuto del modello della pagina, ad esempio intestazione, navigazione e piè di pagina, e il contenuto aggiunto dagli script alla pagina, ad esempio un banner per cookie.
* Il contenuto all&#39;interno dei frame (`<iframe>`), ad esempio video, moduli e mappe incorporati, non è selezionato.

## Suggerimenti

Ogni opportunità include una **Descrizione** del problema, la **regola WCAG** correlata, collegata alla spiegazione W3C del criterio di successo e il relativo **livello WCAG**. Sotto di essi, un elenco come **Correggi uno dei seguenti** spiega cosa cambiare. Il controllo delle etichette ARIA non genera suggerimenti di IA.

## Se un elemento contrassegnato ti sembra corretto

Se un’opportunità non corrisponde a quanto previsto, in genere il motivo è uno dei seguenti:

* **L&#39;elemento fa parte del modello di pagina o di un componente condiviso.** Gli elementi nell’intestazione, nella navigazione e nel piè di pagina vengono controllati insieme al contenuto. La correzione del modello o del componente risolve il problema in ogni pagina che lo utilizza.
* **L&#39;elemento proviene da uno script di terze parti.** Vengono controllati anche i banner dei cookie e gli altri contenuti aggiunti dagli script alla pagina, a meno che non si trovino all’interno di un frame. Correggili nella configurazione dello strumento o contatta il relativo fornitore.
* **Il nome viene visualizzato visivamente ma non è disponibile per le tecnologie per l&#39;accessibilità.** Un&#39;icona, un font di icona o un testo in un&#39;immagine di sfondo CSS non assegnano un nome a un elemento. Aggiungi testo leggibile dalle tecnologie per l’accessibilità, ad esempio un’etichetta di accessibilità.

## Limitazioni note

* **Solo controlli automatici:** il controllo di audit rileva problemi che possono essere rilevati automaticamente. Una pagina senza opportunità non è necessariamente completamente accessibile, pertanto verifica la pagina manualmente, ad esempio con una tastiera e un assistente vocale.
* **Qualità nome:** il controllo di audit verifica che un elemento abbia un nome, non che il nome sia significativo. Il pulsante &quot;Fai clic qui&quot; non viene visualizzato. Rivedi i nomi manualmente.
* **Controlli da rivedere:** alcuni problemi possono essere confermati solo da una persona e la verifica preliminare non li segnala attualmente: campi modulo con più etichette, ID utilizzati da attributi ARIA ed etichette non univoci, frame con lo stesso titolo e attributi `aria-braille` senza un equivalente non braille.
* **Frame:** il contenuto all&#39;interno dei frame (`<iframe>`) non è selezionato.
* **L&#39;evidenziazione dell&#39;editor universale:** non è ancora supportata per questo controllo di audit. Utilizza il testo o il selettore CSS dell’elemento per individuarlo.

## Come risolvere

1. Nel dashboard dei risultati, espandi **Accessibilità** e seleziona **Etichette ARIA** per esaminarne le opportunità.
1. Rivedi la descrizione, la regola WCAG e l’elenco delle correzioni da apportare. Utilizza il navigatore istanze per esaminare ogni elemento interessato.
1. Individua l&#39;elemento con **Evidenzia a pagina** o con il testo o il selettore CSS mostrato nella sezione **Elemento**.
1. Aggiorna il contenuto della pagina, il componente o il modello responsabile del problema:
   * **Nome accessibile mancante:** aggiungere testo visibile o un nome accessibile, ad esempio l&#39;etichetta di accessibilità del componente `aria-label` o `aria-labelledby`. Il nome deve descrivere l&#39;azione del controllo o la posizione del collegamento.
   * **Campo modulo:** associa il campo a un `<label>` visibile e utilizza un valore `autocomplete` valido.
   * **ARIA non valida:** correggere o rimuovere il ruolo o l&#39;attributo. Gli elementi HTML nativi, ad esempio `<button>` e `<nav>`, spesso non richiedono alcun ARIA.
   * **Contenuto attivabile nascosto:** rimuovere `aria-hidden="true"` o rendere non attivabili gli elementi nascosti.
   * **Struttura:** consente di mantenere solo gli elementi dell&#39;elenco direttamente all&#39;interno degli elenchi, inserire elementi dell&#39;elenco all&#39;interno di un elenco e non nidificare controlli interattivi.
1. Esegui **Rianalizza** per controllare nuovamente la pagina dopo aver apportato modifiche.

Il funzionamento di **Evidenziazione a pagina** dipende dalla posizione in cui si esegue Verifica preliminare:

* **Edge Delivery Services:** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea.
* **Editor pagina AEM Sites e Adobe Managed Services (AMS):** quando la verifica preliminare è in grado di trovare l&#39;elemento nella pagina, scorre fino all&#39;elemento e lo delinea. L&#39;evidenziazione richiede la **modalità di modifica**.
* **L&#39;evidenziazione dell&#39;editor universale** non è ancora supportata per questo controllo di audit. Utilizza il selettore di testo o CSS nella sezione **Elemento** per trovare l&#39;elemento.

Per ulteriori informazioni, vedere [Evidenzia a pagina](../../audit-results.md#highlight-on-page).

Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
