# Analisi delle razze canine AKC

Analisi esplorativa e clustering delle razze canine riconosciute dall'**American Kennel Club (AKC)**, con tre casi studio che confrontano cani reali con lo standard della loro razza.

Il notebook unisce due fonti pubbliche: i punteggi caratteriali delle razze e i loro dati fisici (peso, altezza, gruppo AKC). Su questi dati studia la distribuzione delle razze, le raggruppa in archetipi con K-Means e mette a confronto alcuni cani reali con il profilo ufficiale della razza.

## Contenuto

| File | Descrizione |
|---|---|
| `AKC_razzecanine.ipynb` | Notebook con tutta l'analisi |
| `grafici/` | Grafici esportati dal notebook (PNG, 300 dpi), creata all'esecuzione |
| `akc_breeds.xlsx` | Dataset unito e pulito, creato all'esecuzione |

## Dati

| Dataset | Contenuto | Fonte |
|---|---|---|
| Breed traits | 16 tratti per razza (14 numerici su scala 1–5, più tipo e lunghezza del pelo) | [TidyTuesday 2022-02-01](https://github.com/rfordatascience/tidytuesday/tree/master/data/2022/2022-02-01) |
| AKC data | Peso e altezza minimi e massimi, gruppo AKC | [tmfilho/akcdata](https://github.com/tmfilho/akcdata) |

Il notebook scarica i dati direttamente da GitHub, quindi non serve scaricare nulla a mano.

**Pulizia applicata:**
- I due dataset scrivono i nomi delle razze in modo diverso, ad esempio `Retrievers (Labrador)` contro `Labrador Retriever`. Prima dell'unione i nomi vengono normalizzati: spazi speciali, accenti, plurali e ordine delle parole. Per i plurali irregolari c'è una tabella di alias (`Pulik` → `Puli`, `Komondorok` → `Komondor`, …). Tutte le 194 razze analizzate trovano il loro gruppo AKC; 192 hanno anche il peso.
- Un peso pari a 0 kg viene trattato come dato mancante (succede con il Cane Corso).
- *Plott Hounds* è esclusa dalle analisi perché ha tutti i tratti a 0, fuori dalla scala 1–5.

## Struttura del notebook

0. **Setup**: librerie, palette, nomi italiani dei tratti e funzioni di stile comuni a tutti i grafici. Sono definiti una sola volta e nessuna cella successiva li modifica.
1. **Caricamento e unione dei dati**: dati caratteriali e fisici uniti in un solo dataset.
2. **Esplorazione**: distribuzione del peso medio e numero di razze per gruppo AKC.
3. **Clustering K-Means** sui 14 tratti caratteriali standardizzati (z-score):
   - inerzia e punteggio silhouette calcolati da k = 2 a k = 8;
   - *k* viene scelto in automatico come il **massimo della silhouette tra k ≥ 3** (k = 2 separa solo le razze "sopra" e "sotto la media"). Il risultato è **k = 5**;
   - i nomi degli archetipi vengono assegnati in base al profilo (es. "Guardiani pacati" = il cluster con la salivazione più alta), non al numero del cluster, che dipende dall'algoritmo;
   - una heatmap mostra il profilo medio di ogni archetipo e un grafico per archetipo ne mostra i 3 tratti più alti e i 3 più bassi.
4. **Caso studio 1: Beagle reale vs standard AKC.** Un grafico a manubrio (dumbbell) confronta un Beagle di 8 anni con lo standard di razza su stimoli mentali, energia, abbaio e addestrabilità.
5. **Caso studio 2: Spacky e la mappa sociale.** UMAP proietta in 2D le razze secondo 5 tratti sociali, e Spacky viene collocato sulla mappa senza riaddestrare il modello. Le distanze sono calcolate nello spazio originale dei 5 tratti: il notebook elenca le razze con profilo identico a quello di Spacky e confronta il suo profilo con quello AKC del Miniature Pinscher.
6. **Caso studio 3: Simba vs Greyhound AKC.** Un grafico radar a 5 assi (altezza, peso, salivazione, perdita del pelo, lunghezza del pelo) confronta Simba, un meticcio di galgo, con il Greyhound. I valori del Greyhound sono letti dal dataset.

## Grafici prodotti

| File | Contenuto |
|---|---|
| `01_distribuzione_peso.png` | Distribuzione del peso medio |
| `02_razze_per_gruppo.png` | Razze per gruppo AKC |
| `03_gomito_silhouette.png` | Gomito e silhouette per k = 2…8 |
| `04_heatmap_archetipi.png` | Profilo medio dei 5 archetipi |
| `04a`–`04e_archetipo_*.png` | Tratti distintivi di ogni archetipo |
| `05_beagle_vs_standard.png` | Caso studio 1 |
| `06_umap_spacky.png` | Caso studio 2 |
| `07_radar_simba_greyhound.png` | Caso studio 3 |

## Risultati principali

- **Peso:** media **21,8 kg**, mediana **19,3 kg**. La distribuzione è asimmetrica a destra: molte razze piccole e medie, poche giganti.
- **Gruppi AKC:** Sporting (32), Hound, Working e Terrier (31 ciascuno), Herding (30), Non-Sporting (20), Toy (19).
- **Scelta di k:** la silhouette vale 0,144 per k = 2, scende a 0,083 per k = 4 e risale a **0,113 per k = 5**, il massimo tra k ≥ 3.
- **Archetipi (k = 5):**

  | # | Archetipo | Razze | Tratti distintivi | Esempi |
  |---|---|---|---|---|
  | 1 | Sportivi addestrabili | 50 (25,8%) | Molto bisognosi di stimoli, giocosi, energici, facili da addestrare | Labrador, Pastore tedesco, Border Collie |
  | 2 | Compagni socievoli | 48 (24,7%) | Ottimi con altri cani e bambini, adattabili, poco portati alla guardia | Golden Retriever, Bulldog francese, Beagle |
  | 3 | Piccoli vigili riservati | 37 (19,1%) | Piccola taglia, attenti e abbaiatori, diffidenti con bambini e altri cani, perdono poco pelo | Bassotto, Chihuahua, Shiba Inu |
  | 4 | Indipendenti | 33 (17,0%) | Meno affettuosi con la famiglia e meno adattabili, energia nella media | Akita, Pastore belga Malinois, Levriero afgano |
  | 5 | Guardiani pacati | 26 (13,4%) | Sbavano molto, protettivi, perdono pelo, poca energia, abbaiano poco | Rottweiler, Alano, Cane Corso |

- **Collegamenti con i casi studio:** il Beagle appartiene ai *Compagni socievoli*, il Greyhound agli *Indipendenti*.
- **Spacky:** il suo profilo sociale è lontano da quello AKC del Miniature Pinscher, che risulta la 138ª razza più vicina su 194. Nove razze hanno invece un profilo sociale identico al suo, tra cui Papillon, Samoiedo e Leonberger.
- **Simba:** rispetto al Greyhound ha altezza, peso e salivazione quasi uguali, ma perde più pelo e ha il pelo più lungo.

## Come eseguirlo

**Google Colab:** apri il notebook in Colab ed esegui tutte le celle (*Runtime → Esegui tutte*). La prima cella installa `umap-learn`, che Colab non ha di default.

**In locale** (Python 3.10 o successivo):

```bash
pip install pandas numpy matplotlib seaborn scikit-learn umap-learn openpyxl jupyter
jupyter notebook AKC_razzecanine.ipynb
```

Serve una connessione a Internet, perché i dataset vengono scaricati da GitHub all'avvio.

## Stile dei grafici

Tutti i grafici hanno sfondo bianco e dettagli nel colore `#1800ad`, più due sue tinte chiare per la seconda serie e per la griglia. I valori sotto la media (heatmap e grafici degli archetipi) sono in grigio neutro. Le funzioni `stile_assi()` e `salva()` applicano a ogni grafico gli stessi assi e la stessa esportazione nella cartella `grafici/`.

## Note e limiti

- **I cluster non sono gruppi naturali.** La silhouette è bassa per ogni k (sempre sotto 0,15): le razze variano in modo continuo più che dividersi in gruppi netti. Gli archetipi sono un modo utile per descrivere il campione, non categorie nette.
- I punteggi AKC (1–5) descrivono lo **standard di razza**, non il singolo cane. I casi studio servono proprio a mostrare quanto un cane reale possa discostarsene.
- I punteggi dei cani reali (Beagle, Spacky, Simba) sono valutazioni soggettive dei proprietari.
- Nel radar di Simba ogni asse è normalizzato 0–1 sull'**intervallo reale** della variabile: peso e altezza sul minimo e massimo delle razze del dataset, perdita di pelo e salivazione sulla scala AKC 1–5, lunghezza del pelo sui tre livelli Short / Medium / Long (0 / 0,5 / 1). Le distanze tra i due poligoni sono quindi proporzionali alle differenze reali.
- Molte razze hanno lo stesso profilo sociale: 83 profili distinti su 194 razze. Per questo, nel caso di Spacky, si riportano le razze con profilo identico invece di una classifica dei "più vicini", che sarebbe arbitraria tra razze a pari merito.
- La mappa UMAP serve solo a visualizzare: le posizioni e le distanze sul grafico non vanno lette come misure esatte.
- Per i Barboncini (*Poodles*), che l'AKC divide in tre taglie, vengono usati i dati fisici della taglia Standard.

## Crediti

- Dati caratteriali: [TidyTuesday](https://github.com/rfordatascience/tidytuesday), a partire da dati dell'[American Kennel Club](https://www.akc.org/).
- Dati fisici e gruppi: [tmfilho/akcdata](https://github.com/tmfilho/akcdata).
