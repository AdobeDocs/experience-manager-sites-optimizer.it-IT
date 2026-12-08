---
title: Verifica ricerca termine verifica preliminare
description: Scopri in che modo il controllo di ricerca dei termini in Verifica preliminare trova parole e frasi configurate e consiglia sostituzioni prima di pubblicarle.
badgePreflightSEO: label="Verifica preliminare - SEO" type="Caution" url="../seo.md" tooltip="Verifica preliminare - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '692'
ht-degree: 1%
---
# Verifica preliminare - Audit di ricerca del termine

Il controllo di controllo **Term search** individua parole e frasi configurate per la revisione dall&#39;organizzazione o dal sito prima della pubblicazione. È possibile, ad esempio, contrassegnare il testo segnaposto come `TBD`, un nome di prodotto obsoleto o una terminologia che l&#39;organizzazione desidera sostituire. Ogni termine può avere una sostituzione consigliata facoltativa.

## Perché è importante

Nomi obsoleti, copie non completate e terminologia incoerente possono raggiungere i lettori oltre la pagina visibile. Possono inoltre essere visualizzati nei risultati di ricerca, nelle anteprime di condivisione social, nelle descrizioni delle immagini e nelle etichette di accessibilità. La ricerca dei termini consente di trovare queste occorrenze mentre si sta ancora modificando la pagina.

## Prima di iniziare

Gestisci i termini di ricerca e le eventuali sostituzioni consigliate nella pagina **Impostazioni verifica preliminare** in AEM Sites Optimizer. Consultare [Impostazioni di verifica preliminare](../../audit-settings.md#term-search-search-terms) per istruzioni di configurazione, limiti, autorizzazioni e modalità di combinazione dei termini del sito e dell&#39;organizzazione.

Nessun termine di ricerca incorporato. Quando il controllo di audit è abilitato ma né l’organizzazione né il sito dispongono di termini configurati, la verifica preliminare mostra il passaggio. Questo risultato significa che non c’è stato nulla da cercare, non che la pagina sia stata confrontata con un elenco predefinito.

## Controlli dell’audit

Il controllo di audit esegue una ricerca nel HTML di authoring della pagina corrente. Controlla:

* Testo della pagina, inclusi intestazioni, paragrafi, collegamenti, elenchi e celle di tabella.
* Attributi di testo rivolti all’utente, come testo alternativo per immagini, etichette e descrizioni di accessibilità, segnaposto per campi modulo e descrizioni.
* Titolo della pagina.
* Metadati di testo, come la metadescrizione e i titoli per condivisione social, le descrizioni e il testo alt dell’immagine.

I contenuti nascosti o contrassegnati come nascosti dalle tecnologie per l’accessibilità vengono comunque controllati, perché potrebbero essere rivelati in un secondo momento, ad esempio in un menu o in una finestra di dialogo. Gli script, gli stili, il contenuto del modello e i campi di input nascosti non vengono controllati.

## Corrispondenza del testo

Il testo di ricerca viene considerato come testo letterale e non come espressione regolare o pattern di caratteri jolly.

* **Maiuscole/minuscole:** la corrispondenza ignora le differenze maiuscole e minuscole. Ad esempio, `TBD` corrisponde anche a `tbd`.
* **Parole intere:** per le lingue che utilizzano spazi tra le parole, un termine non corrisponde all&#39;interno di una parola più lunga. `Ford`, ad esempio, non corrisponde a `Afford` o `Stanford`.
* **Frasi:** le parole in una frase configurata possono essere separate da spazi, interruzioni di riga o elementi di HTML oppure non dispongono di spazi tra di esse. Ad esempio, `Old Product` corrisponde anche a `OldProduct`.
* **Lingue senza spazi di parola:** i termini in script come cinese e giapponese possono corrispondere all&#39;interno di testo in esecuzione senza spazi intorno al termine.

Il controllo di audit riporta le posizioni corrispondenti, anziché un conteggio di ogni ripetizione all’interno dello stesso testo. Un termine può avere diverse istanze sulla pagina e un elemento può contenere più di un termine configurato.

## Come risolvere

1. [Esegui verifica preliminare](../../audits.md) sulla pagina che si sta modificando.
1. Espandi **SEO** nel dashboard dei risultati, quindi seleziona **Ricerca termine** quando segnala le opportunità.
1. Utilizza **Istanza precedente** e **Istanza successiva** per rivedere i percorsi corrispondenti.
1. Controlla **Dettagli** per il termine configurato trovato. **Consiglio** mostra la sostituzione configurata o richiede di rivedere il testo quando non è stata fornita alcuna sostituzione. La sezione **Elemento** mostra il testo o il selettore interessato.
1. Select **Evidenzia a pagina** dove disponibile per individuare l&#39;elemento interessato.
1. Modifica il contenuto nell’ambiente di authoring. Rivedi il consiglio nel contesto prima di sostituire o rimuovere il testo, in particolare nelle descrizioni delle immagini, nelle etichette di accessibilità e nei metadati.
1. Select **Rianalizza** per controllare la pagina aggiornata.

La ricerca dei termini fornisce solo consigli. Non sostituisce automaticamente il testo né applica una riscrittura generata dall’intelligenza artificiale. Per ulteriori informazioni sulla navigazione nei risultati, vedere [Risultati di controllo in Verifica preliminare](../../audit-results.md).

## Limitazioni note

* **Solo termini configurati:** un risultato passato non esclude altro testo segnaposto o una terminologia inappropriata non presente nell&#39;elenco configurato.
* **Evidenzia nella pagina:** i titoli di pagina, i metadati e il contenuto nascosto potrebbero non avere un elemento visibile da evidenziare. Utilizza **Dettagli** e la sezione **Elemento** per individuare e modificare il contenuto.
* **Set di risultati di grandi dimensioni:** il controllo di audit elenca fino a 10.000 posizioni corrispondenti in tutti i termini di una pagina. Se i risultati sono limitati, **Dettagli** indica quanti risultati sono elencati per il termine interessato. Aggiorna il contenuto corrispondente ed esegui di nuovo il controllo di audit per visualizzare i risultati rimanenti.
