# 🎓 Guida all'Esame — Data Analyst (Knowledge Pillars / Click Academy)

> Documento di preparazione generato il **7 giugno 2026** a partire dalla chat WhatsApp del corso
> (messaggi, PDF di lezione, notebook, formulario) e dalla documentazione ufficiale **Knowledge Pillars**.
>
> ⚠️ **Nota sul nome:** l'ente certificatore si chiama **Knowledge Pillars**, non "Notion Pillars".
> (Confermato dal docente in chat il 28/03/2026: *«L'ente certificatore sarà Knowledge Pillars»*.)

---

## 📌 TL;DR — Le cose da sapere subito

| | |
|---|---|
| **Cosa** | Test di certificazione per l'**attestato di competenza** (Data Analyst in Python) |
| **Ente certificatore** | **Knowledge Pillars** |
| **Erogato da** | Click Academy — docente **Alessio Mangiagi**, che supervisiona il test |
| **Piattaforma** | **Microsoft Teams** (stesso ambiente delle lezioni) |
| **Parte 1 — Risposta multipla** | **Martedì 9 giugno 2026**, ore **18:00–20:00** |
| **Parte 2 — Documento di analisi** | Consegna **Giovedì 11 giugno 2026** |
| **Su cosa vertono le domande** | Sulle **slide/lezioni svolte** (i PDF del corso) |
| **Difficoltà** | *«In linea generale somigliano molto»* al quiz di preparazione → ripassa **`quiz_studente_v2.ipynb`** |
| **Aiuto consentito** | Il docente ha condiviso un **formulario** (vedi §6) — *«potrebbe tornare utile»* |
| **Iscrizione** | Non serve registrarsi di nuovo: *«basta che ci siate»* |

> **Citazione integrale dal messaggio del docente (04/06/2026):**
> *«Vi comunico che in data 09/06 si terrà la prima parte del test di certificazione per ottenere
> l'attestato di competenza […] con i medesimi orari delle lezioni e sarà supervisionato da me.
> Il test si compone di 2 parti: una a risposta multipla e la seconda sarà l'elaborazione di un
> documento di analisi, da presentare in data 11/06. Al termine […] sarà certificata la vostra
> competenza al superamento.»*

---

## 📑 Indice

1. [Struttura dell'esame](#1-struttura-dellesame)
2. [L'ente certificatore: Knowledge Pillars](#2-lente-certificatore-knowledge-pillars)
3. [Programma del corso = Argomenti d'esame](#3-programma-del-corso--argomenti-desame)
4. [Parte 1 — Risposta multipla: cosa ripassare](#4-parte-1--risposta-multipla-cosa-ripassare)
5. [Parte 2 — Documento di analisi: come strutturarlo](#5-parte-2--documento-di-analisi-come-strutturarlo)
6. [Formulario / Cheat sheet](#6-formulario--cheat-sheet)
7. [Domande di autoverifica (con risposte)](#7-domande-di-autoverifica-con-risposte)
8. [Piano di ripasso (2 giorni)](#8-piano-di-ripasso-2-giorni)
9. [Checklist tecnica pre-esame](#9-checklist-tecnica-pre-esame)
10. [Indice dei materiali del corso](#10-indice-dei-materiali-del-corso)
11. [Fonti](#11-fonti)

---

## 1. Struttura dell'esame

L'esame finale per l'attestato di competenza è composto da **due parti distinte**, su due giorni:

### 🟦 Parte 1 — Quiz a risposta multipla (martedì 9/06)
- Si svolge **live su Teams**, negli orari delle lezioni (**18:00–20:00**), **supervisionato dal docente**.
- Le domande **fanno riferimento alle slide** (i PDF di lezione del corso).
- Per stile e difficoltà **somiglia molto al quiz di preparazione** già svolto in classe
  → la migliore simulazione è il notebook **`quiz_studente_v2.ipynb`** (e `test_lezione1.ipynb`, `quiz` vari).
- Argomenti attesi: **Python base, NumPy, Pandas, Matplotlib, (cenni SQL/API/scraping), scikit-learn**.

### 🟩 Parte 2 — Documento di analisi (consegna giovedì 11/06)
- È un **elaborato pratico**: prendere un dataset, **pulirlo, analizzarlo, visualizzarlo** e
  **trarre conclusioni**, documentando il tutto (notebook + commenti / relazione).
- Il modello di riferimento sono i **capstone** svolti durante il corso
  (`capstone__Ferrari.ipynb`, `capstone_mclaren.ipynb`, `Financial_EDA.ipynb`, `BMW_Come_Se_La_Passa.docx`).
- Vedi §5 per una **struttura pronta da seguire**.

### ✅ Esito
Al termine i risultati vengono esaminati e, **al superamento**, viene certificata la competenza.

---

## 2. L'ente certificatore: Knowledge Pillars

**Knowledge Pillars (KP)** è un provider internazionale di **certificazioni IT vendor-neutral**,
100% web-based, con **proctoring da remoto** (esame sostenibile da casa). Le certificazioni KP
sono pensate per attestare competenze pratiche tramite **task reali in ambienti di coding live**.

### La certificazione di riferimento per questo corso
KP **non ha** una certificazione chiamata letteralmente "Data Analyst"; il percorso **Python** pertinente è:

| Certificazione | Livello | Per chi |
|---|---|---|
| **Python Coding Apprentice (PCA)** | Base | Sintassi, variabili, funzioni, cicli, basi OOP |
| **Python Coding Specialist (PCS)** | Intermedio | Strutture dati, OOP, debugging, scripting, **manipolazione dati** |

> 💡 Il corso copre tutto il programma **PCS** *e in più* la parte tipica da Data Analyst
> (NumPy, Pandas, Matplotlib, scikit-learn) che KP valuta nei percorsi **Artificial Intelligence**
> e **Digital Data Explorer**.

### Formato tipico dell'esame KP (Python Coding Specialist)
*(utile come riferimento: il test interno del corso ne ricalca la logica — multipla + pratica)*

| Caratteristica | Valore |
|---|---|
| Numero domande | **35** |
| Durata | **50 minuti** |
| Soglia di superamento | **75%** |
| Formato | *Live-in-the-App* (coding reale nell'ambiente) |
| Tipi di quesito | **Multiple choice**, **drag-and-drop**, **Parsons puzzle** (riordino righe di codice) |
| Esperienza consigliata | ~**150 ore** di pratica/lezioni |

**10 domini d'esame PCS:**
1. Concetti fondamentali di Python (sintassi, keyword, commenti)
2. Variabili e operatori (tipi di dato, casting)
3. Istruzioni condizionali (operatori logici, if/elif/else)
4. Cicli (for / while, break / continue)
5. Funzioni e generatori (parametri, return, lambda)
6. Strutture dati (liste, stringhe, tuple, set, dizionari)
7. Moduli e package (import, creazione, distribuzione)
8. Classi e OOP
9. Gestione delle eccezioni (try/except)
10. Operazioni di I/O (lettura/scrittura file, testo e binario)

> ⚠️ **Importante:** il test del **9–11 giugno è quello interno di Click Academy** (su Teams, supervisionato
> dal docente, domande sulle slide). L'eventuale **esame ufficiale KP** con proctoring online — quello del
> form di prenotazione di aprile — è un passaggio **separato**: tieni d'occhio le mail di Click-Academy /
> Knowledge Pillars per data e modalità definitive.

---

## 3. Programma del corso = Argomenti d'esame

Ricostruito dall'intera sequenza di lezioni condivise in chat. **Questo è ciò su cui studiare.**

### 🐍 Modulo 1 — Python Base
- Tipi e variabili (`int`, `float`, `str`, `bool`, `complex`) e **casting**
- Operatori: aritmetici (`+ - * / // % **`), confronto (`== != < >`), logici (`and or not`, `in`)
- Strutture di controllo: `if / elif / else`, cicli `for` (con `range`), `while`, `break`, `continue`
- **Strutture dati** e loro proprietà → *domanda classica da quiz!*
  - **List** `[]` — mutabile, ordinata, ammette duplicati
  - **Tuple** `()` — **immutabile**, ordinata, ammette duplicati
  - **Set** `{}` — mutabile, **non ordinato**, **niente duplicati**
  - **Dict** `{k: v}` — mutabile, ordinato (3.7+), chiavi uniche
- Funzioni: `def`, parametri di default, `return`, **`lambda`**, **list comprehension**
- Gestione errori: `try / except / finally`, tipi di eccezione
- Moduli e librerie: `import`, `from … import …`, pip
- 📄 *File:* `Esercizi_python_variabili.pdf`, `def.py`, `Gestione degli Errori.pdf`, `Moduli e Librerie in Python.pdf`, `toolbox_AM.py`

### 🔢 Modulo 2 — NumPy
- Creazione array: `np.array`, `zeros`, `ones`, `full`, `eye`, `arange`, `linspace`, `random.*`
- Proprietà: `.shape`, `.ndim`, `.size`, `.dtype`
- Reshape, slicing, trasposta `.T`, `flatten`
- **Vettorizzazione** (operazioni element-wise, niente cicli) e **broadcasting**
- Aggregazioni e **semantica di `axis`** (`axis=0` colonne ↓, `axis=1` righe →) → *domanda classica!*
- `concatenate`, `vstack`/`hstack`, `sort`, `unique`, `where`
- Algebra lineare: `np.linalg.det`, `np.linalg.solve`
- 📄 *File:* le 4 lezioni `Numpy *.pdf`, `NumPy_Ordinamento_IO_MissingData.ipynb`, `esercizi_numpy.ipynb`

### 🐼 Modulo 3 — Pandas (il cuore del corso — 14 lezioni)
- Strutture: **Series** vs **DataFrame**
- Import/export: `read_csv` (sep, encoding, `parse_dates`, `usecols`…), `read_excel`, `read_json` / `json_normalize`, `to_csv`/`to_excel`
- Ispezione: `head`, `tail`, `info`, `describe`, `shape`, `dtypes`, `value_counts`, `nunique`, `isnull().sum()`
- **Selezione: `.loc` (etichette) vs `.iloc` (posizione)** + `query()` → *domanda classica!*
- Filtraggio booleano, `isin`, `str.contains`
- Creazione/modifica colonne, `apply`, `rename`, `drop`, `sort_values`
- **Pulizia dati:** missing data (`dropna`, `fillna`, `interpolate`, `ffill`/`bfill`), **duplicati** (`drop_duplicates`), **outlier**
- **`groupby` + aggregazioni** (`agg`, `pivot_table`)
- **Unione dati:** `merge` (`how='inner'/'left'/'right'/'outer'`) vs `concat` → *domanda classica!*
- **Serie temporali** (datetime, resampling)
- 📄 *File:* dalla 1ª alla 14ª "lezione pandas.pdf" + i relativi notebook (`Lezione_*`, `esercizio_sindaci_*`, `Esercizio_Complesso_Pandas.ipynb`)

### 🗄️ Modulo 4 — SQL (introduttivo)
- Concetti base di database relazionali, query SQL, connessione da Python a **MySQL**
- 📄 *File:* `lezione introduttiva sql.pdf`, `connessione_db_MySql.py`

### 🌐 Modulo 5 — API
- Richieste HTTP, parsing **JSON**, unione (merge) di dati da più API in Pandas
- 📄 *File:* `lezione_api_pandas.py`, `esempio_api.py`, `api_esempio_v2.ipynb`, `esempi api.ipynb`

### 🕷️ Modulo 6 — Web Scraping
- Estrazione dati da pagine HTML (es. BeautifulSoup), casi reali (Wikipedia/F1, books)
- 📄 *File:* `Lezione_Web_Scraping_Python_Completa.ipynb`, `lezione14b_scraping_wikipedia_f1.ipynb`, `Esempio_Scraping_Books.ipynb`

### 📊 Modulo 7 — Matplotlib
- Interfaccia **pyplot** vs **OOP** (`fig, ax = plt.subplots()`)
- Tipi di grafico: linea, barre, scatter, istogramma, box plot, torta, `fill_between`
- Personalizzazione (colori, stili, marker, annotazioni, `axhline`/`axvline`), `subplots`, `savefig`
- 📄 *File:* `prima lezione Matplothlib.pdf`, `Lezione_Matplotlib_COMPLETA_CON_ESERCIZI.ipynb`, `matplotlib_avanzato*.ipynb`

### ⚡ Modulo 8 — Pandas vs Polars (cenni)
- Differenze e quando usare Polars (performance, lazy evaluation)
- 📄 *File:* `pandas vs polar.pdf`, `Pandas_vs_Polars_COMMENTATO.ipynb`

### 🤖 Modulo 9 — scikit-learn (Machine Learning)
- **Flusso standard ML:** dati → `train_test_split` → preprocessing → `fit` → `predict` → valutazione
- Tipi: classificazione, regressione, clustering, riduzione dimensionalità
- Preprocessing: **`StandardScaler`** (z-score), **`MinMaxScaler`**; encoding (`LabelEncoder`, `OneHotEncoder`, `get_dummies`)
- ⚠️ **Regola d'oro:** `fit()` SOLO su `X_train` (mai su test → *data leakage*) → *domanda classica!*
- Modelli: LinearRegression, LogisticRegression, DecisionTree, RandomForest, SVM, KNN, KMeans, **PCA / t-SNE**
- `Pipeline`, **metriche** (accuracy/precision/recall/F1; MSE/RMSE/MAE/R²), cross-validation, GridSearch
- **Overfitting vs Underfitting**
- 📄 *File:* `lezione_scikit+bmw.zip`, `seconda_lezione_sklearn.ipynb`, `lezione_pca_tsne (1).ipynb`, `progetto_finale_STUDENTE(1).ipynb`

---

## 4. Parte 1 — Risposta multipla: cosa ripassare

Le domande multiple amano i **dettagli precisi**. Ecco i punti ad **alto rendimento** (capita spesso che diventino domande):

- **Mutabilità delle strutture** → list/dict/set mutabili, **tuple immutabile**; set senza duplicati/non ordinato.
- **`/` vs `//`** → `5/2 = 2.5` (float), `5//2 = 2` (divisione intera); `%` = resto; `**` = potenza.
- **`range(start, stop, step)`** → `stop` **escluso**.
- **Slicing** `lista[i:j]` → `j` **escluso**; `[::2]` ogni 2; indici negativi.
- **`.append()` vs `.extend()`**, `.pop()` (restituisce e rimuove), `.sort()` (in-place, ritorna `None`).
- **`dict.get(k, default)`** non solleva `KeyError`; `in` verifica le **chiavi**.
- **NumPy `axis`** → `axis=0` opera lungo le colonne (risultato per colonna), `axis=1` lungo le righe.
- **Broadcasting** → quando array di forme diverse possono operare insieme.
- **Pandas `.loc` vs `.iloc`** → `.loc` per **etichette** (estremo destro **incluso**), `.iloc` per **posizione** (estremo destro **escluso**).
- **`merge` `how=`** → inner (solo match), left (tutto df1), right (tutto df2), outer (unione).
- **`groupby`** → split-apply-combine; `agg(['mean','sum','count'])`.
- **Missing data** → differenza tra `dropna`, `fillna`, `interpolate`, `ffill`/`bfill`.
- **`fit` / `transform` / `fit_transform`** → `fit` impara i parametri, `transform` applica; **fit solo sul train**.
- **Metriche** → Accuracy = corretti/totali; Precision = TP/(TP+FP); Recall = TP/(TP+FN); F1 = media armonica; **R²** = varianza spiegata (0–1).
- **Overfitting** → train alta / test bassa; **Underfitting** → entrambe basse.
- **Matplotlib** → differenza `plt.plot` (pyplot) vs `ax.plot` (OOP); cosa fa `plt.subplots()`.
- **Import canonici** → `import numpy as np`, `import pandas as pd`, `import matplotlib.pyplot as plt`.

> 🎯 **Strategia d'esame:** leggi tutta la domanda, escludi le risposte palesemente errate, attenzione a
> "estremo incluso/escluso" e a `axis`. Se c'è codice, **eseguilo mentalmente riga per riga**.
> Tieni il **formulario** (§6) aperto accanto.

➡️ **Allenati ora** con le [domande di autoverifica (§7)](#7-domande-di-autoverifica-con-risposte) e con `quiz_studente_v2.ipynb`.

---

## 5. Parte 2 — Documento di analisi: come strutturarlo

L'obiettivo è dimostrare l'intero **flusso del Data Analyst**: dal dato grezzo all'**insight**.
Usa come modello i capstone del corso (Ferrari/McLaren, BMW, Financial EDA).

### Struttura consigliata (notebook Jupyter + commenti)

```
1. 📋 Introduzione e obiettivo
   - Contesto, dataset usato e fonte
   - Domande di business a cui rispondere (2-4 domande chiare)

2. 📥 Caricamento dati
   - import librerie (pd, np, plt)
   - pd.read_csv/read_excel(...)
   - df.head(), df.shape, df.info(), df.describe()

3. 🧹 Pulizia dei dati (data cleaning)
   - Valori mancanti: df.isnull().sum() → dropna/fillna motivati
   - Duplicati: df.drop_duplicates()
   - Tipi di dato corretti (date con parse_dates, numeri, ecc.)
   - Outlier individuati e gestiti
   - Rinomina/normalizza colonne

4. 🔎 Analisi esplorativa (EDA)
   - Statistiche descrittive, distribuzioni
   - groupby / pivot_table per confronti
   - Correlazioni tra variabili

5. 📊 Visualizzazioni (Matplotlib)
   - Almeno 3-4 grafici PERTINENTI (non decorativi)
   - Ogni grafico ha titolo, assi etichettati, legenda
   - SOTTO ogni grafico: 1-2 frasi che spiegano cosa mostra

6. 💡 Insight e risposte
   - Rispondi esplicitamente alle domande del punto 1
   - Numeri concreti a supporto ("le vendite sono calate del 12%…")

7. ✅ Conclusioni e raccomandazioni
   - Sintesi dei risultati principali
   - Limiti dell'analisi e possibili sviluppi

8. (opzionale) 🤖 Modello predittivo
   - train_test_split → scaler → modello → metriche
```

### Criteri con cui sarà valutato (rubrica probabile)
- ✅ **Pulizia dati** corretta e **giustificata** (perché hai scelto fillna vs dropna?)
- ✅ **Correttezza tecnica** del codice (gira senza errori, niente data leakage)
- ✅ **Qualità delle visualizzazioni** (leggibili, etichettate, pertinenti)
- ✅ **Capacità di trarre insight** (non solo grafici, ma *interpretazione*)
- ✅ **Chiarezza espositiva** (commenti, struttura, narrazione)
- ✅ **Riproducibilità** (notebook eseguibile dall'alto al basso senza intoppi)

### Consigli pratici
- Racconta una **storia**: ogni sezione deve portare alla successiva.
- **Commenta** il codice e usa celle Markdown per spiegare *cosa* e *perché*.
- Non serve il dataset più complesso: serve un'analisi **completa e pulita**.
- Prima di consegnare: **Kernel → Restart & Run All** per verificare che giri da zero.
- Esporta anche una versione leggibile (PDF/HTML) se richiesto.

---

## 6. Formulario / Cheat sheet

> Versione condensata del **formulario ufficiale del docente** (`formulario.docx` —
> *«Python Data Analyst and Science — Guida di Riferimento Rapido»*, Click Academy).
> **Tienilo aperto durante la Parte 1.** Qui sotto i richiami essenziali.

### Import canonici
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split, cross_val_score, GridSearchCV
from sklearn.preprocessing  import StandardScaler, MinMaxScaler, LabelEncoder, OneHotEncoder
from sklearn.linear_model   import LinearRegression, LogisticRegression
from sklearn.metrics        import accuracy_score, r2_score, mean_squared_error
```

### Python — strutture dati a colpo d'occhio
| Struttura | Sintassi | Mutabile | Ordinata | Duplicati |
|---|---|---|---|---|
| List | `[1, 2, 3]` | Sì | Sì | Sì |
| Tuple | `(1, 2, 3)` | **No** | Sì | Sì |
| Set | `{1, 2, 3}` | Sì | **No** | **No** |
| Dict | `{'a': 1}` | Sì | Sì (3.7+) | Chiavi no |

```python
# list comprehension + lambda
quadrati = [x**2 for x in range(10) if x % 2 == 0]
quadrato = lambda x: x ** 2
```

### NumPy
```python
a = np.array([[1,2,3],[4,5,6]])
a.shape          # (2, 3)
a.reshape(3, 2); a.T; a.flatten()
np.arange(0,10,2); np.linspace(0,1,5); np.zeros((3,4)); np.eye(3)
np.sum(a, axis=0)   # somma per colonna ↓   (axis=1 → per riga →)
np.where(a > 3, a, 0)
np.linalg.det(A); np.linalg.solve(A, b)
```

### Pandas — selezione e pulizia
```python
df = pd.read_csv('file.csv', sep=';', parse_dates=['Data'])
df.head(); df.info(); df.describe(); df.isnull().sum()

df.loc[0:4, ['A','B']]      # etichette (estremo incluso)
df.iloc[0:3, 0:2]           # posizione (estremo escluso)
df[(df['età'] > 30) & (df['città'] == 'Roma')]

df.dropna(subset=['A']); df['c'].fillna(df['c'].mean()); df.drop_duplicates()
df.groupby('cat')['val'].agg(['mean','sum','count'])
pd.merge(df1, df2, on='id', how='left')
pd.concat([df1, df2], ignore_index=True)
```

### Matplotlib
```python
fig, ax = plt.subplots(figsize=(10,6))
ax.plot(x, y, color='blue', marker='o', label='Serie')
ax.set_title('Titolo'); ax.set_xlabel('X'); ax.set_ylabel('Y'); ax.legend()
# tipi: ax.bar / ax.scatter / ax.hist(data, bins=20) / ax.boxplot / ax.pie
fig.savefig('grafico.png', dpi=150, bbox_inches='tight')
```

### scikit-learn — flusso standard
```python
X = df.drop('target', axis=1); y = df['target']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)   # fit SOLO sul train!
X_test  = scaler.transform(X_test)        # solo transform sul test

model = LogisticRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
accuracy_score(y_test, y_pred)            # regressione → r2_score / RMSE
```
**Metriche:** Precision = TP/(TP+FP) · Recall = TP/(TP+FN) · F1 = media armonica · R² ∈ [0,1].
**Overfitting:** train alta, test bassa. **Underfitting:** entrambe basse.

---

## 7. Domande di autoverifica (con risposte)

> Domande **generate per esercizio** (non sono le domande reali) sullo stile del quiz del corso.
> Copr­i prima da solo, poi controlla l'[answer key](#-answer-key) in fondo.

1. Quale struttura dati Python è **immutabile**?
   `a)` list `b)` dict `c)` tuple `d)` set
2. `print(7 // 2, 7 % 2)` stampa…
   `a)` `3 1` `b)` `3.5 1` `c)` `3 0` `d)` `4 1`
3. `len(range(0, 10, 2))` vale…
   `a)` 10 `b)` 4 `c)` 5 `d)` 6
4. In NumPy, `np.sum(A, axis=0)` calcola la somma…
   `a)` di tutto l'array `b)` per ogni riga `c)` per ogni colonna `d)` solo della prima riga
5. La differenza principale tra `.loc` e `.iloc` in Pandas è:
   `a)` `.loc` per posizione, `.iloc` per etichette
   `b)` `.loc` per etichette, `.iloc` per posizione
   `c)` sono identici `d)` `.iloc` funziona solo sulle colonne
6. Per tenere **tutte le righe del DataFrame di sinistra** in un merge si usa…
   `a)` `how='inner'` `b)` `how='right'` `c)` `how='left'` `d)` `how='outer'`
7. Qual è l'errore da evitare assolutamente nel preprocessing ML?
   `a)` usare `train_test_split`
   `b)` fare `fit` dello scaler sui dati di **test** (data leakage)
   `c)` impostare `random_state`
   `d)` usare `StandardScaler`
8. `df.drop_duplicates()` serve a…
   `a)` rimuovere colonne `b)` rimuovere valori NaN `c)` rimuovere righe duplicate `d)` ordinare
9. Un modello con **train accuracy alta** e **test accuracy bassa** è in…
   `a)` underfitting `b)` overfitting `c)` perfetto equilibrio `d)` data leakage
10. `df['col'].fillna(df['col'].mean())` fa…
    `a)` elimina le righe con NaN `b)` sostituisce i NaN con la media della colonna
    `c)` calcola solo la media `d)` riempie con 0
11. Quale crea l'interfaccia OOP di Matplotlib?
    `a)` `plt.plot()` `b)` `plt.show()` `c)` `fig, ax = plt.subplots()` `d)` `plt.figure()`
12. `{1, 2, 2, 3}` in Python diventa…
    `a)` `{1, 2, 2, 3}` `b)` `{1, 2, 3}` `c)` errore `d)` `[1, 2, 3]`
13. La metrica **R²** misura…
    `a)` l'errore assoluto `b)` la varianza spiegata dal modello (0–1)
    `c)` il numero di feature `d)` la precision
14. `pd.read_csv('f.csv', sep=';')` serve quando…
    `a)` il file è Excel `b)` il separatore delle colonne è il punto e virgola
    `c)` ci sono valori mancanti `d)` il file è JSON
15. `list.append(x)` vs `list.extend([x, y])`:
    `a)` identici `b)` `append` aggiunge un singolo elemento, `extend` aggiunge più elementi
    `c)` `extend` ordina `d)` `append` rimuove

#### ✅ Answer key
`1-c` · `2-a` · `3-c` · `4-c` · `5-b` · `6-c` · `7-b` · `8-c` · `9-b` · `10-b` · `11-c` · `12-b` · `13-b` · `14-b` · `15-b`

---

## 8. Piano di ripasso (2 giorni)

Oggi è **domenica 7/06**. Parte 1 **martedì 9/06**, documento entro **giovedì 11/06**.

### 🗓️ Domenica 7/06 — Fondamenta + quiz
- [ ] Rileggi i PDF: **Python base**, **NumPy** (4 lezioni), e sfoglia il **formulario** (§6).
- [ ] Svolgi **`quiz_studente_v2.ipynb`** e `test_lezione1.ipynb` → correggi gli errori.
- [ ] Fai le [domande di autoverifica (§7)](#7-domande-di-autoverifica-con-risposte).

### 🗓️ Lunedì 8/06 — Pandas + Matplotlib + sklearn
- [ ] Ripassa i punti caldi Pandas: **loc/iloc**, **groupby**, **merge**, **missing data** (PDF lezioni pandas + notebook).
- [ ] Matplotlib: rifai 2-3 grafici da `Lezione_Matplotlib_COMPLETA_CON_ESERCIZI.ipynb`.
- [ ] scikit-learn: ripercorri il **flusso standard** su `progetto_finale_STUDENTE(1).ipynb`.
- [ ] **Inizia il documento di analisi (Parte 2):** scegli il dataset e imposta le sezioni 1–3 (carico + pulizia).

### 🗓️ Martedì 9/06 — Esame Parte 1 + avanzamento documento
- [ ] Mattina: ripasso flash con il **formulario** + rilettura dei "punti ad alto rendimento" (§4).
- [ ] **18:00 — Parte 1 (risposta multipla) su Teams.**
- [ ] Sera: avanza con EDA e visualizzazioni del documento.

### 🗓️ Mercoledì–Giovedì 10–11/06 — Rifinitura e consegna
- [ ] Completa insight e conclusioni; **Restart & Run All**; rileggi i commenti.
- [ ] **Consegna il documento di analisi (Parte 2) entro l'11/06.**

---

## 9. Checklist tecnica pre-esame

- [ ] **Microsoft Teams** installato/aggiornato e funzionante (microfono/camera se richiesti per la supervisione).
- [ ] Ambiente Python pronto: **Anaconda/Jupyter** o VS Code, con `numpy pandas matplotlib scikit-learn openpyxl` installati.
      ```bash
      pip install numpy pandas matplotlib scikit-learn openpyxl
      ```
- [ ] **Formulario** aperto/stampato accanto.
- [ ] Accesso ai **dataset** del corso (per il documento di analisi).
- [ ] Connessione internet stabile + caricabatterie/PC carico.
- [ ] Cartella di lavoro ordinata con i notebook delle lezioni a portata di mano.
- [ ] Se sarai fuori casa (come accennato in chat): assicurati un PC con Python o un ambiente cloud (Google Colab) come backup.

---

## 10. Indice dei materiali del corso

Tutti i file sono nello zip **`WhatsApp Chat - Data analyst .zip`**. Mappa argomento → file da aprire:

| Argomento | File chiave |
|---|---|
| Python base | `Esercizi_python_variabili.pdf`, `def.py`, `toolbox_AM.py` |
| Errori | `Gestione degli Errori.pdf` |
| Moduli/Librerie | `Moduli e Librerie in Python - Guida Pratica.pdf` |
| NumPy | `Numpy prima/seconda/quarta lezione.pdf`, `NumPy_Ordinamento_IO_MissingData.ipynb`, `esercizi_numpy.ipynb` |
| Pandas (basi→avanzato) | da `prima` a `quattordicesima lezione pandas.pdf` + `Lezione_*.ipynb` |
| Pulizia dati | `Lezione_Missing_Data_Parte1/2.ipynb`, `Lezione_Duplicati_Outlier_Completa.ipynb`, `dataset_sporco.csv` |
| GroupBy / Merge | `Lezione_GroupBy_Aggregazioni.ipynb`, `Lezione_Unire_Dati_Pandas.ipynb`, `Esercizi_Merge_STUDENTI.ipynb` |
| Serie temporali | `lezione_13_pandas_serie_temporali.ipynb`, `esercizi_pandas_serie_temporali.ipynb` |
| SQL | `lezione introduttiva sql.pdf`, `connessione_db_MySql.py` |
| API | `lezione_api_pandas.py`, `api_esempio_v2.ipynb`, `esempi api.ipynb` |
| Web scraping | `Lezione_Web_Scraping_Python_Completa.ipynb`, `lezione14b_scraping_wikipedia_f1.ipynb` |
| Matplotlib | `prima lezione Matplothlib.pdf`, `Lezione_Matplotlib_COMPLETA_CON_ESERCIZI.ipynb`, `matplotlib_avanzato*.ipynb` |
| Pandas vs Polars | `pandas vs polar.pdf`, `Pandas_vs_Polars_COMMENTATO.ipynb` |
| scikit-learn / ML | `seconda_lezione_sklearn.ipynb`, `lezione_pca_tsne (1).ipynb`, `progetto_finale_STUDENTE(1).ipynb` |
| **Quiz di preparazione** ⭐ | **`quiz_studente_v2.ipynb`**, `test_lezione1.ipynb`, `quiz_studente_v2` |
| **Capstone (modello per Parte 2)** ⭐ | `capstone__Ferrari.ipynb`, `capstone_mclaren.ipynb`, `Financial_EDA.ipynb`, `BMW_Come_Se_La_Passa.docx` |
| **Formulario** ⭐ | `formulario.docx` |

---

## 11. Fonti

Documentazione ufficiale Knowledge Pillars consultata per questa guida:

- [Knowledge Pillars — Home (provider di certificazioni IT)](https://knowledge-pillars.com/)
- [Knowledge Pillars — Elenco certificazioni](https://knowledge-pillars.com/certifications/)
- [Knowledge Pillars — Python Coding Specialist (PCS)](https://knowledge-pillars.com/python-coding-specialist/)
- [Knowledge Pillars — Digital Data Explorer](https://knowledge-pillars.com/digital-data-explorer/)

Fonti interne al corso: chat WhatsApp "Data analyst" (Click Academy, docente Alessio Mangiagi),
PDF di lezione, notebook ed esercizi, `formulario.docx`.

---

> 💪 **In bocca al lupo per l'esame!** Concentrati su Pandas (loc/iloc, groupby, merge, pulizia),
> ripassa il formulario, e per il documento segui la struttura della §5. Per la Parte 1, il miglior
> allenamento resta `quiz_studente_v2.ipynb`.
