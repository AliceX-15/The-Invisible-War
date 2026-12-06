# The Invisible War
## Relazione descrittiva del progetto

### Introduzione

*The Invisible War* è un progetto di Visualizzazione dei Dati dedicato all'analisi degli incidenti informatici documentati a livello internazionale. Il titolo richiama la natura spesso poco visibile dei conflitti cyber: operazioni digitali che possono colpire istituzioni, aziende e infrastrutture, sottrarre informazioni o interrompere servizi, pur non essendo sempre immediatamente percepite dall'opinione pubblica.

Il progetto parte da una domanda di ricerca: **è possibile individuare gruppi di incidenti informatici che presentano caratteristiche simili rispetto agli attori coinvolti, ai Paesi bersaglio e al contesto geopolitico?** L'obiettivo non è identificare direttamente gli autori degli attacchi, ma riconoscere profili ricorrenti all'interno dei dati e descriverne le caratteristiche.

### Dataset e controllo della qualità

La fonte principale è il *Global Dataset of Cyber Incidents* di EuRepoC, versione 1.3. Il dataset analizzato comprende **3.414 incidenti**, copre il periodo **2000–2024** e presenta **85 variabili originali**. La copertura geografica è pari al **97,48%**. Le informazioni riguardano, tra gli altri aspetti, attori e iniziatori, destinatari, Paesi coinvolti, tipologie di attacco, contesto geopolitico e date.

Prima di procedere con l'analisi è stata verificata la qualità dei dati. Non sono stati individuati record completamente duplicati né identificativi duplicati: i 3.414 ID risultano univoci. Sono stati inoltre esaminati i valori mancanti, presenti sotto forma di `NaN` oppure `Not available`. Le due rappresentazioni sono state mantenute durante l'esplorazione, evitando di eliminare in blocco gli incidenti incompleti. La scelta è importante perché l'assenza di informazioni sull'attore o sul contesto può caratterizzare alcuni gruppi di eventi.

### Analisi esplorativa e visualizzazione

La prima parte dell'analisi studia come gli incidenti si distribuiscono nel tempo, nello spazio e in base alle tipologie e agli attori. Le visualizzazioni includono grafici temporali, grafici a barre e heatmap per confrontare Paesi, categorie di attacco, attori e destinatari.

Nel dataset si osserva una crescita degli incidenti registrati negli anni più recenti, con un massimo di **723 casi nel 2023** e **700 nel 2024**. Questi valori descrivono gli eventi raccolti dalla fonte e non necessariamente l'andamento reale di tutti gli attacchi avvenuti: la copertura e i processi di documentazione possono variare nel tempo.

Gli Stati Uniti sono il Paese più frequentemente associato agli incidenti, con 871 associazioni, seguiti dalla Russia con 220. Poiché un singolo incidente può coinvolgere più Paesi, questi dati rappresentano associazioni incidente–Paese e non conteggi esclusivi di incidenti unici per ciascun Paese.

Tra le tipologie più rappresentate compaiono *Hijacking with Misuse*, *Disruption* e *Data Theft*. Tra le categorie di attore, i gruppi non statali costituiscono la categoria più numerosa, mentre una quota significativa degli eventi non risulta attribuita. I confronti tra variabili evidenziano alcune associazioni: la *Disruption* è particolarmente rappresentata tra i gruppi non statali, mentre il *Data Theft* compare con frequenza tra gli attori statali e affiliati.

L'impatto economico è stato esaminato ma non è stato utilizzato come elemento centrale: una fascia economica è disponibile soltanto per **94 incidenti su 3.414**, pari al **2,75%**. Una copertura così limitata non permette di generalizzare la distribuzione economica all'intero dataset.

### Preparazione dei dati e metodologia

Per applicare un algoritmo di clustering, le informazioni categoriche devono essere trasformate in una rappresentazione numerica. Sono state selezionate le variabili considerate più pertinenti alla domanda di ricerca, tra cui Paesi e categorie dei destinatari, Paese e categoria dell'attore, data di inizio e contesto del conflitto cibernetico.

Le variabili categoriche sono state codificate tramite rappresentazione **Multi-Hot**: a ogni categoria corrisponde una colonna binaria, valorizzata a 1 quando la categoria è presente e a 0 altrimenti. Questa codifica è adatta al dataset perché un singolo incidente può essere associato a più Paesi o categorie. L'anno è stato standardizzato per renderne la scala confrontabile con quella delle variabili binarie. La matrice finale contiene **3.414 righe e 78 caratteristiche**: 77 variabili codificate più l'anno standardizzato.

Il modello scelto è **K-Means**, un algoritmo di apprendimento non supervisionato. Non vengono fornite etichette predefinite: il modello assegna gli incidenti ai gruppi in base alla distanza tra i vettori che li rappresentano. La scelta del numero di gruppi è stata valutata con *Elbow Method* e *Silhouette Score*. L'Elbow Method ha suggerito **K=7** come compromesso tra compattezza dei gruppi e complessità del modello. Il Silhouette Score è pari a **0,1962**, un valore basso che segnala una separazione debole e una parziale sovrapposizione tra i gruppi. La soluzione va quindi interpretata in senso esplorativo.

L'inizializzazione è stata effettuata con `k-means++`, utilizzando dieci inizializzazioni e un `random_state` fissato a 42 per favorire la riproducibilità. La soluzione assegna a ciascun incidente un'etichetta da C0 a C6.

### Visualizzazione e profili individuati

Per rappresentare i dati in due dimensioni è stata utilizzata la **PCA (Principal Component Analysis)**. La riduzione a due componenti serve alla visualizzazione: K-Means è stato addestrato sulle 78 caratteristiche della matrice preparata, non sulle sole due componenti del grafico. Le prime due componenti spiegano complessivamente circa il **33,1% della varianza**. La prima componente è fortemente correlata con l'anno di inizio (correlazione di Spearman pari a 0,87), indicando che la dimensione temporale contribuisce in modo importante alla struttura rappresentata.

I cluster sono stati interpretati analizzando le medie standardizzate delle caratteristiche e confrontandole con le distribuzioni delle tipologie, dei destinatari, degli iniziatori e del contesto geopolitico. Sono stati assegnati i seguenti nomi descrittivi:

- **C0 – Attori non attribuiti:** gruppo caratterizzato soprattutto dalla mancanza di informazioni sull'iniziatore e sui Paesi associati.
- **C1 – Furto di dati legato a Stati:** profilo associato al *Data Theft* e ad attori statali o affiliati.
- **C2 – Disruption non statale storica:** profilo non statale caratterizzato soprattutto da eventi di interruzione, con una componente temporale più datata.
- **C3 – Attori affiliati a Stati:** gruppo caratterizzato dalla presenza di attori affiliati a Stati.
- **C4 – Attori statali o attribuzione incerta:** profilo più eterogeneo, con iniziatori classificati come statali e una quota consistente di casi sconosciuti.
- **C5 – Disruption non statale recente:** profilo non statale più recente, associato a questioni geopolitiche di sistema o ideologia, risorse e territorio.
- **C6 – Ransomware e bersagli critici:** profilo non statale associato al ransomware e a una presenza significativa di infrastrutture critiche.

I nomi sono stati scelti per sintetizzare i tratti prevalenti e non rappresentano categorie ufficiali definite da EuRepoC o fornite al modello. Le percentuali utilizzate per confrontare i cluster sono calcolate sul totale degli incidenti appartenenti al singolo gruppo; poiché alcune variabili sono multi-etichetta, le percentuali non devono necessariamente sommare a 100%.

L'intensità degli incidenti è stata analizzata successivamente e non è stata utilizzata per costruire i cluster. È quindi un elemento descrittivo aggiuntivo, non una variabile che ha determinato la formazione dei gruppi.

### Robustezza e limiti

La stabilità della soluzione è stata valutata con l'**Adjusted Rand Index (ARI)**, che confronta due partizioni degli stessi dati. Cambiando inizializzazione si ottiene un ARI pari a **0,998**, quindi una soluzione quasi identica. Rimuovendo le categorie incerte l'ARI è 0,656; rimuovendo le variabili temporali è 0,637; rimuovendo entrambe le famiglie di variabili scende a 0,528. Il risultato è molto stabile rispetto all'inizializzazione, ma risente in misura moderata delle informazioni temporali e delle categorie incerte.

I principali limiti riguardano la copertura variabile della raccolta, i valori mancanti, l'aggregazione dei Paesi meno frequenti nella categoria `Other` e la disponibilità molto ridotta dell'impatto economico. Sul piano metodologico, la Silhouette bassa indica cluster non nettamente separati. La codifica Multi-Hot combinata con la distanza euclidea è una scelta operativa utile, ma non esaurisce tutte le possibili modalità di misurare la somiglianza tra dati categorici. Inoltre, la PCA evidenzia una forte influenza della dimensione temporale sulla prima componente.

### Conclusioni

L'analisi consente di individuare profili ricorrenti tra gli incidenti informatici raccolti da EuRepoC. In modo sintetico, emergono profili statali o collegati a Stati, associati in particolare al furto di dati; profili non statali, caratterizzati da *Disruption* o ransomware e da diversi tipi di destinatari; e profili in cui l'attribuzione rimane incerta o incompleta.

I sette cluster costituiscono una sintesi descrittiva utile per esplorare le relazioni tra attori, obiettivi, tipologie e contesto. Non rappresentano una tassonomia definitiva, non identificano necessariamente gruppi reali di aggressori e non permettono di prevedere gli attacchi futuri. Il contributo principale del progetto è mostrare come analisi esplorativa, visualizzazione e clustering possano rendere più leggibile un fenomeno complesso, mantenendo espliciti i limiti dei dati e del modello.

### Fonti

- [EuRepoC – Global Dataset](https://eurepoc.eu/)
- [EuRepoC – Methodology](https://eurepoc.eu/methodology/)
- EuRepoC – *Cyber Conflict Briefing 2023*
- Microsoft – *Digital Defense Report 2024*
- ENISA – *Sectorial Threat Landscape: Public Administration* (novembre 2025)
