## INI Edit Manager _(Progetto ingegneria del software)_

_Cos'è?_
Una applicazione desktop munita di interfaccia grafica che si pone come obbiettivo la avanzata gestione delle modifiche a file .INI, ancora molto usati da applicazioni come videogiochi per persistenza delle impostazioni di configurazione.

_Come funziona?_
Dato un file vergine (senza cambiamenti), il programma permetterebbe all'utilizzatore di applicarvi una successione di _edits_(intesi come un insieme di chiavi aggiunte o modificate), visti come entità dotate di ordine e disattivabili tramite una semplice checkbox.
L'applicazione si occuperebbe del merging automatico della successione di _edits_ tenendo conto dell'ordine, modificabile dall'utente utilizzando drag&drop sulla lista. 
Secondo obbiettivo è quello di mostrare graficamente e intuitivamente i confitti tra _edits_, e conseguentemente offrire all'utente un metodo per risolverli. 
Il software dovrà inoltre offrire tutta una serie di altre funzionalià di comodità per la gestione di file di configurazione (non solo INI) tra cui degne di nota:
* Configurabilità per la gestione di tutte le possibili tipologie di file INI.
* Generazione e recupero di backup.
* Strumento di confronto sia specifico per INI che non (diff).
* Possibilità di commento degli _edits_ e persistenza.

Si sarebbe pensato di utilizzare un linguaggio a programmazione ad oggetti come C# o JavaScript (o meglio TypeScrip), ma una più approfondita analisi sarebbe necessaria per decidere tra essi.
Per la persistenza su userebbero sia file di testo per gli _edits_ e backup, che un database per i dati 
