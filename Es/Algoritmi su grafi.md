# Algoritmi su grafi — esempi svolti

> [!NOTE]
> Tre esempi svolti per esteso (cammino minimo, flusso massimo e **taglio minimo**) con la **presentazione che il prof chiede all'esame**: tabelle iter per iter. La teoria è in [Ottimizzazione su grafi](../Esonero%20I/Ottimizzazione%20su%20grafi.md). Per l'albero ricoprente, l'esempio iter-per-iter (Kruskal con vettore COMP) è già nella nota teorica.

***

## Esercizio 1 — Cammino minimo (Dijkstra)

> [!NOTE]
> ### Dijkstra su digrafo, origine 1

**Dati** (archi $(i,j)$ = peso): $(1,2)=4$, $(1,3)=2$, $(2,3)=3$, $(2,4)=6$, $(2,5)=10$, $(3,4)=1$, $(3,5)=7$, $(4,5)=3$.

**Variabili per nodo**: costo provvisorio, $pred$, $flag$ (0 provvisorio, 1 fissato).

**Tabella iter per iter** (in grassetto il nodo fissato ad ogni passo):

| Passo | Fissato (costo) | Aggiornamento costi provvisori | Costi/prog. dopo il passo |
|---|---|---|---|
| 0 | — | origine: $c_1 = 0$ | $1:0^{\ast},\ 2:\infty,\ 3:\infty,\ 4:\infty,\ 5:\infty$ |
| 1 | **1 (0)** | $2: 0+4=4\ pred_1$; $3: 0+2=2\ pred_1$ | $2:4,\ 3:2,\ 4:\infty,\ 5:\infty$ |
| 2 | **3 (2)** | $4: 2+1=3\ pred_3$; $5: 2+7=9\ pred_3$ | $2:4,\ 4:3,\ 5:9$ |
| 3 | **4 (3)** | $5: \min(9, 3+3) = 6\ pred_4$ (migliora!) | $2:4,\ 5:6$ |
| 4 | **2 (4)** | $4: \min(3, \cdot)$ già fissato; $5: \min(6, 14)$ invariato | $5:6$ |
| 5 | **5 (6)** | — | tutti fissati |

**Soluzione**: distanze $d = (0, 4, 2, 3, 6)$; albero dei cammini minimi $\{(1,2), (1,3), (3,4), (4,5)\}$; cammino a 5: $1 \to 3 \to 4 \to 5$ di costo 6 (non $1\to3\to5$ che costa 9).

> [!CAUTION]
> Il nodo **4 si fissa prima del 2** pur "sembrando più lontano": il criterio di fissaggio è il **costo provvisorio minimo** ($3 < 4$), non l'ordine dei nodi né il numero di archi. È il punto che il prof verifica con le tabelle.

> [!TIP]
> - Dijkstra vale solo con pesi **non negativi**; per tutte le coppie con pesi negativi (senza cicli negativi) → Floyd-Warshall.
> - I cammini minimi non sono un albero ricoprente minimo: confronto classico con il peso di Prim sullo stesso grafo.

***

## Esercizio 2 — Flusso massimo (Ford-Fulkerson)

> [!NOTE]
> ### Rete con capacità, sorgente 1 pozzo 6

**Capacità** $u_{ij}$: $(1,2)=3$, $(1,3)=4$, $(2,3)=2$, $(2,4)=4$, $(3,4)=2$, $(3,5)=3$, $(4,6)=5$, $(5,4)=1$, $(5,6)=4$.

Si parte da flusso $F_0 = 0$. Cammini aumentanti a ogni passo (con $\Delta$ = collo di bottiglia):

| Passo | Cammino aumentante | $\Delta$ | Flusso cumulativo |
|---|---|---|---|
| 1 | $1 \to 2 \to 4 \to 6$ | 3 (arco $(1,2)$ satura) | 3 |
| 2 | $1 \to 3 \to 4 \to 6$ | 2 (arco $(3,4)$ satura) | 5 |
| 3 | $1 \to 3 \to 5 \to 6$ | 2 (arco $(1,3)$ satura) | 7 |

Dopo il passo 3, dal nodo 1 **non si raggiunge nessun altro nodo** nel grafo residuo (entrambi gli archi uscenti dalla sorgente sono saturi): non ci sono più cammini aumentanti → flusso ottimo.

**Flusso massimo $F^\ast = 7$**.

> [!IMPORTANT] Certificato di ottimalità (taglio minimo)
> Taglio $(S, \bar S)$ con $S = \{1\}$: gli archi del taglio sono $(1,2)$ e $(1,3)$, capacità $3 + 4 = 7$.
> $F^\ast = 7 = u[S, \bar S] \quad\Rightarrow\quad \text{per il teorema flusso max = taglio min, } F^\ast \text{ è ottimo.}$

> [!TIP]
> - L'**ordine** dei cammini aumentanti può cambiare il numero di passi, non il valore finale.
> - Mostra sempre il **taglio** a fine algoritmo: senza taglio la soluzione non è "certificata" e all'esame costa punti.
> - **Notazione lavagna del prof** (dalle sue tracce): le sequenze dei cammini sono scritte come coppie $(A, B)$ = flusso $A$ proveniente dal nodo $B$ (es. $(3,1)$ = 3 unità che arrivano dal nodo 1); "Flusso" = totale raggiunto, "Delta" = aumento ottenuto con quel cammino. Per il taglio: $S$ = nodi "pieni"/raggiungibili dal residuo, $\bar S$ = nodi non raggiungibili ("che non riesco a toccare"); gli archi del taglio sono quelli che da $S$ si affacciano a $\bar S$.

***

## Esercizio 3 — Floyd-Warshall con diagonale — Esonero A del 30/06/2022, Esercizio 2

Digrafo su 5 nodi $A, \dots, E$. Lo stato **dopo l'iterazione 1** (pivot $A$) è dato — matrice costi $D$ e predecessori $P$:

| iter 1 | A | B | C | D | E | ‖ | P (A B C D E) |
|---|---|---|---|---|---|---|---|
| **A** | 0 | 3 | inf | inf | inf | ‖ | A A C D E |
| **B** | −2 | 0 | −1 | 2 | −6 | ‖ | B B B B B |
| **C** | 1 | 2 | 0 | −1 | inf | ‖ | C C C C E |
| **D** | 1 | 4 | 2 | 0 | −1 | ‖ | D A D D D |
| **E** | inf | 6 | inf | 4 | 0 | ‖ | A E C E E |

**Regole (da scrivere se richieste):** $D^{(k)}[i][j] = \min\{D^{(k-1)}[i][j],\; D^{(k-1)}[i][k] + D^{(k-1)}[k][j]\}$; quando il min è **strettamente** migliore si aggiorna anche $P[i][j] \leftarrow P[k][j]$ (il predecessore di $j$ sul cammino via $k$). A ogni iterazione si controlla la **diagonale**: $D[i][i] < 0$ ⇒ ciclo negativo, ci si ferma.

**Iterazione 2 (pivot B)** — miglioramenti stricti (riga via $B$, $B$ arriva con costi $-2,0,-1,2,-6$):

| arco | da | via | a |
|---|---|---|---|
| (A,C) | inf | $3 + (-1)$ | **2** |
| (A,D) | inf | $3 + 2$ | **5** |
| (A,E) | inf | $3 + (-6)$ | **−3** |
| (C,A) | 1 | $2 + (-2)$ | **0** |
| (C,E) | inf | $2 + (-6)$ | **−4** |
| (D,E) | −1 | $4 + (-6)$ | **−2** |
| (E,A) | inf | $6 + (-2)$ | **4** |
| (E,C) | inf | $6 + (-1)$ | **5** |

| iter 2 | A | B | C | D | E | ‖ | P (A B C D E) |
|---|---|---|---|---|---|---|---|
| **A** | 0 | 3 | 2 | 5 | −3 | ‖ | A A B B B |
| **B** | −2 | 0 | −1 | 2 | −6 | ‖ | B B B B B |
| **C** | 0 | 2 | 0 | −1 | −4 | ‖ | B C C C B |
| **D** | 1 | 4 | 2 | 0 | −2 | ‖ | D A D D B |
| **E** | 4 | 6 | 5 | 4 | 0 | ‖ | B E B E E |

Diagonale tutta zero → si continua.

**Iterazione 3 (pivot C)** — solo due miglioramenti: $(A,D): 5 \to 2 + (-1) = 1$ (con $P[A][D] = P[C][D] = C$) e $(B,D): 2 \to -1 + (-1) = -2$ (con $P[B][D] = C$).

**Iterazioni 4 (pivot D) e 5 (pivot E):** nessun miglioramento **stretto** (diversi pari, es. $(A,D) = (A,E)+(E,D) = -3+4 = 1$: i pari NON si aggiornano) → matrici ferme alla iter 3, che è quindi la matrice ottima:

| finale | A | B | C | D | E |
|---|---|---|---|---|---|
| **A** | 0 | 3 | 2 | 1 | −3 |
| **B** | −2 | 0 | −1 | −2 | −6 |
| **C** | 0 | 2 | 0 | −1 | −4 |
| **D** | 1 | 4 | 2 | 0 | −2 |
| **E** | 4 | 6 | 5 | 4 | 0 |

**2.3 Cammini (risalendo $P$: predecessore di $j$, poi ricorsione):**

- $A \to D$ costo **1**: $A \to B \to C \to D$ ($3 - 1 - 1$)
- $C \to E$ costo **−4**: $C \to B \to E$ ($2 - 6$)
- $D \to E$ costo **−2**: $D \to A \to B \to E$ ($1 + 3 - 6$) — **conviene rispetto all'arco diretto** $D \to E$ di costo $-1$!

**2.2 Se $(A,C) = -4$ (con $P[A][C]=A$):** l'algoritmo **si ferma all'iterazione 3 (pivot C)** perché la diagonale diventa negativa: $D[A][A] = (A,C) + (C,A)_{\text{via }B} = -4 + 0 = -4 < 0$. Ciclo negativo individuato:

$$
A \to C \to B \to A, \qquad \text{costo } -4 + 2 - 2 = -4
$$

Nessuna matrice ottima esiste (i cammini possono essere arbitrariamente economici ripetendo il ciclo): le domande sui cammini minimi non hanno senso per questa istanza.

> [!CAUTION]
> - Il test ciclo negativo è la **diagonale**, e va fatto a ogni iterazione: nel tema il ciclo si forma proprio con l'arco negativo $(A,C)$ introdotto al punto 2.2.
> - Ricostruzione del ciclo da $P$: se $D[i][i] < 0$ dopo il pivot $k$, il ciclo è (cammino $i \to k$) $\cup$ (cammino $k \to i$); traccia i predecessori, non tirare a indovinare.
> - $(C,A)$ passa $1 \to 0$ all'iter 2: attenzione, non è un errore — il cammino $C \to B \to A$ costa $2 - 2 = 0$.

***

## Esercizio 4 — Taglio minimo (Esame B del 23/02/2026, Esercizio 4)

> [!NOTE]
> ### Rete capacitata, taglio $[S, \bar S]$ con $7 \in S$ e $3 \in \bar S$

**Capacità** $u_{ij}$ (15 archi su nodi $1..7$): $(7,4)=10$, $(3,4)=7$, $(6,7)=5$, $(4,1)=2$, $(1,2)=9$, $(4,2)=2$, $(5,6)=4$, $(5,3)=2$, $(2,3)=11$, $(5,7)=2$, $(3,5)=4$, $(1,3)=10$, $(4,5)=12$, $(6,3)=6$, $(7,1)=5$.

**Definizione (da enunciare):** un taglio $[S, \bar S]$ è una partizione dei nodi con la sorgente in $S$ e il pozzo in $\bar S$; la sua capacità è la somma delle capacità degli archi **uscenti** da $S$ (gli entranti non contano). Il taglio minimo si trova risolvendo il flusso massimo da 7 a 3 e leggendo il taglio dal grafo residuo.

Si parte da $F_0 = 0$ (conservatività verificata in ogni nodo intermedio). Cammini aumentanti (BFS, $\Delta$ = collo di bottiglia):

| Passo | Cammino aumentante | $\Delta$ | Flusso cumulativo |
|---|---|---|---|
| 1 | $7 \to 1 \to 3$ | 5 (arco $(7,1)$ satura) | 5 |
| 2 | $7 \to 4 \to 1 \to 3$ | 2 (arco $(4,1)$ satura) | 7 |
| 3 | $7 \to 4 \to 2 \to 3$ | 2 (arco $(4,2)$ satura) | 9 |
| 4 | $7 \to 4 \to 5 \to 3$ | 2 (arco $(5,3)$ satura) | 11 |
| 5 | $7 \to 4 \to 5 \to 6 \to 3$ | 4 (arco $(5,6)$ satura) | 15 |

Dopo il passo 5 dal nodo 7 **non si raggiunge nessun altro nodo** nel grafo residuo: entrambi gli uscenti da 7 ($(7,4)$ e $(7,1)$) sono saturi → flusso massimo $F^\ast = 15$.

**Flussi finali** (verificati per conservatività nodo per nodo): $(7,4)=10$, $(7,1)=5$, $(4,1)=2$, $(4,2)=2$, $(4,5)=6$, $(1,3)=7$, $(2,3)=2$, $(5,3)=2$, $(5,6)=4$, $(6,3)=4$.

> [!IMPORTANT] Certificato: il taglio trovato
> $S = \{7\}$ (raggiungibili dal 7 nel residuo), $\bar S = \{1,2,3,4,5,6\}$.
> Archi uscenti da $S$: $(7,4)$ cap 10 e $(7,1)$ cap 5 → $u[S, \bar S] = 10 + 5 = 15$.
> $F^\ast = 15 = u[S, \bar S]$ → per il **teorema del flusso massimo = taglio minimo** la soluzione è ottima (e nessun taglio con $7 \in S$, $3 \in \bar S$ può costare meno).

> [!TIP]
> - Il taglio minimo qui è **banale a vedersi solo a posteriori**: coincide con tutti gli uscenti dalla sorgente. Prima di correrlo a mano, tutti gli altri tagli candidati (es. $S=\{7,4\}$: capacità $5 + 2 + 2 + 12 = 21$) sono più cari.
> - Domanda tipica del punto 4.3: altri algoritmi esatti per il taglio minimo → **preflow-push (push-relabel)**; la proprietà che certifica l'ottimalità resta $F = u[S,\bar S]$ (dualità debole flusso-taglio: ogni flusso ≤ ogni taglio, e alla fine vale l'uguaglianza).
> - Complessità di Ford-Fulkerson con BFS (Edmonds-Karp): $O(|V|\,|A|^2)$; dipende dal numero di cammini aumentanti ($\le |A| \cdot u_{\max}$ nella versione generica DFS, che con capacità intere termina ma non è polinomiale).
