# Introduzione alla Ricerca Operativa

## Il metodo delle 5 fasi

<details>
<summary><h3> Flowchart </h3></summary>

```mermaid
graph TD
    A[1. Identificazione del Problema] --> B(2. Raccolta Dati)
    B --> C{3. Modello Matematico}
    
    subgraph D[Risoluzione]
        C --> E[Definizione: variabili, vincoli, funzione obiettivo]
        E --> F[4. Soluzione - Algoritmi: Simplesso, Ford-Fulkerson, metodi su grafi]
    end
    
    F --> G{5. Verifica e Analisi}
    
    G -- Soluzione ottima e ammissibile? --> H(Attuazione / Implementazione)
    
    G -- Soluzione non accettabile? --> I[Ridefinizione di vincoli o obiettivo]
    I --> C
    
    G -- Modello non rappresentativo? --> J[Riesame del problema]
    J --> A

```
</details>


>### Attributi di una buona decisione
>- **efficace**: raggiunge lo scopo;
>- **efficiente**: raggiunge lo scopo consumando poche risorse;
>- **tempestiva**: coerente con l’orizzonte temporale del livello decisionale (strategico, tattico, operativo);
>- **robusta**: rimane buona (per lo meno ammissibile) anche in seguito a piccole variazioni nel valore dei dati;
>- **giustificabile**: può essere dimostrata razionale ad altri.
>

## Modello Matematico
$$
\begin{matrix}
\text{Funzione Obiettivo} & \min c^Tx
\\\
\text{Vincoli} & Ax \leq b
\\\
\end{matrix}
\quad \quad
\begin{matrix}
\text{Parametri} & b \in \mathbb{R}^m\\
& A \in \mathbb{R}^{m \times n}\\
& c \in \mathbb{R}^n
\\\
\\\
\text{Variabili} & x \in \mathbb{R}^n
\end{matrix}
$$

> [!NOTE]
>## Metodo Grafico - Ottimizzazione
>
>1. Cerco tutti i punti del piano ammissibili (Che soddisfano tutte le diseguazioni)
>    - Prendo un vincoli, e li pongo la diseguazioni in una uguaglianza
>    - Prendo 2 punti e traccio la retta
>    - Capire se ci interessa il sopra o quale lato del semipiano ci interessa
>        - Per esempio basta prendere un punto qualsiasi non della retta e capire se soddisfa la diseguazione
>        - Alternativa usare il gradiente è se $\geq$ cancelliamo la direzione opposta al gradiente o viceversa.
>2. Ripeto per tutti vincoli
>    - Fino a ottenere il poliedro delle soluzioni ammissibili
>3. Trovare l'ottimo in uno dei spigoli/angoli **(Vertice)**
>4. Il punto è ottenibile tramite intersezione fra 2 rette
>    - Metto a sistema le 2 rette (Con uguaglianza)
>    - Semplice sistema a 2 equazioni e 2 incognite (Risolvibile facilmente mettendolo in colonna)

> [!CAUTION]
>Se il poliedro è illimitato, bisogna fare attenzione se rispondere che il problema è inrisolubile poichè illimitato superiormente o inferiormente.
>
>Minimizzare è equivalente a Massimizzare con cambio di segno, e viceversa.
>
>>~~***Generalmente si va a destra per massimizzare e sinistra per minimizzare***~~

> [!TIP]
>Utilizzo del gradiente(Derivata parziale nelle 2 componenti) nel metodo grafico:
>- Dove trovare la soluzione ottima
>- Quale parte del piano c'è la soluzione
>
>$$
> \begin{align*}
> f = 2x_1 + x_2 = 4 \\
> \nabla f =
> \begin{bmatrix}
> \frac{\delta f(x_1,x_2)}{\delta x_1}\\
> \frac{\delta f(x_1,x_2)}{\delta x_2}
> \end{bmatrix} \\
> \nabla f =
> \begin{bmatrix}
> 2\\
> 1
> \end{bmatrix}
> \end{align*}
>$$
>

> [!IMPORTANT]
>### Retta isocosto
>E' una retta che si trova tramite il gradiente sulla funzione obbiettivo.
>- Tutti i punti della retta hanno lo stesso costo
>
>Le cordinate del punto x* lo trovo come mettendo a sistema le rette che si intersecano
>
>Per definizione la retta isocosto è perpendicolare($90\degree$) al gradiente.


## Notazioni

$$
x =
  \left\(\begin{matrix}
    x_1\\
    x_2\\
    \vdots\\
    x_n
  \end{matrix}
  \right\)
\text { è un vettore colonna a } n \text{ componenti}
$$

$$
x^T = \left\( x_1 \quad x_2 \quad \dots \quad x_n \right\) \text { è un vettore riga}
$$

$$
A =  
    \left\(\begin{matrix}
    x_{1 1} & \dots & x_{1  n} \\
    \vdots & \ddots & \vdots \\
    x_{m  1} & \dots & x_{m  n} 
    \end{matrix}
    \right\)
\text { è una matrice} (m\times n)
$$
