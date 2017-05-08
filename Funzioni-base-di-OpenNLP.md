OpenNLP mette a disposizione dei command tool o delle API per effettuare le principali operazioni di OpenNLP:
* Tokenizzazione
* Part-of-Speech Tagging o PoS Tagging (equivalente dell'analisi grammaticale in italiano)
* Stemming
* Rilevatore di frasi
* Rilevazione Entità (Named Entity Recognition o NER), che verrà implementata in seguito.
Queste operazioni necessitano di modelli per le lingue specifiche di cui si vuole analizzare il testo. La cartella `basicsnlp-test` contiene il codice sorgente che permette di testare le funzionalità di OpenNLP, attraverso l'analisi di due variabili stringa `sentence` e `sentenceIt`, contenenti rispettivamente un testo d'esempio in inglese e uno in italiano.

### Strumenti e librerie utilizzate
* Java 1.8
* IntelliJ IDEA
* Maven 4
* Librerie [OpenNLP](https://opennlp.apache.org/) Tools (versione 1.7.2), implementate nel progetto come [dipendenze maven](https://opennlp.apache.org/maven-dependency.html) nel file pom.xml.
* [Modelli italiani di OpenNLP](https://github.com/GiuseppeC95/opennlp-italian-models), realizzati dall'utente GitHub aciapetti
* [Modelli inglesi di OpenNLP](http://opennlp.sourceforge.net/models-1.5/), in particolare il modello per la tokenizzazione "en-token.bin" http://opennlp.sourceforge.net/models-1.5/