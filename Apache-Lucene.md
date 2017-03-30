Apache Lucene è un insieme di API per la ricerca full-text. Quest'ultima si pone l'obiettivo di rendere possibile all'utente di cercare quanto desiderato fornendo una chiave di ricerca, anche molto generica.  
Le funzionalità di Lucene possono essere sintetizzati come due macro-funzioni:
- **Indicizzazione**: creazione dell'indice di Lucene, interrogabile  
- **Ricerca**: interpretazione della richiesta dell'utente, ricerca tramite indice e risultati.

## Indicizzazione
L'indice creato dalle API di Lucene è composto da un insieme di **`Document`**, i quali a loro volta sono una composizione di **`Field`** in coppie _<nome,valore>_. Questa tecnica di immagazzinamento presenta un'analogia: possiamo assimilare un documento ad un record di una base di dati.
Di seguito si elencano le funzioni delle principali classi utilizzate per l'indicizzazione.

| Classi             | Funzionalità                                                                         |
| :----------------: |--------------------------------------------------------------------------------------|
| `IndexWriter`      | Crea l'indice, inserisce i documenti nell'indice e ottimizza quest'ultimo            |
| `Analyzer`         | Compie elaborazioni sul testo: elimina le parole ricorrenti e suddivide il testo in _**tokens**_|
| `Document`         | Rappresenta una singola unità d'informazione. È il modo logico in cui Lucene organizza le informazioni |
| `Field`            | Specifica una particolare informazione all'interno del documento                     |
| `Directory`        | Rappresentazione logica di un indice realizzato dalle API di Lucene                  |

## Ricerca
Per effettuare una ricerca su un indice di Lucene è necessario aprirlo tramite un **`IndexSearcher`**: questa classe acquisirà l'indice per poter, in seguito effettuare ricerche mediante le opportune Query.
Le **`Query`** in Lucene vengono utilizzate per interrogare l'indice attraverso IndexSearcher e sono il risultato dell'estrazione svolta dalla classe QueryParser. Il **`QueryParser`** acquisisce la keyword di ricerca e ad analizzarla attraverso `Analyzer`, già descritta in precedenza: questa fase di analisi permette di ottenere una `Query` di ricerca che rispetta le regole predeterminate dall'API.
Ottenuta una Query, essa passa all'IndexSearcher che effettua la ricerca nell'indice e immaggazzina i risultati ( e i relativi score) all'interno di un oggetto **`Hits`**. Di seguito si riassumono le funzioni delle principali classi utilizzate per la ricerca.

| Classi             | Funzionalità                                                                            |
| :----------------: |-----------------------------------------------------------------------------------------|
| `IndexSearcher`    | Apre l'indice, effettua una query su di esso                                            |
| `Query`            | Rappresenta una query costituita in fase di elaborazione della keyword                  |
| `QueryParser`      | Interpreta la keyword fornita dall'utente e la trasforma in una query di Lucene         |
| `Hits`             | Contiene i risultati della ricerca effettuata sull'indice di Lucene, con relativo score |