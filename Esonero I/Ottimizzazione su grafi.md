# Ottimizzazione su grafi

> [!NOTE]
> Panoramica
>
>I problemi su grafi in RO sono PL *speciali* con struttura a rete: si risolvono con algoritmi dedicati più efficienti del simplesso. Tre famiglie:
> - **Cammino minimo** → Dijkstra (singola origine), Floyd-Warshall (tutte le coppie).
> - **Albero ricoprente minimo** → Prim(-Dijkstra), Kruskal.
> - **Flusso massimo** → Ford-Fulkerson (e taglio minimo).
>
> ⚠️ All'esame: per Dijkstra e Prim il prof chiede di **mostrare le tabelle iter per iter** (nodo, flag, costo, predecessore $pred$). Prepara più tabelle, non solo il risultato.

***

## Elementi di teoria dei grafi (definizioni e notazioni)

> [!IMPORTANT]
> Grafo non orientato
>
> $G = (V, E)$: $V$ = vertici (nodi), $E$ = lati (spigoli). Un lato $(i,j)$ è una **coppia non ordinata** di vertici; si dice **incidente** ai suoi vertici terminali.
> - Due lati sono **adiacenti** se hanno un vertice in comune; due vertici sono **adiacenti** se un lato li collega.
> - $n = |V|$, $m = |E|$. Un **multigrafo** ammette lati multipli o anelli.
> - **Grafo pesato**: ad ogni lato è associato un peso $c_{ij}$ (costo, lunghezza, capacità...).

> [!NOTE]
> Grafo orientato (digrafo)
>
> $G = (N, A)$ con archi **orientati**: $(i,j) \ne (j,i)$. In $(i,j)$: $i$ = nodo **coda**, $j$ = nodo **testa**.
> - **Grado esterno** $d^+(i)$ = archi uscenti; **grado interno** $d^-(i)$ = archi entranti; $d(i) = d^+(i) + d^-(i)$.
> - **Rete** = digrafo con pesi su archi e/o nodi.
> - **Cammino orientato**: cammino con tutti gli archi nella stessa direzione. Il grafo è **fortemente connesso** se per ogni coppia di nodi esiste un cammino orientato in entrambe le direzioni.
> - In un taglio: $[S, \bar S]^+$ = archi uscenti da $S$, $[S, \bar S]^-$ = archi entranti in $S$.

> [!IMPORTANT]
> Grado, stella, somma dei gradi
>
> **Stella** $\delta(i)$ = lati incidenti nel vertice $i$; grado $d(i) = |\delta(i)|$.
> Vertice **pari/dispari** se il grado è pari/dispari; **foglia** se $d(i) = 1$.
> $\sum_{i \in V} d(i) = 2m \quad\Rightarrow\quad \text{i vertici dispari sono sempre in numero pari.}$

> [!NOTE]
> Percorsi, connettività, tagli
>
> - **Percorso** = sequenza di vertici e lati adiacenti; **sentiero** = senza lati ripetuti; **cammino** = senza vertici ripetuti; **ciclo** = percorso con vertici iniziale e finale coincidenti. **Aciclico** = senza cicli.
> - **Connesso**: ogni coppia di vertici collegata da un cammino. **Componente** = sottografo massimale connesso. **Ponte** = lato la cui rimozione disconnette; **cutvertex** = idem per un vertice.
> - **Taglio** $(S, \bar S)$: partizione di $V$; i lati del taglio $[S, \bar S]$ hanno un'estremità in $S$ e una in $\bar S$. Un taglio tra $s$ e $t$ ha $s \in S$, $t \in \bar S$ (base di Ford-Fulkerson).

> [!TIP]
> Teorema di Eulero (ponti di Könisberg)
>
> Un grafo connesso è **euleriano** (esiste un ciclo che percorre ogni lato esattamente una volta) **se e solo se tutti i vertici hanno grado pari**.

> [!NOTE]
> Rappresentazioni di un grafo
>
> | Struttura | Dimensione | Non nulli | Uso |
> |---|---|---|---|
> | Matrice di incidenza vertice-lato | $n \times m$ | $2m$ | teorica |
> | Matrice di adiacenza | $n \times n$ | $m$ (simmetrica se non orientata) | grafi densi |
> | Liste di adiacenza / forward star | $O(m)$ | — | grafi sparsi (struttura reale degli algoritmi) |
> La **forward star** memorizza contiguamente le stelle in vettori statici; per digrafi esiste anche la **backward star** (stelle entranti).

## Alberi e proprietà fondamentali

Un **albero** è un grafo connesso e aciclico; una **foresta** è un'unione di alberi. Proprietà:
- Esattamente $n - 1$ lati (meno → non connesso; più → c'è un ciclo).
- Almeno **due foglie**.
- **Unico percorso** fra ogni coppia di vertici.

> [!IMPORTANT]
> Cicli e tagli fondamentali (domanda d'esame tipica)
>
> Dato un albero ricoprente $T_G$ di $G$:
> - Aggiungendo un lato **non** in $T_G$ si genera **esattamente un ciclo fondamentale**; i lati fuori dall'albero sono $m - n + 1$ → altrettanti cicli fondamentali.
> - Rimuovendo un lato di $T_G$ si ottengono due sottoalberi che definiscono un **taglio fondamentale** (di lati ne ha $n-1$); re-inserendo un lato del taglio si riottiene un albero ricoprente.

***

## Cammino minimo — Dijkstra (versione efficiente)

Problema **singola-origine, multipla-destinazione**: dato un **digrafo pesato**, trovare il cammino di costo minimo da un nodo origine $s$ a tutti gli altri.

> [!IMPORTANT]
> Idea e dati per nodo
>
> Si costruisce a partire da $s$ un **albero dei cammini orientati di costo minimo**. Per ogni nodo si tengono:
> - **costo**: lunghezza del cammino minimo attualmente noto da $s$;
> - **pred**: predecessore sul cammino (per ricostruire il percorso);
> - **flag**: $0$ = provvisorio, $1$ = **fissato** (entrato definitivamente in $S$, l'insieme dei nodi "visitati").
> Ad ogni iterazione si fissa (flag $=1$) il nodo con **costo provvisorio minimo**; $S$ cresce man mano. L'ordine di fissaggio dei nodi è ciò che il prof vuole in tabella.

> [!CAUTION]
> Cammini minimi ≠ albero ricoprente minimo
>
> L'**albero dei cammini minimi** (Dijkstra) e l'**albero ricoprente minimo** (Prim) hanno in genere **pesi diversi**: il primo minimizza il costo da $s$ a ogni nodo, il secondo la somma dei lati per connettere tutti i nodi. Confrontare i due pesi è una domanda d'esame tipica.

> [!TIP]
> Sensitività su un arco (cammino minimo)
>
> - Se aumento il peso di un arco **che NON è nell'albero dei cammini minimi** → soluzione **invariata**.
> - Se **diminuisco** il peso di un arco non in soluzione → potrebbe **entrare** nella soluzione ottima (va ricontrollato).
> - Se cambio il peso di un arco **che è** nell'albero → la soluzione può cambiare.

***

## Albero ricoprente minimo — Prim(-Dijkstra)

Dato un grafo **non orientato** e pesato, trovare un **albero ricoprente** (connette tutti i nodi, $n-1$ lati, nessun ciclo) di **peso minimo**. Prim è la variante "a regione crescente" simile a Dijkstra.

> [!IMPORTANT]
> Come funziona Prim
>
> Partendo da un vertice scelto, ad ogni iterazione si aggiunge il **lato di peso minimo** che collega un nodo in $S$ a un nodo fuori da $S$; si fissa il flag del nuovo vertice e si registra il **pred** (il nodo da cui è arrivato il lato). Si aggiungono $n-1$ lati.
> $\text{costo dell'albero} = \sum \text{pesi dei lati scelti}$

> [!TIP]
> Proprietà e sensitività
>
> - **Indipendenza dalla radice**: l'albero ricoprente ottimo ha lo **stesso peso** qualunque sia il vertice di partenza (può cambiare la *forma*, non il peso).
> - **Più alberi ottimi**: esistono se ci sono **lati con lo stesso peso** (scelte a pari merito). Il peso è comunque identico.
> - Togliere lati **non** nella soluzione ottima → **nessun cambiamento**.
> - **Diminuire** il peso di un lato può ridurre il peso totale (nuovo albero ottimo con quel lato).

***

## Albero ricoprente minimo — Kruskal

Versione "a lati ordinati": non serve una radice, si costruisce per **lato minimo globale** unendo componenti.

> [!IMPORTANT]
> Condizioni di ottimalità (giustificano l'algoritmo)
>
> - **Sui tagli**: un albero ricoprente $T_G^{\ast}$ è minimo **se e solo se** per ogni lato $(i,j) \in E(T_G^{\ast})$, rimuovendolo e considerando il taglio $(S, \bar S)$ delle due componenti ottenute, vale $c_{ij} \le c_{pq}$ per ogni lato $(p,q)$ del taglio. (Se esistesse un lato del taglio più economico, la sostituzione darebbe un albero migliore → assurdo.)
> - **Sui cicli**: se un lato **scartato** crea un ciclo, è il **più pesante** di quel ciclo, quindi non può stare in un albero ottimo.

> [!IMPORTANT]
> Come funziona
>
> 0. Parti con $T = \varnothing$ (nessun lato); ogni vertice è una componente a sé.
> 1. Ordina **tutti i lati** in ordine **crescente di peso** (vettore `LATI`).
> 2. Scorri la lista: se il lato unisce **due componenti diverse** → aggiungilo a $T$ e fondi le componenti (vettore `COMP[v]` = componente del vertice $v$); se le estremità sono **nella stessa componente** → scartalo (creerebbe un **ciclo**).
> 3. Fermati quando $|T| = n - 1$.
>
> Complessità: ordinamento $O(m \log n)$ + fase di aggiornamento $\le n$ fusioni di `COMP` → $O(m \log n + n^2)$.

> [!NOTE]
> Esempio iter per iter (come va presentato all'esame)
>
> Grafo: lati $(2,3)=2,\ (3,5)=6,\ (2,4)=14,\ (1,3)=22,\ (4,5)=31,\ (2,6)=45,\ (1,2)=52$.
>
> | # | Lato | COMP prima | Decisione | COMP dopo |
> |---|---|---|---|---|
> | 0 | — | [1,2,3,4,5,6] | — | — |
> | 1 | (2,3)=2 | 2 ≠ 3 | **preso** | [1,2,2,4,5,6] |
> | 2 | (3,5)=6 | 2 ≠ 5 | **preso** | [1,2,2,4,2,6] |
> | 3 | (2,4)=14 | 2 ≠ 4 | **preso** | [1,2,2,2,2,6] |
> | 4 | (1,3)=22 | 1 ≠ 2 | **preso** | [2,2,2,2,2,6] |
> | 5 | (4,5)=31 | 2 = 2 | **scartato** → ciclo $2\text{–}4\text{–}5\text{–}3\text{–}2$, è il lato più pesante del ciclo | — |
> | 6 | (2,6)=45 | 2 ≠ 6 | **preso** → $\vert T\vert = 5 = n-1$, STOP | [2,2,2,2,2,2] |
>
> Albero ottimo: $\{(2,3), (3,5), (2,4), (1,3), (2,6)\}$, peso $2+6+14+22+45 = 89$. Il lato $(1,2)=52$ non viene nemmeno esaminato.

> [!TIP]
> Kruskal vs Prim all'esame
>
> - **Kruskal**: globale, non serve radice; mostra **lista lati ordinata + tabella COMP** ad ogni passo.
> - **Prim(-Dijkstra)**: regione crescente da un nodo; mostra **tabella nodi (costo, flag, pred)**.
> - Stesso peso finale; diversi lati scelti in caso di pari pesi.

***

## Flusso massimo — Ford-Fulkerson (e taglio minimo)

Rete di flusso con **sorgente** $s$ e **pozzo** $t$. Ogni arco ha una **capacità** massima e porta un **flusso**. Obiettivo: massimo flusso da $s$ a $t$.

> [!IMPORTANT]
> Vincoli
>
> - **Capacità**: $0 \le f(\text{arco}) \le \text{capacità}$.
> - **Conservatività**: per ogni nodo intermedio, **ciò che entra = ciò che esce**. Anche $s$ e $t$ rispettano la conservatività se si somma il flusso che esce/entra con segno; il flusso della rete è il valore $F$ che transita.
> - Un flusso iniziale ammissibile ha tipicamente $F_0 = 0$.

> [!NOTE]
> Cammini aumentanti
>
> Si cerca un **cammino aumentante** (un percorso da $s$ a $t$ con archi non saturi) e si **aumenta** il flusso di $\Delta$. $\Delta$ è l'incremento portato da quella sequenza.
> - Notazione tipica nelle tabelle: la coppia $(A, B)$ indica il flusso $A$ sull'arco **proveniente** dal nodo $B$.
> - $F$ = flusso totale raggiunto, $\Delta$ = aumento dato da quella sequenza.
> - L'**ordine** dei cammini aumentanti può variare, ma **il valore ottimo è lo stesso**.

> [!IMPORTANT]
> Taglio minimo = flusso massimo (teorema)
>
> Quando non esistono più cammini aumentanti, si individua un **taglio** $(S, \bar S)$:
> - $S$ = nodi "raggiungibili/pieni";
> - $\bar S$ = nodi che **non riesco a toccare**;
> - gli **archi del taglio** sono quelli diretti che partono da un nodo in $S$ e arrivano a uno in $\bar S$.
>
> La **somma delle capacità** (o flussi saturi) degli archi del taglio = valore del **flusso massimo**. Il taglio di capacità minima certifica l'ottimalità del flusso.

***

## Cammini minimi tutte le coppie — Floyd-Warshall

Calcola i cammini minimi **fra tutte le coppie** di nodi aggiornando progressivamente due matrici: quella dei **percorsi orientati minimi** e quella dei **predecessori**. Ad ogni passo $k$ si considera il nodo $k$ come intermedio.

> [!CAUTION]
> Cicli negativi
>
> Floyd-Warshall **funziona anche con archi di peso negativo**, *ma* se esiste un **ciclo di peso totale negativo** allora i cammini non sono definiti (si può girare nel ciclo per ridurre a volontà).
> - **Test**: alla fine, se nella **diagonale** compare un valore **negativo**, c'è un ciclo negativo → arrestare l'algoritmo e mostrare il ciclo.
> - Un arco negativo può innescare subito un ciclo negativo (es. arco $(C,B)<0$ che crea il ciclo $B \to C \to B$).

***

## Riepilogo: quando usare cosa

| Problema | Grafo | Algoritmo | Output |
|---|---|---|---|
| Cammino min da $s$ a tutti | orientato pesato | **Dijkstra** | albero dei cammini minimi + ordine nodi |
| Cammino min tutte le coppie | orientato (pesi anche <0) | **Floyd-Warshall** | matrice distanze + predecessori |
| Albero ricoprente min | non orientato pesato | **Prim-Dijkstra** o **Kruskal** | $n-1$ lati di peso minimo |
| Flusso massimo | rete con capacità | **Ford-Fulkerson** | flusso max + taglio minimo |

> [!TIP]
> Confronto Dijkstra vs Floyd
>
> - **Dijkstra**: una sola origine, pesi **non negativi**, più efficiente per una sorgente.
> - **Floyd-Warshall**: tutte le coppie, tollera pesi negativi **ma non cicli negativi**.
