In questa pagina si riportano i risultati ottenuti nell'ambito del training.
OpenNLP mette a disposizione dei command tool o delle API per effettuare il training dei modelli per le diverse operazioni di NLP. Nel repository è presente una cartella "models-trainer" contenente il codice sorgente del trainer in sviluppo.

### Strumenti e librerie utilizzate
* Java 1.8
* IntelliJ IDEA
* Maven 4
* [Corpus Paisà](http://www.corpusitaliano.it), fonte linguistica utilizzata per il training
* Librerie [OpenNLP](https://opennlp.apache.org/) Tools (versione 1.7.2), implementate nel progetto come [dipendenze maven](https://opennlp.apache.org/maven-dependency.html) nel file pom.xml.

### Preparazione al training
Il corpus Paisà è disponibile nel formato CONLL e avrà quindi la seguenti caratteristiche:

* i file contengono una o più frasi separate da una riga vuota;
* una frase si compone di uno o più token, ognuno dei quali inizia con una riga nuova;
* ogni token contiene i campi descritti nella tabella seguente;
* i singoli campi sono separati da una tabulazione;
* tutti i file contengono i campi descritti nella tabella seguente;
* i file sono in formato UTF-8 (Unicode).
 
| Numero Campo | Nome | Descrizione |
|----------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|  
| Campo 1 | ID | Numeratore dei token, riparte da 1 per ogni nuova frase |  
| Campo 2 | FORM | Forma flessa (di un lemma) o simbolo di interpunzione |  
| Campo 3 | LEMMA | Lemma |  
| Campo 4 | CPOSTAG | Indicazione generica della parte del discorso |  
| Campo 5 | POSTAG | Indicazione specifica della parte del discorso |  
| Campo 6 | FEATS | Caratteristiche morfosintattiche |  
| Campo 7 | HEAD | HEAD,Testa del token, rappresentata da un numero identificativo o da uno zero ('0'), se assente |  
| Campo 8 | DEPREL | Relazione di dipendenza che lega il token alla propria testa, indicata quale 'ROOT' quando il valore del campo HEAD è zero (cfr. tagset delle dipendenze per informazioni più precise) |  
| Campo 9 | non utilizzato |  |  
| Campo 10 | non utilizzato |  |  

I tool utilizzati per il training in OpenNLP presentano tuttavia una sintassi diversa a seconda del modello che si vuole realizzare.

## Part of Speech Trainer
Il traning di un POS Tagger in OpenNLP si ottiene attraverso inserimento di testo annotato secondo la sintassi `Parola_Tag` .
Nel codice sorgente è presente la classe `PosTrainer`. Essa si occupa attraverso di due importanti operazioni attraverso i suoi metodi:
* **`convertFile()`**: si occupa di creare un file di training `it-pos-paisa.train` coerente con la sintassi di training del PoS Trainer
* **`train`**: esegue il training vero e proprio, utilizza il file `it-pos-paisa.train` per creare il modello di POS Tagging OpenNLP `it-pos-paisa.bin`