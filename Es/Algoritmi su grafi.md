# Algoritmi su grafi — esempi svolti

> [!NOTE]
> Due esempi svolti per esteso (cammino minimo e flusso massimo) con la **presentazione che il prof chiede all'esame**: tabelle iter per iter. La teoria è in [Ottimizzazione su grafi](../Esonero%20I/Ottimizzazione%20su%20grafi.md). Per l'albero ricoprente, l'esempio iter-per-iter (Kruskal con vettore COMP) è già nella nota teorica.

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
