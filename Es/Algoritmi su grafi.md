# Algoritmi su grafi — esempi svolti

> [!NOTE]
> Sei esempi svolti per esteso (cammino minimo, flusso massimo, **taglio minimo**, **Floyd-Warshall**, **Prim-Dijkstra con ottime multiple**, **flusso da un flusso iniziale + sensibilità di capacità**) con la **presentazione che il prof chiede all'esame**: tabelle iter per iter. La teoria è in [Ottimizzazione su grafi](../Esonero%20II/Ottimizzazione%20su%20grafi.md). Per l'albero ricoprente, l'esempio iter-per-iter (Kruskal con vettore COMP) è già nella nota teorica.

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

***

## Esercizio 5 — Prim-Dijkstra efficiente con ottime multiple — Esame A del 15/07/2022, Esercizio 2

Grafo **non orientato** pesato, 9 vertici, 15 lati: $a(1,2)4$, $b(1,3)4$, $c(1,4)8$, $d(2,5)3$, $e(3,5)4$, $f(3,6)6$, $g(3,7)3$, $h(4,7)4$, $i(4,9)4$, $j(6,7)9$, $k(7,9)5$, $l(6,9)3$, $m(6,8)7$, $n(2,8)4$, $o(5,8)2$.

**2.1 Prim-Dijkstra (versione efficiente, coda di candidati) partendo dal vertice 6:**

| iter | lati candidati uscenti da S | scelto | $S$ dopo |
|---|---|---|---|
| 1 | $f6, j9, l3, m7$ | $l$ (6,9) | {6,9} |
| 2 | $f6, j9, m7, i4, k5$ | $i$ (4,9) | {4,6,9} |
| 3 | $f6, j9, m7, k5, h4$ | $h$ (4,7) | {4,6,7,9} |
| 4 | $f6, j9, m7, k5, g3, e4, b4$ | $g$ (3,7) | {3,4,6,7,9} |
| 5 | $f6, j9, m7, k5, e4, b4$ | $b$ (1,3) — **pari con $e$** | {1,3,4,6,7,9} |
| 6 | $f6, j9, m7, k5, e4, a4, d3$ | $d$ (2,5) | {1,2,3,4,6,7,9} |
| 7 | $f6, j9, m7, k5, e4, a4$ | $a$ (1,2) — **pari con $e$** | +2 |
| 8 | $f6, j9, m7, k5, e4, o2, n4$ | $o$ (5,8) | tutti e 9 |

Peso dell'albero $\{l, i, h, g, b, d, a, o\}$: $3+4+4+3+4+3+4+2 = \mathbf{27}$.

**2.2 Esistono più soluzioni ottime? SÌ.** Enumerando tutti gli alberi ricoprenti (verificato per forza bruta sulle $\binom{15}{8}$ scelte), gli MST di peso minimo sono **tre**, tutti di peso 27:

$$
\{a,b,d,g,h,i,l,o\}, \qquad \{a,d,e,g,h,i,l,o\}, \qquad \{b,d,e,g,h,i,l,o\}
$$

Il meccanismo è lo **spezzamento del pari $b$/$e$** (entrambi peso 4): $e(3,5)$ può sostituire $b(1,3)$ o $a(1,2)$ mantenendo connettività e peso. All'esame: mostra i due alberi e spiega che la non unicità viene dai pesi intercambiabili lungo i cicli, non da un errore di Prim.

**2.3 Se $w(e) = 2$:** Prim da 6 cambia solo dopo $g$: entra subito $e$ (poi $o2$, $d3$, e infine $b4$ con pari su $a/n$) → albero $\{l, i, h, g, e, o, d, b\}$ peso $\mathbf{25}$. MST ottimi (veriﬁcati): $\{a,d,e,g,h,i,l,o\}$ e $\{b,d,e,g,h,i,l,o\}$ — resta la parità $a$/$b$.

> [!TIP]
> - "Esistono più ottime?" si risponde **esibendo due alberi**, non con teoria: basta un pari gestito male per perderlo. Dopo l'esecuzione, controlla i lati scartati con peso pari a uno scelto il cui scambio resta un albero.
> - Il test "lato scartato $f$, lato scelto $g$ di pari peso, scambio valido": $f$ chiude con $S$ un ciclo; se tutti gli altri lati di quel ciclo hanno peso ≥ pari, lo scambio è ottimo.

***

## Esercizio 6 — Flusso massimo DA UN FLUSSO INIZIALE + sensibilità — Esame A del 12/09/2024, Esercizio 2

Rete con sorgente 9, pozzo 8. La tabella dà **flusso iniziale** $f$ e capacità $u$:

| arco | $a$ 9→2 | $b$ 9→1 | $c$ 9→3 | $d$ 1→5 | $e$ 5→8 | $f$ 2→4 | $g$ 4→3 | $h$ 3→6 | $i$ 4→1 | $l$ 5→7 | $m$ 6→7 | $n$ 7→4 | $o$ 7→8 | $p$ 6→8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $f$ | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 2 | 0 | 1 | 2 | 1 | 2 | 0 |
| $u$ | 5 | 1 | 15 | 6 | 2 | 4 | 3 | 7 | 3 | 4 | 5 | 4 | 20 | 3 |

**2.1 Il flusso iniziale È ammissibile:** $f \le u$ ovunque; conservazione: nodo 1 entra $1(b)+0(i)$ ed esce $1(d)$; nodo 2: $0=0$; 3: entra $1(c)+1(g)$, esce $2(h)$; 4: entra $1(n)$, esce $1(g)$; 5: entra $1(d)$, esce $1(l)$; 6: entra $2(h)$, esce $2(m)$; 7: entra $1(l)+2(m)$, esce $1(n)+2(o)$. Valore $F = 2$ (uscenti da 9: $0+1+1$; entranti in 8: $0+2+0$ ✓).

**Ford-Fulkerson sul grafo residuo** (i cammini possono usare archi **all'indietro** = ridurre flusso esistente):

| iter | cammino aumentante | Δ | $F$ |
|---|---|---|---|
| 1 | $9 \to 3 \to 6 \to 8$ | 3 ($p$ satura) | 5 |
| 2 | $9 \to 2 \to 4 \to 7 \to 8$ — **arco $(4,7)$ all'indietro**: $n: 1 \to 0$ | 1 (si svuota $n$) | 6 |
| 3 | $9 \to 3 \to 6 \to 7 \to 8$ | 2 ($m$ residuo) | 8 |
| 4 | $9 \to 2 \to 4 \to 1 \to 5 \to 8$ | 2 ($e$ satura) | 10 |
| 5 | $9 \to 2 \to 4 \to 1 \to 5 \to 7 \to 8$ | 1 ($a$ satura) | **11** |

Flussi finali: $a4, b1, c6, d4, e2, f4, g1, h7, i3, l2, m4, n0, o6, p3$ (conservativi: verificato nodo per nodo). Nel residuo dal 9 si raggiungono solo $\{2,3,4,9\}$.

> [!IMPORTANT] Certificato
> $S = \{2,3,4,9\}$, $\bar S = \{1,5,6,7,8\}$: archi del taglio $b$ (1) + $h$ (7) + $i$ (3) = $11 = F^\ast$ → ottimo.

**2.3 Se $u(i) = 7$:** dalla soluzione ottima precedente, un solo nuovo cammino: $9 \to 3 \to 4 \to 1 \to 5 \to 7 \to 8$ (usando $(4,3)$ **all'indietro**: $g: 1 \to 0$), Δ = 1 → $F^\ast = 12$. **Nuovo** taglio ottimo: $S = \{2,3,9\}$ con $b(1) + f(4) + h(7) = 12$.

> [!CAUTION]
> - Aumentare $u(i)$ da 3 a 7 (**+4**) fa crescere il flusso di **solo 1**: dopo il primo guadagno il collo di bottiglia si sposta su $f$. Regola da scrivere: $+\Delta u$ su un arco del taglio ottimo **non** garantisce $+\Delta$ di flusso — dipende dai tagli alternativi (qui ne spunta uno nuovo che non contiene $i$).
> - Partire da un flusso dato non cambia l'algoritmo: si lavora sempre sul **residuo**; l'unica novità sono i cammini con archi indietro (che qui disfano $n$ e poi $g$). Molti perdono punti dimenticando che esistono.

***

## Esercizio 7 — Dijkstra con pari e arco "al contrario" — Esame B del 01/07/2026, Esercizio 4

Digrafo pesato, 7 nodi, 18 archi $(i,j)\,|\,$peso: $(7,4)|10$ $(3,4)|7$ $(6,7)|5$ $(3,7)|11$ $(4,1)|9$ $(1,2)|9$ $(4,2)|2$ $(5,6)|4$ $(5,3)|12$ $(2,3)|11$ $(5,7)|2$ $(3,5)|4$ $(1,3)|1$ $(4,5)|12$ $(6,3)|6$ $(7,1)|5$ $(2,1)|6$ $(1,6)|8$. Cammino minimo **dal nodo 7** verso tutti.

**Dijkstra versione efficiente** (etichette $d[\cdot]$, $\infty$ iniziale, $d[7]=0$):

| estratto | rilassa | effetto |
|---|---|---|
| $7$ ($d=0$) | $(7,4): 10$; $(7,1): 5$ | $d[4]=10$, $d[1]=5$ |
| $1$ ($5$) | $(1,2): 14$; $(1,3): 6$; $(1,6): 13$ | $d[2]=14$, $d[3]=6$, $d[6]=13$ |
| $3$ ($6$) | $(3,4): 13$; $(3,7): 17$; $(3,5): 10$ | $d[4]$ **non** migliora (13 > 10); $d[5]=10$ |
| $4$ ($10$) — **pari con 5** | $(4,1): 19$; $(4,2): 12$; $(4,5): 22$ | $d[2]: 14 \to 12$ ✓ |
| $5$ ($10$) | $(5,6): 14$; $(5,3): 22$; $(5,7): 12$ | nessuno migliora |
| $2$ ($12$) | $(2,3): 23$; $(2,1): 18$ | nessuno |
| $6$ ($13$) | $(6,7): 18$; $(6,3): 19$ | nessuno |

Ordine di aggiunta in $S$: $7, 1, 3, 4/5 \text{ (pari }10\text{)}, 2, 6$. Distanze ottime: $d[1]=5$, $d[3]=6$, $d[4]=10$, $d[5]=10$, $d[2]=12$, $d[6]=13$.

**Cammino ottimo $7 \to 6$: peso 13**, $7 \to 1 \to 6$ ($5 + 8$).

**4.2 Ottime multiple? NO.** Contando i cammini minimi per nodo (verificato per enumerazione): esattamente **uno** per ogni destinazione. Va motivato: l'alternativa $7 \to 1 \to 3 \to 5 \to 6$ costa $14 > 13$, e l'arco $(6,7)$ punta **verso la sorgente** quindi non può mai aiutare a raggiungere 6.

**4.3 Complessità** (versioni di Dijkstra, da discutere come chiede il tema):
- versione **banale** (scansione lineare del minimo): $O(|V|^2)$ — bene con grafi densi;
- versione **efficiente** con coda di priorità (quella del corso): $O(|A| \log |V|)$ con binary heap + decrease-key, o $O(|A| \log |A|)$ con PQ "pigra" (inserimenti duplicati);
- **Fibonacci heap**: $O(|A| + |V| \log |V|)$, teorica.
Differenze: dipende da come si estrae/minimizza e dal costo della decrease-key; con archi non negativi — prerequisito di Dijkstra — tutte danno l'albero dei cammini minimi.

> [!CAUTION]
> - L'arco $(6,7)$ (e $(5,7)$) entrano **nella** sorgente: quando si rilassa 6 o 5 non aggiornano 7 già in $S$ — trappola del tema: qualcuno "raggiunge 6 passando per 7→…→6" e si confonde.
> - Nota la **pari a 10** tra 4 e 5: qualunque dei due esca per primo l'albero e le distanze non cambiano; se cambiando ordine cambiano i *genitori*, entrambi gli alberi sono ugualmente ottimi — ma qui di cammini minimi multipli non ce n'è nessuno.

***

## Esercizio 8 — Albero ricoprente minimo (Kruskal) con ottime multiple da escludere — Esame B del 20/07/2026, Esercizio 4

Grafo **non orientato**, 7 vertici, 16 lati $(i,j)\,|\,$peso: $(6,3)|6$ $(2,5)|5$ $(2,6)|8$ $(5,7)|10$ $(3,7)|7$ $(6,5)|5$ $(1,2)|9$ $(1,7)|2$ $(4,6)|4$ $(1,3)|11$ $(4,5)|4$ $(3,4)|4$ $(2,3)|1$ $(4,7)|12$ $(3,5)|11$ $(2,7)|9$.

**Kruskal iter-per-iter** (lati ordinati per peso crescente; si prende un lato solo se unisce due componenti distinte):

| # | lato | peso | decisione | costo cumulato |
|---|---|---|---|---|
| 1 | $(2,3)$ | 1 | **preso** | 1 |
| 2 | $(1,7)$ | 2 | **preso** | 3 |
| 3 | $(3,4)$ | 4 | **preso** | 7 |
| 4 | $(4,5)$ | 4 | **preso** | 11 |
| 5 | $(4,6)$ | 4 | **preso** | 15 |
| 6 | $(2,5)$ | 5 | scarto — ciclo $2\text{–}3\text{–}4\text{–}5$ | 15 |
| 7 | $(6,5)$ | 5 | scarto — ciclo $3\text{–}4\text{–}5\text{–}6$ | 15 |
| 8 | $(6,3)$ | 6 | scarto — ciclo $3\text{–}4\text{–}6$ | 15 |
| 9 | $(3,7)$ | 7 | **preso** — unisce $\{1,7\}$ al resto | **22** |
| 10+ | $(2,6),(1,2),(2,7),(5,7),(1,3),(3,5),(4,7)$ | ≥8 | scarto — tutti cicli (7 vertici, 6 lati già presi) | 22 |

**$T^\ast = \{(2,3), (1,7), (3,4), (4,5), (4,6), (3,7)\}$, peso $\mathbf{22}$.**

**4.2 Ottime multiple? NO.** Enumerando tutti gli alberi del grafo (8008 candidature verificate a forza bruta) ne esiste **uno solo** di peso 22. Il fatto che ci siano tre lati di peso 4 e due di peso 5 **non** basta a creare alternative: i tre pesi-4 sono tutti e tre necessari (ognuno è l'unico modo per attaccare 4, 5, 6 al resto con quel taglio) e i pesi-5 chiudono tutti cicli. Regola da scrivere: *ottime multiple esistono solo se un lato preso può essere sostituito da un lato di pari peso che attraversa lo stesso taglio* — qui non succede.

**4.3 Complessità:** Kruskal $= O(|E| \log |E|)$ (sorting + union-find quasi lineare, $\alpha(|V|)$ per operazione); Prim $= O(|V|^2)$ banale o $O(|E| \log |V|)$ con heap. Con grafo denso conviene Prim nella versione quadratica, con grafo sparso Kruskal.

> [!CAUTION]
> - Alla riga 9 il totale **salta da 15 a 22** con un lato di peso 7 dopo una serie di salti: non è un errore, i primi 5 lati coprono solo la componente $\{2,3,4,5,6\}$ e l'isola $\{1,7\}$ — i pesi piccoli dentro una componente sono tutti scarti.
> - "Il minimo globale è unico" va **argomentato** (taglio/enumerazione), non affermato: è il tipo di domanda (4.2) che distingue la soluzione da una risposta a sensazione.
