Le librerie utilizzate sono frutto di due importanti branche dell'Informatica e dell'Intelligenza Artificiale: [Natural Language Processing (NLP)](https://en.wikipedia.org/wiki/Natural_language_processing) e [Information Retrieval (IR)](https://en.wikipedia.org/wiki/Information_retrieval).

## 
Le moderne librerie open-source e prodotti commerciarli permettono di analizzare il linguaggio su diversi livelli affinché il computer possa "comprendere" il testo come fa l'uomo. La comprensione di un testo è un compito arduo per un elaboratore. Anche dei task basilari possono essere difficili data la mole di testo e la varietà dei contesti. Questo aspetto è amplificato in ambito letterario rispetto al linguaggio comune: risulta essenziale per il progetto tener conto delle correnti letterarie e dello stile degli autori delle opere, affinché si possa analizzare il testo.

Taming Text riporta un'interessante tabella che espone i diversi livelli di elaborazione del testo e le relative sfide. I livelli sono riportati in ordine crescente di difficoltà.

| Livello   |      Sfide      |
|----------|-------------|
| Caratteri | - Codifica dei caratteri. Es. ASCII, Shift-JIS, Big 5, Latin-1, UTF-8, UTF-16 <br>- Caratteri minuscoli/maiuscoli, punteggiatura, accenti, e numeri necessitano trattamenti differenti per applicazioni differenti.|
| Parole e [morfemi](https://it.wikipedia.org/wiki/Morfema) | - Divisione delle parole (**tokenizzazione**): suddivisione del testo in parole. La complessità dell'operazione dipende dalla lingua (es. Cinese o Giapponese).<br> - Assegnazione delle [Parti del discorso](https://it.wikipedia.org/wiki/Parti_del_discorso) (Part of Speech o PoS)<br> - [Stemming](https://it.wikipedia.org/wiki/Stemming): processo di riduzione di una parola alla sua radice<br> - Anche abbreviazioni, acronimi e spellings giocano un ruolo importante nella comprensione delle parole (Possono rappresentare delle entità)|
| col 3 is | right-aligned |