## Content
La responsabilità di questo modulo è gestire:
Wiki e Allegati.

Questo è il modulo che serve i contenuti.
Contiene inoltre:
- Tassonomie (Tema/Sottotema, tag culturali, fasce d’età consigliate)
- Workflow editoriale base: stato (draft/review/published), autore, revisore, versioning. Il workflow editoriale include anche stati legati alla moderazione, come ad esempio: contenuto rimosso o oscurato per violazione delle linee guida; mantenendo comunque storico e versioning.
- Media e Assets

## GeoPlaces
La responsabilità di questo modulo è gestire:
Comunità, Punti d'interesse, Attività locali, luoghi, eventi che sono soliti svolgersi

Questo è il modulo che contiene le comunità e i posti visitabili di una determinata area geografica.

In merito agli eventi, questà entità qui rappresenta: “ricorrenti”/tipici del territorio (festa patronale, mercatino settimanale) come parte dell’identità del luogo.

## Experiences
La responsabilità di questo modulo è gestire:
Percorsi, Accessibilità dei percorsi, Eventi programmati

Questo è il modulo che contiene i percorsi, gli enigmi e le missioni, così come le informazioni relative ai percorsi, per chi sono pensati, quali aspetti culturali toccano e se ci sono eventi programmati sul territorio nel periodo che l'utente cerca

In merito agli eventi, qui invece l'entità rappresenta: “Esperienze calendarizzate”, come ad esempio un percorso guidato il 12/05 ore 15, caccia al tesoro il 3/06, ecc., con slot, capienza, iscrizione, reminder e inoltre la festa del santo patrono del 25/12/2027, o la festa del verdicchio del 15/10/2026 etc...

## Moderation
La responsabilità di questo modulo è gestire:
La validità di percorsi, utenti, esperienze etc...
Gestisce anche la moderazione dello User Generated Content legato al profilo e ai contenuti creati (feedback, suggerimenti, diario di viaggio):
- stato di visibilità dei contenuti (pubblico/nascosto),
- conteggio e stato delle segnalazioni ricevute,
- eventuali limitazioni al profilo in caso di abusi ripetuti.
- coda di segnalazioni (report) provenienti dall’app (feedback, suggerimenti, pagine wiki, percorsi, eventi, profili),
- strumenti per moderatori e reviewer (cambio stato di visibilità, revisione contenuti, note interne),
- integrazione con Identity per ruoli speciali (moderatori, revisori),
- log delle azioni di moderazione, in coordinamento con Compliance per gli aspetti legali/audit.

## Compliance
La responsabilità di questo modulo è gestire:
Privacy, GDPR, Consensi

Questo modulo fa sì che il GDPR e la conservazione dei dati avvenga a norma di legge. Gestisce i consensi, gestisce l'export e il delete dei dati personali, gestisce il parental control nel caso di utilizzo per le scuole o per i genitori.

Definisce policy: retention, pseudonimizzazione, cosa si può loggare, diritti utente;
Espone servizi per consensi + export + delete + blocco minori.

## Rewards
La responsabilità di questo modulo è gestire:
Ricompense, Inventario

Questo è il modulo che gestisce le carte vinte dal giocatore, eventuali sconti che potremo implementare presso i negozi, l'inventario con gli oggetti collezionati dal giocatore.

Gestisce inventario virtuale (carte, cosmetici, token) e link a un’entità “offerta” esterna.
Logica di assegnazione: “quando succede X, l’utente ottiene Y”.

## Identity
La responsabilità di questo modulo è gestire:
Autenticazione, Utenti, Ruoli, Permessi

Questo è il modulo che gestisce l'autenticazione dell'utente sulla piattaforma.

Usa Identity di net core.

## Profiles
La responsabilità di questo modulo è gestire:
Profili giocatore, Diario di viaggio, feedback delle esperienze, suggerimenti per migliorie, cosmetics

Questo è il modulo che gestisce il profilo giocatore di un utente, le skin da applicare e possedute dal giocatore, raccoglie anche i feedback delle esperienze, i luoghi che ha visitato e offre uno spazio per proporre suggerimenti o altri luoghi da implementare.

Attenzione alla gestione dei cosmetics:
**Rewards**: definisce i tipi di oggetti ottenibili (carte, skin, badge).
**Profiles**: tiene solo cosa è equipaggiato e l'inventario del profilo.
Se mettiamo in Profiles sia la definizione della skin, sia l’ownership, Rewards perde senso.

## PartnerHub (oppure lo fondiamo in ContentCreators)
La responsabilità di questo modulo è gestire:
Partners, Enti locali, Esercenti, Associazioni... e i contenuti da loro creati

Questo modulo ha le responsabilità che riguardano i partner di Playtalia:
- onboarding per i partner di Playtalia che usano l'app per creare contenuti.
- definizione delle offerte dei partner (es. 10% sconto bar X) e condizioni. **Rewards** usa queste offerte come possibile “payload” delle ricompense.
- creazione di comunità, pagine wiki, contenuti e percorsi, inserimento degli eventi.

Agisce come unica fonte di verità per i dati dei partner (accordi, tipi di contenuto permessi, revenue share, contatti) e definisce che tipo di contenuti possono creare (es. solo offerte, anche percorsi, anche eventi), che poi **ContentCreators** userà.

## Notifications
La responsabilità di questo modulo è gestire:
Notifiche di percorsi vicini all'utente, novità e varie altre notifiche

Questo è il modulo che gestisce le notifiche dell'app.

Gestisce:
- canali (push, email, in-app) e template di messaggi.
- subscription/opt-in (collegato a Compliance per i consensi).
- riceve eventi dagli altri moduli (es. RoutePublished, EventStartingSoon) e trasformarli in notifiche.

## Billing
La responsabilità di questo modulo è gestire:
Acquisti in-app

Questo modulo gestisce i metodi di pagamento e gli acquisti in-app.

Gestisce solo flussi di denaro: acquisti di pacchetti, percorsi premium, bundle di cosmetici, fee partner.
Non sa nulla di carte collezionabili/missioni, solo di ordini, pagamenti, fatture.

## Telemetry
La responsabilità di questo modulo è gestire:
L'uso dell'app e dei percorsi da parte dei giocatori: quali percorsi sono scelti, quali missioni vengono scelte, quali enigmi vengono risolti, quanti percorsi vengono abbandonati e quando vengono abbandonati.

Questo modulo è per l'analitica dei dati.
Produce eventi solo usando le API/policy di **Compliance** (es. “dammi un ID pseudonimo per quest’utente”).
**Telemetry** non deve “inventarsi” da sola come offuscare; esegue le regole di Compliance.

## Discovery
La responsabilità di questo modulo è gestire:
La ricerca di luoghi e punti d'interesse, nonché gli eventi

Questo modulo viene alimentato dagli eventi dei moduli (Content + GeoPlaces + Experiences)

Questo modulo agisce come Facade di ricerca e discovery trasversale (Content + GeoPlaces + Experiences)