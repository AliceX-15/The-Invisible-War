# The Invisible War — Sintesi del progetto

## Obiettivo

Il progetto studia gli incidenti informatici raccolti da EuRepoC per verificare se sia possibile individuare profili ricorrenti sulla base di attori, tipologie di attacco, destinatari, Paesi coinvolti e contesto geopolitico.

## Dataset

È stato utilizzato il Global Dataset of Cyber Incidents di EuRepoC, versione 1.3: 3.414 incidenti, 85 variabili originali e periodo 2000–2024. La copertura geografica riportata nell'analisi è del 97,48%.

La prima fase ha riguardato controlli di qualità, identificativi e duplicati, oltre all'esame dei valori mancanti. I valori NaN e “Not available” sono stati mantenuti distinti durante l'esplorazione.

## Analisi esplorativa

Sono state studiate le distribuzioni temporali e geografiche degli incidenti e le relazioni tra tipologie, attori e destinatari. I confronti utilizzano conteggi e percentuali, oltre a heatmap e grafici temporali.

L'impatto economico non è stato usato come variabile centrale perché disponibile soltanto per 94 incidenti, pari al 2,75% del dataset.

## Preparazione e modello

Le variabili categoriche sono state convertite in una matrice numerica tramite codifica Multi-Hot, adatta a incidenti associati a più categorie. L'anno è stato standardizzato. La matrice finale contiene 3.414 righe e 78 caratteristiche.

È stato applicato K-Means con sette cluster. La scelta di K è stata guidata da Elbow Method e Silhouette Score. La Silhouette pari a 0,1962 indica che i gruppi non sono nettamente separati, perciò la soluzione viene interpretata in senso esplorativo.

La PCA è stata utilizzata per rappresentare i dati in due dimensioni, non per addestrare K-Means. Le prime due componenti spiegano circa il 33,1% della varianza.

## Profili individuati

- **C0:** attori non attribuiti.
- **C1:** furto di dati legato a Stati.
- **C2:** Disruption non statale storica.
- **C3:** attori affiliati a Stati.
- **C4:** attori statali o attribuzione incerta.
- **C5:** Disruption non statale recente.
- **C6:** ransomware e bersagli critici.

Le etichette sono descrittive e sono state assegnate dopo l'analisi dei profili; non sono categorie predefinite del dataset.

## Robustezza

Il confronto tramite Adjusted Rand Index mostra ARI = 0,998 cambiando inizializzazione, 0,656 senza categorie incerte, 0,637 senza variabili temporali e 0,528 rimuovendo entrambe le famiglie. La soluzione è quindi molto stabile rispetto all'inizializzazione, ma risente in misura moderata di alcune famiglie di variabili.

## Conclusioni

Nel dataset emergono profili ricorrenti riconducibili a incidenti legati ad attori statali, attività non statali e casi con attribuzione incerta. I cluster sono una sintesi utile per esplorare il fenomeno, ma non costituiscono una tassonomia definitiva né uno strumento predittivo.

## Limiti

I principali limiti sono la copertura variabile della raccolta, i valori mancanti, la bassa disponibilità dell'impatto economico, la Silhouette contenuta e le scelte di codifica/distanza per variabili categoriche.

## Riferimenti

- [EuRepoC – Global Dataset](https://eurepoc.eu/)
- [EuRepoC – Methodology](https://eurepoc.eu/methodology/)
- EuRepoC – Cyber Conflict Briefing 2023.
- Microsoft – Digital Defense Report 2024.
- ENISA – Sectorial Threat Landscape: Public Administration (novembre 2025).
