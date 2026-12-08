---
title: Impostazioni di verifica preliminare
description: Scopri come configurare i controlli di verifica preliminare per un sito o per l’intera organizzazione in AEM Sites Optimizer.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: 4167e388698daeb09a6303b94f8fef3466c342c0
workflow-type: tm+mt
source-wordcount: '2412'
ht-degree: 0%
---
# Verifica preliminare impostazioni di controllo

![La pagina Impostazioni verifica preliminare con l&#39;audit Collegamenti interni è stata espansa e mostra gli URL da ignorare per il sito e per l&#39;organizzazione](./assets/audit-settings/hero.png){align="center"}

Alcuni controlli di verifica preliminare hanno impostazioni che modificano ciò che controllano, ad esempio i collegamenti da ignorare. Puoi gestire queste impostazioni in AEM Sites Optimizer, nella pagina **Impostazioni verifica preliminare**. Puoi impostarli per un singolo sito o per l’intera organizzazione, se disponi dell’autorizzazione necessaria. Vedere [Chi può modificare le impostazioni](#who-can-change-the-settings).

I seguenti controlli di audit hanno impostazioni:

| Audit | Impostazione | Effetto |
|---|---|---|
| [Collegamenti esterni](./opportunities/seo/external-links.md) | **Domini da ignorare** | I collegamenti a questi domini e ai relativi sottodomini non vengono verificati o segnalati. |
| [Collegamenti interni](./opportunities/seo/internal-links.md) | **URL da ignorare** | I collegamenti che corrispondono a queste voci non vengono controllati, conteggiati o segnalati. |
| [Ricerca termine](./opportunities/seo/term-search.md) | **Termini di ricerca** | Trova parole e frasi configurate, con sostituzioni consigliate facoltative. |

## Apri le impostazioni Verifica preliminare

1. Vai a [AEM Sites Optimizer](https://experience.adobe.com/sites-optimizer/home).
1. Select **Settings** (icona ingranaggio) nell&#39;area di navigazione a sinistra.
1. Nella scheda **Impostazioni verifica preliminare**, seleziona **Gestisci impostazioni**.

Viene visualizzata la pagina **Impostazioni verifica preliminare** per il sito selezionato in Sites Optimizer. Il testo sotto il titolo della pagina include il dominio del sito, in modo da poter vedere quale sito stai modificando.

Nella pagina sono elencati tutti i controlli di audit con impostazioni ed esecuzioni per questo sito. Se non viene eseguito un controllo di audit per il sito, le relative impostazioni non vengono visualizzate. Espandi un controllo di audit per visualizzarne e modificarne le impostazioni.

Se non viene eseguito alcun controllo di audit con le impostazioni per il sito, nella pagina viene visualizzato **Nessun controllo preliminare per il sito**. Per attivare un controllo di audit, contatta l’Assistenza clienti Adobe.

### Apri le impostazioni da Verifica preliminare

* **Tutti i controlli:** seleziona **Impostazioni** (icona ingranaggio) nell&#39;intestazione Verifica preliminare o in **Altre azioni** (**...**).
* **Un controllo di audit:** nella pagina dei dettagli **Collegamenti interni** o **Collegamenti esterni**, seleziona **Impostazioni collegamenti interni** o **Impostazioni collegamenti esterni** (icona ingranaggio) alla fine del titolo del controllo di audit. La pagina viene aperta con questo controllo di audit espanso.

La pagina viene aperta in una nuova scheda del browser, per il sito della pagina che stai modificando. Se appartieni a più organizzazioni, verrà aperta nell’ultima organizzazione utilizzata in Experience Cloud. Se il sito si trova in un&#39;altra organizzazione, passare a tale organizzazione e aprire nuovamente le impostazioni.

### Collegamento alle impostazioni della verifica preliminare

Per collegarsi direttamente alla pagina **Impostazioni verifica preliminare** di un sito, utilizzare il seguente URL. Sostituisci `<org>` con la tua organizzazione e `<site id>` con l&#39;ID del sito:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight
```

Per aprire la pagina con un controllo di audit già espanso, aggiungi il parametro `audit` con il nome del controllo di audit dalla tabella seguente. Ad esempio:

```
https://experience.adobe.com/#/@<org>/sites-optimizer/sites/<site id>/settings/preflight?audit=internal-links-preflight
```

| Audit | Valore di `audit` |
|---|---|
| Collegamenti esterni | `external-links-preflight` |
| Collegamenti interni | `internal-links-preflight` |
| **Ricerca termine** | `term-search` |

Senza il parametro `audit`, la pagina si apre con tutti i controlli di audit compressi. Lo stesso accade quando il valore non è nella tabella o quando il controllo di audit non viene eseguito per il sito. In questi casi, la pagina rimuove anche il parametro dall’URL.

## Chi può modificare le impostazioni

Chiunque possa visualizzare un sito può aprire la pagina **Impostazioni verifica preliminare**. Per modificare le impostazioni, è necessario disporre dei seguenti diritti di accesso. Per ulteriori informazioni, vedere [Gestire le autorizzazioni utente](../manage-permissions.md).

* **Sito:** la funzionalità **Configura** per il sito. Senza di esso, nella pagina viene visualizzato **È possibile visualizzare queste impostazioni, ma non si dispone dell&#39;autorizzazione per modificarle.** Se [gestione degli utenti e degli accessi](../manage-permissions.md#turn-on-user-and-access-management) non è attivata per la tua organizzazione, chiunque possa aprire la pagina potrà modificare le impostazioni per questo sito.
* **Organizzazione:** funzionalità **Configura** per il sito e accesso a livello di organizzazione che include **Configura**. Consulta [Ruoli a livello di organizzazione](../manage-permissions.md#organization-wide-roles-admin-console).

Quando è possibile modificare le impostazioni per questo sito ma non per l&#39;organizzazione, è possibile visualizzare le voci dell&#39;organizzazione, ma non è possibile modificarle. Nella pagina viene visualizzata una delle seguenti note per spiegare il motivo:

| Nota | Cosa fare |
|---|---|
| **È possibile modificare le impostazioni per questo sito, ma non per l&#39;organizzazione. Per ottenere l&#39;accesso, chiedere a un amministratore dell&#39;organizzazione.** | Chiedi a un amministratore della tua organizzazione l’accesso a livello aziendale. |
| **È possibile modificare le impostazioni per questo sito, ma non per l&#39;organizzazione. Per modificare le impostazioni dell&#39;organizzazione, contattare l&#39;Assistenza clienti Adobe.** | La gestione degli utenti e degli accessi non è attivata per la tua organizzazione, pertanto solo Adobe può modificare le impostazioni dell’organizzazione. Contatta l’Assistenza clienti Adobe. Vedere [Attivare la gestione degli utenti e degli accessi](../manage-permissions.md#turn-on-user-and-access-management). |
| **Impossibile verificare se è possibile modificare le impostazioni dell&#39;organizzazione. Riprova più tardi.** | Sites Optimizer: impossibile controllare l&#39;accesso. Ricarica la pagina in un secondo momento. |

## Impostazioni del sito e dell’organizzazione

Ogni impostazione dispone di due elenchi di voci:

* **Sito:** voci applicabili solo al sito che si sta modificando.
* **Organizzazione:** voci applicabili a ogni sito dell&#39;organizzazione.

Il controllo di audit utilizza entrambi gli elenchi insieme. Ad esempio, se l&#39;elenco delle organizzazioni ignora `example.com` e l&#39;elenco del sito ignora `example.org`, il controllo dei collegamenti esterni per il sito ignora entrambi i domini.

La pagina mostra le voci di entrambi gli elenchi in una tabella. La colonna **Ambito** mostra l&#39;elenco in cui si trova ogni voce:

| Ambito | La voce è in | Si applica a | **Si applica a** nella finestra di dialogo |
|---|---|---|---|
| **Sito** | Elenco per questo sito | Solo questo sito | **Sito** |
| **Organizzazione** | Elenco organizzazioni | Ogni sito dell’organizzazione | **Organizzazione** |
| **Organizzazione** e **Sito** | Entrambi gli elenchi | Ogni sito dell’organizzazione | **Organizzazione** |

La colonna successiva, denominata in base all&#39;impostazione, ad esempio **URL da ignorare**, mostra la voce. Se è possibile modificare la voce, la riga include anche i pulsanti di modifica e di rimozione.

Affinché **Domini ignorino** e **URL da ignorare**, si applicano le seguenti regole:

* Una voce per questo sito non può ripetere una voce dell&#39;organizzazione, perché la voce dell&#39;organizzazione si applica già a questo sito. La pagina mostra **Questa voce si applica già all&#39;organizzazione.**
* Quando si aggiunge una voce dell&#39;organizzazione già presente nell&#39;elenco del sito, la pagina rimuove la voce dall&#39;elenco del sito e ne informa l&#39;utente. Gli elenchi degli altri siti non vengono modificati.
* Una voce può trovarsi in entrambi gli elenchi se è stata salvata in entrambi in precedenza. Quando è possibile modificare le impostazioni dell&#39;organizzazione e modificare questa voce, la finestra di dialogo inizia da **Organizzazione** e la modifica sostituisce entrambe le copie.

**Termini di ricerca** utilizza colonne separate per **Testo di ricerca** e **Sostituzione consigliata**. Una voce del sito può ripetere un termine di ricerca dell’organizzazione per fornire una sostituzione diversa per quel sito. Vedi [Ricerca termine: termini di ricerca](#term-search-search-terms).

## Aggiunta, modifica e rimozione di voci

Per aggiungere una voce:

1. Espandi il controllo di audit.
1. Seleziona **Aggiungi**. Viene visualizzata una finestra di dialogo.
1. Immettere la voce.
1. Se puoi modificare le impostazioni dell&#39;organizzazione, scegli **Si applica a**: **Questo sito** (impostazione predefinita) o **Organizzazione**. In caso contrario, la voce si applica a questo sito.
1. Seleziona **Aggiungi**. Se la voce non è valida, la finestra di dialogo indica il motivo e non viene aggiunto nulla.

Una nuova voce mostra **Nuovo** nella parte superiore della tabella fino al salvataggio.

Per modificare una voce esistente, utilizzare i pulsanti nella riga corrispondente:

* Per modificare la voce, selezionare il pulsante di modifica (icona a forma di matita). Modificare la voce e selezionare **Applica**. Se puoi modificare le impostazioni dell&#39;organizzazione, puoi anche cambiare **Si applica a** per spostare la voce nell&#39;altro elenco.
* Per eliminare la voce, selezionare il pulsante Rimuovi (icona cestino).

È possibile modificare ed eliminare le voci dell&#39;organizzazione solo se è possibile modificare le impostazioni dell&#39;organizzazione.

Le modifiche non vengono salvate finché non selezioni **Salva**. Fino ad allora, il titolo del controllo di audit mostra **Modifiche non salvate**. Per annullare tutte le modifiche non salvate per il controllo di audit, seleziona **Elimina modifiche**.

## Salva le impostazioni

Select **Salva** per salvare le modifiche per un controllo di audit. Ogni controllo di audit ha il proprio pulsante **Salva**.

Se le modifiche includono voci dell&#39;organizzazione, **Salvare le modifiche per l&#39;organizzazione?** La finestra di dialogo richiede di confermare, perché le modifiche si applicano a ogni sito dell’organizzazione. Select **Salva** per continuare.

Al termine del salvataggio, nella pagina vengono visualizzate le **impostazioni di verifica preliminare salvate.**

Se un altro utente ha modificato le impostazioni dell’organizzazione durante la modifica, il salvataggio si interrompe e la pagina ricarica le impostazioni. Apportare di nuovo le modifiche e quindi salvare.

Le impostazioni vengono applicate alla successiva esecuzione della verifica preliminare. Non modificano i risultati già visualizzati nella verifica preliminare. Per applicare le nuove impostazioni a una pagina, selezionare **Rianalizza** in Verifica preliminare. Vedi [Risultati dell&#39;audit in Verifica preliminare](./audit-results.md#toolbar).

## Collegamenti esterni: domini da ignorare

I collegamenti a un dominio in **Domini da ignorare** e ai relativi sottodomini non vengono controllati e non vengono segnalati. Ad esempio, `example.com` ignora anche `www.example.com` e `blog.example.com`. Tuttavia, `www.example.com` non ignora `example.com`.

Immetti solo un nome di dominio:

* Non includere `https://`, un percorso, una porta, spazi o caratteri jolly come `*`.
* Includere almeno un punto, ad esempio `example.com`.
* Utilizza solo lettere, numeri, trattini e punti. Un trattino non può essere primo o ultimo tra due punti.
* Immettere un nome di dominio internazionalizzato nel relativo formato `xn--` (codice punycode). Ad esempio, immettere `bücher.example` come `xn--bcher-kva.example`.

Le lettere maiuscole diventano minuscole e viene rimosso un punto alla fine. Ogni elenco può avere fino a 200 domini.

Per ulteriori informazioni sul controllo di audit, vedere [Controllo dei collegamenti esterni](./opportunities/seo/external-links.md).

## Collegamenti interni: URL da ignorare

Il controllo dei collegamenti interni non verifica, conteggia o segnala un collegamento che corrisponde a una voce in **URL da ignorare**.

### Immetti una voce

Immetti il percorso a cui è collegata la pagina:

* In un sito AEM immettere il percorso del contenuto, ad esempio `/content/site/en/page.html`.
* In un sito che utilizza l&#39;editor universale con Edge Delivery Services, immettere il percorso del sito, ad esempio `/en/page`.

Gli spazi prima e dopo una voce vengono rimossi. Ogni elenco può contenere fino a 200 voci. Ogni voce può contenere fino a 2.048 caratteri, contando il percorso, `#` e il frammento.

### Confronto dei collegamenti

* **Esatta e con distinzione tra maiuscole e minuscole:** una voce corrisponde solo allo stesso percorso. I caratteri jolly non sono supportati.
* **Stringa di query e barra finale:** verranno ignorati. `/a` e `/a/` sono la stessa voce, ma `/a.html` è una voce diversa.
* **Pagina iniziale:** `/` ignora solo i collegamenti alla home page e non l&#39;intero sito.
* **Frammenti:** una voce senza un frammento ignora ogni collegamento a tale pagina. Una voce con un frammento, ad esempio `/page#pricing`, ignora solo i collegamenti con quel frammento.
Aggiungere il frammento quando viene gestito da JavaScript, ad esempio un percorso come `/app#/settings` o una scheda creata al caricamento della pagina. Il controllo **Frammento mancante** non segnala quindi un collegamento che funziona.
* **Caratteri codificati:** un carattere codificato e il carattere normale sono gli stessi. `/fr/%C3%A9t%C3%A9.html` e `/fr/été.html`, ad esempio, corrispondono. Un elemento `%`, `/`, `?`, `#` o uno spazio codificato, ad esempio `%20`, rimane codificato. Un `%` che non avvia un carattere codificato viene salvato come `%25`.
* **Segmenti con punti:** `.` e `..` segmenti risolti. Ad esempio, `/a/../b` è salvato come `/b`.
* **Host:** una voce con un host, ad esempio `https://www.example.com/a`, corrisponde solo ai collegamenti a tale host e porta. `http` e `https` sono uguali.
Il controllo di audit dei collegamenti interni controlla solo i collegamenti all’host della pagina che stai modificando. Pertanto, un&#39;immissione con un altro host di solito non ha alcun effetto. Per ignorare i collegamenti a un altro sito, aggiungi il dominio a [Domini per ignorare](#external-links-domains-to-ignore).

### Voci non valide

La pagina non aggiunge una voce e Sites Optimizer non la salva quando la voce:

* non ha un host e non inizia con `/`. `page.html`, `../page.html`, `?x` e `..`, ad esempio, non sono validi. Non vengono salvate come pagina iniziale.
* inizia con `//`.
* contiene uno spazio o un carattere di controllo nell’host, nel percorso o nel frammento. È consentito inserire uno spazio nella stringa query perché la stringa query viene ignorata.
* contiene una tabulazione o un&#39;interruzione di riga.
* contiene `*`, anche quando è codificato come `%2A`.
* contiene un nome utente o una password, ad esempio `user:password@`.
* utilizza uno schema diverso da `http` o `https`.
* ha un indirizzo IPv6 tra parentesi come host.
* ha un host internazionalizzato che non è in punycode.

### Avvisi quando si aggiunge una voce

Dopo aver aggiunto una voce, la pagina può mostrare un avviso nella sua riga. Un avviso indica quando:

* la pagina ha modificato la voce nella maschera che salva, ad esempio senza una stringa di query o una barra finale.
* la voce ha un host, quindi corrisponde solo ai collegamenti a tale host. Vedi **Host** in [Modalità di corrispondenza dei collegamenti](#how-links-are-matched).
* la voce comprende anche le voci già presenti nell&#39;elenco. Ad esempio, hai aggiunto `/my/page` mentre `/my/page#hello` è nell&#39;elenco. La pagina mantiene `/my/page#hello`, ma non ha più alcun effetto. Rimuovilo se non è più necessario.

La pagina non aggiunge una voce già coperta da una voce più ampia. Ad esempio, `/a` ignora già `/a#top` e `https://www.example.com/a`, pertanto non puoi aggiungerli. Per ignorare solo i collegamenti più stretti, rimuovere prima la voce più ampia.

Per ulteriori informazioni sul controllo di audit, vedere [Controllo dei collegamenti interni](./opportunities/seo/internal-links.md).

## Ricerca termini: termini di ricerca

Il controllo di ricerca dei termini individua le parole e le frasi in **Termini di ricerca** e consiglia la sostituzione configurata per ciascuno di essi. Le impostazioni di **Ricerca termine** vengono visualizzate solo quando il controllo di audit è abilitato per il sito.

### Aggiungi un termine di ricerca

1. [Aprire le impostazioni di verifica preliminare](#open-the-preflight-settings) ed espandere **Ricerca termine**.
1. In **Termini di ricerca**, seleziona **Aggiungi**.
1. Immettere **Testo di ricerca**, fino a 200 caratteri. Questo campo è obbligatorio. Gli spazi vuoti iniziali e finali vengono rimossi e gli spazi vuoti consecutivi diventano uno spazio singolo.
1. Facoltativamente, immettere un **sostituto consigliato**, fino a 500 caratteri. Lascia vuoto questo campo per chiedere agli autori di rivedere il testo corrispondente senza consigliare una formulazione specifica.
1. Se puoi modificare le impostazioni dell&#39;organizzazione, scegli **Si applica a**: **Questo sito** o **Organizzazione**.
1. Select **Aggiungi**, quindi **Salva** per il controllo di audit. Quando richiesto, conferma le modifiche a livello di organizzazione.

Ogni elenco supporta fino a 100 termini, pertanto un sito può utilizzare fino a 200 termini negli elenchi del sito e dell&#39;organizzazione. Sostituzione consigliata identica al testo di ricerca dopo il rifiuto della normalizzazione degli spazi. È consentita una sostituzione che modifichi solo le maiuscole, ad esempio `tbd` in `TBD`.

### Combinazione dei termini relativi al sito e all&#39;organizzazione

Il controllo di audit controlla i termini da entrambi gli elenchi. Il testo da cercare viene confrontato indipendentemente dal caso quando si combinano le voci:

* Un termine del sito non incluso nell&#39;elenco organizzazione aggiunge un altro termine da controllare.
* Una voce del sito con lo stesso testo di ricerca sostituisce la sostituzione consigliata dall&#39;organizzazione quando il sito fornisce una sostituzione.
* La sostituzione di un sito vuoto consente di mantenere la sostituzione dell&#39;organizzazione. La tabella identifica la sostituzione come ereditata.
* Se si rimuove una voce del sito, viene ripristinata la voce dell&#39;organizzazione, se presente. Non impedisce all’audit di controllare tale termine dell’organizzazione.

Utilizza i pulsanti Modifica e Rimuovi per modificare le voci esistenti, quindi seleziona **Salva**. Le impostazioni vengono applicate alla successiva esecuzione della verifica preliminare. Select **Rianalizza** per controllare una pagina con i termini salvati.

Non esistono termini incorporati. Se entrambi gli elenchi sono vuoti, un controllo di ricerca dei termini abilitato viene visualizzato come passato perché non c’è nulla da cercare.

Per regole di corrispondenza e indicazioni sulla risoluzione dei risultati, consulta [Controllo ricerca termini](./opportunities/seo/term-search.md).
