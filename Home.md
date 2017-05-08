Benvenuto nella Wiki di master-thesis!

Questo repository è punto di riferimento della ricerca condotta da [Yeerida Italia S.r.l.](https://www.yeerida.com/it/home) in collaborazione con [Nexa Center for Internet & Society](https://nexa.polito.it/) del Politecnico di Torino.

La ricerca prevede l'utilizzo di strumenti per la manipolazione avanzata di testi, riconoscimento entità e linked data in ambito letterario.

## Obiettivi
Di seguito vengono elencati gli obiettivi del progetto di ricerca, in ordine di complessità.
* - [X] **Operazioni basilari di NLP**, quali:  
    * **Tokenizzazione di un singolo testo**, ovvero la suddivisione delle informazioni testuali in porzioni più piccole (_tokens_). L'operazione deve tener conto dell'aspetto sintattico dell'informazione, che varia in base alla lingua. E'inoltre necessario prendere dimestichezza con tecniche di estrazione del contenuto testuale da diversi formati.  
        > **ESEMPIO:**  
![](https://raw.githubusercontent.com/GiuseppeC95/master-thesis/master/wiki/Esempio%20Tokenizzazione%20whitespace.png)  
    ![](https://raw.githubusercontent.com/GiuseppeC95/master-thesis/master/wiki/Esempio%20OpenNLP%20EnglishTokenizer.png)  
    * **Part-of-Speech Tagging**: analisi grammaticale eseguita taggando ogni token secondo dei tagset.
    * **[Stemming](https://it.wikipedia.org/wiki/Stemming)**
    * **Rilevazione delle frasi**
* - [ ] **Creazione motore di ricerca testuale semplice**, in cui si cerca la corrispondenza biunivoca tra parola/frase cercata e testo da analizzare.  
* - [ ] **Riconoscimento entità**, ovvero l'analisi del contenuto letterario sotto diversi aspetti (sintattico, morfologico, lessicale).  
* - [ ] **Creazione motore di ricerca per entità**, il cui funzionamento si basi su meccanismi di machine learning o un dizionario (ad esempio Wikipedia).  
    >**ESEMPIO:** Cercando la parola _"angelo"_, il motore di ricerca può trovare i passaggi del testo in cui in compare la parola, oppure dei passaggi che riportano una descrizione o un'allusione al significato della parola _"angelo"_.
-  - [ ] **Creazione relazioni fra entità e Linked Data**, potenziando il riconoscimento delle entità e permettendo la relazione di entità fra testi diversi.   
      >**ESEMPIO:** Capacità di individuare [citazionismi](http://www.treccani.it/vocabolario/citazionismo/) oltre che vere e proprie citazioni letterarie.

## Next TODOs
15/05/2017
* Individuazione di ulteriori Corpora (e individuare i riferimenti) (GC).
* Definire la mail di contatto (GC, GF, FB).
* Mail per un incontro il 22 maggio (GC).
* Test del convertitore di OpenNLP per la conversione di Corpora (GC).
* Training del modello di OpenNLP e test su disco (GC). Se questo non va, vedere cosa può fare Nexa (GF).
* Test con un articolo a casa (GC).

## Tools
Il progetto è sviluppato attraverso le conoscenze del libro di testo [Taming Text](https://www.manning.com/books/taming-text).
GitHub invece è lo strumento principale per riportare i risultati di ricerca e discutere il codice sorgente sviluppato durante il tirocinio.