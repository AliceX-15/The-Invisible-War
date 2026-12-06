# The Invisible War

**Analisi esplorativa e clustering degli incidenti informatici globali**  
Progetto universitario di Visualizzazione dei Dati.

## Panoramica

*The Invisible War* analizza gli incidenti informatici documentati a livello internazionale per individuare profili ricorrenti in relazione agli attori coinvolti, alle tipologie di attacco, ai destinatari, ai Paesi e al contesto geopolitico.

Il progetto utilizza il **Global Dataset of Cyber Incidents di EuRepoC, versione 1.3** e combina analisi esplorativa, visualizzazione dei dati e clustering non supervisionato. La domanda di ricerca è:

> È possibile individuare gruppi di incidenti informatici che presentano caratteristiche simili rispetto ad attori, bersagli e contesto geopolitico?

## Dati e metodologia

- **Dataset:** EuRepoC Global Dataset of Cyber Incidents v1.3
- **Osservazioni:** 3.414 incidenti
- **Periodo:** 2000–2024
- **Variabili originali:** 85
- **Copertura geografica:** 97,48%
- **Clustering:** K-Means, con (K=7)
- **Riduzione dimensionale per la visualizzazione:** PCA

Le attività principali comprendono:
1. controllo della qualità del dataset e analisi dei valori mancanti;
2. analisi delle distribuzioni temporali e geografiche;
3. confronto tra tipologie di attacco, attori, destinatari e contesto;
4. codifica Multi-Hot delle variabili categoriche e standardizzazione dell'anno;
5. applicazione e valutazione del modello K-Means;
6. interpretazione dei cluster e verifica della robustezza tramite Adjusted Rand Index.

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

I sette cluster possono essere letti, in modo sintetico, come profili statali o legati a Stati, profili non statali e profili caratterizzati da attribuzione incerta.

Il modello con sette cluster è una soluzione esplorativa: il Silhouette Score pari a **0,1962** segnala una separazione debole e una parziale sovrapposizione tra i gruppi. La stabilità rispetto a inizializzazioni differenti è invece molto alta (**ARI = 0,998**).

## Conclusioni e limiti

I risultati suggeriscono che nel dataset esistono configurazioni ricorrenti di incidenti, ma non costituiscono una classificazione definitiva degli attacchi, non identificano necessariamente gruppi reali di aggressori e non permettono di prevedere eventi futuri.

L'interpretazione deve tenere conto della copertura variabile della raccolta, dei casi non attribuiti, della disponibilità limitata dei dati economici e della separazione non netta tra cluster.

## Materiali del progetto

- **Presentazione:** `docs/The_Invisible_War_colori_cluster.pptx`
- **Relazione del progetto:** `docs/Relazione_The_Invisible_War.docx`
- **Sintesi in Markdown:** [docs/project-overview.md](docs/project-overview.md)

## Dataset e fonti

- [EuRepoC – Global Dataset](https://eurepoc.eu/)
- [EuRepoC – Methodology](https://eurepoc.eu/methodology/)
- EuRepoC – Cyber Conflict Briefing 2023
- Microsoft – Digital Defense Report 2024
- ENISA – Sectorial Threat Landscape: Public Administration (novembre 2025)

---

*Progetto realizzato per il corso universitario di Visualizzazione dei Dati.*
