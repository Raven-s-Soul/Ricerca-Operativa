# Esercizi svolti — PL e dualità

> [!NOTE]
> Scopo di questo file
>
> I tipi di esercizio d'esame non ancora coperti negli `Es/` (formulazione e algoritmi su grafi hanno già i loro file): **risolvere un PL in piccolo** (Fourier-Motzkin e metodo grafico), **costruire il duale verificando l'ottimalità**, il **simplesso a due fasi** per esteso (tema 23/02/2026), il riconoscimento dell'**illimitazione** con direzione di crescita, la **verifica di candidati ottima** (certificato duale) e la **sensibilità di b** col simplesso rivisto. Tutti i valori numerici di questi esempi sono stati verificati con calcolo esatto in frazioni. Richiamo teorico: [Soluzione di problemi di PL](../Esonero%20I/Soluzione%20di%20problemi%20di%20Programmazione%20Lineare.md) e [Teoria della dualità](../Esonero%20II/Teoria%20della%20dualit%C3%A0.md).

## 1. Fourier-Motzkin — proiettare via una variabile

Sistema di esempio (due variabili):

$$
x_1 + x_2 \le 4, \qquad 2x_1 + x_2 \ge 3, \qquad x_1 + 2x_2 \le 6, \qquad x_1, x_2 \ge 0
$$

**Passo 1 — riscrivi ogni vincolo rispetto alla variabile da eliminare ($x_2$)**, separando limiti inferiori e superiori:

$$
x_2 \ge 3 - 2x_1, \qquad x_2 \ge 0
$$

$$
x_2 \le 4 - x_1, \qquad x_2 \le 3 - \tfrac{1}{2}x_1
$$

**Passo 2 — accoppia ogni inferiore con ogni superiore** (il vincolo accoppiato perde $x_2$):

$$
\begin{align*}
3 - 2x_1 \le 4 - x_1 & \implies x_1 \ge -1 \\
3 - 2x_1 \le 3 - \tfrac{1}{2}x_1 & \implies x_1 \ge 0 \\
0 \le 4 - x_1 & \implies x_1 \le 4 \\
0 \le 3 - \tfrac{1}{2}x_1 & \implies x_1 \le 6
\end{align*}
$$

**Passo 3 — intersezione**: la proiezione del poliedro su $x_1$ è

$$
0 \le x_1 \le 4
$$

(verificato: per ogni $x_1 \in [0, 4]$ esiste un $x_2$ ammissibile, per $x_1$ esterni no).

> [!TIP]
> Lettura geometrica
>
> Eliminare $x_2$ proietta da $\mathbb{R}^2$ a $\mathbb{R}^1$: se dopo l'eliminazione restano vincoli contrastati (es. $x_1 \ge 5$ e $x_1 \le 4$ insieme) il poliedro è vuoto; se resta un punto singolo la proiezione è un vertice.

## 2. Metodo grafico — retta isocosto e gradiente

Problema (massimizzazione):

$$
\max \; z = 2x_1 + 3x_2 \quad \text{con} \quad x_1 + x_2 \le 6, \quad x_1 + 2x_2 \le 8, \quad x_1, x_2 \ge 0
$$

**Vertici del poliedro** (intersezioni di vincoli attivi, con valore della FO — calcolo esatto verificato):

| Vertice | $x_1$ | $x_2$ | $z$ |
|---|---|---|---|
| $A$ | 0 | 0 | 0 |
| $B$ | 6 | 0 | 12 |
| $C$ | 4 | 2 | 14 |
| $D$ | 0 | 4 | 12 |

**Ottimo:** $x^{\ast} = (4, 2)$, $z^{\ast} = 14$ (vertice $C$, intersezione dei due vincoli attivi).

**Lettura con la retta isocosto:** la retta $2x_1 + 3x_2 = k$ ha gradiente $\nabla z = (2, 3)$ ad essa perpendicolare; al crescere di $k$ la retta trasla nella direzione del gradiente e l'ultimo vertice toccato è l'ottimo.

> [!CAUTION]
> Più soluzioni ottime
>
> Se la retta isocosto è parallela a un vincolo attivo sul bordo ottimo (qui succederebbe con p.es. FO $x_1 + x_2$), **tutto il lato** fra due vertici è ottimo, non solo uno: i due estremi hanno lo stesso valore di $z$.

## 3. Duale — costruzione e verifica dell'ottimalità

Primale (min con vincoli $\ge$, la forma standard del corso):

$$
(P) \quad \min \; 3x_1 + 2x_2 \quad \text{con} \quad x_1 + x_2 \ge 4, \quad x_1 + 3x_2 \ge 6, \quad x \ge 0
$$

**Costruzione:** ogni vincolo del primale genera una variabile duale ($y_1, y_2$); ogni variabile del primale genera un vincolo duale; $A \to A^{\top}$, $b \leftrightarrow c$; $\min$ con $\ge$ diventa $\max$ con $\le$:

$$
(D) \quad \max \; 4y_1 + 6y_2 \quad \text{con} \quad y_1 + y_2 \le 3, \quad y_1 + 3y_2 \le 2, \quad y \ge 0
$$

**Soluzioni** (calcolo esatto verificato su entrambi):

$$
x^{\ast} = (0, 4), \quad z^{\ast} = 8 \qquad \qquad y^{\ast} = (2, 0), \quad w^{\ast} = 8
$$

**Dualità forte:** $z^{\ast} = w^{\ast} = 8$ — le due soluzioni sono ottime.

**Complementarità** (per conferma, vincolo per vincolo):

| Variabile | Valore | Condizione di complementarità | Verifica |
|---|---|---|---|
| $x_1$ | 0 | il vincolo duale 1 può essere lasco | $y_1 + y_2 = 2 < 3$ ✓ |
| $x_2$ | 4 > 0 | il vincolo duale 2 deve essere stretto | $y_1 + 3y_2 = 2$ ✓ |
| $y_1$ | 2 > 0 | il vincolo primale 1 deve essere stretto | $x_1 + x_2 = 4$ ✓ |
| $y_2$ | 0 | il vincolo primale 2 può essere lasco | $x_1 + 3x_2 = 12 > 6$ ✓ |

> [!CAUTION]
> Controlli d'esame
>
> Errore classico: duale di $\min$ con $x \ge 0$ e vincoli $\ge$ ha vincoli $\le$ — se sbagli il verso, il duale risulta illimitato e la dualità forte non torna. Se calcoli $z^{\ast} \ne w^{\ast}$, almeno uno dei due è sbagliato: fermati e ricontrolla i versi prima di consegnare.

***

## 4. Simplesso a due fasi, duale e ottimi multipli — Esame B del 23/02/2026 (2° appello), Esercizio 3

Testo: *"risolvere il problema all'ottimo utilizzando l'algoritmo del simplesso, indicando la soluzione ottima e il suo costo. Indicare inoltre il duale del problema. Qual è il costo della soluzione ottima del duale?"*

$$
(P) \quad \min \; 2x_2 - x_4 \quad \text{con} \quad
\begin{cases}
-x_1 + 2x_2 - x_3 + x_4 \ge 7\\
-x_1 + x_2 + 2x_3 - 2x_4 \le 0\\
x_1 \le 2\\
x_1, x_2 \ge 0,\; x_4 \le 0 \quad (x_3 \text{ libera})
\end{cases}
$$

### Forma standard

Sostituzioni per i segni non standard: $x_4 = -x_4'$ con $x_4' \ge 0$; $x_3 = u - v$ con $u, v \ge 0$ (colonna di $x_3$ **libera** nel duale → vincolo di uguaglianza). Slacks: $s_1$ (surplus sulla $\ge$), $s_2, s_3$:

$$
\begin{cases}
-x_1 + 2x_2 - u + v - x_4' - s_1 = 7\\
-x_1 + x_2 + 2u - 2v - 2x_4' + s_2 = 0\\
x_1 + s_3 = 2
\end{cases}
\qquad \min \; 2x_2 + x_4'
$$

### Fase 1 (artificiale $\phi$ sulla prima riga)

La prima soluzione di base ha $s_1 = -7 < 0$: serve $\phi$. Base iniziale $\{\phi, s_2, s_3\}$ con $\phi = 7$, $s_2 = 0$ (**degenerata**: RHS nullo), $s_3 = 2$.

| Iter | Entrante | Uscente | Rapporto | Nota |
|---|---|---|---|---|
| 1 | $x_2$ | $s_2$ | $0/1 = 0$ | pivot **degenerato** ($\Delta = 0$), $\phi$ resta 7 |
| 2 | $x_1$ | $s_3$ | $2/1 = 2$ | |
| 3 | $v$ | $\phi$ | $5/5 = 1$ | $\phi$ esce di base: **fine fase 1, $\phi^\ast = 0$** |

Base finale fase 1: $\{v, x_2, x_1\}$, soluzione $x = (2, 4, -1, 0)$ ammissibile (costo 8, non ancora ottimo).

### Fase 2 (costi $c = (0, 2, 0, 0, 1, 0, 0, 0)$ su $x_1, x_2, u, v, x_4', s_1, s_2, s_3$)

| Iter | Entrante | Uscente | Rapporto |
|---|---|---|---|
| 1 | $s_2$ (costo ridotto $-2$) | $x_2$ | $4/1 = 4$ |

Dopo il pivot tutti i costi ridotti sono $\ge 0$: $(x_2: 2,\; x_4': 1,\; u, v, s_1, s_2, s_3: 0)$ → **ottimo**.

**Soluzione ottima di base:** $x^{\ast} = (2, 0, -9, 0)$, $\;z^{\ast} = 0$.

**Non è unica:** $s_1$ ha costo ridotto $0$ → soluzione di base ottima adiacente $(0, 0, -7, 0)$; la direzione $(0, 0, -1, 0)$ (decrescere $x_3$ libera) ha costo $0$ → **raggio ottimo illimitato**. Faccia ottima: $\{(x_1, 0, x_3, 0): 0 \le x_1 \le 2,\; x_3 \le -7 - x_1\}$.

### Duale e verifica

$$
(D) \quad \max \; 7y_1 + 2y_3 \quad \text{con} \quad
\begin{cases}
-y_1 - y_2 + y_3 \le 0 & (x_1 \ge 0)\\
2y_1 + y_2 \le 2 & (x_2 \ge 0)\\
-y_1 + 2y_2 = 0 & (x_3 \text{ libera})\\
y_1 - 2y_2 \ge -1 & (x_4 \le 0)\\
y_1 \ge 0,\; y_2 \le 0,\; y_3 \le 0 & (\text{versi da } \min)
\end{cases}
$$

Il vincolo di uguaglianza forza $y_1 = 2y_2$ con versi opposti → $y_1 = y_2 = 0$; allora $w = 2y_3 \le 0$. **Duale ottimo:** $y^{\ast} = (0,0,0)$, $w^{\ast} = 0$ (coerente con i costi ridotti delle slack nel tableau finale).

**Dualità forte:** $z^{\ast} = w^{\ast} = 0$ ✓. Complementarità: $x_2 = 0$ e $x_4 = 0$ lasciano liberi i vincoli duali 2 e 4 (infatti laschi: $0 < 2$, $0 > -1$); $y^{\ast} = 0$ non forza alcun vincolo primale stretto ✓.

> [!TIP]
> Scorciatoia da esame (vale i punti del teorema): $\min \; 2x_2 - x_4$ con $x_2 \ge 0$ e $x_4 \le 0$ ha **costo sempre $\ge 0$**. Basta esibire un punto ammissibile con $x_2 = x_4 = 0$ (es. $(0,0,-7,0)$) per concludere $z^{\ast} = 0$ citando il teorema (dualità debole/forte). Il simplesso serve se la richiesta è "utilizzando l'algoritmo".

> [!CAUTION]
> Trappole di questo tema: $x_3$ **libera** (dimenticare $u - v$ o il vincolo duale di uguaglianza), $x_4 \le 0$ (sostituzione $x_4 = -x_4'$), pivot degenerato in fase 1 ($s_2 = 0$ nella base iniziale: non è cycling, ma va segnalato).

***

## 5. PL illimitato superiormente e duale inammissibile — Esame B dell'11/07/2023, Esercizio 1

Tema che **non ha soluzione ottima**: da riconoscere e dimostrare, non da "forzare" col simplesso.

$$
(P) \quad \max \; -x_1 + 2x_2 \quad \text{con} \quad
\begin{cases}
-x_1 + x_2 - 2x_3 = 2\\
2x_1 + x_2 + 3x_3 \le -1\\
x_1 + 2x_2 + x_3 \ge 1\\
x_1 \le 0,\; x_3 \ge 0 \quad (x_2 \text{ libera})
\end{cases}
$$

**(a) Forma standard:** $x_2 = u - v$ ($u,v \ge 0$); la $\le$ con RHS negativo si moltiplica per $-1$ ($-2x_1 - x_2 - 3x_3 \ge 1$); surplus $s_1, s_2$ sulle due $\ge$, $\phi$ artificiale:

$$
\begin{cases}
-x_1 + u - v - 2x_3 = 2\\
-2x_1 - u + v - 3x_3 - s_1 = 1\\
x_1 + 2u - 2v + x_3 - s_2 = 1
\end{cases}
$$

**(b) Simplesso → illimitato.** La fase 1 porta alla SBA $x = (-1, 1, 0)$ ($\phi^\ast = 0$, ammissibile; base degenere: tutte e tre le restrizioni sono strette in un punto). In fase 2 la variabile $x_3$ entra con costo ridotto **positivo per il max** (aumenta l'obiettivo), ma la colonna non ha pivot positivi: il rapporto non esiste → **criterio di illimitazione**. Direzione di crescita ammissibile (verificata per ogni $t \ge 0$):

$$
x(t) = (-1, 1, 0) + t \left( -\tfrac{5}{3}, \tfrac{1}{3}, 1 \right), \qquad z(t) = 3 + \tfrac{7}{3}t \to +\infty
$$

L'uguaglianza e il terzo vincolo restano **sempre stretti** lungo la direzione (incremento $=0$), il secondo resta soddisfatto (incremento $-2t$), i segni pure: il poliedro è un **raggio**. $P$ è **illimitato superiormente**.

**(c) Duale:** $y_1$ libera (uguaglianza), $y_2 \ge 0$ ($\le$ in max), $y_3 \le 0$ ($\ge$ in max); colonne: $\le$ per $x_1 \le 0$, $=$ per $x_2$ libera, $\ge$ per $x_3 \ge 0$:

$$
(D) \quad \min \; 2y_1 - y_2 + y_3 \quad \text{con} \quad
\begin{cases}
-y_1 + 2y_2 + y_3 \le -1\\
y_1 + y_2 + 2y_3 = 2\\
-2y_1 + 3y_2 + y_3 \ge 0\\
y_2 \ge 0,\; y_3 \le 0
\end{cases}
$$

**(d) Il duale è inammissibile.** Sostituendo $y_1 = 2 - y_2 - 2y_3$ (dal vincolo di uguaglianza): il vincolo 1 diventa $y_2 + y_3 \le \tfrac{1}{3}$, il vincolo 3 diventa $y_2 + y_3 \ge \tfrac{4}{5}$ — **incompatibili**. Nessuna intersezione possibile (indipendente dai segni di $y_2, y_3$).

**Coerenza (teoremi da citare):** dualità debole ⇒ se il primale è illimitato il duale non può avere soluzioni ammissibili ✓. La direzione di crescita illimitata del primale **è** la certificazione che si consegna all'esame: punto ammissibile + direzione con $\Delta z > 0$ e crescita compatibile con tutti i vincoli.

> [!CAUTION]
> Confronto con la faccia buona del tema: l'unico **vertice** è $(-1,1,0)$ con costo 3 — se ti fermi all'enumerazione dei vertici "sembra ottimo". Il vincolo $x_1 + 2x_2 + x_3 \ge 1$ è un'**uguaglianza nascosta** sul raggio (le due disuguaglianze lo intrappolano), e il poliedro non è un poliedro limitato. Controlla sempre i costi ridotti/le direzioni, non solo i vertici.

***

## 6. Verifica di candidati ottima — Secondo appello 23/07/2025 B, Esercizio 4

Tema: *"per ognuno dei vettori $x^a = (0, -1, 6)$, $x^b = (-7/5, 0, 1/5)$, $x^c = (-1, -1, 1)$ indicare se è o non è soluzione ottima del PL, motivando la risposta"*.

$$
(P) \quad \min \; 3x_1 - 2x_2 + x_3 \quad \text{con} \quad
\begin{cases}
3x_1 + 2x_2 - x_3 \le -1\\
2x_1 - x_2 - x_3 \ge -3\\
-x_1 + 2x_2 + 3x_3 = 2\\
3x_1 - 2x_2 \le -1\\
x_2 \le 0,\; x_3 \ge 0 \quad (x_1 \text{ libera})
\end{cases}
$$

**Metodo in due mosse (vale pieno):** ① verifica ammissibilità riga per riga; ② per la ottima, esibisci il **duale ottimo** e chiudi con dualità forte/ortogonalità — non serve "risolvere" il PL.

**① Ammissibilità** (calcolo esatto):

| Punto | C1 | C2 | C3 (eq) | C4 | Segni | Esito |
|---|---|---|---|---|---|---|
| $x^a = (0,-1,6)$ | $-8 \le -1$ ✓ | $-4 \ge -3$ **✗** | $16 \ne 2$ **✗** | $2 \le -1$ **✗** | ✓ | **non ammissibile → non ottima** |
| $x^b = (-7/5, 0, 1/5)$ | $-\tfrac{22}{5} \le -1$ ✓ | $-3 = -3$ ✓ | $2 = 2$ ✓ | $-\tfrac{21}{5} \le -1$ ✓ | ✓ | ammissibile, $z(x^b) = -4$ |
| $x^c = (-1,-1,1)$ | $-6 \le -1$ ✓ | $0 \ge -3$ ✓ | $2 = 2$ ✓ | $-5 \le -1$ ✓ | ✓ | ammissibile, $z(x^c) = 0$ |

**② Il certificato.** Duale (primale min: $y_1 \le 0$, $y_2 \ge 0$, $y_3$ libera, $y_4 \le 0$; colonne: $=$ per $x_1$ libera, $\ge$ per $x_2 \le 0$, $\le$ per $x_3 \ge 0$):

$$
(D) \quad \max \; -y_1 - 3y_2 + 2y_3 - y_4 \;\text{ con }\;
\begin{cases}
3y_1 + 2y_2 - y_3 + 3y_4 = 3\\
2y_1 - y_2 + 2y_3 - 2y_4 \ge -2\\
-y_1 - y_2 + 3y_3 - 2y_4 \le 1
\end{cases}
$$

Candidato duale (da complementarità su $x^b$: vincoli attivi C2, C3 e $x_2 = 0$; $y_1 = y_4 = 0$ perché C1, C4 laschi; colonna 3 stretta perché $x_3 > 0$):

$$
y^{\ast} = (0, 2, 1, 0): \quad
\begin{array}{ll}
\text{col 1: } 4 - 1 = 3 \;\checkmark\text{(stretto)} & \text{col 2: } 0 \ge -2 \;\checkmark\text{(lasco, ok: } x_2 = 0)\\
\text{col 3: } 1 \le 1 \;\checkmark\text{(stretto, ok: } x_3 > 0) & w(y^{\ast}) = -6 + 2 = -4
\end{array}
$$

$z(x^b) = -4 = w(y^{\ast})$ → **per dualità forte $x^b$ è ottima** (ed è SBA: le righe strette C2, C3 più $x_2 = 0$ formano una base non degenere). $y^\ast$ è ottima per il duale per lo stesso motivo.

**Per $x^c$: non ottima per dualità debole** — $w(y^{\ast}) = -4 < 0 = z(x^c)$: ogni ammissibile del duale è un **basso** per il primale, quindi un punto con costo strettamente maggiore non può essere ottimo. (Il vertice ottimo è unico: enumerando il poliedro, $x^b$ è l'unico con $z = -4$; gli altri vertici costano $-4/9$ e $4/7$.)

> [!TIP]
> - Schema d'esame per i "verifica se è ottimo": ammissibilità → duale con la complementarità del punto → uguaglianza dei costi. Per i "non ottima" basta **un** duale ammissibile di valore migliore (dualità debole come coltello: economico e infallibile).
> - $x^a$ è il diversivo del tema: sembra costruito a tavolino ma viola l'uguaglianza — controlla **tutte** le righe, non la prima che sembra andare bene.

***

## 7. Simplesso rivisto + sensibilità di b (e illimitazione) — Esame B del 15/07/2022, Esercizio 3

$$
(P) \quad \min \; 4x_1 - 3x_2 + x_3 \quad \text{con} \quad
\begin{cases}
3x_1 + x_2 + x_3 = 3\\
2x_1 - 3x_2 - x_3 \le 6\\
2x_1 + x_2 \ge -10\\
x_2 \ge 0,\; x_3 \le 0 \quad (x_1 \text{ libera})
\end{cases}
$$

**(a) Forma standard** (tutte variabili $\ge 0$, RHS $\ge 0$): $x_1 = g - h$, $x_3 = -w$:

$$
\begin{cases}
3g - 3h + x_2 - w + \phi = 3\\
2g - 2h - 3x_2 + w + s_2 = 6\\
-2g + 2h - x_2 + s_3 = 10 \quad \text{(terza moltiplicata per } -1\text{)}
\end{cases}
\qquad \min \; 4g - 4h - 3x_2 - w
$$

Nota lo stile: la $\le$ con RHS positivo mantiene la slack $s_2$ basicabile; la $\ge$ con RHS negativo si **moltiplica per $-1$** e diventa una slack $s_3$ — così l'unica artificiale è $\phi$ sulla prima riga.

**(b) Fase 1:** entra $g$ esce $\phi$ (rap $3/3 = 1$) → $\phi^\ast = 0$, base $\{g, s_2, s_3\}$ con $g = 1$, $s_2 = 4$, $s_3 = 12$ (ammissibile).
**Fase 2:** con $c_B = (4, 0, 0)$, i costi ridotti su $\{h, x_2, w\}$ si calcolano da $y = c_B B^{-1} = (4/3, 0, 0)$: $r_{x_2} = -3 - \tfrac{4}{3} = -\tfrac{13}{3}$ → entra $x_2$, esce $g$ (rapporto $3$). Dopo il pivot, $h$ ha costo ridotto negativo **senza pivot positivi** → **criterio di illimitazione: $P$ è illimitato inferiormente**.

Certificazione nella forma originaria (da esibire sempre): per ogni $t \ge 0$,

$$
x(t) = (-t,\; 3 + 3t,\; 0), \qquad z(t) = -13t - 9 \to -\infty
$$

Verifica riga per riga: $R1$: $-3t + 3 + 3t = 3$ (resta stretta), $R2$: $-11t - 9 \le 6$ ✓, $R3$: $3 + t \ge -10$ ✓, segni ✓.

**(c) Sensibilità di $\bar b$:** si prende la base trovata in (b), $B = \{g, s_2, s_3\}$ (dopo la fase 1), e il nuovo $\bar b = (1, 4, 1)$:

$$
B^{-1} = \begin{pmatrix} \tfrac13 & 0 & 0\\ -\tfrac23 & 1 & 0\\ \tfrac23 & 0 & 1 \end{pmatrix}
\quad\Rightarrow\quad
B^{-1}\bar b = \left( \tfrac13,\; \tfrac{10}{3},\; \tfrac53 \right) \ge 0
$$

→ la base resta **ammissibile** (nessun RHS negativo). L'**ottimalità non è toccata** da $\bar b$ (i costi ridotti non cambiano) — e qui non era comunque ottima: $r_{x_2} = -\tfrac{13}{3} < 0$ ancora. Costo della soluzione di base: $z = 4 \cdot \tfrac13 = \tfrac43$.

**(d) Duale** (il testo lo chiede esplicitamente, non essendci ottima primale): $y_1$ libera ($=$), $y_2 \le 0$ ($\le$ in min), $y_3 \ge 0$ ($\ge$ in min); colonne $x_1$ libera → $=$, $x_2 \ge 0$ → $\le$, $x_3 \le 0$ → $\ge$:

$$
(D) \quad \max \; 3y_1 + 6y_2 - 10y_3 \quad \text{con} \quad
\begin{cases}
3y_1 + 2y_2 + 2y_3 = 4\\
y_1 - 3y_2 + y_3 \le -3\\
y_1 - y_2 \ge 1
\end{cases}
$$

Il duale è **inammissibile**: da $C_1$, $y_1 = \tfrac{4 - 2y_2 - 2y_3}{3}$; sostituendo in $C_2$ si ottiene $11y_2 - y_3 \ge 13$, ma i segni del duale ($y_2 \le 0$, $y_3 \ge 0$) impongono $11y_2 - y_3 \le 0$ — impossibile. Coerente con la dualità debole: un primale illimitato non può avere duale ammissibile.

> [!TIP]
> Schema sensibilità col simplesso rivisto (vale sempre): una variazione di **$\bar b$ tocca solo l'ammissibilità** ($B^{-1}\bar b \ge 0?$), una di **$c$ tocca solo l'ottimalità** (ricalcola i costi ridotti), e il nuovo costo è $c_B B^{-1} \bar b_{\text{new}}$. Se entrambi cambiano, controlla entrambi.

***

## 8. Vertici e direzioni estreme del poliedro — Esonero E del 25/11/2025, Esercizio 4

$$
(P) \quad \max \; x_1 \quad \text{con} \quad
\begin{cases}
x_1 + 3x_2 - x_3 \ge -2\\
3x_1 + 4x_2 - x_3 \ge 0\\
-x_1 + 4x_2 - 2x_3 \le 13\\
x_1 + x_2 - x_3 = 0\\
x_1, x_2, x_3 \ge 0
\end{cases}
$$

**a) Poliedro.** L'uguaglianza elimina $x_3 = x_1 + x_2$; sostituendo: il primo vincolo diventa $2x_2 \ge -2$ (sempre vero con $x_2 \ge 0$), il secondo $2x_1 + 3x_2 \ge 0$ (sempre vero), il terzo $-3x_1 + 2x_2 \le 13$. Il poliedro è quindi

$$
P = \left\{ (x_1, x_2, x_3) : x_1, x_2 \ge 0,\; x_3 = x_1 + x_2,\; 2x_2 \le 13 + 3x_1 \right\}
$$

— nel piano $(x_1, x_2)$ è un **settoriale chiuso** delimitato dagli assi e dalla retta $2x_2 = 13 + 3x_1$. Forma standard: prima riga moltiplicata per $-1$ (RHS positivo), slack $s_1, s_3$, surplus $s_2$.

**b) Vertici (SBA della forma standard) e direzioni estreme** — enumerazione di tutte le basi con $x_B = B^{-1}\bar b \ge 0$:

| | punto | $s_1$ | $s_2$ | $s_3$ | righe strette |
|---|---|---|---|---|---|
| $v_1$ | $(0, 0, 0)$ | 2 | 0 | 13 | C2, C4, $x_1$, $x_2$ |
| $v_2$ | $\left(0, \tfrac{13}{2}, \tfrac{13}{2}\right)$ | 15 | $\tfrac{39}{2}$ | 0 | C3, C4, $x_1$ |

Uniche due SBA ⇒ **unico spigolo** $[v_1, v_2]$ (su $x_1 = 0$). Cono di ricessione ($Ad = 0$, $d \ge 0$): nel piano $(x_1, x_2)$ è il cono del settore, con **due raggi estremi**:

$$
d^1 = (1, 0, 1), \qquad d^2 = \left( 2, 3, 5 \right)
$$

(sono le direzioni dei due lati del settore: $d^1$ sull'asse $x_2 = 0$, $d^2$ parallela alla retta $2x_2 = 13 + 3x_1$). Verifica ricessione, riga per riga: $d^1$: $C_1: 1 + 0 - 1 = 0$ ✓, $C_2: 3 + 0 - 1 = 2 \ge 0$ ✓, $C_3: -1 + 0 - 2 = -3 \le 0$ ✓, $C_4: 0$ ✓; $d^2$: $C_1: 2 + 9 - 5 = 6 \ge 0$ ✓, $C_2: 6 + 12 - 5 = 13 \ge 0$ ✓, $C_3: -2 + 12 - 10 = 0$ ✓, $C_4: 0$ ✓. Per il teorema di rappresentazione: $P = \operatorname{conv}\{v_1, v_2\} + \operatorname{cone}\{d^1, d^2\}$.

**c) Ottima: non esiste — $P$ è illimitato superiormente** per il max: per ogni $t \ge 0$, $x(t) = v_1 + t\,d^1$ è ammissibile (raggio estremo del cono) e il costo vale $x_1(t) = t \to +\infty$. Certificazione d'esame: vertice ammissibile + **direzione estrema con $c \cdot d = 1 > 0$** (vale anche $d^2$: $c \cdot d^2 = 2 > 0$).

> [!TIP]
> - "Indicare i vertici e le direzioni estreme" si risolve sempre così: forma standard → enumerazione delle basi (vertici = SBA) → cono $Ad = 0, d \ge 0$ (direzioni) → citare il teorema di rappresentazione.
> - Notare che le "direzioni" **non sono le stesse cose** delle direzioni di crescita del punto (b) dell'esercizio 5: qui sono un oggetto strutturale del poliedro; se una di esse migliora il costo, ecco il collegamento con l'illimitazione — è la stessa trappola dei temi 2022 e 2023 vista dal lato geometrico.

***

## 9. Esame B del 01/07/2026 — verifica dei candidati + PL con variabili libere

*(trascritto dal tema incollato nelle pagine OneNote del PDF lezioni — 14/09/2026, file "Esame_260701_B")*

### 9.1 — "Uno tra $A$, $B$, $C$ è soluzione ottima?" (Esercizio 2)

$$
(P) \quad \max \; 2x_1 + 2x_2 - 3x_4 \quad \text{con} \quad
\begin{cases}
2x_1 + x_2 - x_3 - 3x_4 \ge -2\\
-x_1 + x_2 + 2x_3 + x_4 \le 1\\
2x_1 - 3x_2 - x_3 - 3x_4 = 0\\
x_1 \ge 0,\; x_2, x_4 \le 0 \quad (x_3 \text{ libera})
\end{cases}
\qquad
\begin{array}{l}
A = (0,0,0,0)\\
B = (\tfrac13, 0, \tfrac23, 0)\\
C = (-1, -1, 1, 0)
\end{array}
$$

**① Ammissibilità** (esatto): $A$: tutte le righe soddisfatte, $z(A) = 0$ ✓ ammissibile. $B$: $C_1: \tfrac23 + 0 - \tfrac23 - 0 = 0 \ge -2$ ✓; $C_2: -\tfrac13 + 0 + \tfrac43 + 0 = 1$ (stretta) ✓; $C_3: \tfrac23 - 0 - \tfrac23 = 0$ ✓; segni ✓, $z(B) = \tfrac23$. $C$: $C_1: -2 - 1 - 1 - 0 = -4 \ngeq -2$ **✗** (anche $C_2: 2 \nleq 1$ e $x_1 \ge 0$ violato) → **non ammissibile, non ottima**.

**② Certificato per $B$** — duale ($y_1 \le 0$ perché $\ge$ in max, $y_2 \ge 0$, $y_3$ libera; colonne: $\ge c_1$ per $x_1 \ge 0$, $\le c_2$ per $x_2 \le 0$, $=$ per $x_3$ libera, $\le c_4$ per $x_4 \le 0$):

$$
(D) \;\min\; -2y_1 + y_2 \;\text{ con }\;
\begin{cases}
2y_1 - y_2 + 2y_3 \ge 2\\
y_1 + y_2 - 3y_3 \le 2\\
-y_1 + 2y_2 - y_3 = 0\\
-3y_1 + y_2 - 3y_3 \le -3
\end{cases}
$$

Da complementarità su $B$ (attive: $C_2$, $C_3$, $x_1 > 0$, $x_3$ libera; $C_1$ lasca → $y_1 = 0$): si ottiene

$$
y^\ast = \left(0, \tfrac23, \tfrac43\right): \quad
\begin{array}{ll}
\text{col 1: } -\tfrac23 + \tfrac83 = 2 \;\checkmark\text{stretto} & \text{col 2: } \tfrac23 - 4 = -\tfrac{10}{3} \le 2 \;\checkmark\\
\text{col 3: } \tfrac43 - \tfrac43 = 0 \;\checkmark & \text{col 4: } -\tfrac{10}{3} \le -3 \;\checkmark\\
w(y^\ast) = \tfrac23 = z(B) & \Rightarrow \; B \textbf{ è ottima } (z^\ast = \tfrac23)
\end{array}
$$

**Risposta d'esame:** $A$ ammissibile ma **non ottima** ($0 < \tfrac23 = w(y^\ast)$, dualità debole); $B$ **ottima**; $C$ **non ammissibile** (viola $C_1$). Enumerando le SBA il massimo è proprio $\tfrac23$ (le altre SBA valgono $0$ e $\tfrac35$).

### 9.2 — max $x_1 - 2x_2$ con $x_1, x_2$ libere (Esercizio 3)

$$
(P) \quad \max \; x_1 - 2x_2 \quad \text{con} \quad
\begin{cases}
x_1 - 3x_2 \le 4\\
-x_1 + x_2 \ge 0\\
3x_1 + 2x_2 \le 15\\
-x_1 \ge -4
\end{cases}
\qquad (x_1, x_2 \textbf{ libere: non c'è non-negatività!})
$$

**(a)** Il poliedro **non ha vertice all'origine né assi come bordi**: l'intersezione dei semipiani è un triangolo **non limitato** con i soli vertici $(-2, -2)$ (dove si incontrano $C_1$ e $C_2$) e $(3, 3)$ ($C_2 \cap C_3$), più la direzione estrema $(-1, 0)$. Valutazioni: $z(-2,-2) = 2$, $z(3,3) = -3$, e lungo la direzione $z$ **decresce** ($\Delta z = -1$ per passo). Quindi **(a) esiste l'ottima: $x^\ast = (-2, -2)$, $z^\ast = 2$** — né inammissibile né illimitato (ma il poliedro illimitato va detto: l'illimitazione *geometrica* non implica illimitazione *del costo*).

**(b)** Duale (max: $\le \to y \ge 0$, $\ge \to y \le 0$; $x$ libere $\to$ vincoli di uguaglianza):

$$
(D) \quad \min \; 4y_1 + 15y_3 - 4y_4 \quad \text{con} \quad
\begin{cases}
y_1 - y_2 + 3y_3 - y_4 = 1\\
-3y_1 + y_2 + 2y_3 = -2\\
y_1, y_3 \ge 0,\; y_2, y_4 \le 0
\end{cases}
$$

**(c)** Costo ottimo del duale: $y^\ast = (\tfrac12, -\tfrac12, 0, 0)$ è duale ammissibile e $w(y^\ast) = 4 \cdot \tfrac12 = 2 = z^\ast$ → il costo ottimo del duale esiste e vale **2** (verifica: col1 $\tfrac12 + \tfrac12 = 1$ ✓, col2 $-\tfrac32 - \tfrac12 = -2$ ✓, segni ✓).

**(d)** Teorema da enunciare: **dualità forte** (se uno dei due problemi ha ottima finita, anche l'altro sì e i costi coincidono) — è quello che giustifica "$w^\ast = z^\ast = 2$"; in alternativa il teorema fondamentale della PL (se esiste ottima, esiste un vertice ottimo) per la parte (a).

> [!CAUTION]
> - Il tema 2026 è costruito sulla **non-negatività assente** in (9.2): i vincoli $x_1, x_2 \ge 0$ NON ci sono — disegnarli è l'errore più comune (darebbe vertici inventati come $(0,0)$, $(4,0)$…).
> - In (9.1) il vincolo di uguaglianza rende il segno di $x_3$ "libero" di fatto: occhio al vincolo duale di **uguaglianza** sulla colonna 3.

