### INI Edit Manager _(Progetto ingegneria del software)_

_Cos'è?_

Una applicazione desktop munita di interfaccia grafica che si pone come obbiettivo la gestione avanzata delle modifiche a file .INI, ancora molto usati da applicazioni come videogiochi per persistenza delle impostazioni di configurazione.

_Come funziona?_

Dato un file vergine (senza cambiamenti), il programma permetterebbe all'utilizzatore di applicarvi una successione di _edits_ (intesi come un insieme di chiavi aggiunte o modificate), visti come entità dotate di ordine e disattivabili tramite una semplice checkbox.
L'applicazione si occuperebbe del merging automatico della successione di _edits_ tenendo conto dell'ordine, modificabile dall'utente utilizzando drag&drop sulla lista. 
Configurazioni differenti di ordine possono essere salvate sottoforma di _profili_, che l'utente può selezionare per ottenere risultati differenti velocemente.
Importante obbiettivo è quello di mostrare graficamente e intuitivamente i confitti tra _edits_, e conseguentemente offrire all'utente un metodo facile per risolverli. 
Il software dovrà inoltre offrire tutta una serie di altre funzionalià di comodità per la gestione di file di configurazione (non solo INI) tra cui degne di nota:
* Configurabilità per la gestione di tutte le possibili tipologie di file INI.
* Generazione e recupero di backup.
* Strumento di confronto sia specifico per INI che non (diff tool).
* Editor di testo adeguato per poter modificare _edits_ e risolvere conflitti.
* Possibilità di commento degli _edits_ e persistenza.

_Cosa porta di nuovo?_

Il programma mira a portare una visione orizzontale delle modifiche ai file, invece di una visione temporale di una sequenza di cambiamenti. Confrontata con un sistema di versioning come git, l'applicazione permette molto più facilmente di annullare cambiamenti non recenti ma soprattutto permette di modificare l'ordine di applicazione (e quindi soluzione di conflitti), sia modificando il profilo corrente, sia alternando tra profili creati.

_User base:_

L'idea del programma nasce da una esigenza presente nelle comunità di modifica di videogiochi (modding), attiva e presente su molte piattaforme web (comunità che conta più di 10 milioni di utenti). Questo, oltre a garantire un effettivo utilizzo del prodotto finale, permetterebbe anche il testing di beta software direttamente da parte di end user interessati, e raccolta di feedback durante lo sviluppo.