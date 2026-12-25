# Formulazione - temi d'esame (2022-2026)

> [!NOTE]
> Come è fatto questo file
>
>Raccolta dei temi d'esame di Ricerca Operativa I (Roma Tre) con i soli **esercizi di formulazione** risolti secondo il formato standard (Variabili → Funzione Obiettivo → Vincoli → Non negatività). Per gli altri esercizi di ogni esame (grafici, PL, dualità, teoria) è indicato l'argomento nell'indice, da svolgere separatamente.
>L'esercizio di formulazione dell'**Esonero E del 28/11/2025** (cassette dell'orto) è già svolto in [Formulazione.md](./Formulazione.md).
>
>Gli scenari sotto sono **adattamenti per studio**, non trascrizioni dei testi ufficiali; i PDF degli esami **non sono inclusi** in questo repository.

***

## Mappa rapida: tipologia → trappola tipica

| Tipologia | Esercizi qui | Trappola numero uno |
|---|---|---|
| Allocazione/coverage di risorse | odontoiatrici, tostatrici | capacità **per tipo**, non poolizzata; unità (q→kg, h↔giorno) |
| Makespan su tempo | letti ASL | $T$ come variabile, $x_{iA}+x_{iB}\le T$; binarie solo se "un fornitore, un ospedale" |
| Miscelazione (processi o componenti) | integratori, asfalto | pesi in grammi; indici medi → moltiplica per le tonnellate totali |
| Pianificazione multi-periodo | vinicola | ricavi anno 1 = budget anno 2 **e** incasso in F.O.; hl→L ×100 |
| Turnazioni | autisti | versione semplice (copertura per tipo) vs pattern di turno combinati |
| Trasporto | farmaci, arance, corsi ENAC | bilancia offerte/domande ($\le$ o $=$); archi vietati = variabili assenti; offerta<domanda → origine fittizia |

> [!TIP]
> Tutti i temi d'esame hanno in genere **un** esercizio di formulazione (quelli qui) + uno di algoritmi (grafico) + uno di PL/dualità. I temi completi con tutti e tre gli esercizi sono nell'indice sotto: gli esercizi non di formulazione sono da svolgere singolarmente.

***

## Indice temi d'esame

| Tema | Esercizio 1 | Esercizio 2 | Esercizio 3/4 |
|---|---|---|---|
| Esame A 15/07/2022 | **Formulazione** (odontoiatrici) | Prim-Dijkstra da vertice 6, 9 vertici | PL: forma standard, simplesso rivisto, sensitività costo, duale (ortogonalità) |
| Esame A 10/07/2024 | **Formulazione** (letti ASL) | Ford-Fulkerson, flusso iniziale da verificare | PL ottimo/illimitato + duale + teorema; domanda teoria |
| Esame A 11/09/2023 | **Formulazione** (integratori) | Ford-Fulkerson (sorgente 9, pozzo 8) | PL: verifica ottimalità x=(12,0,-2,1,0), duale, forma standard; teoria |
| Esame B 15/07/2022 | **Formulazione** (vinicola) | Dijkstra da nodo 7, 9 nodi | PL: forma standard, simplesso rivisto, sensitività b, duale |
| Esame B 11/07/2023 | PL: forma standard, simplesso, duale | Dijkstra da 10; Prim-Dijkstra da 7; soluzioni ottime multiple | 2 domande teoria |
| Esame B 10/07/2024 | **Formulazione** (autisti IsolAuto) | Dijkstra da matrice di incidenza, nodo 9 | PL ottimo/illimitato + duale + teorema |
| Esame B 23/07/2025 (2° app.) | PL: simplesso rivisto, duale, teorema | Albero ricoprente (Kruskal o Prim), 16 lati | Definizioni SBA + teorema SBA ottima; verifica vettori candidati |
| Esame Invernale 2024 | Dijkstra da 8; Prim-Dijkstra da 7; confronto pesi | PL: simplesso, duale, costo duale | 2 domande teoria |
| Esame B 23/02/2026 (2° app.) | **Formulazione** (asfalto aeroporto) | Teoria | PL: simplesso rivisto + duale |
| Esame B 20/07/2026 | **Formulazione** (corsi ENAC → [sezione](#esame-b-del-20072026--corsi-enac-trasporto)) | Domanda teoria | PL: min $2x_1+2x_2-3x_4$ con vincolo di uguaglianza e $x_1,x_4\le0$ + teorema; grafi: albero ricoprente 7 vertici/16 lati → [svolto](%22Algoritmi%20su%20grafi.md%22) ($T^\ast$ peso 22, unico) |
| Esame B 01/07/2026 | Domanda teoria | PL: tra $A=(0,0,0,0)$, $B=(1/3,0,2/3,0)$, $C=(-1,-1,1,0)$ quale è ottima? (max $2x_1+2x_2-3x_4$) → [svolto](%22Esercizi%20svolti%20-%20PL%20e%20dualit%C3%A0.md%22) | PL: max $x_1-2x_2$ con $x_1,x_2$ **libere**: ottimo $(-2,-2)$, duale $w^\ast=2$ → [svolto](%22Esercizi%20svolti%20-%20PL%20e%20dualit%C3%A0.md%22); grafi: Dijkstra dal nodo 7 su 7 nodi e 18 archi, no ottime multiple → [svolto](%22Algoritmi%20su%20grafi.md%22) |
| Esonero A 30/06/2022 | **Formulazione** (tostatrici caffè) | Floyd-Warshall su 5 nodi, cicli negativi | Duale di un PL |
| Esonero B 30/06/2022 | **Formulazione** (arance) | Ford-Fulkerson (arco b cap 60) | Duale di un PL |
| Esonero A 11/04/2025 | Prim-Dijkstra/Kruskal su 7 vertici, 16 lati | **Formulazione** (farmaci, variante PLN) | PL 2D: poliedro, vertici, direzioni estreme; teoria |
| Esonero E 28/11/2025 | Dijkstra da nodo 4, 8 nodi | **Formulazione** (orto stellato → vedi [Formulazione.md](./Formulazione.md)) | Definizioni euleriane; PL 2D: poliedro, vertici, direzioni |
| Esonero 26/04/2022 A | PL: metodo grafico, direzioni estreme, min→max | Forma standard + simplesso rivisto | Teoria |
| Esonero 26/04/2022 B | PL: metodo grafico, direzioni estreme | Forma standard + simplesso rivisto | Teoria |
| Esonero 26/04/2022 C | Simplesso rivisto (3 eq., x≥0) | Proiezione propria + grafico/Fourier-Motzkin + forma standard | Teoria |
| Esonero 26/04/2022 D | Simplesso rivisto (3 eq., x≥0) | Proiezione propria + grafico/Fourier-Motzkin + forma standard | Teoria |

***

## Esame A del 15/07/2022 — Centro odontoiatrico

> [!NOTE]
>### Esame A del 15/07/2022, Esercizio 1

Scenario adattato per studio: un gruppo di medici fonda un centro odontoiatrico. Tipologie di cura: ablazione tartaro (AT, 30 min), otturazioni molari/premolari (OMP, 45 min), montaggio protesi (RP, 1 ora), estrazione elementi dentali (EED, 1,5 ore). Ogni medico è assegnato a **una sola cura alla volta**, rispetta i tempi e svolge personalmente ogni cura. Richiesta giornaliera: 100 AT, 40 OMP, 20 EED, 10 RP. Ogni medico lavora al massimo **5 ore al giorno** e può svolgere ogni tipo di cura. A parità di costo orario per medico, formulare come PL il minimo numero complessivo di medici richiesto giornalmente.

**Tipologia:** Allocazione di risorse (copertura a capacità per risorsa).

**Variabili di decisione:** per ogni tipologia di cura $k$, $x_k$ = numero di medici addetti a $k$ in giornata ($k \in \{AT, OMP, RP, EED\}$).

**Funzione obiettivo:**
$\min \; x_{AT} + x_{OMP} + x_{RP} + x_{EED}$

**Vincoli** (le 5 ore = 300 minuti di capacità per medico, usati solo sulla cura $k$):

$$
\begin{cases}
300\,x_{AT} \ge 30 \cdot 100\\
300\,x_{OMP} \ge 45 \cdot 40\\
300\,x_{RP} \ge 60 \cdot 10\\
300\,x_{EED} \ge 90 \cdot 20
\end{cases}
$$

**Non negatività:** $x_k \ge 0$ (ed eventualmente $x_k \in \mathbb{Z}$: qui escono interi comunque, $x_{AT}=10,\ x_{OMP}=6,\ x_{RP}=2,\ x_{EED}=6$, totale 24 medici).

> [!TIP]
> Trappola
>
> Il testo vieta di **poolizzare il tempo**: un medico addetto a AT non può usare i minuti residui per OMP. Per questo i vincoli sono di copertura **per tipologia**, non un unico vincolo di tempo complessivo.

***

## Esame A del 10/07/2024 — Consegna letti ASL

> [!NOTE]
>### Esame A del 10/07/2024, Esercizio 1

Scenario adattato per studio: l'ASL deve consegnare 22 letti ortopedici all'ospedale A e 19 all'ospedale B, non ne ha propri. Tre fornitori: fornitore 1 consegna 3 letti/giorno ad A **oppure** 2 a B; fornitore 2: 4 ad A oppure 3 a B; fornitore 3: 3 ad A oppure 4 a B. L'ospedale A esige tutti i letti entro 3 giorni lavorativi. Formulare la PL per la consegna dei letti ai due ospedali nel modo più rapido possibile.

**Tipologia:** Allocazione di risorse su un orizzonte temporale (makespan).

**Variabili di decisione:** per ogni fornitore $i \in \{1,2,3\}$: $x_{iA}$ = giorni in cui il fornitore $i$ consegna ad A; $x_{iB}$ = giorni in cui consegna a B; $T$ = durata complessiva della campagna di consegna (giorni).

**Funzione obiettivo:**
$\min \; T$

**Vincoli:**

$$
\begin{cases}
3x_{1A} + 4x_{2A} + 3x_{3A} \ge 22 \quad \text{(domanda A)}\\
2x_{1B} + 3x_{2B} + 4x_{3B} \ge 19 \quad \text{(domanda B)}\\
x_{iA} + x_{iB} \le T \quad \text{per } i=1,2,3 \text{ (un fornitore finisce entro } T\text{)}\\
x_{iA} \le 3 \quad \text{per } i=1,2,3 \text{ (A servito entro 3 giorni)}
\end{cases}
$$

**Non negatività:** $x_{iA}, x_{iB} \ge 0$; $T \ge 0$ (in pratica $T \ge \max$ dei carichi).

> [!TIP]
> Trappola
>
> "Oppure" NON richiede per forza binarie: la variabile di tempo per fornitore separa già i ruoli, e l'ottimo LP usa tipicamente un fornitore su un solo ospedale. Se il testo imponesse "un fornitore intero su un solo ospedale per tutta la campagna", servirebbe $y_i \in \{0,1\}$ con $x_{iA} \le 3y_i,\ x_{iB} \le T(1-y_i)$.

***

## Esame A dell'11/09/2023 — Integratori NaturaFarma

> [!NOTE]
>### Esame A dell'11/09/2023, Esercizio 1

Scenario adattato per studio: l'azienda produce 4 integratori (A, B, C, D) con profitti per grammo venduto: A 0,50 €, B 0,75 €, C 0,66 €, D 0,85 €. Quattro processi: il 1produce 3 g di A con 1,5 g di vitamine V, 1,5 g di minerali M, 2 g di fibre F; il 2 produce 5 g di B con 1 g di V, 1,25 g di M, 1,5 g di F (altre sostanze illimitate); il 3 produce 2 g di C con 1 g di V, 1,8 g di F; il 4 produce 1 g di D con 0,7 g di V, 1,7 g di M. Disponibilità: 8 kg di V, 7 kg di M, 5 kg di F. Il controllo qualità analizza 1 g di integratore per 1 kg prodotto e si richiedono almeno 9 g analizzati. Modello PL per massimizzare il profitto.

**Tipologia:** Miscelazione basata su processi (attività): le variabili contano quante volte si esegue ogni processo.

**Variabili di decisione:** $x_j$ = numero di esecuzioni (livello di attività) del processo $j$, $j = 1,\dots,4$.

**Funzione obiettivo** (profitto per esecuzione = grammi prodotto × €/g):
$\max \; 1{,}50\,x_1 + 3{,}75\,x_2 + 1{,}32\,x_3 + 0{,}85\,x_4$

**Vincoli** (tutto in grammi: 8 kg = 8000 g, ecc.):

$$
\begin{cases}
1{,}5x_1 + 1x_2 + 1x_3 + 0{,}7x_4 \le 8000 \quad \text{(V)}\\
1{,}5x_1 + 1{,}25x_2 + 1{,}7x_4 \le 7000 \quad \text{(M)}\\
2x_1 + 1{,}5x_2 + 1{,}8x_3 \le 5000 \quad \text{(F)}\\
3x_1 + 5x_2 + 2x_3 + 1x_4 \ge 9000 \quad \text{(analisi: } \text{1 g per 1 kg prodotto, } \ge 9 \text{ g)}
\end{cases}
$$

**Non negatività:** $x_j \ge 0$.

> [!CAUTION]
>Due conversioni nascoste: **kg→g** nelle disponibilità, e il vincolo di analisi è una **$\ge$ sul prodotto totale** (9 g analizzati ⇒ almeno 9 kg di prodotto), non un costo.

***

## Esame B del 15/07/2022 — Investimento vinicolo

> [!NOTE]
>### Esame B del 15/07/2022, Esercizio 1

Scenario adattato per studio: si possono investire 30000 € e coltivare 4 ettari con: uva rossa standard (costo 9500 €/ha; 45 hl al primo anno, 65 hl/giorno gli anni successivi; vende 0,75 €/L), uva rossa trattata (11000 €/ha; 20 hl poi 30 hl; 2,25 €/L), uva bianca (9000 €/ha; 60 hl poi 90 hl; 0,65 €/L). Strategia: il capitale si investe al primo anno; all'inizio del secondo si reinvestono i guadagni del primo; alla fine del secondo si smette di investire. Formulare la PL per massimizzare il guadagno alla fine del terzo anno.

**Tipologia:** Pianificazione multi-periodo (attività su orizzonte temporale).

**Variabili di decisione:** $x_R, x_P, x_B$ = ettari piantati al **primo** anno (rossa, rossa pregiata, bianca); $y_R, y_P, y_B$ = ettari piantati al **secondo** anno.

Ricavi unitari per ettaro (1 hl = 100 L): anno 1: $r^{(1)} = (3375,\ 4500,\ 3900)$; anni successivi: $r^{(2)} = (4875,\ 6750,\ 5850)$.

**Funzione obiettivo** (cassa finale al 3° anno = ricavi anno 3 + cassa trasportata; la costante 30000 si può omettere):
$\max \; 4875(x_R+y_R) + 6750(x_P+y_P) + 5850(x_B+y_B) + \big[3375x_R + 4500x_P + 3900x_B\big] - \big[9500x_R + 11000x_P + 9000x_B\big] - \big[9500y_R + 11000y_P + 9000y_B\big]$

**Vincoli:**

$$
\begin{cases}
9500x_R + 11000x_P + 9000x_B \le 30000 \quad \text{(capitale anno 1)}\\
9500y_R + 11000y_P + 9000y_B \le 3375x_R + 4500x_P + 3900x_B \quad \text{(anno 2 finanziato dai ricavi anno 1)}\\
x_R + x_P + x_B + y_R + y_P + y_B \le 4 \quad \text{(ettari disponibili)}
\end{cases}
$$

**Non negatività:** tutte le variabili $\ge 0$.

> [!CAUTION]
>Il ricavo dell'anno 1 compare **due volte** (viene reinvestito e, se non speso, resta in cassa): per questo nel vincolo 2 è il budget e nell'obiettivo entra come incasso netto. E attenzione hl→litri (×100) nei prezzi.

***

## Esame B del 10/07/2024 — Turnazione autisti IsolAuto

> [!NOTE]
>### Esame B del 10/07/2024, Esercizio 1

Scenario adattato per studio: la ditta di autonoleggio con conducente deve turnizzare gli autisti per tre resort (A, B, C). Corse: 1 porto→A (30 min), 2 porto→B (60 min), 3 porto→C (90 min), 4 aeroporto→C (75 min). Ogni veicolo ha un conducente fisso, ogni conducente copre un solo cliente per tutta la corsa; tutti possono fare tutto; turni da 3 ore. Domanda media giornaliera: 20 corse 1, 15 corse 2, 12 corse 3, 23 corse 4. Formulazione PL che minimizza il numero di turni.

**Tipologia:** Pianificazione di attività / turnazioni (copertura).

**Variabili di decisione:** $x_k$ = numero di turni giornalieri dedicati alla corsa tipo $k$, $k = 1,\dots,4$. In un turno da 180 min un autista compie $\lfloor 180/dur_k \rfloor$ corse dello stesso tipo: 6, 3, 2, 2.

**Funzione obiettivo:**
$\min \; x_1 + x_2 + x_3 + x_4$

**Vincoli** (copertura domanda):

$$
\begin{cases}
6x_1 \ge 20\\
3x_2 \ge 15\\
2x_3 \ge 12\\
2x_4 \ge 23
\end{cases}
$$

**Non negatività:** $x_k \ge 0$ (in pratica interi: $4+5+6+12 = 27$ turni).

> [!TIP]
> Trappola
>
> Versione più ricca (se il testo ammette **combinare** corse nello stesso turno, es. 30+60+90 = 180): si formulano **pattern di turno** $x_p$ (una variabile per combinazione fattibile di corse dentro 180 min) e i vincoli coprono la domanda per tipo di corsa. È la stessa logica delle turnazioni con pattern del corso.

***

## Esame B del 23/02/2026 — Aeroporto ViaggiareSereni (asfalto)

> [!NOTE]
>### Esame B del 23/02/2026 (2° appello), Esercizio 1

Scenario adattato per studio: l'aeroporto produce conglomerati bituminosi per tre aree (Pista principale, Taxiway, Piazzale aeromobili) combinando quattro componenti presso l'impianto interno.

| Componente | Costo (€/ton) | Resistenza | Flessibilità | Disponibilità (ton) |
|---|---|---|---|---|
| Inerte calcareo | 28 | 6 | 5 | 5.000 |
| Inerte basaltico | 35 | 9 | 4 | 4.000 |
| Fresato riciclato | 18 | 4 | 6 | 3.500 |
| Legante bituminoso modificato | 90 | 3 | 10 | 2.000 |

Requisiti per miscela: Pista $4.000$ t con resistenza media $\ge 7{,}5$ e flessibilità media $\ge 5$; Taxiway $3.000$ t con resistenza media $\ge 6{,}5$ e flessibilità media $\ge 5{,}5$; Piazzale $2.500$ t con resistenza media $\ge 7{,}5$ e flessibilità media $\ge 5$.

**Tipologia:** Miscelazione su componenti (qualità *media* per miscela).

**Variabili di decisione:** $x_{k,m}$ = tonnellate del componente $k \in \{Cal, Bas, Fre, Leg\}$ destinate alla miscela $m \in \{Pis, Tax, Pia\}$.

**Funzione obiettivo:**
$\min \sum_{k,m} c_k\, x_{k,m}$ con $c = (28, 35, 18, 90)$.

**Vincoli:**

$$
\begin{cases}
\sum_k x_{k,Pis} = 4000,\quad \sum_k x_{k,Tax} = 3000,\quad \sum_k x_{k,Pia} = 2500 & \text{(fabbisogni a tonnellate fisse)}\\[2pt]
6x_{Cal,Pis} + 9x_{Bas,Pis} + 4x_{Fre,Pis} + 3x_{Leg,Pis} \ge 7{,}5 \cdot 4000 & \text{(resistenza Pista)}\\
5x_{Cal,Pis} + 4x_{Bas,Pis} + 6x_{Fre,Pis} + 10x_{Leg,Pis} \ge 5 \cdot 4000 & \text{(flessibilità Pista)}\\
6x_{Cal,Tax} + 9x_{Bas,Tax} + 4x_{Fre,Tax} + 3x_{Leg,Tax} \ge 6{,}5 \cdot 3000 & \text{(resistenza Taxiway)}\\
5x_{Cal,Tax} + 4x_{Bas,Tax} + 6x_{Fre,Tax} + 10x_{Leg,Tax} \ge 5{,}5 \cdot 3000 & \text{(flessibilità Taxiway)}\\
6x_{Cal,Pia} + 9x_{Bas,Pia} + 4x_{Fre,Pia} + 3x_{Leg,Pia} \ge 7{,}5 \cdot 2500 & \text{(resistenza Piazzale)}\\
5x_{Cal,Pia} + 4x_{Bas,Pia} + 6x_{Fre,Pia} + 10x_{Leg,Pia} \ge 5 \cdot 2500 & \text{(flessibilità Piazzale)}\\[2pt]
\sum_m x_{Cal,m} \le 5000,\quad \sum_m x_{Bas,m} \le 4000,\quad \sum_m x_{Fre,m} \le 3500,\quad \sum_m x_{Leg,m} \le 2000 & \text{(disponibilità)}
\end{cases}
$$

**Non negatività:** $x_{k,m} \ge 0$.

> [!CAUTION]
> Gli indici sono **medie**: il vincolo $\frac{\sum_k ind_k\, x_{k,m}}{\sum_k x_{k,m}} \ge \bar{ind}$ è lineare **solo perché** il denominatore è fissato dai vincoli di fabbisogno, e si porta a destra come $\bar{ind} \cdot \text{tonnellate}$. Con tonnellate libere sarebbe un vincolo frazionario (non PL). Disponibilità totale 14.500 t > fabbisogno 9.500 t: offerte in **surplus**, $\le$ corrette.

***

## Esame B del 20/07/2026 — Corsi ENAC (trasporto)

> [!NOTE]
>### Esame B del 20/07/2026, Esercizio 1

Scenario adattato per studio: l'ENAC eroga corsi di aggiornamento obbligatorio per il personale di assistenza a terra in 4 aeroporti (OLB, TRN, NAP, FLR) con istruttori di 3 centri di formazione accreditati (Roma, Milano, Catania). Ore docenza disponibili: Roma 75, Milano 60, Catania 45. Fabbisogno aeroporti: OLB 35, TRN 42, NAP 48, FLR 40. Il costo orario (viaggio + trasferta + pernottamento + organizzazione) dipende dal centro di provenienza:

| Centro | OLB | TRN | NAP | FLR |
|---|---|---|---|---|
| **Roma** | 72 | 58 | 48 | 56 |
| **Milano** | 48 | 46 | 74 | 92 |
| **Catania** | 84 | 71 | 65 | 81 |

Le ore di un aeroporto possono essere coperte da più centri e ogni centro può servire più aeroporti. **Tutti i fabbisogni devono essere soddisfatti.**

**Tipologia:** Problema del trasporto (ore di docenza, offerta > domanda).

**Variabili di decisione:** $x_{ij}$ = ore di docenza dal centro $i \in \{Rm, Mi, Ct\}$ all'aeroporto $j \in \{OLB, TRN, NAP, FLR\}$.

**Funzione obiettivo:**
$\min \sum_{i,j} c_{ij}\, x_{ij}$ con la tabella costi sopra.

**Vincoli:**

$$
\begin{cases}
\sum_j x_{Rm,j} \le 75,\quad \sum_j x_{Mi,j} \le 60,\quad \sum_j x_{Ct,j} \le 45 & \text{(ore disponibili: totale 180)}\\
\sum_i x_{i,OLB} = 35,\quad \sum_i x_{i,TRN} = 42,\quad \sum_i x_{i,NAP} = 48,\quad \sum_i x_{i,FLR} = 40 & \text{(fabbisogni: totale 165)}
\end{cases}
$$

**Non negatività:** $x_{ij} \ge 0$.

> [!CAUTION]
> Offerta (180 h) **>** domanda (165 h): le origini hanno $\le$ (possono avanzare ore), le destinazioni **$=$** perché il testo impone "tutti i fabbisogni devono essere soddisfatti" (equivalenti a $\ge$ con costi positivi). Se si volesse un trasporto bilanciato, si aggiunge una **destinazione fittizia** da 15 h a costo 0.

***

## Esonero A del 30/06/2022 — Tostatrici caffè

> [!NOTE]
>### Esonero A del 30/06/2022, Esercizio 1

Scenario adattato per studio: ogni giorno una tostatrice produce una quantità fissa di caffè con una tostatura: A: 240 kg chiara, o 190 media, o 120 scura; B: 600, o 450, o 300; C: 1000, o 750, o 600. Mercato: almeno 100 quintali chiari, 80 medi, 60 scuri. Costi orari: A 50 €, B 90 €, C 180 €. Modello PL per la produzione giornaliera (2 turni da 9 ore) di costo minimo.

**Tipologia:** Allocazione di risorse (macchine su prodotti).

**Variabili di decisione:** $x_{m,r}$ = ore di lavoro della tostatrice $m \in \{A,B,C\}$ in tostatura $r \in \{\text{ch}, \text{me}, \text{sc}\}$. La giornata è 18 h, quindi le produttività orarie sono le quantità di tabella divise 18.

**Funzione obiettivo:**
$\min \; 50(x_{A,ch}+x_{A,me}+x_{A,sc}) + 90(x_{B,ch}+x_{B,me}+x_{B,sc}) + 180(x_{C,ch}+x_{C,me}+x_{C,sc})$

**Vincoli** (domanda in kg: 100 q = 10000 kg, 80 q = 8000, 60 q = 6000):

$$
\begin{cases}
240x_{A,ch} + 600x_{B,ch} + 1000x_{C,ch} \ge 18 \cdot 10000\\
190x_{A,me} + 450x_{B,me} + 750x_{C,me} \ge 18 \cdot 8000\\
120x_{A,sc} + 300x_{B,sc} + 600x_{C,sc} \ge 18 \cdot 6000\\
x_{m,ch} + x_{m,me} + x_{m,sc} \le 18 \quad \text{(giornata macchina, per } m\in\{A,B,C\}\text{)}
\end{cases}
$$

**Non negatività:** $x_{m,r} \ge 0$.

> [!CAUTION]
>I quintali (1 q = 100 kg) e le "quantità al giorno" delle tostatrici vanno portati sulla **stessa scala** delle variabili-orarie: o si divide la capacità per 18, o (come sopra) si moltiplica il fabbisogno per 18.

***

## Esonero A dell'11/04/2025 — Distribuzione farmaci

> [!NOTE]
>### Esonero A dell'11/04/2025, Esercizio 2

Scenario adattato per studio: un'azienda farmaceutica distribuisce settimanalmente un farmaco refrigerato a 4 reti di farmacie: fabbisogni R1 = 90, R2 = 100, R3 = 80, R4 = 120 unità. Stabilimenti: S1 = 110, S2 = 140, S3 = 160 unità/settimana. Costi unitari di distribuzione in tabella; "—" = rotta proibita: S1→R3 e S2→R2.

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| **S1** | 50 | 15 | — | 12 |
| **S2** | 33 | — | 12 | 9 |
| **S3** | 34 | 20 | 42 | 30 |

**Tipologia:** Problema del trasporto (sbilanciato con archi vietati).

**Variabili di decisione:** $x_{ij}$ = unità spedite da stabilimento $S_i$ a rete $R_j$ (si omettono $x_{13}$ e $x_{22}$, inesistenti).

**Funzione obiettivo:**
$\min \; 50x_{11} + 15x_{12} + 12x_{14} + 33x_{21} + 12x_{23} + 9x_{24} + 34x_{31} + 20x_{32} + 42x_{33} + 30x_{34}$

**Vincoli** (offerta totale 410 > domanda totale 390 → offerta $\le$, domanda $=$):

$$
\begin{cases}
x_{11} + x_{12} + x_{14} \le 110\\
x_{21} + x_{23} + x_{24} \le 140\\
x_{31} + x_{32} + x_{33} + x_{34} \le 160\\
x_{11} + x_{21} + x_{31} = 90\\
x_{12} + x_{32} = 100\\
x_{23} + x_{33} = 80\\
x_{14} + x_{24} + x_{34} = 120
\end{cases}
$$

**Non negatività:** $x_{ij} \ge 0$.

### Variante con piattaforma logistica (PLN)

Modalità B: stabilimento → PLN → rete, costi stabilimento→PLN: $S1 = 15$, $S2 = 10$, $S3 = 12$ (ultima colonna tabella); ogni rete riceve **solo da una modalità** a settimana (tracciabilità).

> [!CAUTION]
> La tracciabilità "o A o B per rete" è una scelta binaria: **non è più una PL pura**. Formulazione MILP: $x^A_{ij}$ flusso diretto, $u_i$ flusso $S_i \to$ PLN, $w_j$ flusso PLN $\to R_j$, $z_j \in \{0,1\}$ con $z_j = 1$ se $R_j$ usa la modalità B:
> $w_j \le d_j z_j, \qquad \sum_i x^A_{ij} \le d_j (1 - z_j), \qquad \sum_j w_j = \sum_i u_i$
> costi: $\sum c^A_{ij}x^A_{ij} + \sum_i 15/10/12 \cdot u_i$ + costi corrieri locali per la PLN→rete se il testo li precisa.

***

## Esonero B del 30/06/2022 — Arance siciliane

> [!NOTE]
>### Esonero B del 30/06/2022, Esercizio 1

Scenario adattato per studio: una ditta vende arance da tre province siciliane con prezzi di vendita e disponibilità: Catania 0,41 €/kg (60 t), Enna 0,36 €/kg (40 t), Siracusa 0,31 €/kg (50 t). L'acquirente paga il trasporto verso le città di destinazione: Genova 0,13 €/kg via mare; Roma 0,12 via treno merci; Napoli 0,10 via treno; Milano = costo via mare fino a Genova + 0,03 €/kg via terra. Richieste delle associazioni: Roma 70 t, Milano 50 t, Napoli 35 t, Genova 20 t. Formulare la pianificazione degli approvvigionamenti a costo minimo.

**Tipologia:** Problema del trasporto (sbilanciato: offerta < domanda).

**Variabili di decisione:** $x_{ij}$ = tonnellate dalla provincia $i \in\{Ct, En, Sr\}$ alla città $j \in \{Rm, Mi, Na, Ge\}$.

Costi unitari (prezzo origine + trasporto destinazione):

| Origine | Rm | Mi | Na | Ge |
|---|---|---|---|---|
| **Ct** | 0,53 | 0,57 | 0,51 | 0,54 |
| **En** | 0,48 | 0,52 | 0,46 | 0,49 |
| **Sr** | 0,43 | 0,47 | 0,41 | 0,44 |

**Funzione obiettivo:**
$\min \sum_{i,j} c_{ij}\, x_{ij}$

**Vincoli:**

$$
\begin{cases}
\sum_j x_{Ct,j} \le 60,\ \sum_j x_{En,j} \le 40,\ \sum_j x_{Sr,j} \le 50 \quad \text{(offerte: totale 150)}\\
\sum_i x_{i,Rm} \ge 70,\ \sum_i x_{i,Mi} \ge 50,\ \sum_i x_{i,Na} \ge 35,\ \sum_i x_{i,Ge} \ge 20 \quad \text{(domande: totale 175)}
\end{cases}
$$

**Non negatività:** $x_{ij} \ge 0$.

> [!CAUTION]
>Offerta totale (150 t) **<** domanda totale (175 t): il sistema a uguaglianze sarebbe **inammissibile**. O si usano $\ge$ sulla domanda (il testo non impone di soddisfarla tutta, i vincoli sono il disponibile), o si aggiunge una **origine fittizia** (mancanza) da 25 t con costo di penalizzazione per le quantità non servite. Milano non è un origine: è destinazione con costo mare+terra ($0{,}13 + 0{,}03$).

***

## Esonero E del 28/11/2025 — Orto stellato

> [!NOTE]
>Vedere [Formulazione.md](./Formulazione.md): l'esercizio delle cassette di verdure (miscelazione/copertura) è già risolto lì per esteso.
