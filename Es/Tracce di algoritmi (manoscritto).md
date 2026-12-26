# Tracce di algoritmi (appunti manoscritti)

> [!NOTE]
> Origine di queste tracce
>
> Trascrizione fedele dei quaderni manoscritti (foto del 11/07/2026, cartella `RO/Self/Foto`): tracce eseguite a mano di un algoritmo per lezione, nello stile richiesto all'esame (tabelle iter-per-iter). Le tabelle riportano le intestazioni **esatte** usate a mano (`PME` = predecessore, `COMP`/`CAMP` = vettore componenti, ecc.). Trascritte senza correzioni: eventuali refusi dell'originale sono marcati `[?]`.
>
> Confronto teorico: [Ottimizzazione su grafi](../Esonero%20II/Ottimizzazione%20su%20grafi.md) e [Soluzione di problemi di PL](../Esonero%20I/Soluzione%20di%20problemi%20di%20Programmazione%20Lineare.md).
>
> Avanzamento: 3/22 foto elaborate per esteso (Kruskal 20-33-04, Kruskal 20-33-08, Prim 20-33-11) + 18 identificate a bassa risoluzione (sotto; 20-34-15 ha letture in conflitto) + 1 non identificata (20-33-11B: 504 API vision su 4 tentativi). Coda: 0 — tutte le foto hanno ora una riga.

## Identificazioni preliminari a bassa risoluzione (da RICONTROLLARE)

*(thumbnail ~250px — l'API vision nelle ultime sessioni accetta solo payload piccolissimi; identificazione dell'algoritmo, NON trascrizione)*

| foto | contenuto (bassa confidenza) |
|---|---|
| 20-33-06 | Dijkstra su digrafo pesato di 5 nodi: tre pannelli "1) 2) 3)" dello stesso grafo con albero che cresce e vettore distanze tra parentesi; annotazione "= source" $[?]$ |
| 20-33-07 | tabella matriciale (A–F?) + grafo orientato disegnato (nodo destro doppio?) + tabella di trace $[?]$ |
| 20-33-08B | liste numerate + disegnini di alberi + grafo a ~6 vertici in basso (traccia di algoritmo su grafo non identificato) $[?]$ |
| 20-33-09 | **Prim con matrice dei pesi** (titolo a mano letto "Minimum Cost Spanning Tree" $[?]$): matrice con intestazioni lettere, testo della regola greedy, grafo con lati dell'albero evidenziati |
| 20-33-10 | **Dijkstra** (trace): grande tabella iter-per-iter in alto, due tabelle affiancate con frecce di rilassamento al centro, grafo pesato con costo finale in basso |
| 20-34-11 | **Kruskal**: lista di lati pesati ordinata in alto, prosa della regola del ciclo, grafo non orientato con lati scelti evidenziati |
| 20-33-06B | **Prim** (titolo a mano "Prim's algorithm"): grafo a 4 vertici 1–4 con albero che cresce da una radice, lista numerata 1./2./3. dei passi; in cima formula residua $\frac12 \sum \deg$ $[?]$ |
| 20-34-14 | **Simplesso (PL)**: due tabelle pivot successive (riga costo in alto, variabili di base a sinistra, colonna dx) separate da testo con soluzione di base $x_i$ e valore $f$ |
| 20-34-12 | **Simplesso/PL** (pagine fitte di formule numerate in due colonne: test del rapporto minimo, formule di pivot — non è un grafo) $[?]$ |
| 20-34-16 | **Ford-Fulkerson**: testo tipo teorema, grafo a livelli con sorgente a sinistra e pozzo a destra, passi del metodo, tabellina capacità/flussi $[?]$ |
| 20-33-10B | **Dijkstra** (trace): quattro blocchi con tabella V/C/PRE, digrafo pesato (5–6 nodi) e insieme $S$ dei vertici fissati; stesso grafo ripetuto con tie-break diversi |
| 20-33-11B | **IDENTIFICAZIONE FALLITA** (504 API vision su 4 tentativi, anche su semibande ~11–15 KB) |
| 20-34-12B | **Prim** (tre esempi MST impilati): tabelle V/E/MST iter-per-iter, grafo con lati d'albero in grassetto, insieme $S$ che cresce e saldo dei pesi finale |
| 20-34-13 | **Dijkstra** (note disegnate): albero dei predecessori in alto, due digrafi pesati con didascalia "shortest path" (1→6, 5→6) $[?]$ — didascalie lette a bassa risoluzione |
| 20-34-13B | **Dijkstra** su digrafo di 8 nodi ($1\to2\,(1)$, $1\to3\,(4)$, $1\to4\,(2)$, $1\to5\,(5)$…): tabella V/D/PRED, insieme $S$ d'ordine, dist$(8)=6$ e cammino ricostruito; identificata dalla semibanda alta (metà pagina) |
| 20-34-15 | **CONTRADDITTORIA — RICONTROLLARE**: due letture a bassa risoluzione in conflitto — serie di matrici quadrate $n\times n$ per iterazione $D^{(k)}$ (Floyd?) $[?]$ vs semibanda bassa con due esercizi MST (grafi A–D pesi 1/2/3 e A–E con arco $-6$, radici in doppio cerchio, note "MST = 6" e "MST = 8") $[?]$ |
| 20-34-15B | **Kruskal**: titolo a mano "ALGORITMO DE KRUSKAL" $[?]$, due matrici 5×5 A–E (pesi iniziali + celle cerchiate), prosa "buscar la arista de menor peso", foresta C–D(2) e A–B(7) disegnata |
| 20-34-17 | **Ford-Fulkerson**: intestazione "MAXFLOW" $[?]$, rete di capacità $S\to\{A,B,C,D\}\to$ pozzo, annotazione "augmenting path", schizzi accessori in basso |
| 20-34-18 | **Prim** (MST): albero risultato in alto, grafo di input a 6 vertici con archi scartati, insiemi $S=\{1,2,3\}\to S=\{1..5\}$ che crescono, saldo finale; note a margine in spagnolo $[?]$ |

> [!WARNING]
> Queste righe sono **solo identificazioni**: nessuno di questi contenuti è verificato cifra per cifra. Le semibande ad alta risoluzione (≤24 KB, 700px) sono pronte in `%LOCALAPPDATA%\hermes\cache\scratch\ro-foto\` per la trascrizione completa quando l'API vision torna stabile (soglia payload crollata da ~25 KB a ~5 KB in serata).

<!-- SEZIONI TRASCITTE: in inserimento dalla trascrizione automatica delle 22 foto -->

## Kruskal — esempio con vettore COMP (photo 20-33-04)

Stesso esempio già risolto iter-per-iter in [Ottimizzazione su grafi → sezione Kruskal](../Esonero%20II/Ottimizzazione%20su%20grafi.md) (stesso grafo: pesi 52/45/2/14/22/6/31, peso ottimo 89). L'appunto a mano non aggiunge nulla oltre alla conferma visiva della regola a penna rossa: *un lato si prende solo se unisce due componenti (non crea ciclo)* — già nei callout.

## Kruskal iterativo con lista di archi — "lezione 07" (photo 20-33-08)

Titolo a mano: **GRAFI – ITERATIVO (KRUSKAL) CON LISTA DI ARCHI**.

Grafo a 6 nodi: $(1,2)=1$, $(1,3)=5$, $(1,6)=10$, $(2,5)=5$, $(2,6)=3$, $(3,6)=5$, $(3,4)=4$, $(4,6)=12$, $(5,6)=10$.

- Tabella con colonne **FATTO | COSTO | MIE**, righe 1–6: ad ogni passo il lato esaminato, il suo peso e le componenti risultanti (es. $MIE$: "1", "1 3", "1 5", "1 3" $[\,?]$).
- Annotazione (rosso): scarto il lato $(3,4)$ perché le estremità sono già connesse (ciclo) — "per completare la ricerca" si prosegue con gli altri candidati.
- Seconda tabella ripetuta con i candidati per esteso; in basso i due disegnini dell'albero finale ($(1,3,4)$ e $(4,3,5)$ con $6$ sotto $3$).

## Prim(-Dijkstra) — traccia completa con tabella V/C/PME (photo 20-33-11)

Tabella **V | C | PME** per i vertici $1..7$ (C = chiave/costo corrente, PME = predecessore), grafo: $(1,2)=4$, $(2,3)=4$, $(3,4)=3$, $(2,6)=4$, $(3,6)=4$, $(6,5)=3$, $(5,7)=2$.

- Ordine di fissaggio: $S = \{1, 2, 4, 6, 7, 3, 5\}$ $[\,?]$ (lettura incerta su 4/7).
- Valore finale a mano: **$4+4+4+3+2+3 = 18$**.
- Sezione 2): *"adesso andiamo ad aggiungere un nuovo arco di peso 10 in 6"* $[\,?]$ — regola (rosso): si sceglie l'arco di **peso minore possibile** uscente da $S$.
- Sezione 3): confronto fra due scelte in 2 (lato $[2,4]$ vs $[4,2]$ evidenziati) per mostrare che il lato ottimo deve essere il **minimo del taglio**; un lato non minimo (peso 10) non entra.

> [!CAUTION]
> Da ricontrollare contro l'originale cartaceo: la calligrafia rende ambigui alcuni valori della tabella V/C/PME e l'ordine di $S$.

