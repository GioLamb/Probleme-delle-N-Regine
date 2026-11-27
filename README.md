# N-Queens Solver (Python)

Implementazione iterativa in Python per risolvere il classico **problema delle N-Regine** (*N-Queens problem*), utilizzando un algoritmo di **backtracking** basato su stack (lista) senza ricorsione.

## Descrizione del problema

L'obiettivo è posizionare $N$ regine su una scacchiera di dimensioni $N \times N$ in modo tale che nessuna regina possa attaccare un'altra. Di conseguenza, non possono esserci due regine sulla stessa riga, sulla stessa colonna o sulla stessa diagonale.

## Come funziona il codice

Il programma gestisce lo stato attraverso una matrice bidimensionale (`SCACCHIERA`) e una lista di tuple (`regine`) che tiene traccia delle coordinate `(riga, colonna)` delle regine attualmente posizionate:

1. **Inizializzazione (`inizio`)**: Richiede all'utente la dimensione $N$ della scacchiera e valida che sia un intero positivo.
2. **Controllo delle collisioni (`verifica_coordinate` e `calcolo_diagonali`)**: Prima di posizionare una regina nella riga corrente, verifica che la colonna e le diagonali discendenti delle regine già presenti non intersechino la nuova posizione.
3. **Ricerca e Backtracking (`soluzione`)**:
   - Posiziona la prima regina in `(0, 0)` (esiste quasi sempre una soluzione con una regina nell'angolo, nello specifico per $N=1$ e per ogni $N \ge 4$).
   - Gestisce direttamente i casi base: $N=1$ (soluzione immediata) e $N=2, 3$ (nessuna soluzione esistente).
   - Procede riga per riga: se non trova una colonna valida nella riga corrente, esegue il *backtracking* rimuovendo l'ultima regina inserita e spostandola nella colonna successiva disponibile.

## Requisiti

* Python 3.x (non sono richieste librerie esterne)

## Utilizzo

1. Clona il repository o scarica il file sorgente:
   ```bash
   git clone [https://github.com/tuo-username/nome-repository.git](https://github.com/tuo-username/nome-repository.git)
   cd nome-repository
   ```

2. Esegui lo script da terminale (sostituisci `n_queens.py` con il nome effettivo del tuo file):
   ```bash
   python n_queens.py
   ```

3. Inserisci la dimensione desiderata della scacchiera quando richiesto:
   ```text
   Inserisci una dimensione della scacchiera. Es. '8' per una scacchiera 8x8
   4

   Ecco la scacchiera di partenza
   [0, 0, 0, 0]
   [0, 0, 0, 0]
   [0, 0, 0, 0]
   [0, 0, 0, 0]

   Ecco la scacchiera finale
   [0, 1, 0, 0]
   [0, 0, 0, 1]
   [1, 0, 0, 0]
   [0, 0, 1, 0]
   ```
   *(Nota: l'esempio sopra mostra una configurazione valida generale per $N=4$; lo script restituirà la prima soluzione trovata partendo dalla cella `(0, 0)`).*

## Struttura delle funzioni

| Funzione | Descrizione |
| :--- | :--- |
| `inizio()` | Acquisisce l'input $N$ e inizializza la matrice `SCACCHIERA` con tutti `0`. |
| `stampa_scacchiera()` | Stampa riga per riga lo stato attuale della scacchiera. |
| `calcolo_diagonali(regine)` | Calcola le coordinate delle diagonali occupate dalle regine già posizionate. |
| `verifica_coordinate(x, y, regine)` | Controlla se la cella `(x, y)` è sicura rispetto a colonne e diagonali occupate. |
| `soluzione()` | Esegue il ciclo principale di posizionamento e backtracking fino al completamento. |
| `main()` | Coordina il flusso di esecuzione del programma. |

## Licenza

Distribuito sotto licenza MIT. Vedi il file `LICENSE` per maggiori informazioni.
