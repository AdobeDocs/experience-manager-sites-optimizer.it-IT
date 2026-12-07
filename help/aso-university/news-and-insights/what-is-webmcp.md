---
title: Cos’è WebMCP
description: Scopri come WebMCP consente agli agenti di intelligenza artificiale personali di utilizzare direttamente gli strumenti del sito web, come si differenzia da MCP e come prepararsi per le interazioni guidate da agenti.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 418
last-substantial-update: 2026-12-04
jira: KT-23352
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2141'
ht-degree: 0%
---
# Cos’è WebMCP

Da **Quentin Yacoub**, specialista SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509210/?captions=ita&learn=on&enablevpops)

WebMCP è uno standard web proposto che consente a una pagina web di pubblicare strumenti che gli agenti personali possono chiamare direttamente, invece che
facendo clic sulla pagina nel modo desiderato. È in fase di incubazione nella community W3C Web Machine Learning
Gruppo ed è ancora sperimentale. Oggi funziona nei browser basati su Chromium tramite prove di origine e nel ChatGPT
browser incorporato dell’app desktop. Per la maggior parte dei siti, il punto di partenza migliore è un sito accessibile e uno strumento di sola lettura
sulla ricerca o sul filtro più utile. In AEM Sites Optimizer, il
[Integrazione WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration), in versione beta, consiglia
È molto probabile che gli strumenti WebMCP per le pagine vengano utilizzati dagli agenti personali.

## Elementi principali da ricordare

* WebMCP consente a una pagina di comunicare agli agenti personali le azioni offerte, in modo che un agente possa chiamare uno strumento invece di indovinarlo
tramite l’interfaccia di.
* WebMCP viene eseguito nel browser del visitatore e si integra con MCP, che collega le piattaforme AI server.
* Gli strumenti di sola lettura sono il punto più sicuro da cui iniziare. Qualsiasi strumento che cambia qualcosa deve chiedere alla persona di confermare.
* WebMCP è sperimentale e il supporto è prima Chromium, quindi un sito accessibile conta ancora di più.

## Perché gli agenti personali lottano con i siti web oggi?

Gli agenti personali non rispondono più solo alle domande. Cercano, confrontano prodotti e prenotano articoli per le persone che li usano,
su siti web progettati per gli occhi umani. Per utilizzare una pagina, in genere un agente esamina le schermate e legge la pagina
o legge la struttura di accessibilità, ovvero la versione strutturata della pagina utilizzata dagli assistenti vocali. Poi funziona
quale controllo utilizzare, fa clic, scorre, controlla nuovamente la pagina e la ripete.

Ognuno di questi passaggi richiede tempo e denaro, e ognuno ha la possibilità di sbagliare qualcosa. Un errore di lettura
un filtro o un menu nascosto può essere sufficiente a impedire il completamento dell&#39;intera operazione.

## Cos’è WebMCP?

WebMCP consente a una pagina web di pubblicare strumenti che gli agenti personali possono chiamare direttamente. Uno strumento è una funzione già nota al sito
come eseguire, ad esempio una ricerca di prodotto, descritta in un modo che un modello di intelligenza artificiale può comprendere.

WebMCP è uno standard proposto, non completo. Il gruppo della community W3C Web Machine Learning lo sta incubando come
uno standard web aperto. In pratica, consente all’interfaccia di funzionare come un’API per gli agenti personali senza dover generare e
mantenerne uno separato.

## Cosa cambia quando una pagina offre uno strumento?

Prendi un esempio: un agente personale che fa acquisti per scarpe da corsa di taglia 42 sotto i 120 $.

| Senza WebMCP | Con WebMCP |
|---|---|
| L’agente personale carica la pagina, trova i filtri, fa clic su una dimensione, quindi su un prezzo, scorre i risultati e controlla nuovamente la pagina. | La pagina comunica all&#39;agente di disporre di uno strumento denominato `search_products`. L’agente la chiama una volta con una query, una dimensione e un prezzo massimo. |
| Ogni passaggio dipende dall’agente personale che interpreta un’interfaccia creata per le persone. | L&#39;agente ottiene indietro i risultati strutturati: nomi dei prodotti, prezzi e azioni. |

L’attività è la stessa. La differenza è che l&#39;agente personale chiede al sito esattamente ciò di cui ha bisogno invece di lavorare
nella pagina, un clic alla volta.

## Cosa dice uno strumento WebMCP a un agente personale?

Uno strumento WebMCP fornisce all’agente personale tre tipi di informazioni:

* **Nome e descrizione.** La descrizione è scritta per un modello, non per una persona. Funziona come un meta
description for AI: l&#39;agente personale la legge per decidere se lo strumento si adatta all&#39;attività.
* **Parametri.** Una definizione strutturata di ciò che l’agente personale può richiedere, ad esempio una query di ricerca, una dimensione o un valore massimo
prezzo.
* **Suggerimenti di sicurezza.** Uno strumento può dichiarare di leggere solo i dati, in modo che gli agenti personali possano chiamarli senza chiedere alla persona
prima. Uno strumento che registra, acquista o invia qualcosa deve essere contrassegnato come consequenziale e chiedere alla persona di confermare.
Gli agenti trattano questi suggerimenti come affermazioni fatte dal sito, non come prova, e applicano comunque la propria conferma
regole.

Gli sviluppatori dichiarano gli strumenti in JavaScript. Chrome supporta inoltre un&#39;opzione dichiarativa che consente di trasformare un modulo di HTML esistente
in uno strumento; il W3C explain descrive ancora tale approccio basato su moduli come nell’esplorazione.

## Quali sono le differenze tra WebMCP e MCP?

MCP, Model Context Protocol, connette una piattaforma di intelligenza artificiale al back-end di un servizio. WebMCP porta gli strumenti nella pagina web
stesso.

| | MCP | WebMCP |
|---|---|---|
| Dove viene eseguito | Sui server, connessi a una piattaforma di intelligenza artificiale | Nella pagina web, nel browser del visitatore |
| Cosa riutilizza | Un’integrazione separata creata e mantenuta | Il codice già in esecuzione sul sito |
| Stato di accesso e utente | Gestito dall’integrazione stessa | La sessione a cui il visitatore ha già effettuato l’accesso |
| Cosa vede la persona | Una conversazione con l’app di intelligenza artificiale | Aggiornamento della pagina durante il lavoro dell’agente personale |

I due non sono rivali. WebMCP è progettato per integrare MCP, non per sostituirlo, e un sito può supportare entrambi.

## Per cosa si può utilizzare WebMCP?

È utile pensare in due direzioni: dalla lettura dei dati all’azione, e da semplice a complesso.

| Livello | Esempi | Strumento di esempio | Cosa serve |
|---|---|---|---|
| Inizia qui: ricerca contenuti | Blog, sito di notizie, documentazione di aiuto | `search_news(query)` | Sola lettura. Un indice statico del contenuto può essere sufficiente. |
| Azioni luce | Modulo lead o contatto, richiesta preventivo | `request_quote(name, email, need)` | Invia informazioni ma non acquisti o prenotazioni. |
| Dati live | Ricerca prodotti con filtri, livelli di stock, date di apertura | `search_products(query, size, maxPrice)` | Sola lettura, ma richiede le tue API live. |
| Flussi ad alta quota | Carrello, prenotazione, azioni account, pagamento | `checkout(cartId)` | Una sessione di accesso e una conferma esplicita. Il pagamento viene spesso restituito alla persona o a un protocollo commerciale dedicato. |

Più ci si sposta verso le azioni, gli utenti connessi e il pagamento, più attenzione è necessario per uno strumento.

## Quanto WebMCP aiuta gli agenti personali?

A ottobre 2026 il team Forms di Adobe Experience Manager (AEM) ha gestito un benchmark controllato su un campione di vantaggi
applicazione. Rispetto al clic e alla digitazione con script, il completamento del modulo tramite gli strumenti WebMCP ha richiesto:

* **85% di tempo di esecuzione in meno:** mediana di 4,25 secondi anziché 28,09 secondi.
* **71% di passaggi in meno:** 5 interazioni invece di 17.

Il test ha riguardato 6 scenari con 3 esecuzioni ciascuno, ha utilizzato dati sintetici ed escluso il tempo che un modello impiega a riflettere. It
è un modulo campione in un test controllato, non una misura dei risultati su un sito attivo. Mostra la direzione: a
uno strumento strutturato è più semplice da utilizzare per un agente personale rispetto a una pagina creata per gli occhi umani.

## Qual è la situazione attuale di WebMCP?

WebMCP è passato da una proposta all&#39;uso reale in circa un anno:

* **Agosto 2025:** ingegneri di Microsoft e Google pubblicano il primo esplicatore WebMCP.
* **Settembre 2025:** il gruppo della community W3C Web Machine Learning aggiunge WebMCP al proprio statuto, in modo che possa essere sviluppato come
apri web standard.
* **25 agosto 2026:** OpenAI annuncia il supporto di WebMCP nell&#39;app desktop ChatGPT.

Supporto a novembre 2026:

| Browser o agente personale | Stato |
|---|---|
| Google Chrome | Prova di origine da Chrome 149. Gli sviluppatori possono inoltre attivare WebMCP localmente con un flag Chrome. |
| Microsoft Edge | Prova di origine da Edge 150. |
| App desktop ChatGPT | Nel browser incorporato dell’app, ChatGPT Work e Codex possono individuare e utilizzare gli strumenti WebMCP di una pagina, che OpenAI chiama strumenti del sito. |
| Firefox | La [posizione](https://github.com/mozilla/standards-positions/issues/1412) di Mozilla è neutra. |
| Safari | WebKit [si oppone](https://github.com/WebKit/standards-positions/issues/670) alla proposta. |

## Cosa bisogna tenere presente prima di adottare WebMCP?

* **WebMCP è sperimentale.** La bozza di specifica è ancora in fase di revisione e l’API può essere nuovamente modificata.
* **Supporto limitato.** Oggi funziona principalmente nei browser basati su Chromium e nell’app desktop integrata di ChatGPT
browser.
* **Si tratta di un protocollo tra diversi.** Gli agenti personali utilizzano anche MCP, il protocollo Universal Commerce Protocol (UCP) e Agentic
Protocollo ACP (Commerce Protocol), e non è ancora chiaro su quali agenti si baseranno maggiormente.
* **Le azioni richiedono assistenza.** Gli strumenti che toccano carrelli, prenotazioni o account richiedono sessioni di accesso, passaggi di conferma e
un&#39;adeguata verifica di sicurezza.
* **Le chiamate allo strumento non vengono visualizzate come tali nei registri del server.** Uno strumento viene eseguito nel browser del visitatore. Il server potrebbe visualizzare
le richieste effettuate da uno strumento alle API, ma nulla le contrassegna come chiamate allo strumento di un agente personale. Per misurare l’uso, registra ogni
chiama come evento di analytics.
* **L&#39;accessibilità viene prima.** La maggior parte degli agenti personali naviga ancora tra le pagine come fanno le persone. WebMCP è un bonus oltre a un
un sito solido e accessibile, non un sito sostitutivo.

## Dove dovresti iniziare?

1. **Semplifica la lettura del tuo sito da parte degli agenti personali.** Pagine pulite e accessibili sono la base su cui ogni agente si basa,
con o senza WebMCP. [Esegui un controllo gratuito](https://sitesoptimizer.live/agent-ready) della capacità degli agenti di raggiungere
e leggi il tuo sito.
1. **Esegui il pilota di uno strumento di sola lettura** per la ricerca o il filtro più utili. Il rischio è basso e imparerai rapidamente
se lo usano gli agenti personali.
1. **Misura l&#39;attività dell&#39;agente personale,** comprese le chiamate allo strumento, in modo da vedere cosa funziona.

## Come può essere d’aiuto AEM Sites Optimizer?

[AEM Sites Optimizer](https://sitesoptimizer.live/) dispone di due opportunità beta per i due modi in cui gli agenti personali utilizzano le pagine:
chiamata di strumenti e lettura della struttura di accessibilità. Le pagine che offrono entrambi sono le uniche che ogni agente può utilizzare in modo affidabile,
quindi Sites Optimizer li tratta come un lavoro.

### Integrazione WebMCP (beta)

L’opportunità di integrazione di WebMCP consiglia gli strumenti WebMCP per le pagine sulle quali è più probabile che gli agenti personali accedano, i gruppi
in flussi e mostra quali pagine le hanno già registrate. Puoi visualizzare in anteprima gli strumenti consigliati sul tuo sito
prima di implementarli. Gli strumenti sono ospitati da te: per pubblicarli, aggiungi un tag script a ogni pagina, in genere
una volta nel modello di intestazione condivisa. [Informazioni sull&#39;integrazione WebMCP](https://sitesoptimizer.live/opportunities/webmcp-integration)

### Accessibilità incentrata sull&#39;agente (beta)

Molti agenti personali si basano sulla struttura di accessibilità per comprendere una pagina. Verifiche dell&#39;opportunità di accessibilità incentrata sull&#39;agente
se tale struttura è leggibile sulle tue pagine, in modo che un agente possa denominare, trovare e agire sugli elementi. Correggerlo aiuta a
tutti gli agenti, inclusi quelli che non possono chiamare gli strumenti WebMCP.
[Informazioni sull&#39;accessibilità incentrata sull&#39;agente](https://sitesoptimizer.live/opportunities/agent-centric-accessibility)

Sites Optimizer dispone anche di una nuova scheda, in versione beta per i clienti di co-innovazione, che mostra il traffico dell’agente personale verso il tuo
in modo da poter misurare il risultato.

## Domande frequenti

### WebMCP contribuisce alla visibilità SEO (Search Engine Optimization) o delle Ricerche IA?

Non direttamente. Né il W3C explainer né la documentazione di Chrome presentano WebMCP come un segnale di classificazione o citazione.
WebMCP consente a un agente personale di completare un’attività su una pagina già raggiunta. La ricerca dipende ancora dalla possibilità di ricerca per indicizzazione,
contenuto accessibile e i soliti fondamenti SEO (Search Engine Optimization).

### È possibile testare WebMCP senza influire sui visitatori?

Sì. In Chrome, il flag `chrome://flags/#enable-webmcp-testing` attiva WebMCP solo nel tuo browser, in modo da poter
provare prima uno strumento localmente. Il team di Chrome offre anche estensioni di test, come Ispettore strumento contesto modello,
che consente di provare gli strumenti di una pagina con un agente personale utilizzando prompt in linguaggio semplice. I visitatori di Chrome ricevono solo WebMCP
dopo aver registrato il sito per la prova di origine e aver aggiunto il token alle pagine.

### Uno strumento WebMCP cambia qualcosa per i visitatori umani?

No. La registrazione di uno strumento non modifica la pagina visualizzata dagli utenti. Nei browser senza supporto WebMCP, uno script di registrazione
che controlla l’API semplicemente non fa nulla. L’interfaccia umana rimane il modo principale per utilizzare il sito e gli strumenti
lavora al suo fianco per gli agenti personali.

### Un sito di contenuti richiede WebMCP?

Non necessariamente. La ricerca dei contenuti è il punto più semplice da cui iniziare e un indice statico dei tuoi articoli può essere sufficiente.
I maggiori vantaggi riguardano i siti attivi, come e-commerce, prenotazioni di viaggi, dashboard software e complessi
forms, in cui uno strumento salva molti passaggi da un agente personale ed evita costosi errori. Per qualsiasi sito, l’accessibilità è prioritaria.

## Documentazione correlata

* [WebMCP Explainer, gruppo della community W3C Web Machine Learning](https://github.com/webmachinelearning/webmcp)
* [WebMCP, Chrome per sviluppatori](https://developer.chrome.com/docs/ai/webmcp)
* [Strumenti del sito, Informazioni su ChatGPT](https://learn.chatgpt.com/docs/webmcp)
* [Opportunità problemi di accessibilità, AEM Sites Optimizer](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)

## Informazioni sull’autore

**Quentin Yacoub**, specialista SEO/GEO in Adobe

Quentin ha iniziato a lavorare nella SEO nel 2021. Realizza strumenti che ottimizzano le prestazioni organiche attraverso la ricerca tradizionale con AEM
Sites Optimizer e l’individuazione basata sull’intelligenza artificiale con Adobe Brand Visibility.

[Connetti su LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
