# Tracce di algoritmi (appunti manoscritti)

> [!NOTE]
> Origine di queste tracce
>
> Trascrizione fedele dei quaderni manoscritti (foto del 11/07/2026, cartella `RO/Self/Foto`): tracce eseguite a mano di un algoritmo per lezione, nello stile richiesto all'esame (tabelle iter-per-iter). Le tabelle riportano le intestazioni **esatte** usate a mano (`PME` = predecessore, `COMP`/`CAMP` = vettore componenti, ecc.). Trascritte senza correzioni: eventuali refusi dell'originale sono marcati `[?]`.
>
> Confronto teorico: [Ottimizzazione su grafi](../Esonero%20I/Ottimizzazione%20su%20grafi.md) e [Soluzione di problemi di PL](../Esonero%20I/Soluzione%20di%20problemi%20di%20Programmazione%20Lineare.md).
>
> Avanzamento: 3/22 foto elaborate (Kruskal 20-33-04, Kruskal 20-33-08, Prim 20-33-11). Le altre 19 in coda.

<!-- SEZIONI TRASCITTE: in inserimento dalla trascrizione automatica delle 22 foto -->

## Kruskal — esempio con vettore COMP (photo 20-33-04)

Stesso esempio già risolto iter-per-iter in [Ottimizzazione su grafi → sezione Kruskal](../Esonero%20I/Ottimizzazione%20su%20grafi.md) (stesso grafo: pesi 52/45/2/14/22/6/31, peso ottimo 89). L'appunto a mano non aggiunge nulla oltre alla conferma visiva della regola a penna rossa: *un lato si prende solo se unisce due componenti (non crea ciclo)* — già nei callout.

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

