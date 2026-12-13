# The Invisible War

**Analisi esplorativa e clustering degli incidenti informatici globali**

## Panoramica

*The Invisible War* analizza gli incidenti informatici documentati a livello internazionale per individuare profili ricorrenti in relazione agli attori coinvolti, alle tipologie di attacco, ai destinatari, ai Paesi e al contesto geopolitico.

Il progetto utilizza il **Global Dataset of Cyber Incidents di EuRepoC, versione 1.3** e combina analisi esplorativa, visualizzazione dei dati e clustering non supervisionato.

**Domanda di ricerca:** è possibile individuare gruppi di incidenti informatici che presentano caratteristiche simili rispetto ad attori, bersagli e contesto geopolitico?

## Dati e metodologia

| Elemento | Descrizione |
|---|---|
| Dataset | EuRepoC Global Dataset of Cyber Incidents v1.3 |
| Osservazioni | 3.414 incidenti |
| Periodo | 2000–2024 |
| Variabili originali | 85 |
| Copertura geografica | 97,48% |
| Clustering | K-Means, K=7 |
| Visualizzazione multidimensionale | PCA |

Le attività principali comprendono il controllo della qualità del dataset, l'analisi delle distribuzioni temporali e geografiche, il confronto tra tipologie di attacco e categorie di attore, la codifica Multi-Hot delle variabili categoriche, l'applicazione di K-Means e la verifica della robustezza tramite Adjusted Rand Index.

## Risultati principali

L'analisi individua sette profili descrittivi:

| Cluster | Profilo interpretativo |
|---|---|
| C0 | Attori non attribuiti |
| C1 | Furto di dati legato a Stati |
| C2 | Disruption non statale storica |
| C3 | Attori affiliati a Stati |
| C4 | Attori statali o attribuzione incerta |
| C5 | Disruption non statale recente |
| C6 | Ransomware e bersagli critici |

Il modello con sette cluster è una soluzione esplorativa: il Silhouette Score pari a **0,1962** segnala una separazione debole e una parziale sovrapposizione tra i gruppi. La stabilità rispetto a inizializzazioni differenti è invece molto alta (**ARI = 0,998**).

## Conclusioni e limiti

I risultati suggeriscono che nel dataset esistono configurazioni ricorrenti di incidenti, ma non costituiscono una classificazione definitiva degli attacchi, non identificano necessariamente gruppi reali di aggressori e non permettono di prevedere eventi futuri.

L'interpretazione deve tenere conto della copertura variabile della raccolta, dei casi non attribuiti, della disponibilità limitata dei dati economici e della separazione non netta tra cluster.

## Documentazione

- [Presentazione PowerPoint](docs/The_Invisible_War.pptx)
- [Relazione tecnica del progetto](docs/Relazione%20tecnica.pdf)

## Dataset e fonti

- [EuRepoC – Global Dataset](https://eurepoc.eu/)
- [EuRepoC – Methodology](https://eurepoc.eu/methodology/)
- [EuRepoC – Cyber Conflict Briefing 2023](https://eurepoc.eu/wp-content/uploads/2024/01/EuRepoC-Cyber-Conflict-Briefing-2023-Cyber-Activity-Balance.pdf)
- [Microsoft – Digital Defense Report 2024](https://www.microsoft.com/en-us/security/security-insider/intelligence-reports/microsoft-digital-defense-report-2024)
- [ENISA – Sectorial Threat Landscape: Public Administration](https://www.enisa.europa.eu/publications/enisa-sectorial-threat-landscape-public-administration)

## Uso dell'AI generativa
- **Dove ha aiutato:** nella scelta e preparazione del dataset, nell'organizzazione del notebook, nella scrittura del codice e nella creazione dei grafici.
- **Errore principale riscontrato:** inizialmente non era stata standardizzata la variabile anno, che rischiava di avere un'influenza eccessiva sul clustering.
- **Grafici:** alcune rappresentazioni avevano etichette sovrapposte o problemi di leggibilità, che ho corretto modificando il codice.
- **Il mio contributo:** ho verificato i risultati, corretto gli errori e controllato che le conclusioni fossero coerenti con i dati e i grafici.
