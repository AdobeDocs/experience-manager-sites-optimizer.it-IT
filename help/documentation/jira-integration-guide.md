---
title: Integrare Sites Optimizer con Jira
description: Scopri come preparare Jira Cloud, collegarlo ad AEM Sites Optimizer e creare ticket Jira da problemi di opportunità, con e senza allegati della patch di codice.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 3%
---

# Integrare Sites Optimizer con Jira

Trasforma i problemi di opportunità in biglietti Jira senza uscire da AEM Sites Optimizer. Ogni ticket contiene le pagine interessate, i dettagli del problema e la correzione suggerita, in modo che il tuo team possa pianificare e tenere traccia del lavoro in Jira. Quando viene suggerita una patch di codice per i problemi selezionati, Sites Optimizer la allega al ticket.

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>L&#39;integrazione funziona solo con **siti Jira Cloud**. Jira Data Center e Jira Server non sono supportati.

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>Contatta il team del tuo account o il Customer Success Engineer se non trovi **Connetti a Jira Cloud** nelle **Impostazioni** o **Crea ticket** per le opportunità supportate.

## Come funziona {#how-it-works}

L’impostazione dell’integrazione prevede tre fasi:

| Fase | Chi lo fa | Dove |
|---|---|---|
| [Prepara gli account](#prerequisites) | Amministratore del sito Jira e amministratore dell’organizzazione Adobe | Amministrazione di Atlassian e Adobe Admin Console |
| [Connetti Jira e imposta le impostazioni predefinite](#configure-jira) | Utente Sites Optimizer che autorizza la connessione | **Impostazioni** in Sites Optimizer |
| [Crea ticket](#create-tickets) | Chiunque lavori sulle opportunità | Pagine dell’opportunità |

Le prime due fasi vengono completate una volta per l&#39;organizzazione. Dopodiché, chiunque abbia accesso può creare biglietti a partire dalle opportunità supportate.

## Preparare gli account {#prerequisites}

Sites Optimizer crea i ticket Jira per conto dell’account che autorizza la connessione. Prepara l’account sia in Jira che in Adobe prima di connetterti. Questi passaggi si applicano a ogni sito Jira Cloud.

>[!TIP]
>
>Utilizzare un account di servizio dedicato per la connessione, ad esempio `aso-jira@yourcompany.com`, anziché un account personale. Un account personale funziona, ma non è consigliato: i biglietti vengono creati per conto di quella persona e la connessione dipende dal loro accesso.

### Invita l’account sul tuo sito Jira {#invite-to-jira}

1. Vai a [admin.atlassian.com](https://admin.atlassian.com), seleziona la tua organizzazione e seleziona **Invita utenti**.

   ![Pagina di panoramica dell&#39;amministrazione di Atlassian con l&#39;azione rapida Invite users](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. Inserisci l’indirizzo e-mail dell’account.
1. Nell&#39;elenco **App**, individua **Jira** e imposta **Ruolo** su **Utente**. Non utilizzare **Guest**, che consente di accedere a un solo spazio assegnato.

   ![Finestra di dialogo Invita utenti con il ruolo Jira impostato su Utente](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}

1. Imposta **Appartenenza al gruppo** su `jira-users-<site>`, il gruppo Jira predefinito. In questo modo viene concesso l&#39;accesso al prodotto e il ruolo di progetto predefinito **Membro**.

   ![Elenco iscrizioni gruppo con il gruppo jira-users predefinito evidenziato](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. Verificare che il ruolo sia **Utente** e che il gruppo sia `jira-users-<site>`, quindi selezionare **Invia invito**.

L&#39;account invitato accetta l&#39;invito e accede o crea un account Atlassian.

>[!IMPORTANT]
>
>L’account deve essere autorizzato a creare problemi in ogni progetto Jira in cui desideri che Sites Optimizer crei i biglietti. Se i tuoi progetti utilizzano schemi di autorizzazione personalizzati, chiedi all&#39;amministratore Jira di concedere all&#39;account l&#39;autorizzazione **Crea problemi**.

### Concedi all’account l’accesso a Sites Optimizer {#grant-aso-access}

L’account che autorizza la connessione Jira deve essere in grado di accedere a Sites Optimizer per la tua organizzazione. La modalità di accesso dipende dal piano Sites Optimizer.

>[!BEGINTABS]

>[!TAB Clienti a pagamento]

Aggiungi l’account a un profilo di prodotto AEM Sites Optimizer in Adobe Admin Console:

1. Vai a [adminconsole.adobe.com](https://adminconsole.adobe.com) e seleziona **Prodotti** > **Adobe Experience Manager Sites Optimizer**.
1. Seleziona il profilo di prodotto necessario per l’account. L’integrazione Jira è disponibile in tutti i profili di prodotto di Sites Optimizer.

   ![Adobe Admin Console con i profili di prodotto di Sites Optimizer](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. Seleziona la scheda **Utenti**, seleziona **Aggiungi utente**, immetti l&#39;indirizzo e-mail dell&#39;account e seleziona **Salva**.

Per ulteriori informazioni sui profili di prodotto e sui ruoli, vedere [Gestione delle autorizzazioni utente](/help/documentation/manage-permissions.md).

>[!TAB Clienti di prova]

La versione di prova di Sites Optimizer non include i profili di prodotto di Sites Optimizer in Admin Console. L’account deve invece accedere a Adobe Experience Manager nell’organizzazione Adobe:

1. Assicurati che l’account sia un utente dell’organizzazione Adobe.
1. Assicurati che all’account sia assegnato un profilo di prodotto per almeno uno dei seguenti prodotti:

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   Se l&#39;account non dispone di uno di questi profili di prodotto, chiedere all&#39;amministratore di sistema dell&#39;organizzazione Adobe di assegnarne uno in [Adobe Admin Console](https://adminconsole.adobe.com).

1. Accedi a Sites Optimizer con l’account e seleziona la tua organizzazione. Consulta [Versione di valutazione di Sites Optimizer](/help/documentation/trial.md).

>[!ENDTABS]

>[!IMPORTANT]
>
>Aggiungi l&#39;account alla tua organizzazione Adobe **prima** che autorizzi la connessione Jira. In caso contrario, la connessione non riesce e viene visualizzato il messaggio &quot;Non sei membro di questa organizzazione&quot;.

## Connetti Jira e imposta le impostazioni predefinite dei ticket {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### Connetti a Jira {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. Accedi a Sites Optimizer con l’account che hai preparato.
1. Seleziona **Impostazioni** e passa alla sezione **Connetti a Jira Cloud**. Una nuova connessione mostra lo stato **Non connesso**.

   ![Pagina Impostazioni che mostra la sezione Connessione a Jira Cloud con lo stato Non connesso](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. Seleziona **Connetti a Jira Cloud**.
1. Sulla pagina Atlassian, autorizzare la connessione e selezionare il sito Jira quando richiesto.

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

Quando ritorni a Sites Optimizer, lo stato diventa **Connesso** e nella sezione viene visualizzato **Sito connesso** con l&#39;URL del sito Jira.

>[!NOTE]
>
>La connessione si applica all’intera organizzazione. È condivisa da tutti i siti e gli utenti e qualsiasi modifica apportata in **Impostazioni** è valida per tutti. Puoi collegare un sito Jira alla volta. Per utilizzare un sito Jira diverso, disconnetti prima quello corrente.

### Impostare le impostazioni predefinite per la creazione dei ticket {#ticket-defaults}

Dopo la connessione, imposta le impostazioni predefinite che Sites Optimizer applica a ogni ticket.

![Sezione Connessione a Jira Cloud che mostra lo stato Connesso, il sito Jira connesso e il modulo predefinito per la creazione di ticket](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| Campo | Obbligatorio | Descrizione |
|---|---|---|
| **Progetto** | Sì | Il progetto Jira in cui vengono creati i biglietti. |
| **Tipo di problema** | Sì | Il tipo di problema Jira per i nuovi ticket, ad esempio **Attività**. Disponibile dopo aver selezionato un progetto. |
| **Etichette** | No | Etichette aggiunte a ogni ticket, ad esempio `aso` o `sites-optimizer`. |
| **Priorità** | No | Priorità predefinita del ticket, ad esempio **Alta**, **Medium** o **Bassa**. |
| **Problema principale (epic)** | No | Chiave di un epico a cui collegare i ticket, ad esempio `ASO-42`. |

Seleziona **Salva impostazioni predefinite**. Un messaggio &quot;Ticket default default saved&quot; conferma la modifica.

>[!IMPORTANT]
>
>Impossibile creare i ticket finché non hai impostato sia **Progetto** che **Tipo di problema**. **Priorità** e **Problema principale (epic)** devono corrispondere esattamente ai valori Jira, comprese le maiuscole.

Le modifiche apportate ai valori predefiniti vengono applicate solo ai nuovi ticket. I biglietti già creati non vengono modificati. Quando si crea un ticket, è possibile modificare uno qualsiasi di questi valori per il ticket senza influire sui valori predefiniti salvati.

### Verificare la connessione {#verify-connection}

Verifica che l’impostazione funzioni:

* L&#39;elenco **Progetto** in **Impostazioni predefinite per la creazione dei ticket** mostra il progetto Jira.
* La creazione di un ticket da un’opportunità restituisce una chiave e un collegamento del ticket Jira.
* Se viene suggerita una patch di codice per i problemi, il ticket la include come allegato.

### Gestire la connessione {#manage-connection}

Utilizza i pulsanti nella sezione **Connetti a Jira Cloud** per gestire la connessione:

* **Vai a Jira**: apre il sito Jira connesso.
* **Riconnetti a Jira**: viene visualizzato quando lo stato è **È necessaria una nuova autorizzazione**. Selezionala e autorizza nuovamente la connessione con lo stesso sito Jira.
* **Disconnetti**: rimuove l&#39;integrazione dopo la conferma di **Disconnetti Jira?**. Non puoi più creare biglietti dalle opportunità fino a quando non ti connetti di nuovo.
* **Cancella valori predefiniti**: rimuove tutti i valori predefiniti salvati. La creazione del ticket rimane non disponibile finché non hai impostato di nuovo **Progetto** e **Tipo di problema**.

### Risoluzione dei problemi di connessione {#connection-errors}

| Messaggio | Cosa fare |
|---|---|
| Non sei membro di questa organizzazione. Chiedi all’amministratore di aggiungerti prima di connettere Jira. | Aggiungi l’account alla tua organizzazione Adobe e al tuo profilo di prodotto. Vedere [Concedere all&#39;account l&#39;accesso a Sites Optimizer](#grant-aso-access). |
| Hai selezionato un sito Jira diverso. Disconnettere prima la connessione corrente, quindi connettere il nuovo sito. | Seleziona **Disconnetti**, quindi connetti il sito Jira desiderato. |
| Una connessione a questo sito Jira per la tua organizzazione esiste già. | Il sito è già connesso. Apri **Impostazioni** per rivedere la connessione. |
| L&#39;autorizzazione di Jira è stata negata. Riprova e concedi l’accesso quando richiesto. | Seleziona di nuovo **Connetti a Jira Cloud** e consenti l&#39;accesso alla pagina di Atlassian. |
| La sessione di autorizzazione è scaduta. Prova a riconnetterti. | Seleziona di nuovo **Connetti a Jira Cloud** e completa l&#39;autorizzazione Atlassian entro 10 minuti. |

## Crea biglietti Jira dalle opportunità {#create-tickets}

Puoi creare biglietti tra le sette opportunità seguenti:

* [Testo alternativo mancante](/help/documentation/opportunities/missing-alt-text.md)
* [Backlink interrotti](/help/documentation/opportunities/broken-backlinks.md)
* [Collegamenti interni interrotti](/help/documentation/opportunities/broken-internal-links.md)
* [Web vitals di base](/help/documentation/opportunities/core-web-vitals.md)
* [Problemi di accessibilità](/help/documentation/opportunities/accessibility-issues.md) (correggere le etichette ARIA)
* Contrasto colore
* [Problemi di accessibilità dei moduli](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

Negli esempi di questo articolo vengono utilizzati testo alt mancante, backlink interrotti e core web vitals. I passaggi sono gli stessi per le altre opportunità.

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### Creare un ticket {#create-a-ticket}

I passaggi sono gli stessi per ogni opportunità supportata.

1. Apri l’opportunità e seleziona uno o più problemi.
1. Seleziona **Crea ticket**.

   Se Jira non è connesso, nella pagina verrà visualizzato **Configura Jira**. Selezionala per aprire la sezione Jira in **Impostazioni**, quindi completa [Connetti Jira e imposta le impostazioni predefinite dei ticket](#configure-jira).

1. Nella finestra di dialogo **Crea ticket Jira**, controlla i dettagli del ticket. La finestra di dialogo è precompilata dai valori predefiniti e dai problemi selezionati.
1. Seleziona **Crea**.

La finestra di dialogo contiene i campi seguenti:

| Campo | Descrizione |
|---|---|
| **Nome ticket** | Il riepilogo del ticket. Obbligatorio. |
| **Tag** | Etichette aggiunte al ticket Jira. |
| **Progetto** | Il progetto Jira. Obbligatorio. |
| **Priorità** | La priorità del biglietto. |
| **Tipo di problema** | Il tipo di problema Jira. Obbligatorio. Seleziona prima un progetto. |
| **Epica (padre)** | Chiave di un&#39;epica padre, ad esempio `ASO-42`. |
| **Nome problema** e **Descrizione problema** | Una coppia per ogni problema selezionato. Modificali per regolare ciò che il ticket dice su ogni problema. |

Sites Optimizer crea il ticket e mostra &quot;Jira ticket created&quot;. La chiave Jira del ticket viene visualizzata come collegamento nella colonna **Collegamento ticket** dell&#39;elenco dei problemi. Seleziona il collegamento per aprire il ticket in Jira. I problemi senza ticket mostrano un trattino (-).

![Elenco dei problemi di testo alternativo mancante con la colonna Collegamento ticket che mostra la chiave del ticket Jira creato per un problema](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>Quando selezioni più di un problema, in Sites Optimizer viene creato **un ticket raggruppato** in cui sono elencati tutti i problemi selezionati. Non crea un ticket separato per ogni problema. Ogni problema può appartenere a un solo ticket. **Crea ticket** è disabilitato se non è selezionato alcun problema o se un problema selezionato presenta già un ticket. Cancella i problemi che già mostrano un collegamento ticket, quindi seleziona **Crea ticket**.

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

Nei campi **Descrizione problema** e **Descrizione** è possibile utilizzare Markdown, ad esempio `**bold**`, `*italic*`, `- bullets` ed elenchi numerati. Passa a **Anteprima** per controllare la formattazione.

Negli esempi seguenti vengono utilizzate opportunità che ogni cliente Sites Optimizer può utilizzare, in modo da visualizzare la stessa esperienza in qualsiasi piano. Il primo esempio crea un ticket per un problema, il secondo per diversi problemi contemporaneamente e il terzo mostra un ticket con un allegato di patch del codice.

### Esempio: crea un ticket per un problema {#example-single-issue}

Utilizza un ticket a emissione singola quando per una correzione è necessario il relativo proprietario o una data di scadenza. In questo esempio viene utilizzato **Testo alt mancante**.

1. Apri **Testo alternativo mancante** e seleziona un&#39;immagine.

   ![Opportunità di testo alternativo mancante con un&#39;immagine selezionata e l&#39;azione Crea ticket disponibile](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. Seleziona **Crea ticket**.
1. Nella finestra di dialogo **Crea ticket Jira**, mantieni il **nome ticket** precompilato, ad esempio `[ASO] Missing alt text – found on https://www.adobe.com/it/products/photoshop/generative-fill.html`, o modificalo.
1. Rivedi **Nome problema** e **Descrizione problema**. La descrizione elenca l&#39;**URL pagina**, l&#39;**URL immagine** e il **testo alternativo suggerito**.

   ![Crea una finestra di dialogo per ticket Jira per il testo alt mancante, che mostra il nome del ticket, il progetto, il tipo di problema e un blocco di problema](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. Seleziona **Crea**.

Il ticket Jira elenca la pagina interessata, seguita dal problema:

```markdown
**Affected pages:**
- https://www.adobe.com/it/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/it/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/it/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/it/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![Ticket Jira creato da un problema di testo alternativo mancante che mostra la pagina interessata, l&#39;URL dell&#39;immagine e il testo alternativo suggerito](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### Esempio: crea un ticket per più problemi {#example-multiple-issues}

Utilizza un ticket raggruppato quando un team risolve diversi problemi insieme. In questo esempio vengono utilizzati **collegamenti interrotti**.

1. Apri **Collegamenti interrotti** e seleziona diversi collegamenti precedenti.
1. Seleziona **Crea ticket**.
1. Nella finestra di dialogo **Crea ticket Jira**, controlla **Nome ticket**. Con diversi problemi selezionati, viene visualizzato il numero di pagine interessate, ad esempio `[ASO] Broken backlink found – 2 pages`. La finestra di dialogo mostra una coppia **Nome problema** e **Descrizione problema** per ogni backlink selezionato.

   ![Crea una finestra di dialogo per ticket Jira per i backlink interrotti che mostrano un nome di ticket e un blocco di problema per ogni backlink selezionato](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. Per ogni backlink, controlla l&#39;**URL di destinazione interrotto** e il **reindirizzamento suggerito**. Se disponibile, la descrizione include anche la **motivazione IA**. Se hai modificato il reindirizzamento suggerito nell’opportunità, il ticket utilizza l’URL modificato.
1. Seleziona **Crea**.

Sites Optimizer crea un ticket. Elenca le pagine di riferimento, seguite da una sezione per ogni backlink. Le linee orizzontali separano le sezioni:

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/it/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/it/shockwave/download/
```

![Ticket Jira creato da due backlink interrotti che mostrano le pagine di riferimento e una sezione per ogni backlink](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

Entrambi i backlink ora mostrano la stessa chiave Jira nella colonna **Ticket link**, perché appartengono a un ticket raggruppato.

![Elenco dei problemi di backlink interrotti con la stessa chiave del ticket Jira visualizzata nella colonna Collegamento ticket per i due backlink nel ticket](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### Esempio: un ticket con un allegato di patch del codice {#example-core-web-vitals}

Quando Sites Optimizer suggerisce una patch di codice per i problemi selezionati, la patch viene allegata al ticket Jira. Se vengono applicate più patch, queste vengono combinate in un unico file, in modo che gli sviluppatori possano rivedere e applicare le modifiche. Esempi comuni di vitali web di base.

1. Apri **Core Web Vitals** e seleziona le pagine da correggere.
1. Seleziona **Crea ticket**.
1. Nella finestra di dialogo, controlla il **nome ticket**, ad esempio `[ASO] Core Web Vitals issue – 2 affected pages`, e i dettagli di ogni pagina:

   * **Pagina**
   * **Problemi relativi al desktop**: le metriche non riuscite sul desktop, con i relativi valori.
   * **Problemi relativi ai dispositivi mobili**: metriche non riuscite su dispositivi mobili, con i relativi valori.
   * **Consigli**: le correzioni suggerite per la pagina.

   ![Crea una finestra di dialogo per ticket Jira per i core Web Vitals che mostra i campi dei ticket e, per una pagina interessata, i problemi del desktop, i problemi relativi ai dispositivi mobili e i consigli](./assets/jira-integration/cwv-dialog.png){align="center"}

1. Seleziona **Crea**.

Se viene suggerita una patch di codice per le pagine selezionate, questa verrà allegata al ticket come un singolo file `.diff`. Un ticket contiene al massimo un allegato, fino a 3 MB. Se non viene suggerita alcuna patch, Sites Optimizer crea comunque il ticket con i dettagli e le raccomandazioni, ma senza un allegato.

>[!NOTE]
>
>Se la patch di codice combinata per la selezione è più grande di 3 MB, non è possibile creare il ticket. Seleziona un numero inferiore di pagine e crea di nuovo il ticket.

![Ticket Jira creato da core Web Vitals con il file di patch del codice combinato nella sezione Allegati](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

Scarica il file `.diff` dal ticket Jira e applicalo all&#39;archivio del codice, ad esempio con `git apply`. Il file contiene la patch per ogni pagina selezionata:

![Il file di patch del codice combinato che mostra una modifica per ciascuna delle due pagine selezionate](./assets/jira-integration/cwv-diff-file.png){align="center"}

Rivedi le modifiche prima di unirle. Per ulteriori informazioni, vedere [Preparazione delle patch del codice](/help/documentation/opportunities/preparing-code-patches.md).

## Cosa contiene ogni ticket {#ticket-contents}

| Opportunità | Dettagli ticket |
|---|---|
| Testo alternativo mancante | Pagine interessate e, per ogni immagine, l’URL della pagina, l’URL dell’immagine e il testo alternativo suggerito. |
| Backlink interrotti | Pagine di riferimento e, per ogni backlink, l’URL di destinazione interrotto e il reindirizzamento suggerito. Se disponibile, la motivazione dell’intelligenza artificiale. |
| Collegamenti interni interrotti | Pagine di riferimento e, per ogni collegamento, l’URL di destinazione non funzionante e il reindirizzamento suggerito. Se disponibile, la motivazione dell’intelligenza artificiale. |
| Web vitals di base | Pagine interessate e, per ogni pagina, problemi del desktop, problemi relativi ai dispositivi mobili e consigli. Al ticket viene allegata una patch di codice suggerita. |
| Problemi di accessibilità (Correzione delle etichette ARIA), contrasto dei colori e problemi di accessibilità del Forms | URL interessati, descrizioni dei problemi, posizione del HTML difettoso e correzioni suggerite. Quando è disponibile una correzione del codice, questa viene allegata al ticket. |

## Risoluzione dei problemi di creazione dei ticket {#ticket-errors}

Se in Sites Optimizer viene visualizzato &quot;Impossibile creare il ticket Jira&quot;, verifica quanto segue:

* **Tipo di progetto e di problema**: il progetto e il tipo di problema selezionati esistono ancora in Jira e l&#39;account connesso può creare problemi in tale progetto.
* **Campi obbligatori**: il progetto Jira non richiede campi aggiuntivi non compilati da Sites Optimizer, ad esempio un campo obbligatorio personalizzato. Scegli un progetto o un tipo di problema senza campi obbligatori aggiuntivi oppure chiedi all’amministratore Jira di renderli facoltativi.
* **Priorità e elemento padre**: **Priorità** e **Epic (elemento padre)** corrispondono esattamente ai valori presenti nel sito Jira, incluse le maiuscole.
* **Dimensione allegato**: per i ticket con una patch di codice, la patch combinata è di almeno 3 MB. Seleziona un numero inferiore di problemi e riprova.
* **Stato connessione**: in **Impostazioni**, lo stato **Connetti a Jira Cloud** è **Connesso**. Se viene visualizzato **È necessaria una nuova autorizzazione**, selezionare **Riconnetti a Jira**.

## Domande frequenti {#faq}

+++Posso creare un ticket per ogni problema invece di un ticket raggruppato?

No. Se si selezionano più problemi, viene sempre creato un ticket raggruppato.

+++

+++Posso cambiare il tipo di progetto o di problema per un ticket?

Sì. Modifica **Progetto** o **Tipo di problema** nella finestra di dialogo **Crea ticket Jira**. La modifica si applica solo a quel biglietto. Per modificare le impostazioni predefinite per tutti i nuovi ticket, aggiorna **Impostazioni predefinite per la creazione dei ticket** in **Impostazioni**.

+++

+++Sites Optimizer mostra lo stato di un biglietto Jira?

Sites Optimizer mostra un collegamento al ticket Jira nella colonna **Ticket link** dell&#39;elenco dei problemi. Gestisci il ticket stesso, compresi stato, assegnatario e commenti, in Jira.

+++

+++Posso utilizzare il centro dati Jira o il server Jira?

No. L’integrazione supporta solo Jira Cloud.

+++

## Consulta anche {#also-see}

* [Impostazioni di Sites Optimizer](/help/documentation/settings.md)
* [Panoramica sulle opportunità](/help/documentation/opportunities/overview.md)
* [Preparazione delle patch del codice](/help/documentation/opportunities/preparing-code-patches.md)
