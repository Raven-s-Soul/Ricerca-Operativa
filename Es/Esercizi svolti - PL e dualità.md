# Esercizi svolti — PL e dualità

> [!NOTE]
> Scopo di questo file
>
> I due tipi di esercizio d'esame non ancora coperti negli `Es/` (formulazione e algoritmi su grafi hanno già i loro file): **risolvere un PL in piccolo** (Fourier-Motzkin e metodo grafico) e **costruire il duale verificando l'ottimalità**. Tutti i valori numerici di questi esempi sono stati verificati con calcolo esatto in frazioni. Richiamo teorico: [Soluzione di problemi di PL](../Esonero%20I/Soluzione%20di%20problemi%20di%20Programmazione%20Lineare.md) e [Teoria della dualità](../Esonero%20I/Teoria%20della%20dualit%C3%A0.md).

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
