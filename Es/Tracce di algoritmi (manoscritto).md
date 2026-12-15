# Tracce di algoritmi (appunti manoscritti)

> [!NOTE]
> Origine di queste tracce
>
>Trascrizione fedele dei quaderni manoscritti (foto del 11/07/2026, cartella `RO/Self/Foto`): tracce eseguite a mano di un algoritmo per lezione, nello stile richiesto all'esame (tabelle iter-per-iter). Le tabelle riportano le intestazioni **esatte** usate a mano ($PME$ = predecessore, $COMP$/$CAMP$ = vettore componenti, ecc.). Trascritte senza correzioni: eventuali refusi dell'originale sono marcati $[\,?]$.
>Controfronto teorico: [Ottimizzazione su grafi](../Esonero%20I/Ottimizzazione%20su%20grafi.md) e [Soluzione di problemi di PL](../Esonero%20I/Soluzione%20di%20problemi%20di%20Programmazione%20Lineare.md).

<!-- SEZIONI TRASCITTE: in inserimento dalla trascrizione automatica delle 22 foto -->

## Kruskal — esempio con vettore COMP (photo 20-33-04)

Lo stesso grafo dell'esempio in [Ottimizzazione su grafi](../Esonero%20I/Ottimizzazione%20su%20grafi.md): lati $(1,2)=52$, $(2,6)=45$, $(2,3)=2$, $(2,4)=14$, $(1,3)=22$, $(3,5)=6$, $(4,5)=31$.

- Intestazione: **GRAF** / **ALGORITMO DI KRUSKAL**.
- Lista candidati: $(1,3), (3,5), (1,2), (2,4), (4,5), (2,6), \dots$
- $CAMP = [1, 2, 3, 4, 5, 6]$ stato iniziale; dopo la 1ª iterazione $COMP = [1, 4, 2, 4, 5, 6]$.
- Annotazione (rosso): il lato $(1,3)$ *"si aggiunge solo perché non crea un ciclo"*; il lato accettato è segnato in verde sul secondo disegno del grafo.

> [!TIP]
> Regola evidenziata a mano: si aggiunge un lato solo se unisce due componenti (non crea ciclo) — è la proprietà del taglio fondamentale.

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

