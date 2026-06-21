# progetto_smart_farming
Progettazione concettuale, logica (SQL) e analitica (OLAP/Tableau) di un sistema IoT per lo Smart Farming con query SQL e MongoDB. Sviluppato presso l'Università degli Studi di Salerno per il corso di Basi di Dati di Statistica per i Big Data.

## Descrizione del progetto

Il progetto **Smart Farming** ha l'obiettivo di modellare e implementare un database per la gestione di un sistema agricolo intelligente. Il dominio scelto riguarda una realtà agricola moderna in cui produttori, colture, bestiame, sensori, risorse, scorte, prodotti, clienti e vendite vengono gestiti in modo integrato.

Il sistema rappresenta sia la parte operativa dell'attività agricola, come la gestione di colture, bestiame, risorse, inventario e scorte, sia la parte analitica, attraverso interrogazioni SQL, una componente MongoDB, uno star schema per il data warehousing, analisi OLAP, dashboard e visualizzazioni realizzate con Excel e Tableau.

---

## Struttura della Repository

La cartella del progetto contiene la relazione finale in PDF, lo script SQL principale e tutti gli artefatti utilizzati per la progettazione, l'implementazione e l'analisi del database.

```text
progetto_smart_farming/
│
├── progetto.pdf
├── progetto.sql
│
└── artefatti/
    ├── diagramma_eer/
    │   ├── diagramma_eer.drawio
    │   └── diagramma_eer.jpg
    │
    ├── composite_usage_map/
    │   ├── composite_usage_map.drawio
    │   └── composite_usage_map.jpg
    │
    ├── progettazione_database/
    │   ├── codice_progettazione.sql
    │   └── codici_popolamento/
    │
    ├── query_sql/
    │   ├── query_beccaro.sql
    │   ├── query_merola.sql
    │   └── query_scianni.sql
    │
    ├── trigger/
    │   └── trigger.sql
    │
    ├── mongodb/
    │   ├── collection_popolamento_(vendita).csv
    │   └── collection_popolamento_(vendita).json
    │
    ├── star_schema/
    │   ├── star_schema_vendite.drawio
    │   └── star_schema_vendite.jpg
    │
    ├── analitiche_data_warehousing/
    │   ├── query_data_warehousing.sql
    │   ├── fact_table.csv
    │   ├── olap.xlsx
    │   ├── pivot_table_excel.png
    │   ├── grafici_excel.png
    │   └── dashboard_analitiche.jpeg
    │
    ├── caso_studio/
    │   ├── caso_studio.twb
    │   └── dashboard_caso_studio.png
    │
    └── programmi_python/
        ├── menu_produttore.py
        └── menu_cliente.py
```

---

## File principali

- `progetto.pdf`: relazione finale del progetto.
- `progetto.sql`: script unico che crea lo schema `smart_farming`, crea le tabelle e inserisce i dati di popolamento.
- `artefatti/progettazione_database/codice_progettazione.sql`: script contenente solo la progettazione fisica del database, quindi la creazione dello schema e delle tabelle.
- `artefatti/progettazione_database/codici_popolamento/`: script separati per il popolamento delle singole tabelle.
- `artefatti/query_sql/`: query SQL realizzate dai componenti del gruppo.
- `artefatti/mongodb/`: file CSV e JSON utilizzati per popolare la collezione MongoDB dedicata alle vendite.
- `artefatti/programmi_python/`: programmi Python con menu interattivo per interrogare il database.
- `artefatti/trigger/trigger.sql`: trigger per l'aggiornamento automatico delle scorte dopo l'inserimento di una vendita.
- `artefatti/star_schema/`: star schema delle vendite in formato modificabile `.drawio` e immagine `.jpg`.
- `artefatti/analitiche_data_warehousing/`: query analitiche, fact table, file OLAP, pivot table, grafici e dashboard.
- `artefatti/caso_studio/`: dashboard del caso studio e file Tableau `.twb`.

---

## Importazione del database MySQL

### Metodo consigliato: script unico

Il modo più semplice per ricostruire il database è eseguire il file:

```text
progetto.sql
```

Questo file crea lo schema `smart_farming`, crea le tabelle principali e inserisce i dati di popolamento.

Procedura consigliata in MySQL Workbench:

1. Aprire MySQL Workbench.
2. Aprire il file `progetto.sql`.
3. Eseguire tutto lo script.
4. Verificare che lo schema `smart_farming` sia stato creato correttamente.
5. Eseguire, se si desidera abilitare l'aggiornamento automatico delle scorte, il trigger presente nella cartella `artefatti/trigger/`.

Il trigger è mantenuto in un file separato:

```text
artefatti/trigger/trigger.sql
```

### Metodo alternativo: script separati

In alternativa, è possibile eseguire prima lo script di creazione:

```text
artefatti/progettazione_database/codice_progettazione.sql
```

Successivamente, gli script di popolamento devono essere eseguiti rispettando l'ordine delle chiavi esterne. Un ordine consigliato è:

```text
1. produttore.sql
2. cliente.sql
3. risorsa.sql
4. prodotto.sql
5. attivita.sql
6. coltura.sql
7. bestiame.sql
8. sensore.sql
9. rilevazione_ambientale.sql
10. inventario_risorsa.sql
11. uso_risorsa.sql
12. agricolo.sql
13. derivato_animale.sql
14. composizione_ricetta.sql
15. scorta.sql
16. vendita.sql
17. trigger.sql
```

---

## Query SQL

Le query SQL sono contenute nella cartella:

```text
artefatti/query_sql/
```

I file presenti sono:

```text
query_beccaro.sql
query_merola.sql
query_scianni.sql
```

Le interrogazioni coprono diversi aspetti del progetto, tra cui:

- stato di salute del bestiame;
- prodotti preferiti dai clienti;
- fatturato dei produttori;
- consumo delle risorse;
- controllo delle scorte;
- analisi delle rilevazioni ambientali;
- prodotti mai venduti;
- ricette e ingredienti più utilizzati.

---

## MongoDB

La parte MongoDB del progetto è basata sui dati relativi alle vendite. I file per il popolamento della collezione si trovano in:

```text
artefatti/mongodb/
```

I dati di popolamento sono forniti in formato CSV e JSON:

```text
collection_popolamento_(vendita).csv
collection_popolamento_(vendita).json
```
Il codice di input e l'output di tutte le query MongoDB sono inclusi come immagini nel file `progetto.pdf`.

---

## Programmi Python

Nella cartella:

```text
artefatti/programmi_python/
```

sono presenti due programmi Python:

```text
menu_produttore.py
menu_cliente.py
```

I programmi consentono di interrogare il database tramite un menu testuale. Prima dell'esecuzione è necessario verificare i parametri di connessione al database, in particolare la password dell'utente MySQL, presente nella funzione di connessione.

Per installare la libreria Python necessaria per i menu interattivi:

```bash
pip install mysql-connector-python
```

---

## Data Warehousing, OLAP e dashboard

La parte analitica del progetto si trova principalmente nelle cartelle:

```text
artefatti/star_schema/
artefatti/analitiche_data_warehousing/
artefatti/caso_studio/
```

Lo **star schema** è stato costruito intorno alle vendite, considerate come fatto principale del sistema. La cartella `star_schema` contiene sia il diagramma modificabile in formato `.drawio`, sia l'immagine esportata in `.jpg`.

La cartella `analitiche_data_warehousing` contiene gli artefatti utilizzati per la parte OLAP e per le analisi sulle vendite:

- `query_data_warehousing.sql`: query analitiche eseguite sul database relazionale;
- `fact_table.csv`: tabella dei fatti esportata per le analisi;
- `olap.xlsx`: file Excel contenente l'analisi OLAP;
- `pivot_table_excel.png`: immagine della tabella pivot realizzata in Excel;
- `grafici_excel.png`: immagine dei grafici realizzati a partire dai dati;
- `dashboard_analitiche.jpeg`: dashboard analitica esportata come immagine.

Le analisi consentono di osservare l'andamento delle vendite, il fatturato, il comportamento dei clienti e altri indicatori utili per valutare le performance commerciali del sistema Smart Farming.

La cartella `caso_studio` contiene inoltre:

- `caso_studio.twb`: file Tableau del caso studio;
- `dashboard_caso_studio.png`: immagine esportata della dashboard Tableau.

Il file `.twb` può essere aperto con Tableau o Tableau Public; l'immagine `.png` permette invece di visualizzare rapidamente il risultato finale anche senza aprire il software.

---

## Composite Usage Map e ottimizzazione

La Composite Usage Map si trova in:

```text
artefatti/composite_usage_map/
```

La cartella contiene:

```text
composite_usage_map.drawio
composite_usage_map.jpg
```

La mappa è stata utilizzata per stimare i volumi delle principali tabelle e le frequenze di accesso generate dalle operazioni del sistema.

Una scelta progettuale discussa nel progetto riguarda la gerarchia `prodotto`, specializzata in `agricolo` e `derivato_animale`. La soluzione adottata mantiene le tabelle separate per preservare normalizzazione, integrità referenziale e pulizia del modello; è stata comunque analizzata anche una possibile alternativa di denormalizzazione.

---

## Trigger

Il file:

```text
artefatti/trigger/trigger.sql
```

contiene il trigger `aggiorna_scorta`, che viene eseguito dopo l'inserimento di una nuova vendita. Il trigger sottrae automaticamente dalla tabella `scorta` la quantità venduta e aggiorna la data di aggiornamento della scorta.

---

## Note finali

Il progetto combina progettazione concettuale, progettazione logica, implementazione SQL, popolamento del database, interrogazioni, uso di MongoDB, data warehousing, analisi OLAP, dashboard, Tableau e semplici programmi Python. L'obiettivo complessivo è mostrare come un sistema di Smart Farming possa essere rappresentato attraverso un database relazionale, integrato con strumenti analitici e con una componente in MongoDB.
