---
title: Verifica collegamenti interni verifica preliminare
description: Scopri l’audit dei collegamenti interni in Verifica preliminare per AEM Sites Optimizer.
badgePreflightSEO: label="Verifica preliminare - SEO" type="Caution" url="../seo.md" tooltip="Verifica preliminare - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
source-git-commit: b9b85a69fbf835d4e9e3268803f690b53e1d4e6e
workflow-type: tm+mt
source-wordcount: '1621'
ht-degree: 0%
---
# Verifica preliminare - Audit dei collegamenti interni

L&#39;audit di **Collegamenti interni** esamina i collegamenti presenti nella pagina che puntano al tuo sito. Il controllo di audit controlla ogni collegamento interno dalla pagina che stai modificando e contrassegna quelli interrotti, non sicuri o puntati da qualche parte che un visitatore non può seguire.

## Perché è importante

Un collegamento interno interrotto è un vicolo cieco per il lettore e una scansiona inutile per un motore di ricerca, che non passa alcun valore sulla pagina che doveva raggiungere. I collegamenti interni sono anche il tipo più semplice per rompere per errore: una pagina viene spostata o rinominata e ogni collegamento ad essa smette silenziosamente di funzionare. Poiché i collegamenti si trovano tutti sul tuo sito, puoi anche correggerli da solo.

## Controlli dell’audit

L’audit segnala un’opportunità per ogni collegamento interno che presenta uno dei seguenti problemi:

* **Collegamento interrotto:** il collegamento restituisce `Status 404`, `Status 405` o `Status 410` oppure reindirizza in un ciclo o più di 20 volte. Un collegamento che raggiunge uno di questi errori dopo un reindirizzamento viene segnalato nello stesso modo.
* **Collegamento non sicuro:** il collegamento utilizza `http://` invece di `https://`. Quando funziona la versione protetta dello stesso URL, la verifica preliminare offre il suggerimento.
* **URL editor:** il collegamento punta a un URL dell&#39;editor di AEM anziché alla pagina del contenuto. Il collegamento funziona durante l’authoring ed è questo che lo rende facile da ignorare, ma ogni visitatore arriva all’interfaccia di authoring. Verifica preliminare suggerisce l’URL del contenuto.
* **Frammento mancante:** il collegamento punta a un ancoraggio, ad esempio `#pricing`, che non è presente nella pagina di destinazione. La pagina si apre ancora, ma il lettore arriva in cima invece della sezione che intendevi, quindi è meno grave di un collegamento interrotto. Se la pagina presenta lo stesso ancoraggio con maiuscole e minuscole diverse, Verifica preliminare suggerisce l&#39;ancoraggio corretto. Se la pagina di destinazione stessa è danneggiata, viene invece segnalato come **collegamento interrotto**.
* **Collegamento non verificato:** La verifica preliminare non è in grado di stabilire se il collegamento funziona, pertanto richiede di controllare personalmente il collegamento anziché segnalarlo come interrotto. Ciò si verifica quando:
  * Il check-out genera un timeout o un errore di rete.
  * Il collegamento richiede l&#39;accesso: restituisce `Status 401` o reindirizza alla pagina di accesso.
  * Il collegamento restituisce `Status 403` (è possibile che non si disponga dell&#39;accesso alla pagina), `Status 429` (troppe richieste) o un errore del server, ad esempio `Status 500` o `Status 503`.
  * Il controllo di audit termina prima di completare il controllo del collegamento.
  * La verifica preliminare non richiede il collegamento perché non è sicuro, ad esempio un collegamento a un percorso di sistema di AEM come `/libs`.

Un collegamento che si risolve correttamente non viene contrassegnato, anche quando sono presenti più reindirizzamenti durante il percorso. Non è nemmeno un collegamento che reindirizza a un sito diverso, perché non è più un collegamento interno.

## Collegamenti selezionati

Un collegamento è interno quando il suo host è l’host della pagina che stai modificando. L’host è il nome di dominio più qualsiasi porta non standard. I collegamenti a qualsiasi altro host, incluso un sottodominio del sito, sono esterni. Il controllo di controllo [Collegamenti esterni](./external-links.md) li controlla.

Quando modifichi una pagina in un&#39;istanza Autore, un collegamento con un URL completo al sito pubblicato, ad esempio `https://www.example.com/en/page.html`, ha un host diverso. Il controllo di audit dei collegamenti esterni lo controlla.

Il controllo di audit ignora due tipi di collegamenti:

* Collegamenti di navigazione del sito, a meno che non siano inclusi. Vedi [Includi collegamenti di navigazione del sito](#include-site-navigation-links).
* Collegamenti che corrispondono a una voce in **URL da ignorare**. Vedi [Ignora URL specifici](#ignore-specific-urls).

## Controllo dei collegamenti

Il controllo di audit controlla i collegamenti dalla sessione di authoring, in modo da visualizzarli nel modo in cui hai effettuato l’accesso. Una pagina che esiste solo nell’istanza di authoring viene risolta correttamente invece di apparire interrotta. Poiché il sito è in esecuzione e si è connessi, un errore come `Status 404` indica un problema con la pagina collegata.

I collegamenti alla pagina che stai modificando, compresi i collegamenti a una sezione della stessa pagina, vengono controllati rispetto alla pagina acquisita dalla verifica preliminare. La verifica preliminare non carica nuovamente la pagina. In un sito Universal Editor, segue il reindirizzamento un collegamento alla pagina che include una voce nel foglio dei reindirizzamenti.

I collegamenti che AEM Link Checker ha già contrassegnato come non validi vengono inclusi nel controllo di audit, anche se l’editor rimuove il collegamento cliccabile dalla pagina. Vengono quindi ricontrollate anziché considerate attendibili, pertanto non viene segnalato un collegamento che da allora ha iniziato a funzionare.

Ogni collegamento arriva fino a 30 secondi. Un controllo che si interrompe non viene ritentato. Un controllo che raggiunge un errore di rete o un errore del server viene ripetuto una volta. Non è stato segnalato un collegamento che funziona al nuovo tentativo.

Un collegamento che la verifica preliminare non può controllare non interrompe il controllo di audit. Verifica preliminare dei report che si collegano come non verificati e verifica il resto. Il controllo di audit non può essere completato quando la sessione di accesso non è più valida, ad esempio quando ogni collegamento a cui l’istanza di authoring ha risposto ti chiedeva di accedere. Vedi [Audit non completati](../../audit-results.md#audits-that-could-not-be-completed).

Su un sito lento, il controllo di audit può richiedere alcuni minuti. Se il controllo di audit termina, i collegamenti già controllati mantengono i relativi risultati. I collegamenti che non hanno completato il controllo vengono segnalati come non verificati, non come passati.

Viene segnalata un’opportunità per ogni posizione in cui appare un collegamento, quindi un collegamento errato utilizzato in tre punti offre tre istanze da correggere, ciascuna delle quali evidenzia il proprio punto sulla pagina. Quando uno di questi punti presenta più di un problema, la verifica preliminare li mostra insieme su un&#39;unica scheda.

## Includi collegamenti di spostamento del sito

Per impostazione predefinita, il controllo dei collegamenti interni ignora i collegamenti di navigazione del sito. Questi collegamenti non vengono né controllati né segnalati. Un collegamento nel corpo della pagina viene comunque selezionato anche se lo stesso URL viene visualizzato anche in un menu.

Un collegamento conta come navigazione se il collegamento stesso o qualsiasi elemento precedente è un elemento `<nav>` o ha un attributo `role="navigation"`.

Per includere i collegamenti di navigazione nella successiva esecuzione del controllo:

1. Prima di avviare un controllo di audit o al termine di un&#39;esecuzione, apri **Opzioni** (icona dei dispositivi di scorrimento) nell&#39;intestazione Verifica preliminare. Se l&#39;icona dei cursori non è visibile, apri **Altre azioni** (**...**) e seleziona **Opzioni**.
1. Select **Mostra collegamenti di spostamento del sito**.
1. Select **Analizza pagina** per avviare un&#39;esecuzione oppure **Rianalizza** se i risultati sono già visualizzati.

![Il menu Opzioni verifica preliminare con l&#39;opzione Mostra collegamenti di navigazione del sito](./assets/internal-links/options-menu.png){align="center"}

**Mostra collegamenti di spostamento del sito** controlla i collegamenti ai controlli di controllo, non solo i risultati visualizzati.

La modifica dell’impostazione non avvia un controllo di audit né modifica i risultati già visualizzati sullo schermo. Quando tali risultati hanno utilizzato un&#39;impostazione diversa, viene visualizzato un punto in **Rianalizza**, con l&#39;etichetta **Rianalizza per applicare le nuove impostazioni**. Esegui nuovamente i controlli di audit per applicare la modifica o ripristina l’impostazione precedente per cancellare il punto.

Verifica preliminare salva l&#39;impostazione nel browser e la mantiene dopo la disconnessione. Le schede sullo stesso sito condividono l’impostazione. Per ignorare nuovamente i collegamenti di spostamento, deselezionare **Mostra collegamenti di spostamento del sito** prima della successiva esecuzione.

L’impostazione non è disponibile durante l’esecuzione dei controlli di audit.

## Ignora URL specifici

Alcuni collegamenti funzionano, ma il controllo di audit li segnala comunque. Ad esempio, un collegamento con un frammento gestito da JavaScript, ad esempio un percorso in un&#39;app a pagina singola, può essere segnalato come **frammento mancante**. Per interrompere la segnalazione di questi collegamenti, aggiungili a **URL da ignorare** nelle [impostazioni di verifica preliminare](../../audit-settings.md#internal-links-urls-to-ignore). Il controllo di audit non verifica, conteggia o segnala un collegamento che corrisponde a una voce.

Puoi impostare **URL da ignorare** per un sito o per l&#39;intera organizzazione se disponi dell&#39;autorizzazione. In breve:

* Immetti il percorso a cui è collegata la pagina. Su un sito AEM, questo è il percorso del contenuto, ad esempio `/content/site/en/page.html`. In un sito Universal Editor con Edge Delivery Services, corrisponde al percorso del sito, ad esempio `/en/page`.
* La corrispondenza è esatta e sensibile a maiuscole e minuscole. I caratteri jolly non sono supportati.
* La stringa di query e la barra finale vengono ignorate.
* Una voce senza un frammento ignora ogni collegamento a tale pagina. Una voce con un frammento, ad esempio `/page#pricing`, ignora solo i collegamenti con quel frammento.

Il controllo di audit dei collegamenti interni controlla solo i collegamenti all’host della pagina che stai modificando. Per interrompere il controllo dei collegamenti a un altro sito, aggiungi il dominio a **Domini per ignorare** per il controllo [Collegamenti esterni](./external-links.md).

Per tutte le regole, vedi [Collegamenti interni: URL da ignorare](../../audit-settings.md#internal-links-urls-to-ignore). Le impostazioni vengono applicate alla successiva esecuzione della verifica preliminare.

Per aprire queste impostazioni da Verifica preliminare, selezionare **Impostazioni collegamenti interni** (icona ingranaggio) alla fine del titolo del controllo nella pagina dei dettagli. Si aprono in una nuova scheda del browser.

## Filtrare i risultati

Nella pagina dei dettagli, utilizza il filtro accanto all&#39;intestazione **Istanze** per mostrare solo alcune delle opportunità:

| Filtro | Opportunità visualizzate |
|---|---|
| **Tutti** (impostazione predefinita) | Ogni opportunità |
| **Interrotto** | Collegamenti interrotti e URL dell’editor |
| **Verifica necessaria** | Collegamenti non sicuri, frammenti mancanti e collegamenti non verificati |

Un collegamento `http://` non sicuro la cui versione `https://` è interrotta ha due opportunità sulla stessa scheda. **Interrotto** mostra solo l&#39;opportunità di collegamento interrotto e **Verifica necessaria** mostra solo l&#39;opportunità di collegamento non sicuro. Per ulteriori informazioni, vedere [Istanze filtro](../../audit-results.md#filter-instances).

## Dove viene eseguito il controllo di audit

Il controllo di audit viene eseguito nell’Editor pagina di AEM Sites, nell’Editor universale, in Adobe Managed Services (AMS) e nell’authoring basato su documenti tramite Sidekick.

## Come risolvere

Quando il controllo di audit individua le opportunità, ciascuna di esse descrive il problema e la modifica consigliata e identifica il collegamento coinvolto. Utilizza **Evidenzia a pagina** per passare direttamente al collegamento nel contenuto e utilizza la sezione **URL corrente** per copiare l&#39;URL o aprirlo in una nuova scheda in modo da poter confermare il problema. Per informazioni su come esaminare e risolvere le opportunità, vedere [Risultati dell&#39;audit in Verifica preliminare](../../audit-results.md).
