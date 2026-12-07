---
title: Come si ottimizza un sito web per gli agenti di intelligenza artificiale personali?
description: Scopri come aiutare gli agenti di intelligenza artificiale personali ad accedere, leggere e utilizzare il tuo sito web e come testarne l’avanzamento.
role: Developer, User
level: Beginner, Intermediate, Experienced
last-substantial-update: 2026-12-04
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2331'
ht-degree: 1%
---
# Come si ottimizza un sito web per gli agenti di intelligenza artificiale personali?

Da **Quentin Yacoub**, specialista SEO/GEO

Per ottimizzare un sito web per gli agenti di intelligenza artificiale personali, assicurati che gli agenti possano raggiungere le pagine, leggere i contenuti chiave anche quando non eseguono JavaScript e utilizzare i pulsanti e i moduli. La lezione di ASO University definisce questo lavoro Personal Agent Optimization (PAO), un nuovo termine piuttosto che uno standard di settore. PAO si basa sull’ottimizzazione SEO (Search Engine Optimization) e GEO (Generative Engine Optimization), in quanto un agente deve ancora trovare prima il sito. Ciò che cambia è il modo in cui misuri il successo: in base all’attività che l’agente completa, come una prenotazione o un acquisto, non in base a un clic o a una citazione.

**In questa pagina**

* [Cos’è l’ottimizzazione degli agenti personali (PAO)?](#what-is-pao)
* [Quali sono le differenze tra PAO e SEO?](#pao-vs-seo-geo)
* [Come puoi assicurarti che gli agenti possano raggiungere il tuo sito?](#access)
* [Come puoi assicurarti che gli agenti possano leggere i tuoi contenuti?](#read)
* [Come si aiutano gli agenti a utilizzare i pulsanti e i moduli?](#interact)
* [Dove dovresti iniziare?](#where-to-start)
* [Come può essere d’aiuto AEM Sites Optimizer?](#how-sites-optimizer-helps)
* [Domande frequenti](#faq)
* [Documentazione correlata](#related-documentation)

## Elementi principali da ricordare

* Gli agenti personali non si limitano a leggere il tuo sito. La utilizzano per terminare un’attività per qualcuno, quindi il successo è l’attività completata, ad esempio una prenotazione o un acquisto.
* La maggior parte dei problemi si suddivide in tre aree: l’agente non può raggiungere la pagina, non può vedere il contenuto o non può utilizzare i pulsanti e i moduli.
* Il lavoro di accessibilità aiuta agenti e persone, ma un buon punteggio di accessibilità non dimostra che gli agenti abbiano successo. Verifica i tuoi percorsi chiave con agenti reali.

## Cos’è l’ottimizzazione degli agenti personali (PAO)? {#what-is-pao}

L’ottimizzazione degli agenti personali (Personal Agent Optimization, PAO) è il lavoro di rendere il tuo sito web facile da trovare, accedere, leggere e utilizzare per gli agenti personali, in modo che possano completare il compito che sono venuti a fare. Un agente personale è un assistente di intelligenza artificiale che prende un obiettivo da una persona, come prenotare un tavolo o acquistare un prodotto, e lo completa sul web per loro. Il termine deriva dal presentatore della lezione dell&#39;Università ASO. È una novità, non ancora uno standard di settore.

PAO è più semplice da seguire nell’ordine in cui lavora un agente:

1. **Trova.** L&#39;agente trova il sito quando esegue ricerche sul Web. Questo è il lavoro di SEO e GEO.
1. **Accesso.** L’agente raggiunge le pagine senza blocchi, sfide o viceversa.
1. **Letto.** L&#39;agente visualizza il contenuto, inclusi prezzi e date.
1. **Interagire.** La ricerca, i pulsanti e i moduli funzionano per l’agente.
1. **Traccia.** Puoi vedere quali agenti visitano e dove falliscono.

Accesso, Lettura e Interazione sono le funzionalità principali. Ciò che conta è il risultato a cui conducono: una prenotazione, un abbonamento, una risposta o un acquisto.

![Diagramma di ottimizzazione agente personale in ordine. Prima: trova, dove gli agenti trovano il tuo sito quando effettuano ricerche sul web, che è l’attività di SEO e GEO. Quindi il core, tre passaggi: Accesso, in cui gli agenti raggiungono il sito senza blocchi, sfide o vicoli ciechi; Lettura, in cui gli agenti visualizzano il contenuto, i prezzi e le date; e Interazione, in cui ricerca, pulsanti e moduli funzionano per gli agenti. Il nucleo termina con un&#39;attività completata: una prenotazione, un abbonamento, una risposta o un acquisto. Dopo: tenere traccia delle visite degli agenti e delle relative posizioni non riuscite.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-1-pao-in-order.png){width="66%" align="center"}

*La ricerca del sito viene eseguita prima, ma i tre passaggi principali determinano se l&#39;agente completa l&#39;attività.*

## Quali sono le differenze tra PAO e SEO? {#pao-vs-seo-geo}

PAO non sostituisce SEO o GEO. Si basa su di loro, perché un agente deve trovare il tuo sito e leggerlo prima di poter agire. La differenza è chi utilizza il sito e cosa ottieni quando funziona.

| | SEO | GEO | PAO |
|---|---|---|---|
| Chi utilizza il sito | Motori di ricerca | Motori generativi | Agenti personali |
| Cosa fanno | Scansionare, indicizzare e classificare le pagine | Leggi le pagine e citale in una risposta | Utilizza il tuo sito per completare un&#39;attività |
| Su cosa si basa | Pagine che possono essere scansionate e indicizzate | Contenuto leggibile, strutturato e quotabile | Accesso, funzionamento degli agenti di interfaccia e protocolli degli agenti |
| Che cosa si vince | Un clic | Una citazione | Una prenotazione, un acquisto o un abbonamento |

Il lavoro di ricerca e contenuto che già esegui viene trasferito. La novità consiste nel permettere agli agenti di passare e fornire loro un&#39;interfaccia in grado di operare.

## Come puoi assicurarti che gli agenti possano raggiungere il tuo sito? {#access}

L’accesso inizia con una decisione: quali agenti desideri accogliere? Il blocco di alcuni agenti è una scelta valida, purché la configurazione applichi effettivamente la scelta effettuata.

Nell’esperienza del presentatore, il bloccante più comune oggi non è robots.txt. Si tratta della rete CDN (Content Delivery Network) o del firewall. La stessa guida di OpenAI rileva inoltre che i firewall possono [bloccare o interrompere il browser cloud](https://developers.openai.com/commerce/agent-access). Tre situazioni da verificare:

| Cosa si mette in mezzo | Cosa fare |
|---|---|
| **Una sfida bot.** Una sfida CAPTCHA o JavaScript interrompe il browser dell’agente prima del caricamento della pagina. | Dai il benvenuto agli agenti tramite la rete CDN e il firewall. |
| **Impostazione predefinita non scelta.** Dal 15 settembre 2026, [i nuovi domini Cloudflare bloccano i bot classificati come agenti o di formazione sulle pagine che visualizzano annunci](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/), mentre i bot di ricerca rimangono consentiti. I clienti possono modificare l’impostazione. | Controlla le impostazioni del bot AI della tua rete CDN. |
| **Regola per un nome che nessuno invia.** Alcuni agenti personali navigano con un normale agente utente di Chrome, quindi le regole robots.txt scritte per il nome di un agente non vengono considerate. | Non fare affidamento solo su robots.txt. |

### Controllo rapido: trova gli agenti nei registri

Ecco una vera richiesta dell’agente Dots di OpenAI, tratta dai registri del sito di test del presentatore di novembre 2026:

```text
GET /barista-one -> 200
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ... Chrome/156.0.0.0 Safari/537.36
Signature-Agent: "https://chatgpt.com"
```

L’agente utente si presenta come un normale browser Chrome su Linux, pertanto una regola che cerca un nome bot OpenAI non corrisponderebbe a esso. L&#39;intestazione `Signature-Agent` è ciò che la rende disponibile: OpenAI [documenti](https://developers.openai.com/commerce/agent-access) che le richieste provenienti dal browser cloud di ChatGPT possono contenere una firma con questa intestazione. Quindi controlla il codice di stato restituito dal sito. Un 200 significa che l&#39;agente è passato. Un 403 significa che è stato bloccato.

## Come puoi assicurarti che gli agenti possano leggere i tuoi contenuti? {#read}

Una volta che un agente entra, deve vedere il tuo contenuto. Alcuni agenti leggono prima il HTML non elaborato, senza eseguire JavaScript. Se la pagina carica contenuti chiave, come il prezzo, con JavaScript, tale HTML può essere una shell vuota:

```html
<body>
  <div id="root"></div>
  <script src="/app.js"></script>
</body>
```

Per un agente che legge solo questo HTML, la pagina non contiene alcun prodotto, nessun prezzo e nessun pulsante. Nel test del presentatore, Meta Muse ha impiegato il doppio per trovare un prezzo caricato da JavaScript.

Per rendere il contenuto leggibile:

* **Eseguire il rendering delle pagine chiave sul server o utilizzare pagine statiche** in modo che il contenuto sia in HTML dall&#39;inizio.
* **Mantieni visibile il contenuto chiave senza che sia presente un account di accesso, una bacheca dei cookie o un elemento interstiziale**.
* **Utilizzare intestazioni chiare e scrivere i prezzi e le date come testo** in modo che i dettagli siano facili da trovare.

## Come si aiutano gli agenti a utilizzare i pulsanti e i moduli? {#interact}

Per agire, gli agenti che utilizzano un browser leggono la struttura di accessibilità della pagina. Questa è la struttura utilizzata dagli utenti che leggono lo schermo: il ruolo di ogni elemento, ad esempio pulsante o casella di testo, e il suo nome, ad esempio &quot;Aggiungi al carrello&quot;. Questo rende l&#39;accessibilità la scommessa più sicura e aiuta prima le persone.

I nomi devono corrispondere alle funzioni di ogni pulsante. Nel test condotto dal presentatore con quattro agenti personali nel novembre 2026, ogni agente ha dovuto aggiungere un prodotto al carrello:

* **Nomi scambiati.** Quando il pulsante del carrello è stato chiamato &quot;Aggiungi alla lista dei desideri&quot; e il pulsante della lista dei desideri &quot;Aggiungi al carrello&quot;, gli agenti hanno fatto clic sulla lista dei desideri prima in 5 di 10 esecuzioni. Tutti e cinque hanno ancora il prodotto nel carrello, ma su un pulsante Paga o Elimina, un clic sbagliato non può essere annullato.
* **Nessun nome.** Quando i pulsanti delle icone non avevano alcun nome, gli agenti hanno fatto clic sulla lista dei desideri prima in 0 di 12 esecuzioni.

È un piccolo test, ma la lezione è chiara: un nome sbagliato può essere peggio di nessun nome. Un nome mancante non è la correzione, però. Gli agenti possono indovinare da un’icona, ma gli assistenti vocali non possono.

![Diagramma illustrativo di due pulsanti icona, un carrello e un cuore, denominato tre modi diversi nella lettura degli agenti di codice. Nomi scambiati: il pulsante del carrello si chiama Aggiungi alla lista dei desideri e il pulsante del cuore Aggiungi al carrello. Nel test del presentatore, gli agenti hanno fatto clic sulla lista dei desideri prima in 5 esecuzioni su 10. Nessun nome: nessun pulsante ha un nome e gli agenti hanno fatto clic sulla lista dei desideri prima in 0 di 12 esecuzioni, ma gli assistenti vocali non possono indovinare il nome di un pulsante dalla sua immagine. Nomi corrispondenti: il pulsante del carrello è denominato Aggiungi al carrello e il pulsante del cuore Aggiungi alla lista dei desideri, che funziona per gli agenti e per gli assistenti vocali.](assets/how-to-optimize-websites-for-personal-ai-agents/fig-3-wrong-label.png){width="66%" align="center"}

*Un nome errato può fuorviare un agente se non un nome e solo un nome corrispondente funziona anche per gli assistenti vocali.*

Altre tre cose possono essere d&#39;intralcio:

* **Pulsanti di sola icona.** Assegna a ogni pulsante e collega un nome chiaro che corrisponda a quello utilizzato.
* **Popup.** Nel benchmark WebMCP del presentatore a ottobre 2026, un banner di cookie ha bloccato Gemini. Tenere i popup lontani dai pulsanti di cui gli agenti hanno bisogno.
* **Forms senza etichette.** I campi senza etichetta visibile lasciano l’agente in grado di indovinare cosa digitare. Assegna a ogni campo un’etichetta visibile.

Tieni presente un limite: i punteggi di accessibilità controllano i prerequisiti, non i risultati. Un buon punteggio mostra che le nozioni di base sono presenti, non che un agente possa completare l’attività. Verifica i tuoi percorsi chiave con agenti reali.

## Dove dovresti iniziare? {#where-to-start}

1. **Controlla l&#39;accesso.** Assicurati che gli agenti possano raggiungere il tuo sito senza blocchi CDN, problemi con i bot o contenuti solo per JavaScript.
1. **percorsi di chiavi di prova.** Esegui le attività più importanti con agenti reali e osserva dove si bloccano. Le correzioni apportate all’accessibilità consentono di rimuovere molti blocchi.
1. **Esperimento, quindi misura.** Prova ciò che non è ancora stato provato, come le versioni Markdown delle tue pagine, llms.txt o WebMCP, e misura ciò che ciascuno porta.
1. **Agenti di tracciamento.** Combina analisi, file solo agente e registri CDN. Nessuno di loro vede tutto da solo.

Gli agenti stanno cambiando rapidamente, quindi continua a testare ciò che funziona sul tuo sito.

## Come può essere d’aiuto AEM Sites Optimizer? {#how-sites-optimizer-helps}

AEM Sites Optimizer può aiutarti con diversi di questi passaggi, dalla risoluzione dei problemi di accessibilità ai test di preparazione del sito per gli agenti personali.

### Opportunità dei problemi di accessibilità

L&#39;[opportunità di problemi di accessibilità](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) individua i problemi di accessibilità nel sito e li mappa in base alle linee guida per l&#39;accessibilità dei contenuti Web (WCAG). Per ogni problema, mostra la linea guida, l&#39;impatto sugli utenti, gli elementi che non riescono e la loro posizione sulla pagina, con suggerimenti generati dall&#39;intelligenza artificiale in **Come risolvere il problema**. La distribuzione automatica delle correzioni richiede Sites Optimizer Ultimate. In caso contrario, **Richiedi approvazione** invia all&#39;amministratore del sito AEM un&#39;e-mail con i dettagli della correzione.

### Ottimizzazione agente personale (beta)

L’ottimizzazione dell’agente personale è disponibile in versione beta per i clienti di co-innovazione. Mostra quali agenti personali visitano il tuo sito e dove non riescono, valuta quanto è pronto il tuo sito quando un agente reale testa le tue attività chiave e suggerisce una correzione per ogni problema che trova. La scheda **Preparazione** suddivide il punteggio nelle stesse aree trattate in questo articolo: Accesso, Lettura e Interazione, più un punteggio di **Test agente**.

![Pagina Ottimizzazione agente personale in AEM Sites Optimizer, nella scheda Preparazione, per il sito demo frescopa.coffee, contrassegnato come Dati di esempio. Un punteggio di preparazione di 51 su 100 deriva da un test di Muse con 5 attività il 12 novembre 2026. Il punteggio è suddiviso in Access 14.4 su 25, Read 15.5 su 25, Interact 6.2 su 25 e Agent test 15 su 25. Una nota indica che Muse ha completato 2 delle 5 attività nell&#39;ultimo test, con un collegamento a 19 correzioni ad alta priorità.](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png){align="center"}

*Scheda Preparazione in Ottimizzazione agente personale (beta). frescopa.coffee è il sito demo di Adobe e i numeri sono dati di esempio. [Visualizza la schermata completa](assets/how-to-optimize-websites-for-personal-ai-agents/how-to-optimize-websites-for-personal-ai-agents-01-pao-readiness.png).*

Per vedere quanto è pronto il tuo sito per gli agenti personali, esegui la [verifica gratuita su sitesoptimizer.live](https://sitesoptimizer.live/). Immetti il dominio; non è necessario alcun accesso.

## Domande frequenti {#faq}

### Puoi far entrare gli agenti personali senza far entrare tutti i bot?

Sì, se la rete CDN o il firewall sono in grado di controllare chi ne fa richiesta. Poiché alcuni agenti utilizzano un normale agente utente del browser, una regola basata solo sull’agente utente non può escluderli. Alcuni agenti firmano le richieste con Web Bot Auth, una firma che la rete CDN può verificare. OpenAI, ad esempio, [documenti](https://developers.openai.com/commerce/agent-access) che consentono la firma delle richieste dal browser cloud di ChatGPT e che Akamai, Cloudflare, HUMAN e Vercel verifichino automaticamente tali firme. Cloudflare consente inoltre di [gestire il traffico di IA per categoria](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/): Ricerca, agente e formazione.

### Hai bisogno di llms.txt o WebMCP?

Non necessariamente. Entrambi valgono la pena di essere testati, ma nessuno dei due è ancora provato. [llms.txt](https://llmstxt.org/) è una proposta per un file Markdown che consente agli agenti di utilizzare un sito Web e suggerisce inoltre di offrire versioni Markdown delle pagine. [WebMCP](https://webmachinelearning.github.io/webmcp/) è una bozza di API JavaScript di un gruppo della community W3C che consente a un sito Web di offrire le proprie funzionalità agli agenti come strumenti che possono chiamare. Considera entrambi come esperimenti: aggiungine uno, quindi misura quali cambiamenti avvengono.

## Documentazione correlata {#related-documentation}

* [Inizia a usare AEM Sites Optimizer](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Opportunità dei problemi di accessibilità](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Linee guida per l’accessibilità dei contenuti web (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentazione per gli sviluppatori OpenAI: accesso agente](https://developers.openai.com/commerce/agent-access)
* [Registro modifiche Cloudflare: nuove opzioni per gestire il traffico AI](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
* [La proposta llms.txt](https://llmstxt.org/)
* [Specifiche bozza WebMCP](https://webmachinelearning.github.io/webmcp/)

## Informazioni sull’autore

**Quentin Yacoub**, specialista SEO/GEO

Quentin Yacoub è uno specialista SEO e GEO che lavora come esperto di domini con il team di progettazione di AEM Sites Optimizer.
