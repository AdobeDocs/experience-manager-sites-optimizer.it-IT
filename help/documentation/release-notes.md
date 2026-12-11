---
title: Note sulla versione
description: Scopri le nuove funzioni, i miglioramenti e le correzioni di bug più recenti in Adobe Experience Manager Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 82dab18ce2ef5c3886ef134ad93f639a9c99c9ae
workflow-type: tm+mt
source-wordcount: '6715'
ht-degree: 1%
---

# Note sulla versione

In questa pagina sono documentati gli ultimi aggiornamenti, le nuove funzioni e i miglioramenti introdotti in Adobe Experience Manager Sites Optimizer.

Le funzionalità contrassegnate **(Accesso anticipato)** sono disponibili su richiesta. Contattare il team del proprio account o il Customer Success Engineer per abilitarle per la propria organizzazione.

## 7-9 dicembre 2026 {#december-7-9-2026}

### Miglioramenti

- **Classificazione dei problemi di accessibilità**: identifica i risultati relativi alle best practice e i problemi che richiedono una revisione manuale quando tali risultati sono disponibili, con etichette coerenti nei dettagli dei problemi, nei report e nelle esportazioni.
- **Dettagli convalida etichetta ARIA** — Prima della distribuzione, verifica quando le etichette proposte sono state controllate sul sito senza modificarle, anziché in una copia.
- **Copertura del traffico dell&#39;agente personale (accesso anticipato)** — Esaminare il traffico dell&#39;agente Claude quando disponibile e vedere quando ha avuto inizio il conteggio, senza considerare i giorni non misurati precedenti come traffico zero.
- **Personal Agent Protocol Traffic Accounting (Early Access)**. I totali del traffico, i tassi di successo e i dettagli del grafico includono ora i controlli dei file di protocollo degli agenti quando vengono conteggiate tali richieste, con le spiegazioni quando contribuiscono solo alcuni controlli degli agenti.

### Correzioni di bug

- Sono state ripristinate le azioni **Visualizza** per Criteri sulla sicurezza dei contenuti, autorizzazioni per il sito Web, vulnerabilità del sito Web e problemi di scripting tra siti.
- I risultati delle autorizzazioni dei rapporti Approfondimenti ora mostrano gli utenti interessati, i percorsi e le autorizzazioni consigliate, mentre le politiche sulla sicurezza dei contenuti e i risultati di Core Web Vitals mostrano consigli più chiari.
- I progetti che contengono solo siti ai quali non è più possibile accedere sono nascosti prima che venga aperto il selettore dei progetti o che venga selezionata un&#39;impostazione predefinita.
- Un errore temporaneo di connessione o server non rimuove più un elemento di navigazione disponibile in Ottimizzazione agenti personali per il resto della sessione.
- La preparazione dell’agente personale mantiene i controlli quando un sito non può essere raggiunto e distingue i problemi di connessione o certificato dai timeout e dalle richieste bloccate.
- Personal Agent Readiness non visualizza più date di test successivo non confermate o promette una pianificazione di test settimanale.
- L’ottimizzazione agente personale mantiene il traffico nascosto quando non è disponibile alcuna attività supportata e mostra le relative schede senza modificare la selezione dopo il caricamento. Le visualizzazioni delle attività, i filtri e i dettagli di distribuzione non causano più salti di pagina o vuoti di grandi dimensioni.
- Le intestazioni dei controlli del sito agenti personali e i conteggi degli assegni bloccati ora rimangono leggibili a larghezze ridotte.
- Il traffico degli agenti personali ora mantiene l’intero periodo di registro disponibile quando una sorgente campionata non aggiunge agenti misurati, invece di abbreviare inutilmente la finestra di reporting.

## 30 novembre - 6 dicembre 2026 {#november-30-december-6-2026}

### Nuove funzioni

- **Anteprima report approfondimenti Sites Optimizer (accesso anticipato)** — Gli utenti di prova possono aprire un report dalla Home per esaminare ulteriori opportunità di ottimizzazione, classificate in base al valore annuale previsto, con indicatori di priorità chiari e riepiloghi di valore compatti.
- **Aggiornamento contenuto**: confronta il contenuto originale con gli aggiornamenti suggeriti, modifica il testo sostitutivo e distribuisci gli aggiornamenti idonei dopo una verifica dell&#39;accesso alla modifica. Rivedi i suggerimenti ignorati e gli aggiornamenti distribuiti nelle schede dedicate.
- **Tracciamento dell&#39;avanzamento dei problemi (accesso anticipato)** — Monitora i problemi rimanenti e risolti con l&#39;avanzamento generale e i raggruppamenti per categorie. I totali rimangono stabili quando si cambia tipo di opportunità.
- **Presentazione della distribuzione di collegamenti interrotti (accesso anticipato)**: seguire una procedura dettagliata interattiva per selezionare le correzioni, esaminare la posizione in cui la distribuzione scrive le modifiche e trovare le correzioni distribuite.

### Miglioramenti

- **Accesso al profilo del sito**: il profilo del sito e la relativa architettura, il rendering lato client, l&#39;inserimento di contenuti e le visualizzazioni di risoluzione delle immagini sono ora disponibili per i siti AEM as a Cloud Service e Edge Delivery Services, con riserva delle autorizzazioni di accesso.
- **Revisione della distribuzione Alt Text**: controlla le modifiche al contenuto specifiche pianificate per ogni correzione di testo alt selezionata prima della distribuzione, inclusi i campi interessati, le risorse e le modifiche di ereditarietà, se disponibili.
- **ARIA Label Fix Organization (Early Access)** — Concentrati sulle etichette pronte per la correzione, individua i problemi che richiedono uno sviluppatore ed espandi le righe compatte per rivedere le correzioni di codice già confermate in tempo reale.
- **Distribuzione di Call-to-action in AEM Multi-Site Manager (accesso anticipato)**: quando si distribuisce una correzione per un call to action mancante sopra la piega, scegliere la pagina di origine o la copia locale e rivedere le conseguenze dell&#39;ereditarietà e le autorizzazioni di destinazione.
- **Disponibilità impostazioni verifica preliminare** - Nelle impostazioni ora vengono visualizzati solo i controlli di verifica preliminare abilitati per il sito selezionato. È quindi possibile concentrarsi sui controlli che verranno eseguiti.
- **Richieste di accesso completo agenti personali** — Gli utenti di prova possono richiedere l&#39;accesso completo all&#39;ottimizzazione agenti personali anche dopo aver contattato le vendite per un&#39;altra funzionalità e vedere chi ha richiesto l&#39;accesso e quando.
- **Revisione correzioni agenti personali (accesso anticipato)** — Aprire l&#39;opportunità pertinente da un risultato di preparazione e verificare se i suggerimenti si applicano alle relative pagine, altre pagine o correzioni in attesa di un nuovo test.
- **Guida per il monitoraggio e la risoluzione dei problemi degli agenti personali (accesso anticipato)**: ottieni indicazioni specifiche per le barriere relative al consenso dei cookie e per i contenuti che gli agenti non possono leggere senza JavaScript.
- **Diagnostica protocollo agente personale (accesso anticipato)** - Identificare l&#39;indirizzo del file di protocollo non riuscito e la posizione in cui la richiesta è stata inviata da un reindirizzamento.
- **Verifiche di preparazione bloccate (accesso anticipato)** — Verifiche distinte rifiutate dal sito rispetto a verifiche non eseguite, con dettagli utili per risolvere il problema di accesso.

### Correzioni di bug

- Personal Agent Traffic ora mantiene le misurazioni dai giorni di registro completi quando gli altri giorni sono incompleti, identifica i giorni esclusi e rende accessibili gli avvisi sui dati con un clic, un tocco o una tastiera.
- Personal Agent Traffic (Traffico agente personale) non segnala più una tendenza verso l’alto o verso il basso guidata da un singolo giorno insolitamente occupato e spiega quando sono disponibili troppe poche visite per mostrare il percorso di un’attività.
- Le correzioni idonee ai collegamenti interrotti non vengono più bloccate in modo errato dalla distribuzione in Dispatcher.
- Le pagine dei siti di un progetto non scompaiono più dietro una schermata di caricamento quando l’elenco dei progetti viene aggiornato.
- Le modifiche di aggiornamento del contenuto ora vengono riaperte con il testo salvato corrente, evitano i falsi avvisi di conflitto e ripristinano correttamente la riscrittura AI quando si ripristina una modifica.
- La documentazione del Centro assistenza e i collegamenti alle note sulla versione ora si aprono nella lingua selezionata quando è supportata da Experience League.
- Le etichette di stato dell’ambito di controllo ora vanno a capo invece di essere tagliate.

## 23-29 novembre 2026 {#november-23-29-2026}

### Nuove funzioni

- **Controllo gratuito agente personale** - Gli utenti di prova possono esaminare i controlli del sito selezionati e il risultato dell&#39;attività di un agente personale, con indicatori chiari di ciò che l&#39;accesso completo sblocca. L’avanzamento e i risultati vengono aggiornati automaticamente durante l’esecuzione del controllo.

### Miglioramenti

- **Esplorazione report di accessibilità (accesso anticipato)** — Esplora tutte le pagine sottoposte a audit, esamina i risultati a livello di elemento, esporta i dettagli del problema e rivedi le spiegazioni delle modifiche nei report di accessibilità aggiornati. Le linee guida per i grafici di tendenza distinguono le modifiche nelle pagine sottoposte a audit dalle modifiche nei problemi relativi a pagine comparabili.
- **Modifica attività agente personale (accesso anticipato)**: le istruzioni e le notifiche sulle modifiche in conflitto a livello di attività consentono di salvare le attività utilizzabili dal test di idoneità successivo.
- **Dettagli della ricerca dell&#39;agente personale (accesso anticipato)** — I dettagli dell&#39;esecuzione di preparazione ora elencano le ricerche eseguite sul sito insieme alle ricerche Web, se disponibili.
- **Guida delle patch del codice Core Web Vitals**: le patch del codice ora contengono un&#39;etichetta **Beta** con istruzioni per esaminarle con gli sviluppatori e testarle all&#39;esterno della produzione prima della distribuzione.
- **Aree opportunità senza nuovi problemi** — I clienti a pagamento possono esaminare le aree opportunità senza nuove ottimizzazioni, invece di eliminarle dall&#39;elenco.
- **Guida alle dimensioni dei ticket Jira**: prima di creare un ticket, verificare quando la descrizione supera il limite di Jira e se è necessario ridurre le descrizioni o selezionare un numero inferiore di problemi.
- **Verifica preliminare ambito impostazioni**: controlla le impostazioni specifiche del sito insieme alle impostazioni dell&#39;organizzazione ereditate, modifica gli ambiti autorizzati nelle finestre di dialogo di modifica e identifica le aggiunte non salvate.

### Correzioni di bug

- **Contrassegna come distribuito** ora aggiorna i suggerimenti idonei che in precedenza rimanevano invariati dopo l&#39;azione e le correzioni completate manualmente vengono identificate correttamente nelle visualizzazioni e nelle esportazioni distribuite.
- Ora la copertura dei controlli in Impostazioni viene caricata quando i risultati dei controlli di audit includono solo una data dell’ultima esecuzione e non elenca più i controlli di intestazione obsoleti.
- Le descrizioni della copertura dei controlli ora chiariscono che i controlli di audit vengono eseguiti automaticamente su una pianificazione ricorrente e dipendono dalle origini dati collegate.
- Personal Agent Optimization non richiede più di connettere i registri già connessi.
- Il traffico dell’agente personale non conta più i reindirizzamenti come richieste di pagina riuscite, identifica 404 pagine di errore rilevate e chiarisce quali controlli del protocollo sono esclusi dai totali delle pagine.
- Personal Agent Traffic ora spiega che le richieste di agenti non firmate possono portare a un numero inferiore di partecipanti invece di suggerire che tutte le visite sono mancanti.
- Personal Agent Traffic conserva le ultime misurazioni complete disponibili quando i registri più recenti non sono stati letti, con date che ne chiariscono l’età.
- I rapporti sull’accessibilità ora utilizzano l’ambito effettivo della pagina sottoposta ad audit ed evitano di mostrare una modifica percentuale quando i periodi di reporting non sono comparabili.
- I collegamenti ai rapporti sull’accessibilità identificano chiaramente le correzioni di testo alternativo e contrasto dei colori e le annotazioni del grafico di tendenza non vengono più tagliate ai bordi del grafico.
- Le opportunità di accessibilità ora indicano correttamente se i relativi problemi contribuiscono al rapporto sull’accessibilità.
- Gli avvisi relativi alla distribuzione di testo alternativo non si sovrappongono più ai titoli o alle istruzioni per la ripetizione delle autorizzazioni.
- Negli elenchi delle opportunità di prova non vengono più annunciati come funzionalità bloccate i controlli dei click-through obsoleti.

## 16-22 novembre 2026 {#november-16-22-2026}

### Nuove funzioni

- **Preparazione dell&#39;agente personale (accesso anticipato)** — Rivedi il punteggio di preparazione del tuo sito, i risultati delle attività testate e i miglioramenti con priorità per gli agenti di intelligenza artificiale personali quando i risultati sono disponibili.

### Miglioramenti

- **Esportazione correzioni implementate** — Esporta correzioni dalla scheda **Distribuito** in formato CSV con date di distribuzione, inclusi nomi di file immagine e URL per correzioni di testo alternativo.
- **Tassi di conversione traffico a pagamento (accesso anticipato)** — Vedere i tassi di conversione Adobe Analytics per pagina nel rapporto Traffico a pagamento e la relativa esportazione CSV quando i dati di conversione sono disponibili per il periodo selezionato.
- **Informazioni sulla versione di prova**: le schede delle metriche della versione di prova ora si adattano a schermi più piccoli e spiegano che l&#39;aggiornamento consente di ottenere ulteriori informazioni sull&#39;accessibilità e sullo stato del sito.
- **Connessione Jira Cloud** — Le impostazioni ora identificano esplicitamente Jira Cloud nella scheda e nell&#39;azione di connessione, chiarendo quale servizio Jira è possibile connettere.
- **Distribuzione delle etichette ARIA**: distribuire le correzioni delle etichette ARIA idonee e verificate ad AEM Author dall&#39;opportunità di accessibilità anziché applicare manualmente ogni etichetta.
- **Dettagli attività traffico agente personale (accesso anticipato)**: rivedi le attività in un elenco con gli agenti di paging visitati e gli errori riscontrati, insieme a percorsi di pagina più chiari e dati della pagina superiore da registri traffico completi, quando disponibili.

### Correzioni di bug

- Monitoraggio integrità sito ora mantiene i risultati esistenti quando un controllo di audit è disabilitato e utilizza l’idoneità al controllo coerente per i punteggi e le schede dei problemi.
- I punteggi delle categorie di Monitoraggio integrità sito rimangono allineati tra le righe di pagina, anche quando alcuni punteggi sono mancanti o le etichette vengono racchiuse in altre lingue.
- I suggerimenti canonici non consigliano più di modificare una mappatura che appare intenzionale senza spiegare la scelta di revisione, e la guida ora consiglia invece di richiedere URL assoluti.
- Le correzioni del codice di accessibilità confermate vengono ora visualizzate **Live** invece di **Patch ready** e non ti viene più richiesto di confermare la distribuzione.
- Testo alt **Dettagli** non mostra più i controlli di selezione o di azione collettiva quando non sono disponibili né correzioni automatiche né la creazione di ticket Jira.
- I riquadri del conteggio del profilo del sito non includono più la parola inglese &quot;of&quot; quando viene selezionata un’altra lingua.
- **Le ultime date scansionate** ora vengono visualizzate correttamente in tutte le lingue in Core Web Vitals, nel report sull&#39;accessibilità del desktop e in Analisi del traffico a pagamento.
- Le etichette dei problemi relativi ai metadati nella revisione dell’implementazione di AEM Multi-Site Manager ora utilizzano la lingua selezionata e vanno a capo senza sovrapporsi alle informazioni adiacenti.
- La distribuzione dei collegamenti interrotti ora spiega in modo coerente i requisiti di aggiornamento o blocca la distribuzione quando la configurazione del sito è incompleta.
- I pulsanti **Distribuisci** disattivati nelle tabelle delle opportunità di valutazione spiegano ora perché la distribuzione non è disponibile.
- I filtri Testo alt ora distinguono il testo alt mancante dal testo alt vuoto, mentre i messaggi a stato vuoto descrivono correttamente la scheda selezionata.

## 9-15 novembre 2026 {#november-9-15-2026}

### Nuove funzioni

- **Ulteriori opportunità di accesso facilitato (accesso anticipato)** — Trovare l&#39;accesso da tastiera, la lingua e il titolo della pagina, la tabella dati, i file multimediali e animati, nonché i problemi relativi alla spaziatura e alle dimensioni del target come opportunità di accesso facilitato separate, ciascuna con la propria pagina dei dettagli.
- **Traffico agenti personali (accesso anticipato)** - Esamina il traffico stimato dagli agenti di IA personali, incluse le attività giornaliere e le pagine più richieste, quando le misurazioni del traffico sono disponibili per il sito.

### Miglioramenti

- **Verifica preliminare pannello elementi** - Nella sezione **Elemento** è ora visualizzata una miniatura immagine o un testo leggibile anziché un selettore CSS e consente di copiare il testo o il selettore CSS dell&#39;elemento.
- **Verifica preliminare HTTPS canonico**: il controllo Canonical ora contrassegna un URL canonico che utilizza `http://` invece di `https://`, invece di contrassegnare un URL canonico il cui protocollo è diverso da quello della pagina.
- **Priorità correzioni di Core Web Vitals** — Nella scheda **Corrente** sono ora elencati i problemi di Core Web Vitals con le patch del codice più testate, in modo da poter iniziare con le correzioni più affidabili.
- **Guida di Core Web Vitals**: i suggerimenti di sola guida ora identificano la metrica interessata e il tipo di correzione, semplificando la comprensione delle modifiche consigliate quando non è disponibile alcuna patch di codice.
- **Collegamenti interni interrotti in AEM Multi-Site Manager (accesso anticipato)** — Quando si distribuisce una correzione per un collegamento interno interrotto ereditato ad AEM Author, scegliere se correggere la pagina di origine o la copia locale.
- **Azioni di ottimizzazione degli agenti personali (accesso anticipato)**: le opportunità collegate distinguono ora le correzioni pronte per la distribuzione dalle patch di codice da rivedere e mostrano il numero di correzioni pronte e distribuite quando disponibili.
- **Esclusioni report di accessibilità**: i report ora identificano quanti problemi ignorati vengono esclusi quando tali informazioni sono disponibili. Nei messaggi di salto e ripristino viene spiegato che le modifiche vengono applicate al successivo rapporto di accessibilità.
- **Rapporti sul traffico a pagamento di Adobe Analytics (accesso anticipato)** — Passaggio dal monitoraggio degli utenti effettivi a Adobe Analytics nel rapporto Traffico a pagamento quando i dati sul traffico a pagamento di Adobe Analytics sono disponibili per il periodo selezionato.

### Correzioni di bug

- È stato risolto un problema che poteva nascondere un&#39;opportunità dalle schede **Corrente** e **Distribuita**.
- Il collegamento Linee guida per l’utente di IA nella divulgazione di IA ora si apre nella lingua selezionata.
- Gli annunci Novità vengono ora visualizzati in cinese semplificato e tradizionale anziché in inglese.
- È stato risolto un problema che impediva agli utenti con il ruolo Suggerimento automatico di modificare collegamenti interrotti, testo alternativo e suggerimenti di metadati.
- Core Web Vitals ora disabilita **Select all** quando non è possibile selezionare alcun suggerimento e ne spiega il motivo, anche quando le patch sono disponibili solo per il download.
- Le finestre di dialogo di distribuzione ora rimangono aperte durante l’elaborazione di una richiesta di distribuzione, anziché chiudersi immediatamente.
- La distribuzione di testo alternativo ora spiega quando la pagina originale non può essere determinata e la destinazione **Source** non è disponibile.
- In Impostazioni, la copertura dei controlli di audit ora elenca i controlli a catena di reindirizzamento abilitati invece dei controlli di pagina con errore 404 e descrive la sezione come una visualizzazione di sola lettura dei controlli di audit disponibili.

## 2-8 novembre 2026 {#november-2-8-2026}

### Nuove funzioni

- **Correzioni del codice di etichetta ARIA (accesso anticipato)** — Rivedi e scarica le patch del codice a livello di componente per i problemi di etichetta ARIA supportati. Scopri quali etichette richiedono prima una modifica del codice e identifica i problemi che richiedono uno sviluppatore.
- **Opportunità per gli agenti (accesso anticipato)**: scopri come il tuo sito offre servizi efficaci agli agenti di intelligenza artificiale che navigano per conto dei visitatori, con opportunità per gli strumenti degli agenti, accessibilità leggibile dagli agenti, stabilità e reperibilità del sito.

### Miglioramenti

- **Copertura del valore stimato (accesso anticipato)**: il valore stimato è ora disponibile per i collegamenti interrotti, i collegamenti interni interrotti, i dati canonici, strutturati, i tag Meta, il consenso per i cookie e le opportunità di conversione dei moduli quando sono disponibili i dati di supporto. Le opportunità di interruzione del lavoro possono inoltre mostrare risparmi di manodopera una tantum stimati.
- **Dettagli valore stimato (accesso anticipato)** — Le schede delle opportunità e le pagine dei dettagli ora mostrano un&#39;unica stima del titolo, con intervalli e spiegazioni più chiare nel raggruppamento. I risparmi di manodopera Core Web Vitals sono identificati come risparmi una tantum anziché mensili.
- **Biglietti Jira per Core Web Vitals (accesso anticipato)**: creazione di biglietti Jira per pagine selezionate con problemi relativi a desktop e dispositivi mobili, raccomandazioni e patch di codice disponibili, anche quando una pagina non dispone di patch distribuibili.
- **Ticket Jira per utenti di prova** — Gli utenti di prova possono collegare Jira e creare ticket per Testo alternativo, Backlink interrotti, Collegamenti interni interrotti, Core Web Vitals, Accessibilità, Contrasto colore e problemi di accessibilità dei moduli.
- **Revisione testo alternativo immagine-prima**: la scheda Testo alternativo **Corrente** elenca ora i suggerimenti per immagine, mostra ogni pagina interessata e aggiunge un pannello dei dettagli per la modifica e la distribuzione. Per i siti di AEM Multi-Site Manager, scegliere se applicare una correzione all&#39;origine o localmente nello stesso flusso di distribuzione.
- **Conferma della distribuzione della correzione del codice (accesso anticipato)** - Conferma da una scheda di correzione del codice dell&#39;etichetta ARIA se la modifica distribuita è attiva.
- **Stati opportunità di valutazione** — Testo alternativo, Backlink interrotti e schede Core Web Vitals rimangono disponibili quando non vengono trovati problemi correnti e le relative pagine di dettaglio distinguono un elenco di problemi vuoto da una quota di ottimizzazione mensile completata.
- **Suggerimenti per l&#39;accesso facilitato** — Vengono visualizzati per primi i suggerimenti con patch di codice scaricabili, semplificando la ricerca delle correzioni pronte all&#39;uso.
- **Guida alla distribuzione di moduli di terze parti**: le opportunità di visualizzazione di moduli elevati e conversioni basse ora spiegano quando un modulo non viene creato in AEM e non può essere distribuito automaticamente e disabilitano la distribuzione per tali moduli.
- **Consigli per moduli mirati**: le opportunità per moduli non mostrano più consigli incompleti, ad esempio quelli senza una variante utilizzabile o una correzione distribuibile, o le relative varianti di test collegate.

### Correzioni di bug

- I rapporti sull’accessibilità per dispositivi mobili ora utilizzano i risultati della scansione mobile anziché le correzioni da desktop nei dettagli dei problemi e nelle esportazioni CSV. Inoltre, i rapporti unificati non si collegano più a un rapporto approfondito sostituito.
- È stato risolto un problema che poteva nascondere i consigli di Core Web Vitals per le pagine di traffico a pagamento.
- Le schede Velocità sito e Tempo medio di caricamento su Monitor stato home e sito ora visualizzano l&#39;unità dei secondi nella lingua selezionata.
- Gli errori generici durante l’aggiunta di membri in Autorizzazioni ora vengono visualizzati nella lingua selezionata.
- Le schede delle opportunità di sospensione non visualizzano più un&#39;etichetta di sottotipo ridondante.
- L’onboarding di prova spiega ora perché non è possibile aggiungere un dominio invece di mostrare un errore generico.
- Le opportunità di testo alternativo non elencano più immagini identificate come decorative.
- Il segnaposto &quot;NA&quot; nella home page viene ora visualizzato nella lingua selezionata.

## 26 ottobre - 1 novembre 2026 {#october-26-november-1-2026}

### Nuove funzioni

- **Copertura dei controlli in Impostazioni** — Le impostazioni ora includono una sezione **Copertura dei controlli** che elenca i controlli in esecuzione per il sito, raggruppati per categoria come SEO (Search Engine Optimization), Accessibilità, Sicurezza e Conversion &amp; Engagement, inclusi i controlli abilitati per le pagine di errore 404, gli script tra siti e il consenso dei cookie.
- **Valore stimato (accesso anticipato)**: Core Web Vitals, Testo alternativo, accessibilità, Contrasto colore, Accessibilità modulo e opportunità di sicurezza ora mostrano un valore stimato, ad esempio manodopera risparmiata o rischio evitato, per aiutare a dare priorità alle correzioni. La manodopera salvata per le correzioni di accessibilità e sicurezza viene visualizzata come valore una tantum e le opportunità Sitemap e Hreflang mostrano quanti problemi sono stati segnalati.

### Miglioramenti

- **Ticket Jira per Alt Text (Accesso anticipato)** — Crea ticket Jira per uno o più problemi Alt Text, con l&#39;URL della pagina, l&#39;URL dell&#39;immagine e il testo alternativo suggerito incluso in ogni ticket.
- **Dettagli correzione contrasto colore**: nei siti supportati, esaminare una riga separata per ogni pagina e causa principale, con una correzione condivisa per gli elementi interessati e una spiegazione dell&#39;impatto di ogni elemento sull&#39;utente.
- **Contesto di distribuzione Cloud Manager**: la timeline degli avvisi del sito ora identifica **Distribuzioni Cloud Manager** e spiega quali distribuzioni di produzione vengono visualizzate.
- **Distribuzione dei tag di Meta**: quando sono disponibili informazioni sulle relazioni tra pagine, la finestra di dialogo della distribuzione si apre senza una connessione aggiuntiva ad AEM Author, rendendo più affidabile la scelta di correggere la pagina di origine o una copia locale in AEM Multi-Site Manager.
- **Verifica preliminare degli audit che non è stato possibile completare** — Un controllo di audit che non è stato completato ora mostra il motivo, invece di apparire come superato. Conta come non passato nella cifra **% passata** e le esportazioni CSV e PDF lo elencano sempre.
- **Verifica preliminare stato testo alternativo**: mentre il controllo di IA per un&#39;immagine è ancora in esecuzione, viene visualizzata l&#39;opportunità di testo alternativo con un indicatore **Suggerimento generatore**. La visualizzazione dei dettagli dell’opportunità si mantiene anche sull’opportunità che stai visualizzando quando cambiano i risultati.
- **Motivi della verifica preliminare dei collegamenti esterni**: il controllo dei collegamenti esterni spiega altri tipi di errore, inclusi errori del server, loop di reindirizzamento, collegamenti che richiedono l&#39;accesso e collegamenti non disponibili per motivi legali. I collegamenti che scadono o bloccano i controlli automatici ora richiedono di confermarli manualmente.
- **Verifica preliminare dei dettagli di Lorem Ipsum**. I risultati di Lorem Ipsum identificano ora la posizione del testo segnaposto, spiegano come correggerlo e mostrano il testo all&#39;interno del tag HTML.
- **Verifica preliminare acquisizione pagina**. La verifica preliminare attende ora fino a 30 secondi per il caricamento di una pagina lenta prima di analizzare la pagina, all&#39;esterno dell&#39;editor universale.

### Correzioni di bug

- La cronologia degli eventi degli avvisi del sito ora visualizza la metrica e il valore Core Web Vitals corretti per ogni evento imprevisto, le riduzioni delle prestazioni sono etichettate **Degradazione** in modo coerente negli avvisi del sito e i collegamenti di suggerimento aprono un suggerimento disponibile invece di uno obsoleto.
- È stato risolto un problema che poteva impedire il rollback delle correzioni di opportunità distribuite.

## 19-25 ottobre 2026 {#october-19-25-2026}

### Nuove funzioni

- **Rapporto unificato sull&#39;accessibilità (accesso anticipato)**: il rapporto sull&#39;accessibilità riunisce ora tutti i risultati in un unico rapporto, con una panoramica dei problemi e un&#39;espansione per tipo di problema, gruppo di pagine e pagina. Apri un pannello laterale per le indicazioni sulla correzione a livello di elemento ed esporta il rapporto come file CSV.
- **Impostazione collegamenti di navigazione preliminare del sito** — Scegliere se il controllo di audit dei collegamenti interni controlla i collegamenti all&#39;interno dei menu di navigazione del sito. L&#39;impostazione è disattivata per impostazione predefinita, pertanto i controlli di audit vengono completati più rapidamente e **Rianalizza** mostra quando un&#39;impostazione modificata non è ancora stata applicata.
- **Filtri istanza verifica preliminare**. Nelle pagine dei dettagli Collegamenti interni e Collegamenti esterni, filtrare le istanze per **Interrotte** o **Da verificare**.

### Miglioramenti

- **Reindirizzamenti Dispatcher con collegamenti interrotti (accesso anticipato)**: nei siti AEM as a Cloud Service in cui Sites Optimizer distribuisce i reindirizzamenti tramite Dispatcher, le correzioni dei collegamenti interrotti ora sono etichettate come distribuite in Dispatcher invece che in AEM Author ed è possibile eseguire il rollback di un reindirizzamento distribuito.
- **Stato di controllo di Monitoraggio integrità sito**. I punteggi di integrità ora riflettono i controlli abilitati per il sito. I controlli disattivati sono nascosti, quelli che devono essere configurati vengono mostrati con una spiegazione e non vengono conteggiati per i punteggi delle categorie.
- **Nessun CTA sopra le proposte pieghevoli** — Nessun CTA sopra i suggerimenti pieghevoli ora mostra una proposta call-to-action strutturata con **Controllo** e **Proposte** affiancati, schermate e opportunità vengono visualizzate solo quando entrambe le schermate sono disponibili.
- **Autorizzazioni di gruppo (accesso anticipato)** — Concedi l&#39;accesso al sito ai gruppi di utenti della tua organizzazione, non solo alle singole persone, e visualizza un distintivo **Utente inattivo** per i membri che non si trovano più nella directory della tua organizzazione.
- **Dati strutturati ripristinabili ignorati** — I problemi relativi ai dati strutturati ignorati vengono ora visualizzati in una scheda **Ignorati**, in cui è possibile ripristinarli.
- **Domande frequenti su suggerimenti dati strutturati**: i suggerimenti sulle domande frequenti ora mostrano esattamente le coppie domanda-risposta che verranno distribuite. Non è più possibile eliminare singole coppie dalla tabella.
- **Avanzamento verifica preliminare dell&#39;audit** — Il misuratore di fattibilità mostra ora la percentuale di audit superati e ogni categoria mostra quando i controlli sono ancora in esecuzione, con un conteggio &quot;superato finora&quot; fino a quando i risultati non sono definitivi.
- **Verifica preliminare della copertura dei collegamenti interni**: l&#39;audit dei collegamenti interni ora controlla ogni collegamento idoneo dello stesso host sulla pagina, inclusi i collegamenti nei componenti ripetuti come gli elenchi di schede. I collegamenti di spostamento del sito sono inclusi solo quando è selezionato **Mostra collegamenti di spostamento del sito**. I collegamenti esterni alla navigazione del sito vengono elencati per primi e la verifica preliminare segnala chiaramente quando una pagina contiene troppi collegamenti per il check-in.
- **Azioni intestazione verifica preliminare** — **Rianalizza** e **Chiudi** rimangono sempre visibili nell&#39;intestazione Verifica preliminare e **Esporta** e **Impostazioni** vengono spostati nel menu **Altre azioni** quando lo spazio è limitato.
- **Tentativi di verifica preliminare dei collegamenti interni**: il controllo dei collegamenti interni ora ritenta i collegamenti che non riescono temporaneamente, pertanto è meno probabile che un&#39;interruzione breve venga segnalata come collegamento interrotto.
- **Indicatori di avanzamento verifica preliminare** — Gli indicatori di elaborazione ora vengono visualizzati solo sugli audit ancora in esecuzione, non sulle relative categorie.
- **Dettagli opportunità verifica preliminare** — Le opportunità non mostrano più i badge di gravità e le esportazioni CSV e PDF non includono più la gravità.

### Correzioni di bug

- La ricerca dell’opportunità ora restituisce risultati coerenti indipendentemente dalla maiuscola a lettere maiuscole, accenti, trattini o spazi aggiuntivi, anche quando si incolla il nome di un’opportunità.
- Monitoraggio integrità sito non elenca più i documenti PDF come pagine.
- **Ulteriori informazioni** i collegamenti nella finestra di dialogo Connetti ad AEM Sites, le etichette di gravità composte e le schede della metrica iniziale di prova ora vengono visualizzati correttamente in tutte le lingue supportate.
- Ora gli URL lunghi nei dettagli dell’opportunità di verifica preliminare vanno a capo invece di allargare la scheda.

## 12-18 ottobre 2026 {#october-12-18-2026}

### Miglioramenti

- **Biglietti Jira in blocco per l&#39;accessibilità (accesso anticipato)** — Problemi di accessibilità multipla, contrasto dei colori e accessibilità dei moduli di Select e creazione di un ticket Jira con un titolo raggruppato e un singolo allegato di correzione del codice combinato.
- **Metriche di Monitoraggio integrità sito** - Monitoraggio integrità sito non utilizza più la metrica CTR (tasso di click-through) ritirata nella logica di integrità o nel dashboard.
- **Verifica preliminare corrispondenza sito**: quando una pagina corrisponde a più siti onboarded, la verifica preliminare spiega il problema e consente di continuare con uno dei siti corrispondenti.
- **Suggerimenti per la verifica preliminare del testo alternativo** — Le opportunità di testo alternativo suggerite mostrano il testo alternativo consigliato come suggerimento pronto all&#39;uso, seguito dal motivo del suggerimento quando ne è disponibile uno.
- **Verifica preliminare Lorem Ipsum Details** - Quando viene trovato testo segnaposto in un attributo, ad esempio il testo alt di un&#39;immagine, l&#39;opportunità mostra quale attributo corrisponde.

### Correzioni di bug

- Le opportunità con suggerimenti obsoleti ora mostrano uno stato coerente nell’elenco delle opportunità e nelle pagine dei dettagli.

## 5-11 ottobre 2026 {#october-5-11-2026}

### Nuove funzioni

- **Domande frequenti: dati strutturati Visualizzazione distribuita (accesso anticipato)** — Una visualizzazione **Distribuita** elenca le correzioni di dati strutturati delle Domande frequenti, mostrando la pagina in cui ogni correzione è stata applicata con un collegamento per aprirla in AEM.

### Miglioramenti

- **Avvisi sito e Core Web Vitals (Accesso anticipato)**: consente di spostarsi tra gli avvisi sito e i suggerimenti Core Web Vitals con un solo clic. Gli incidenti degli avvisi sono collegati alle correzioni disponibili e le righe di Core Web Vitals mostrano un badge **Avviso** quando la pagina presenta un avviso per il sito.
- **Verifica preliminare nell&#39;editor universale**: i controlli di audit nell&#39;editor universale ora utilizzano il contenuto di cui è stato eseguito il rendering della pagina, rendendoli più veloci e affidabili.
- **Dettagli collegamento di verifica preliminare** - I collegamenti interrotti contrassegnati dal Link Checker di AEM ora mostrano il testo visibile del collegamento invece di un selettore CSS.

### Correzioni di bug

- La connessione di un account Google Ads da Experience Cloud ora viene eseguita in modo affidabile, il selettore dell’account non viene più riaperto dopo il salvataggio della selezione e la scheda di connessione viene aggiornata dopo la disconnessione.
- **Distribuisci** in una singola riga di dati strutturati delle domande frequenti ora apre la finestra di dialogo Gestione multisito in modo da poter scegliere se aggiornare la pagina di origine o solo la pagina locale.

## 28 settembre - 4 ottobre 2026 {#september-28-october-4-2026}

### Nuove funzioni

- **Opportunità dell&#39;agente di intelligenza artificiale personale (accesso anticipato)**: filtra le opportunità che consentono agli agenti di intelligenza artificiale personali di leggere e interagire con il tuo sito, con distintivi e indicazioni che spiegano i vantaggi.

### Miglioramenti

- **Distribuzione di collegamenti interni interrotti (accesso anticipato)**: fornire un URL sostitutivo per un collegamento che non può essere corretto automaticamente e distribuire l&#39;aggiornamento convalidato.
- **Stato pubblicazione testo alternativo**: verifica quando una modifica del testo alternativo viene confermata in tempo reale nella pagina pubblicata, mantenendo gli stati di cancellazione degli errori e di rilevamento.
- **Patch codice Core Web Vitals** - Esamina il file delle patch in base al file con i numeri di riga ed evidenzia aggiunte ed eliminazioni.
- **Distribuzione del codice Core Web Vitals (accesso anticipato)** — Invia patch di codice idonee come richiesta di pull nell&#39;archivio del codice configurato.

### Correzioni di bug

- Le opportunità di accessibilità di Forms ora supportano la creazione di problemi Jira.
- I collegamenti di follow-up per la distribuzione ora consentono di aprire l’archivio del codice configurato.
- I rapporti dettagliati sull’accessibilità ora si aprono e visualizzano il contenuto anziché essere reindirizzati alla home page o visualizzati vuoti.
- I conteggi e i gruppi di date distribuiti con Testo alternativo ora corrispondono alle correzioni visualizzate, senza gruppi di distribuzione non riusciti vuoti.
- Il ripristino dei suggerimenti Sitemap e Core Web Vitals ignorati ora ne aggiorna lo stato in modo affidabile.

## 21-27 settembre 2026

### Miglioramenti

- **Domande frequenti sulla distribuzione strutturata dei dati (accesso anticipato)**: per le pagine gestite con AEM Multi-Site Manager, scegliere se applicare gli aggiornamenti dei dati strutturati alla pagina di origine o solo alla pagina locale.
- **Distribuzione modulo**: distribuire in modo affidabile la correzione associata alla variante di modulo selezionata.
- **Esperienze localizzate**: le etichette di autorizzazione e il contenuto della tabella troncata sono più chiari nelle lingue supportate.

### Correzioni di bug

- I download delle patch di Core Web Vitals sono disponibili ogni volta che esiste una patch.
- Le esportazioni CSV ora mantengono i caratteri localizzati in Excel.
- Le metriche delle prestazioni non rimangono più bloccate nel caricamento quando i dati di origine sono incompleti.

## 14-20 settembre 2026

### Miglioramenti

- **Autorizzazioni granulari**: gli amministratori possono concedere ai membri l&#39;accesso ai tipi di opportunità selezionati gestendo separatamente le autorizzazioni a livello di sito.

### Correzioni di bug

- La distribuzione dei metadati ora ripristina l’avviso visualizzato quando si corregge una pagina locale che interrompe l’ereditarietà.

## 7-13 settembre 2026

### Nuove funzioni

- **Esclusioni di posizionamento di Google Ads**: controlla i rischi di posizionamento per gli account Google Ads connessi e scarica elenchi di esclusione specifici del sito per le campagne automatizzate e Performance Max.

### Miglioramenti

- **Guida all&#39;errore di distribuzione**: i messaggi di errore ora spiegano se un aggiornamento del contenuto richiede l&#39;accesso alla connessione, una nuova analisi o il supporto.

### Correzioni di bug

- I valori e i layout dei rapporti sull’accessibilità ora vengono visualizzati più chiaramente nelle lingue supportate.
- I totali del canale di traffico a pagamento e della piattaforma ora includono il traffico non classificato in precedenza.
- I conteggi distribuiti dei collegamenti interrotti ora corrispondono alle righe visualizzate, inclusi gli stati di rollback e di distribuzione precedente.
- I siti Edge Delivery Services idonei non vengono più bloccati in modo errato dalla distribuzione di collegamenti interrotti.

## 31 agosto - 6 settembre 2026

### Miglioramenti

- **Connessioni al contenuto di AEM**: le impostazioni ora riconoscono le configurazioni Edge Delivery Services create da AEM, ne mantengono i dettagli di origine e bloccano gli URL di origine non supportati prima del salvataggio.
- **Onboarding di prova**: la voce di dominio ora spiega i requisiti del sito di produzione supportato prima dell&#39;aggiunta di un sito di prova.

### Correzioni di bug

- Le etichette e i selettori del mese Traffico a pagamento ora vengono visualizzati correttamente nelle lingue supportate.
- Le esportazioni CSV ora utilizzano l’URL di pagina corretto per ogni problema di accessibilità.
- I siti Edge Delivery Services idonei non vengono più bloccati in modo errato dalla distribuzione di testo alternativo.

## 20-27 agosto 2026

### Nuove funzioni

- **Visualizzazione avvisi**: esaminare una sequenza temporale di 90 giorni relativa a problemi di integrità del sito rilevati automaticamente, correlare le modifiche con le distribuzioni e gli aggiornamenti dei contenuti e controllare le pagine interessate e le metriche delle prestazioni in un&#39;unica posizione.
- **Rapporti e risultati positivi**: utilizza la sezione Rapporti per esaminare la cronologia di ottimizzazione, le tendenze delle prestazioni e le vincite prima e dopo che ti aiutano a comunicare l&#39;impatto del lavoro di ottimizzazione.
- **Novità e Centro assistenza**: scopri le funzionalità rilasciate di recente, apri la documentazione del prodotto e accedi alle note sulla versione direttamente dal Centro assistenza in-app.
- **Connessione Google Ads (accesso anticipato)**: collega un account Google Ads per inserire dati sulle prestazioni del traffico a pagamento nelle opportunità e nelle raccomandazioni di Sites Optimizer.

### Miglioramenti

- **Controlli elenco opportunità**: consente di filtrare e ordinare le opportunità in base all&#39;URL, allo stato di visualizzazione principale, alla priorità o all&#39;ultima versione, di salvare le visualizzazioni nell&#39;URL per la condivisione e di esportare i dati dei suggerimenti in formato CSV.
- **Controlli flusso di lavoro suggerimenti**: modifica i suggerimenti generati dall&#39;intelligenza artificiale prima della distribuzione, ignora i singoli suggerimenti, ignora le opportunità complete e ripristina quelle ignorate quando diventano di nuovo rilevanti.
- **Cronologia distribuzione**: esaminare la cronologia della distribuzione in base alla data, distinguere le distribuzioni automatiche dalle modifiche contrassegnate come distribuite manualmente e seguire i collegamenti di richiesta pull per le correzioni basate sul codice.
- **Integrazioni marchio e Slack**: Select è un marchio Adobe GenStudio per la generazione di contenuti on-brand e condividono aggiornamenti di ottimizzazione pertinenti con un canale Slack configurato.

## 6-19 agosto 2026

### Nuove funzioni

- **Verifica preliminare nell&#39;Editor pagine di AEM Sites** — Se l&#39;ambiente di authoring esegue AEM 2026.7.0 o versione successiva, è possibile aprire Verifica preliminare direttamente dalla barra degli strumenti Editor pagine per analizzare la pagina corrente senza uscire dal flusso di lavoro di authoring.
- **Opzioni di esportazione verifica preliminare** — Esporta i risultati della verifica preliminare come CSV o PDF, con opzioni che includono l&#39;esecuzione dei metadati e dei controlli passati, facilitando la condivisione dei risultati e la verifica della fattibilità.

### Miglioramenti

- **Dettagli della sessione di verifica preliminare** - Quando si continua una sessione di controllo precedente, la verifica preliminare mostra quando è stata eseguita l&#39;esecuzione e semplifica l&#39;identificazione degli elementi interessati tramite la visualizzazione di testo leggibile o di un selettore CSS.

## 1-19 luglio 2026

### Nuove funzioni

- **Gestione delle autorizzazioni (accesso anticipato)** — Gli utenti con la funzionalità Gestione utenti possono ora controllare l&#39;accesso al sito da una nuova scheda Autorizzazioni: cercare le persone per nome o per e-mail e concedere o revocare funzionalità specifiche. Le azioni che un utente non può eseguire appaiono disabilitate con una descrizione che spiega come richiedere l’accesso.
- **Distintivi di stato distribuzione** — Le correzioni contrassegnate come distribuite manualmente ora visualizzano un distinto contrassegno &quot;Contrassegnato come distribuito&quot; nella vista Distribuito, semplificando la distinzione tra aggiornamenti manuali e distribuzioni automatiche.

### Miglioramenti

- **Correzione automatica per GitHub (Cloud Manager)** — L&#39;autocorrezione della patch di codice per opportunità quali Core Web Vitals, Sicurezza e Accessibilità dei moduli può ora generare richieste di pull sugli archivi Git personali di Cloud Manager ospitati su GitHub, in linea con il supporto esistente per GitLab, Bitbucket e Azure DevOps. Una nuova funzione Settings consente di controllare la conferma della configurazione una tantum per il sito.
- **Correzione automatica tramite ramo (Cloud Manager Standard)**: la correzione automatica tramite ramo è ora disponibile per gli archivi standard di Cloud Manager quando è abilitata per il sito.
- **Visualizzazione distribuita: eseguita da**. Nella visualizzazione distribuita vengono ora visualizzati gli utenti che hanno contrassegnato ogni correzione come distribuita e la data dell&#39;ultimo aggiornamento dello stato tramite le nuove colonne &quot;Eseguito da&quot; e &quot;Ultimo aggiornamento stato&quot;.
- **Feedback disconnessione di Google Ads** - La disconnessione di un account di Google Ads nelle impostazioni ora viene visualizzata la dicitura &quot;Disconnessione in corso...&quot;, con un messaggio di errore non consentito se la disconnessione non riesce, in modo che sia possibile riprovare.

### Correzioni di bug

- L’opportunità di correzione delle etichette ARIA ora mostra l’URL corretto della pagina nella finestra di dialogo Dettagli quando una correzione si estende su più pagine.
- Il messaggio informativo della finestra di dialogo Ignora ora viene visualizzato correttamente, con testo correttamente allineato, in coreano, cinese semplificato e cinese tradizionale.
- Le finestre di dialogo delle pagine correlate per Testo alternativo e Metadati non validi o mancanti ora vengono caricate in modo affidabile e la vista Distribuiti metadati non validi o mancanti e le correzioni di metatag ora funzionano correttamente con il formato di suggerimento più recente.

## 11-22 maggio 2026

### Nuove funzioni

- **Rapporto Avvisi sito (accesso anticipato)**: un nuovo rapporto di 90 giorni sugli avvisi sito fornisce una visualizzazione trimestrale dello stato del sito, utilizzando blocchi giornalieri codificati a colori per evidenziare periodi di avvisi elevati in modo da poter identificare e analizzare rapidamente le tendenze nel tempo.
- **Onboarding della telemetria operativa**: i siti che non hanno ancora connesso i dati di telemetria operativa ora ricevono un banner permanente nella home page e una finestra di dialogo di onboarding guidata per completare la configurazione, garantendo la piena visibilità delle prestazioni dell&#39;utente reale.
- **Testo alt.: Consapevolezza di Multi-Site Manager**: durante la generazione di correzioni di testo alt per i siti che utilizzano AEM Multi-Site Manager o Copia per lingua, Sites Optimizer ora controlla se le correzioni possono essere applicate in modo sicuro a ogni variante di lingua prima di suggerirle.

### Miglioramenti

- **Precisione testo alternativo**: i suggerimenti di testo alternativo ora derivano dal segnale di controllo più recente e i problemi rilevati nuovamente vengono evidenziati sia nelle schede Problemi correnti che Distribuiti per ottenere un quadro completo.

### Correzioni di bug

- Lo stato del pulsante Distribuisci ora riflette correttamente la possibilità di distribuire una correzione.
- Il tema scuro viene ora applicato correttamente all’aggiornamento della pagina.
- I report mostrano le date nelle impostazioni internazionali dell&#39;utente.
- È ora possibile configurare in modo indipendente le preferenze internazionali per la lingua e il formato numero/data.
- Il testo alternativo immagine interrotto è ora accessibile agli assistenti vocali.

## 21 aprile - 10 maggio 2026

### Nuove funzioni

- **Nessuno stato di onboarding del sito**: i clienti che non hanno ancora aggiunto un sito ricevono ora un prompt chiaro e actionable nella home page per iniziare rapidamente.
- **Documentazione nel Centro assistenza**: la documentazione di AEM Sites Optimizer su Experience League è ora accessibile direttamente dal Centro assistenza in-app, senza uscire dal prodotto.

### Correzioni di bug

- Nei siti senza suggerimenti attivi viene ora visualizzata correttamente la finestra di dialogo Azione richiesta.
- I suggerimenti saltati vengono ora visualizzati come previsto nella scheda Ignorato.
- I menu a discesa del selettore del traffico a pagamento non troncano più il testo tradotto.
- Il selettore pagina mappa del sito ora è ridimensionato correttamente.

## 13 marzo - 20 aprile 2026

### Nuove funzioni

- **Onboarding delle versioni di prova**: i nuovi utenti delle versioni di prova hanno ora un flusso di configurazione guidato: immetti il dominio, attendi l&#39;analisi, quindi esplora le prime opportunità, nessuna configurazione necessaria per iniziare.
- **Pagina Opportunità di prova** - Gli utenti di prova possono cercare, ordinare e filtrare le opportunità, con tre suggerimenti sbloccati e rimanenti visualizzati in un&#39;anteprima bloccata con un prompt di aggiornamento.
- **Avanzamento ottimizzazione mensile**: una barra di avanzamento nella home page tiene traccia di quante azioni di ottimizzazione sono state eseguite in questo mese, consentendoti di mantenere gli obiettivi di integrità del sito.
- **Controlla URL di destinazione (accesso anticipato)** — In Impostazioni è ora possibile specificare fino a 100 URL personalizzati per garantire che tali pagine siano sempre incluse nei controlli.
- **Configurazione tipo di consegna**: le impostazioni ora consentono di specificare il tipo di consegna del sito (Edge Delivery Services, AEM Cloud Service o AEM Managed Services) e di connettere il provider di contenuti.
- **Core Web Vitals Redesign**: l&#39;opportunità Core Web Vitals è stata riprogettata con il collegamento Jira, il download CSV e il supporto a selezione multipla per le azioni batch.
- **Tabella unificata backlink interrotti**: i backlink interrotti da tutte le origini ora vengono visualizzati in un&#39;unica tabella unificata, con la possibilità di esportare direttamente le regole di reindirizzamento CDN.
- **Nessun CTA sopra il Piega: distribuisci all&#39;autore** — Correzioni per l&#39;opportunità No CTA sopra il Piega ora può essere distribuita direttamente all&#39;autore AEM.
- **Distribuzione automatica Forms**: le correzioni delle opportunità Forms possono ora essere distribuite direttamente in AEM Author.
- **Supporto di AEM Multi-Site Manager**: le opportunità che interessano più copie in lingua di un sito ora indicano il sito principale in cui è stata applicata la correzione, utilizzando una colonna &quot;Corretto a&quot;.
- **Ignora correzioni non riuscite** - È ora possibile ignorare singole correzioni che non sono riuscite a distribuire, mantenendo il flusso di lavoro sbloccato.
- **Apri in AEM Editor**: i suggerimenti di opportunità ora includono un collegamento diretto per aprire la pagina interessata nell&#39;editor visivo di AEM per le modifiche in linea rapide.

## 28 febbraio - 13 marzo 2026

### Nuove funzioni

- **Opportunità di mancata corrispondenza intento annuncio**: un nuovo tipo di opportunità identifica le pagine di destinazione del traffico a pagamento che non vengono convertite, presentando il tasso di mancato recapito, il costo per clic e le metriche del traffico per dare priorità ai miglioramenti della pagina di destinazione.
- **Nessun CTA sopra il riquadro**: questa opportunità è ora un tipo di prima classe dedicato con la propria pagina dei dettagli e i filtri, facilitando il tracciamento e l&#39;assegnazione di priorità ai miglioramenti delle conversioni.
- **Suggerimenti URL sitemap**. L&#39;opportunità Sitemap ora suggerisce URL sostitutivi per le pagine che restituiscono errori 404, semplificando la correzione delle voci di sitemap interrotte.
- **Backlink interrotti riprogettati**: la pagina dei dettagli Backlink interrotti è stata riprogettata per migliorarne la chiarezza e l&#39;usabilità.

### Miglioramenti

- **Pagine principali per la ricerca organica V2**: i dati sul traffico organico ora provengono da un set di dati Ahrefs di 30 giorni, che fornisce informazioni più complete e actionable sulle prestazioni della ricerca.
- **Vulnerabilità sicurezza: albero delle dipendenze** — I dettagli delle vulnerabilità di sicurezza ora includono una visualizzazione ad albero delle dipendenze che consente di comprendere l&#39;impatto completo di una vulnerabilità nel progetto.

## 14-27 febbraio 2026

### Nuove funzioni

- **Pagine principali per la ricerca organica**: Site Health Monitor ora include una scheda dedicata che mostra le pagine principali del traffico organico del sito, fornendo visibilità su quale contenuto determina il maggior traffico di ricerca.
- **Correzione automatica testo alternativo V2**: prima di distribuire una correzione di testo alternativo, è possibile eseguire una valutazione preliminare di &quot;Correggibilità del controllo&quot; per verificare che la correzione possa essere applicata correttamente al contenuto.
- **Visualizzazione distribuita per testo alternativo**: le correzioni di testo alternativo vengono ora visualizzate in una scheda Distribuito, fornendo una cronologia completa dei miglioramenti dell&#39;accessibilità e dei problemi in sospeso.
- **Gate di distribuzione organizzazione esterna**: durante la distribuzione di correzioni in un sito gestito esternamente, è ora necessario un passaggio di conferma esplicito per evitare modifiche accidentali.

### Miglioramenti

- **Esenzioni URL tag Meta**: è ora possibile escludere URL specifici dalla convalida dei tag Meta tramite la configurazione, riducendo i falsi positivi per titoli intenzionalmente brevi o non standard.
- **Filtro URL avanzato**: gli elenchi di opportunità ora supportano la corrispondenza dei prefissi di route secondaria quando si filtra per URL, semplificando l&#39;attivazione di sezioni specifiche del sito.
- **Grafici di tendenza migliorati** — I grafici di tendenza del traffico ora gestiscono correttamente i dati su base annua, rimuovendo i cali fuorvianti ai limiti dell&#39;anno.

## 6-13 febbraio 2026

### Nuove funzioni

- **Modalità manutenzione**: Sites Optimizer gestisce le finestre di manutenzione pianificate in modo corretto, visualizzando un messaggio di stato chiaro anziché dati incompleti o fuorvianti durante i periodi di inattività.
- **Visualizzazione distribuita per i collegamenti interrotti** — I collegamenti fissi vengono ora tracciati in una scheda Distribuito, raggruppati per data in modo da poter visualizzare immediatamente la cronologia degli aggiornamenti.
- **Nessun CTA al di sopra dell&#39;opportunità di piegatura**: un nuovo tipo di opportunità espone le pagine in cui non è visibile un call-to-action chiaro al di sopra della piega, consentendo di identificare e migliorare le pagine con un basso potenziale di conversione.
- **Integrazione Jira per l&#39;accessibilità e il contrasto dei colori (accesso anticipato)**: le opportunità di accessibilità Forms e Contrasto colore possono ora essere collegate direttamente ai ticket Jira per il tracciamento semplificato dei problemi all&#39;interno del flusso di lavoro esistente.

### Miglioramenti

- **Visualizzazioni distribuite per tag e sicurezza di Meta**: i tag di Meta e le opportunità di sicurezza ora includono schede distribuite con raggruppamenti di date, coerenti con altri tipi di opportunità.
- **Tracciamento distribuzione testo alternativo**: &quot;Contrassegna come distribuito&quot; è ora disponibile per le correzioni di testo alternativo e il testo alternativo modificato manualmente viene mantenuto durante le esecuzioni di rianalisi.

## 26 gennaio - 6 febbraio 2026

### Nuove funzioni

- **Visualizzazione distribuita per Canonical e Hreflang** — Le modifiche alle opportunità Canonical e Hreflang ora sono raggruppate per data di distribuzione in una scheda Distribuito, che fornisce una chiara cronologia di ciò che è stato corretto e quando.
- **Esportazione CSV**: è ora possibile esportare i dati delle opportunità per High Organic Low CTR e Forms in CSV per l&#39;analisi offline e il reporting.
- **Opportunità preferite**: avvia qualsiasi opportunità dalla relativa intestazione per aggiungerla ai preferiti, velocizzando il passaggio alle opportunità su cui stai lavorando attivamente.
- **Visualizzazione distribuita per le catene di reindirizzamento** — Le correzioni apportate alle catene di reindirizzamento ora possono essere contrassegnate come distribuite direttamente dalla pagina dei dettagli.

### Miglioramenti

- **Stime di costo migliorate per il banner dei cookie** — I calcoli dei costi per l&#39;opportunità del banner dei cookie sono stati perfezionati per una maggiore precisione.

## 16-23 gennaio 2026

### Nuove funzioni

- **Monitoraggio integrità sito (disponibilità generale)**: Monitoraggio integrità sito è ora disponibile per tutti i clienti, fornendo una visualizzazione continua dell&#39;integrità delle prestazioni del sito. I nuovi siti vengono configurati automaticamente al momento dell’onboarding.
- **Supporto del sito secondario**: i siti con ambito di percorsi secondari URL specifici sono ora completamente supportati in Monitoraggio integrità sito.

### Miglioramenti

- **Avvisi di disponibilità dei dati**: le opportunità di traffico a pagamento con meno di 1.000 pagine visualizzano ora un avviso di sufficienza dei dati, che consente di concentrare le attività di ottimizzazione laddove i dati sul traffico sono statisticamente significativi.
- **Convalida titolo Meta flessibile**: il requisito minimo di caratteri per i metatitoli è stato ridotto, offrendo maggiore flessibilità nella creazione di titoli di pagina concisi.
- **Finestra di dialogo Novità localizzata**: la finestra di dialogo degli annunci delle funzionalità in-app ora viene visualizzata nella lingua preferita.
- **Badge pubblicato** — Le varianti nell&#39;opportunità High Organic Low CTR distribuite ora mostrano un badge &quot;Published&quot;, che semplifica la distinzione tra modifiche attive e in sospeso.
- **Collegamenti richiesta pull in Accesso facilitato**: la scheda Distribuito dell&#39;opportunità di accesso facilitato ora mostra l&#39;URL della richiesta pull associato per ogni correzione, semplificando la traccia delle modifiche alla cronologia del controllo del codice sorgente.
