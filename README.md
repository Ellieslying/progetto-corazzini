# Il lessico della malinconia nella poesia di Sergio Corazzini

Progetto di informatica umanistica – Python

## 1. Obiettivo e domanda di ricerca

Il progetto analizza le frequenze lessicali delle poesie di Sergio Corazzini, con particolare attenzione al lessico della malinconia e della fragilità individuale.

**Domanda di ricerca:** quali parole caratterizzano la poesia di Corazzini e in che modo riflettono la sensibilità crepuscolare?

## 2. Fonte dei dati

- Autore: Sergio Corazzini.
- Raccolta: *Tutte le poesie*.
- Fonte: Biblioteca Italiana, repository `linhd-postdata/biblioteca_italiana`.
- Formato: JSON.
- [Documento utilizzato](https://raw.githubusercontent.com/linhd-postdata/biblioteca_italiana/master/json/sergio_corazzini.json).

Il programma acquisisce automaticamente il documento tramite una richiesta HTTP. Il JSON contiene una lista di poesie, organizzate in strofe e versi. Non è necessario scaricare manualmente i testi.

## 3. Struttura prevista del progetto

```text
progetto-corazzini/
├── README.md
├── index.html
├── analisi_corazzini.py
├── requirements.txt
├── frequenze_corazzini.csv
└── grafico_corazzini.png
```

Il file CSV e il grafico PNG vengono generati dal programma. La pagina HTML presenta il progetto e i suoi risultati.

## 4. Librerie utilizzate

| Libreria | Funzione |
| --- | --- |
| requests | Acquisizione del documento JSON dal Web |
| re | Normalizzazione e tokenizzazione |
| collections.Counter | Conteggio delle occorrenze |
| csv | Esportazione delle frequenze |
| matplotlib.pyplot | Creazione del grafico |

Le librerie `re`, `collections` e `csv` sono incluse in Python. Le dipendenze esterne sono `requests` e `matplotlib`.

## 5. Installazione ed esecuzione

Il codice è stato sviluppato in Google Colab. Una volta esportato lo script definitivo, sarà possibile eseguirlo anche localmente con Python 3.

```bash
python -m pip install requests matplotlib
python analisi_corazzini.py
```

Su Mac, se necessario, utilizzare `python3` al posto di `python`.

## 6. Metodologia

1. Acquisizione del documento tramite `requests.get()` e conversione in una struttura Python con `risposta.json()`.
2. Estrazione dei versi attraverso tre cicli `for`, che attraversano poesie, strofe e versi.
3. Unione dei versi in una stringa e conversione in minuscolo.
4. Uniformazione degli apostrofi e rimozione di alcuni articoli e preposizioni elise, per contare insieme forme come `anima` e `l'anima`.
5. Tokenizzazione tramite espressione regolare.
6. Esclusione delle stopword attraverso una lista di forme selezionate manualmente.
7. Conteggio delle frequenze tramite `Counter` e selezione delle prime 15 forme con `most_common(15)`.
8. Esportazione delle frequenze in CSV e creazione di un grafico a barre orizzontali.
9. Conteggio delle occorrenze di un insieme di parole associate alla malinconia e calcolo della percentuale sul totale dei token prima del filtro delle stopword.

## 7. Risultati

Il corpus contiene 14.542 token secondo il conteggio iniziale. La percentuale finale del lessico malinconico è quella riportata dall'ultima esecuzione su Colab.

### Le 15 parole più frequenti

| Parola | Occorrenze |
| --- | ---: |
| cuore | 75 |
| anima | 60 |
| dolce | 60 |
| oh | 50 |
| triste | 44 |
| forse | 42 |
| sole | 39 |
| morte | 39 |
| mai | 33 |
| cielo | 33 |
| piccola | 32 |
| stelle | 32 |
| occhi | 30 |
| ora | 30 |
| ogni | 29 |

### Lessico della malinconia

| Parola | Occorrenze |
| --- | ---: |
| triste | 44 |
| morte | 39 |
| pianto | 25 |
| morire | 19 |
| dolore | 14 |
| tristezza | 14 |
| malinconia | 11 |
| nostalgia | 11 |
| silenzio | 10 |
| malinconico | 3 |
| paura | 3 |
| angoscia | 2 |
| lacrime | 0 |
| sofferenza | 0 |
| solitudine | 0 |

**Totale: 195 occorrenze, pari all'1,34% del corpus secondo l'output di Colab.**

## 8. Interpretazione e conclusioni

Le parole più frequenti evidenziano diverse dimensioni del linguaggio poetico di Corazzini. Termini come *cuore* e *anima* rimandano all'interiorità, mentre *triste*, *morte* e *pianto* suggeriscono la presenza di immagini legate alla fragilità e alla sofferenza. Parole come *sole*, *cielo* e *stelle* evidenziano invece la ricorrenza di elementi naturali.

I risultati appaiono coerenti con la sensibilità crepuscolare dell'autore. Tuttavia, l'analisi delle frequenze costituisce uno strumento di supporto alla lettura critica e non può sostituire l'interpretazione letteraria.

## 9. Limiti della ricerca

- La selezione delle stopword e del lessico malinconico è una scelta interpretativa.
- Il programma conta forme grafiche, non lemmi: singolari, plurali e altre varianti possono essere conteggiati separatamente.
- La normalizzazione degli apostrofi è parziale e modifica la definizione operativa di token.
- La presenza di una parola non dimostra automaticamente la presenza di un'emozione; il conteggio non considera metafore, negazioni e contesti.
- L'assenza di una forma esatta non dimostra l'assenza del relativo tema.
- Senza confrontare Corazzini con altri autori non è possibile stabilire se l'incidenza dell'1,34% sia particolarmente elevata.
- La fonte remota punta a un ramo modificabile del repository. Per migliorare la riproducibilità si possono registrare la revisione della fonte e le versioni delle librerie.

## 10. Presentazione del progetto

La pagina `index.html` può essere aperta direttamente nel browser oppure pubblicata attraverso GitHub Pages. GitHub Pages presenta i contenuti statici del progetto, ma non esegue il codice Python.
