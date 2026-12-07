---
title: Che cos’è un agente di intelligenza artificiale personale?
description: Scopri come gli agenti di intelligenza artificiale personali trovano, leggono e agiscono sulle pagine web e come preparare il sito web per loro.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 383
last-substantial-update: 2026-12-04
jira: KT-23353
hide: true
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '1833'
ht-degree: 1%
---
# Che cos’è un agente di intelligenza artificiale personale? {#personal-ai-agent-overview}

Da **Quentin Yacoub**, specialista SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509219/?captions=ita&learn=on&enablevpops)

Un agente di intelligenza artificiale personale è un assistente di intelligenza artificiale che prende un obiettivo da una persona e lo completa sul web per loro. Utilizza il proprio browser per cercare, fare clic e compilare i moduli, e continua a funzionare dopo che la persona ha chiuso l’app. A differenza di un chatbot, che legge le pagine per rispondere a una domanda, un agente gestisce il sito, quindi ha bisogno di un’interfaccia che può utilizzare. Rendere le pagine accessibili è il modo più pratico per prepararsi e le stesse correzioni aiutano anche le persone.

**In questa pagina**

* [Che cos’è un agente di intelligenza artificiale personale?](#what-is-a-personal-ai-agent)
* [Quanto rapidamente vengono adottati gli agenti personali?](#adoption)
* [In che modo un agente personale è diverso da un chatbot di intelligenza artificiale?](#agent-vs-chatbot)
* [In che modo un agente personale utilizza il tuo sito web?](#how-agents-use-your-site)
* [Perché l’accessibilità è importante per gli agenti di intelligenza artificiale?](#why-accessibility-matters)
* [Come puoi sapere quando gli agenti visitano il tuo sito?](#detecting-agents)
* [Come può essere d’aiuto AEM Sites Optimizer?](#how-sites-optimizer-helps)
* [Domande frequenti](#faq)
* [Documentazione correlata](#related-documentation)

## Elementi principali da ricordare

* Gli agenti personali agiscono per conto di una persona. Non si limitano a rispondere alle domande, ma eseguono ricerche, fanno clic e compilano moduli sul sito.
* Gli agenti che gestiscono un browser si basano sulla struttura della pagina, la stessa struttura di accessibilità utilizzata dagli assistenti vocali. Nomi chiari, moduli etichettati e un layout stabile semplificano le attività degli agenti e delle persone.
* Nessun singolo segnale mostra ogni visita dell&#39;agente. La combinazione di registri CDN, richieste firmate, agenti utente, beacon di pagina e file solo agente fornisce una stima migliore.

## Che cos’è un agente di intelligenza artificiale personale? {#what-is-a-personal-ai-agent}

Un agente di IA personale è un assistente che agisce per una persona. Gli si dà un obiettivo, come &quot;trovare una macchina per espresso sotto $300 con ottime recensioni e comprarla&quot;, e funziona attraverso i passaggi sul web fino a quando il lavoro è fatto.

Quattro caratteristiche distinguono un agente personale da altri strumenti di intelligenza artificiale:

* **Ci vuole un obiettivo, non solo una domanda.** La persona descrive un risultato, non una ricerca.
* **Utilizza un browser reale.** L’agente viene eseguito sul proprio computer nel cloud, dove esegue ricerche, fa clic e compila i moduli.
* **È sempre attivo.** Continua a funzionare dopo che la persona ha chiuso l’app e può eseguire attività in base a una pianificazione.
* **Richiede prima di agire.** Prenotazioni, pagamenti e messaggi attendono l&#39;approvazione della persona.

Esempi noti includono Muse di Meta, OpenAI&#39;s Dots e Grok Bot.

## Quanto rapidamente vengono adottati gli agenti personali? {#adoption}

Fino a poco tempo fa, agenti come questi erano per lo più strumenti per gli utenti tecnici. Nell’autunno 2026, le versioni consumer hanno raggiunto rapidamente un pubblico di grandi dimensioni:

* **Muse:** più di 10 milioni di persone negli Stati Uniti e in Canada hanno installato Muse dopo che è diventato disponibile l&#39;8 settembre 2026, l&#39;amministratore delegato di Meta, Mark Zuckerberg, ha detto alla [chiamata sui guadagni del 21 ottobre](https://finance.yahoo.com/technology/ai/articles/mark-zuckerberg-says-over-10-183219964.html). Sono circa sei settimane.
* **Punti:** OpenAI [ha introdotto i punti](https://openai.com/index/introducing-dots/) il 29 settembre 2026. L&#39;11 ottobre, Thibault Sottiaux di OpenAI ha postato che 1 milione di punti erano in esecuzione per i loro utenti. Questa cifra conta gli agenti, non le persone uniche.
* **Grok Bot:** Grok Bot ha raggiunto 800.000 utenti pagati settimanalmente in ottobre, più che raddoppiando in un mese, secondo Gwynne Shotwell sulla chiamata dei guadagni di SpaceX terzo trimestre 2026 il 20 ottobre.

## In che modo un agente personale è diverso da un chatbot di intelligenza artificiale? {#agent-vs-chatbot}

Un chatbot risponde alle domande mentre ne parli. Un agente personale completa le attività in background. Questa differenza cambia ciò di cui ciascuno ha bisogno dal tuo sito web.

| | chatbot AI | Agente personale |
|---|---|---|
| Che cosa gli dai | Una domanda | Un obiettivo o un lavoro fisso |
| Quando funziona | Mentre chatta con esso | In background, anche con l’app chiusa |
| Funzionamento del sito | Legge le pagine e le cita in una risposta | Ricerche, clic e riempimenti nei moduli |
| Requisiti del sito | Contenuto che può leggere | Un&#39;interfaccia operativa |

Alcuni chatbot potevano già navigare sul web, ad esempio la modalità agente ChatGPT o Perplexity Comet. La novità è che gli agenti personali agiscono autonomamente, in background, senza che la persona guardi ogni passaggio.

## In che modo un agente personale utilizza il tuo sito web? {#how-agents-use-your-site}

Una tipica visita dell’agente prevede quattro passaggi, ciascuno dei quali può interrompersi.

1. **Trova.** L’agente trova il tuo sito, spesso tramite un motore di Ricerca IA, prima che raggiunga le tue pagine.
1. **Letto.** Di solito carica la pagina nel suo browser, come farebbe una persona. Alcuni agenti possono anche recuperare solo il HTML non elaborato.
1. **Att.** Utilizza la struttura della pagina per trovare il pulsante o il campo destro, quindi fa clic e digita.
1. **Conferma.** Per qualsiasi cosa delicata, come un pagamento, restituisce il controllo alla persona.

Punti comuni di errore:

* **Accesso bloccato.** Un firewall o un problema di bot può arrestare l’agente prima del caricamento della pagina.
* **Contenuto nascosto.** Il contenuto visualizzato solo dopo l’esecuzione di JavaScript non è visibile a un agente che ha recuperato solo il HTML non elaborato.
* **Struttura non chiara.** Un pulsante di icona senza un nome accessibile, ad esempio un attributo `aria-label` mancante, non consente all&#39;agente di visualizzare le operazioni del pulsante. Potrebbe fare clic su quello sbagliato.

![Diagramma della visita di un agente personale in quattro passaggi. Trova: trova il tuo sito, spesso tramite un motore di Ricerca IA. Lettura: carica la pagina nel browser o recupera il HTML non elaborato. Act: utilizza la struttura della pagina per trovare il pulsante o il campo giusto. Conferma: consegna alla persona alcuni passaggi sensibili, come il pagamento. Il passaggio di lettura può non riuscire quando un firewall o una sfida bot blocca l’agente o quando il contenuto viene visualizzato solo dopo l’esecuzione di JavaScript. Il passaggio Act può non riuscire quando un pulsante di icona non ha un nome accessibile.](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png){width="66%" align="center"}

*Una visita dell&#39;agente prevede quattro passaggi. La maggior parte degli errori si verifica durante la lettura o il tentativo di lettura della pagina.*

[Visualizza diagramma a grandezza intera](assets/what-is-a-personal-ai-agent/fig-1-agent-visit.png)

## Perché l’accessibilità è importante per gli agenti di intelligenza artificiale? {#why-accessibility-matters}

Quando una persona visualizza una pagina, un agente che gestisce un browser legge la struttura di accessibilità. Si tratta della versione strutturata della pagina utilizzata dagli assistenti vocali: il ruolo di ogni elemento, ad esempio intestazione, casella di testo o pulsante, e il relativo nome, ad esempio &quot;E-mail&quot; o &quot;Prenota una chiamata&quot;. Se questi nomi sono mancanti o vaghi, l&#39;agente deve indovinare.

![Il diagramma illustrativo di un modulo mostra due modi. Che cosa vede una persona: un modulo con l’intestazione Prenota una demo, un campo E-mail e un pulsante rosso Prenota una chiamata. Cosa legge l&#39;agente: la struttura di accessibilità per lo stesso modulo, che elenca un&#39;area principale, un titolo denominato Prenota una demo, una casella di testo denominata E-mail e un pulsante denominato Prenota una chiamata.](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png){align="center"}

*Lo stesso modulo visualizzato da una persona e letto da un agente.*

[Visualizza diagramma a grandezza intera](assets/what-is-a-personal-ai-agent/fig-3-accessibility-tree.png)

Quattro sono le aree più importanti:

| Priorità | Che cosa significa |
|---|---|
| Cancella nomi | Utilizza collegamenti e pulsanti reali, etichettati per le operazioni effettive. |
| Niente di intralcio | Evita pop-up e cookie wall che nascondono il contenuto. |
| Un layout stabile | I contenuti che si spostano durante il caricamento possono indurre un agente a fare clic sulla cosa sbagliata. |
| Moduli etichettati | Assegna a ogni campo un’etichetta visibile in modo che l’agente sappia cosa digitare. |

Questo lavoro non è solo per gli agenti. Le stesse correzioni semplificano l’utilizzo del sito da parte degli utenti, inclusi gli utenti che utilizzano utilità per la lettura dello schermo e altre tecnologie per l’accessibilità.

## Come puoi sapere quando gli agenti visitano il tuo sito? {#detecting-agents}

Rilevare gli agenti personali è più difficile di quanto non sembri. La maggior parte non si identifica, naviga da computer cloud che sembrano visitatori normali e i tag di analisi li ignorano o li contano come persone.

Nessun singolo segnale vede ogni agente, quindi combinane diversi:

| Segnale | Cosa può mostrare |
|---|---|
| Registri CDN | Ogni richiesta, inclusi i crawler di intelligenza artificiale che non eseguono mai JavaScript |
| Richieste firmate | Agenti che firmano le richieste con Autenticazione bot Web. OpenAI [documenti](https://developers.openai.com/commerce/agent-access) questo per alcune richieste dal browser cloud di ChatGPT. |
| Agenti utente | Agenti che si nominano nella stringa user-agent |
| Beacon pagina | Agenti che caricano la pagina in un browser ed eseguono i tag, ad esempio Adobe Analytics |
| File solo agente | Richieste di file effettuate per gli agenti, ad esempio `llms.txt` o versioni Markdown delle pagine. Le persone raramente richiedono questi, quindi sono un segnale forte. |

Ogni segnale ha dei punti ciechi. Insieme, ti forniscono una stima dell’attività di ogni agente.

![Diagramma che raggruppa cinque modi per rilevare le visite degli agenti in base al punto in cui ognuno osserva la visita. Nella richiesta stessa: la stringa user-agent, quando un agente nomina se stesso, e una firma di autenticazione bot web, aggiunta da alcuni agenti. Sui server e sulla rete CDN: registri CDN che registrano ogni richiesta, inclusi i crawler di intelligenza artificiale che non eseguono mai JavaScript e richieste di file solo agente, come le versioni di pagine llms.txt o Markdown. Nel browser: beacon di pagina, come Adobe Analytics, che visualizzano solo i visitatori che caricano la pagina ed eseguono i relativi tag. Una nota indica che ogni segnale presenta dei punti ciechi e insieme stimano le visite per ogni agente.](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png){width="66%" align="center"}

*Ogni segnale vede le visite dell&#39;agente da un luogo diverso. Nessuno di loro vede ogni agente.*

[Visualizza diagramma a grandezza intera](assets/what-is-a-personal-ai-agent/fig-2-detection-signals.png)

## Come può essere d’aiuto AEM Sites Optimizer? {#how-sites-optimizer-helps}

AEM Sites Optimizer è in grado di rilevare i problemi di accessibilità nel sito e suggerire correzioni in base alle linee guida per l’accessibilità dei contenuti web (WCAG). La lezione dell’Università ASO rileva inoltre che Sites Optimizer offre una dashboard che tiene traccia degli agenti personali che visitano il tuo sito e delle attività che svolgono.

### Opportunità dei problemi di accessibilità

In [Opportunità per problemi di accessibilità](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues) sono elencati tutti i problemi con le relative linee guida WCAG, il relativo impatto sugli utenti, gli elementi che presentano errori e la posizione in cui compaiono nella pagina. I suggerimenti generati da IA vengono visualizzati in **Come risolvere il problema**. La distribuzione automatica delle correzioni richiede Sites Optimizer Ultimate; in caso contrario, **Richiedi l&#39;approvazione** invia una notifica all&#39;amministratore del sito AEM. Prima di applicare le modifiche, consulta la documentazione corrente per conoscere i requisiti del sito.

## Domande frequenti {#faq}

### Dovresti bloccare gli agenti personali?

Si tratta di una decisione commerciale, ma rivedendola deliberatamente. Un firewall o una sfida bot configurata per i bot indesiderati può inoltre impedire a un agente di completare un’attività per un cliente reale prima del caricamento della pagina.

### Un sito accessibile garantisce che gli agenti completino i loro compiti?

No. L’accessibilità rimuove gli ostacoli comuni, ad esempio pulsanti senza nome e campi senza etichetta, ma un agente può ancora essere bloccato a livello di rete o perdere contenuti che vengono caricati solo con JavaScript. Gli agenti trasmettono inoltre alla persona alcuni passaggi sensibili, come il pagamento.

## Documentazione correlata {#related-documentation}

* [Inizia a usare AEM Sites Optimizer](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/basics)
* [Opportunità dei problemi di accessibilità](https://experienceleague.adobe.com/it/docs/experience-manager-sites-optimizer/content/documentation/opportunities/accessibility-issues)
* [Linee guida per l’accessibilità dei contenuti web (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
* [Documentazione per gli sviluppatori OpenAI: accesso agente](https://developers.openai.com/commerce/agent-access)
* [Che cos’è Poppy: il protocollo Agente personale?](what-is-poppy-the-personal-agent-protocol.md)
* [Cos’è WebMCP](what-is-webmcp.md)

## Informazioni sull’autore

**Quentin Yacoub**, specialista SEO/GEO

Quentin Yacoub è uno specialista SEO e GEO che lavora come esperto di domini con il team di progettazione di AEM Sites Optimizer.
