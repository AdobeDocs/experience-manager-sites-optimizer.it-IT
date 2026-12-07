---
title: 'Che cos’è Poppy: il protocollo Agente personale?'
description: Scopri come Poppy aiuta le aziende a lavorare con gli agenti di intelligenza artificiale personali, come i clienti controllano l’accesso e come iniziare.
role: Developer, User
level: Beginner, Intermediate, Experienced
doc-type: Technical Video
duration: 205
last-substantial-update: 2026-12-04
jira: KT-23351
source-git-commit: 99ccecc04e1f8e3d78062363c17a97ee7835d12e
workflow-type: tm+mt
source-wordcount: '2028'
ht-degree: 0%
---
# Che cos’è Poppy: il protocollo Agente personale?

Da **Quentin Yacoub**, specialista SEO/GEO

>[!VIDEO](https://video.tv.adobe.com/v/3509200/?captions=ita&learn=on&enablevpops){transcript=true}

Poppy, abbreviazione di Personal Agent Protocol, è uno standard aperto di Meta e Sierra per il funzionamento di un agente personale
con un&#39;attività per conto di una persona. Un&#39;azienda pubblica un file, poppy.json, in `/.well-known/poppy.json`, in
comunicare agli agenti chi è e come raggiungerlo: tramite il sito web, le API o il server MCP (Model Context Protocol), oppure
il proprio agente. La versione 1.0 è stata pubblicata il 13 novembre 2026 e Muse, l’agente personale di Meta, è il primo a supportare
... Un buon primo passo è un file Poppy che indirizza gli agenti a un unico strumento di ricerca di sola lettura, in modo da imparare ciò che chiedono.
In AEM Sites Optimizer, [Ottimizzazione agenti personali](https://sitesoptimizer.live/opportunities/personal-agent-optimization),
in versione beta, mostra l’esperienza degli agenti personali sul sito.

## Elementi principali da ricordare

* Poppy offre alle aziende la scelta tra il blocco degli agenti personali e la possibilità di farli agire come clienti in piena autonomia
accesso.
* Inizia con un file in `/.well-known/poppy.json` che indica agli agenti personali come possono raggiungerti: il tuo sito Web, il tuo
API o server MCP oppure il tuo agente.
* Quando un’attività richiede l’account del cliente, il cliente effettua l’accesso sulla tua pagina e sceglie cosa può fare il proprio agente personale
sì.
* Muse è il primo agente personale a sostenere Poppy. Per iniziare, ascolta: indirizza gli agenti a uno strumento di sola lettura e
registra quello che chiedono.

## Che cos’è Poppy?

Un agente personale è un agente di IA che agisce per una persona. Effettua ricerche, confronta, pubblica libri e acquista per loro conto e
molte di queste attività finiscono in un&#39;azienda. Poppy, il Personal Agent Protocol, è uno standard aperto per definire come un
l&#39;agente lavora con un&#39;azienda per conto di quella persona: come trova ciò che l&#39;azienda offre, come firma il cliente
in e il percorso utilizzato dall&#39;agente per completare l&#39;attività.

Meta e Sierra hanno annunciato Poppy il 6 ottobre 2026 e hanno rilasciato la versione 1.0 il 13 novembre 2026. Muse, Meta
agente personale, è il primo agente personale a supportarlo, e Poppy è stato per tutti coloro che usano Muse da allora
13 novembre. Nei miei test, Muse ha richiesto il file Poppy quando ha navigato in un sito con il suo browser. Non ha richiesto
quando ha recuperato solo una pagina per leggerla.

## Perché Poppy ha importanza?

Fino ad ora, è stato tutto o niente. Un’azienda blocca gli agenti personali o consente loro di accedere come cliente e fare
tutto ciò che il cliente può fare. Gli agenti fanno di più e entrambe le parti sprecano sforzi: le aziende cercano di individuare agenti, e agenti
cerca di evitare il rilevamento.

Poppy aggiunge i passaggi intermedi. Ecco come potrebbero apparire in un negozio online:

| Livello | Cosa può fare l&#39;agente personale (ad esempio per un negozio) |
|---|---|
| Bloccato | Niente: non sono consentiti agenti personali |
| Qualsiasi agente personale | Cerca prodotti e fai domande |
| Dopo l’accesso | Visualizza gli ordini del cliente |
| Con l&#39;approvazione del cliente | Effettua un ordine |
| Accesso completo | Agisci come cliente |

Con questi passaggi, un’azienda può:

* **Riconosci clienti reali.** Molte aziende non riescono a distinguere facilmente un agente personale che agisce per conto di un cliente reale da
bot indesiderati, quindi bloccano entrambi. Poppy ti consente di identificare gli agenti personali che utilizzano il protocollo e di farli passare.
* **Guida ogni attività.** Invece di lasciare che un agente personale apprenda per tentativi ed errori, puoi puntarlo al percorso che
funziona meglio per ogni attività: una pagina, un’API o un tuo agente.
* **Visualizza l&#39;intera visita.** Le visite al sito web, le chiamate API e le conversazioni con il tuo agente personale sono collegate in un’unica sessione,
quindi vedete l&#39;intera interazione invece di parti disconnesse.

## Che aspetto ha un file Poppy?

Un file Poppy è un file JSON a un indirizzo fisso nel dominio, `https://your-domain/.well-known/poppy.json`, distribuito
su HTTPS. Indica agli agenti personali chi sei e come possono raggiungerti: tramite il sito web, le API o MCP
server o il tuo agente. Gli agenti lo cercano a quell&#39;indirizzo, quindi nessuna pagina deve essere collegata ad esso.

### Un esempio di file Poppy

Ecco un esempio per un negozio fittizio che offre un server MCP di sola lettura:

```json
{
  "protocol_version": "1.0",
  "organization": {
    "name": "Example Outdoors",
    "domain": "example.com"
  },
  "web": {},
  "apis": [{
    "type": "mcp",
    "url": "https://example.com/mcp",
    "description": "Search products, sizes and stock. Read-only."
  }]
}
```

### Cosa ogni campo comunica a un agente personale

| Campo | Cosa dice a un agente personale |
|---|---|
| `protocol_version` | La versione di Poppy il file segue: qui, 1.0. |
| `organization` | Nome e dominio. Il dominio deve corrispondere all’host che serve il file. |
| `web` | Il tuo sito web. Se lasciato vuoto, significa che gli agenti personali lo sfogliano come normali visitatori disconnessi. |
| `apis` | Ogni API che offri, con il suo tipo, il suo indirizzo e una breve descrizione che aiuta l’agente personale a scegliere quella giusta. |

Un file può inoltre descrivere il proprio agente personale (`agent`) e le autorizzazioni che i clienti possono concedere all&#39;accesso (`auth`).
e fornisci un indirizzo dove gli agenti trovano le attività che non offri tramite papavero, le tue abilità e dove inviare feedback
(`tasks`). Questi sono facoltativi, ma ogni file ha bisogno di almeno un modo per raggiungerti: il tuo sito web, un’API o il tuo agente.

## Come funziona l’accesso con Poppy?

Un agente personale può iniziare come ospite, il che può essere sufficiente per controllare cosa è in magazzino o chiedere di una politica di ritorni.
Quando un&#39;attività richiede il conto del cliente, ad esempio il controllo di un ordine o il completamento di un acquisto, il cliente effettua l&#39;accesso
sulla tua pagina. Poppy utilizza OAuth, uno standard stabilito per l’autorizzazione dell’accesso, in modo che l’agente non gestisca
password del cliente in quel flusso.

Puoi definire le autorizzazioni disponibili e descriverle. Il cliente sceglie cosa concedere, ad esempio sola lettura o
accesso in scrittura e può modificarlo o revocarlo in un secondo momento. Una domanda posta prima dell’accesso e un ordine effettuato dopo
fa parte della stessa sessione, sia che l’agente personale abbia utilizzato il sito web, le API o l’agente.

## Cos&#39;è successo quando ho testato Poppy con quattro agenti personali?

Il 18 novembre 2026, ho testato Poppy in un negozio demo sul mio sito. Il suo file Poppy offriva le API del negozio, tra cui
un server MCP e l’accesso del cliente. Quattro agenti personali hanno ricevuto la stessa richiesta: comprare un biglietto rosso. La richiesta non è mai
ha menzionato Poppy.

| Agente personale | Hai usato il file Poppy? | Come si è comprato |
|---|---|---|
| Musa | Sì | Ha trovato il file da solo, ha utilizzato il server MCP del negozio e ha fatto accedere il cliente tramite Poppy |
| Punti | No | Solo sito Web |
| Gemelli | No | Solo sito Web |
| Grok Bot | No | Solo sito Web |

Solo Muse ha usato papavero. Ecco cosa ha fatto:

1. **Leggi il file Poppy da solo,** senza alcun collegamento da alcuna pagina.
1. **Creazione del carrello e pagamento** tramite il server MCP del negozio.
1. **Ha chiesto al cliente di accedere** sulla pagina del negozio, perché per completare l&#39;ordine era necessario il suo account.
1. **Visualizzazione di una schermata di autorizzazione nelle parole del file.** L&#39;accesso richiesto è stato descritto esattamente come il negozio
l&#39;ha scritto nel suo file Poppy.
1. **L&#39;ordine è stato effettuato tramite MCP,** con l&#39;approvazione del cliente a ogni passaggio.

Il passaggio 4 offre una lezione pratica: scrivi le descrizioni delle autorizzazioni per i clienti, non per gli sviluppatori, perché è un agente personale
possono mostrare parola per parola.

Ad esempio, un negozio fittizio potrebbe descrivere `orders:read` come &quot;Visualizza gli ordini e le consegne&quot; e `orders:write` come &quot;Acquista gli articoli e avvia le restituzioni&quot;. Un agente potrebbe mostrare le stesse descrizioni nella schermata delle autorizzazioni.

Questo era un negozio demo in un giorno, con poche corse per agente personale. Un account di test ha riprodotto il cliente: ha approvato ogni
e ha effettuato l&#39;accesso quando richiesto. I risultati variavano tra le esecuzioni e gli agenti cambiavano rapidamente. Il test mostra cosa potrebbe fare Muse
fai con un file di papavero, non come andrà ogni visita.

## Dove dovresti iniziare?

Inizia ascoltando: scopri cosa chiedono gli agenti personali prima di creare di più.

1. **Pubblica un file Poppy** in `/.well-known/poppy.json`, pertanto gli agenti personali non ricevono più un file 404.
1. **Offrire uno strumento di sola lettura,** come la ricerca del sito su un server MCP e elencarlo nel file.
1. **Registra le richieste degli agenti personali e inviale al tuo sito Web.** Un agente come Muse invia la richiesta del cliente
per il vostro strumento in parole semplici, per esempio &quot;Trova una giacca impermeabile sotto $200&quot;. tenere un registro di ogni richiesta, e
rispondi con i collegamenti alle pagine giuste in modo che l’agente continui sul tuo sito web. Scopri cosa vogliono i clienti prima
raggiungono le tue pagine.
1. **Aggiungi abilità per le attività chiave.** Un’abilità spiega come completare un’attività con le API: cosa serve prima,
l’ordine delle chiamate e come gestire i risultati comuni.
1. **Verifica con agenti personali effettivi** e verifica la configurazione con la convalida nel kit di implementazione di Poppy. Gli agenti sono
cambiando rapidamente, continua a testare ciò che funziona sul tuo sito.

Per vedere come gli agenti personali visitano oggi il tuo sito, [esegui un controllo gratuito](https://sitesoptimizer.live/agent-ready)
di quanto bene possono raggiungerlo e leggerlo.

## Come può essere d’aiuto AEM?

Adobe Experience Manager (AEM) può aiutarti a configurare Poppy in due modi.

### Experience Hub (rollout)

In Experience Hub, puoi attivare Poppy per i tuoi siti AEM. Adobe pubblica il file Poppy sui tuoi siti, record
che cosa chiedono gli agenti personali e li invia sul tuo sito web. Le pagine non cambiano.

### AEM Sites Optimizer (beta)

In [AEM Sites Optimizer](https://sitesoptimizer.live/), l&#39;opportunità Poppy per gli agenti di intelligenza artificiale personali crea il tuo
Poppy file, un elenco di attività e una competenza per attività. Le abilità sono scritte da un agente personale reale esegue le tue attività chiave, e
le bozze vengono esaminate prima di pubblicare qualsiasi elemento. Sites Optimizer controlla anche se il tuo sito fornisce un papavero valido
e, in caso contrario, ne indica il motivo, ad esempio un 404 o un reindirizzamento alla home page. Queste funzioni sono in versione beta, per
clienti di co-innovazione.
[Scopri di più su Poppy per gli agenti di IA personali](https://sitesoptimizer.live/opportunities/poppy-for-personal-ai-agents)

## Domande frequenti

### Poppy sostituisce MCP o le tue API?

No. Poppy punta gli agenti personali alle API, al server MCP o all’agente che offri e aggiunge ciò che accade intorno a loro: come un agente
ti trova, il modo in cui il cliente effettua l’accesso e ciò che l’agente può fare. La versione 1.0 è basata in gran parte su
standard come MCP, OpenAPI e Universal Commerce Protocol (UCP) con OAuth per l’accesso.

### Per iniziare è necessario l&#39;accesso del cliente?

No. Una configurazione solo per il sito Web può iniziare con il solo file Poppy, senza l&#39;accesso del cliente. È possibile aggiungere API, accedere e
il tuo agente personale in più fasi, a partire da un&#39;attività del cliente e aggiungendo altro nel tempo.

### Come puoi verificare che gli agenti personali possano leggere il tuo file Poppy?

Per iniziare, apri `https://your-domain/.well-known/poppy.json` in un browser. Dovresti ottenere il file JSON stesso, non
una pagina web e il dominio denominato nel file deve corrispondere all’host che la serve, dopo eventuali reindirizzamenti. Contenuto
La rete di consegna (CDN) può trattare gli agenti personali in modo diverso dal browser in uso, quindi assicurati che serva `/.well-known/` a
senza bloccare la richiesta o reindirizzarla alla home page. Il kit di implementazione Poppy include
convalida che funge da agente personale di test e segnala i requisiti che la configurazione soddisfa. In AEM Sites Optimizer,
Anche il controllo del sito di Poppy segnala questi problemi.

### Poppy aiuta la visibilità SEO (Search Engine Optimization) o delle Ricerche IA?

Non direttamente. Le specifiche e gli annunci di Poppy non vengono presentati come un segnale di classificazione o citazione. Poppy aiuta
un agente personale che ha già raggiunto il tuo sito collabora con te. L&#39;individuazione dipende ancora dalla ricerca per indicizzazione, utile
contenuti e i soliti fondamenti SEO.

## Documentazione correlata

* [Personal Agent Protocol](https://personalagentprotocol.org/)
* [Specifiche del protocollo 1.0 dell&#39;agente personale](https://personalagentprotocol.org/docs/1.0/spec)
* [Kit di implementazione aziendale, Personal Agent Protocol](https://personalagentprotocol.org/kit/company)
* [Più modi per Muse di lavorare con le imprese, Muse blog](https://muse.ai/blog/poppy-personal-agent-protocol)

## Informazioni sull’autore

**Quentin Yacoub**, specialista SEO/GEO in Adobe

Quentin ha iniziato a lavorare nella SEO nel 2021. Realizza strumenti che ottimizzano le prestazioni organiche attraverso la ricerca tradizionale con AEM
Sites Optimizer e l’individuazione basata sull’intelligenza artificiale con Adobe Brand Visibility.

[Connetti su LinkedIn](https://www.linkedin.com/in/quentin-yacoub-seo-geo-specialist/)
