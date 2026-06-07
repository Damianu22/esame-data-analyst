# ⚡ Piano di Ripasso Express — max punteggio, tempo minimo

> Budget reale: **oggi (dom 7/06) ~1–2h** · **domani (lun 8/06) ~30 min** · **martedì 9/06 ~30 min** (l'esame Parte 1 è **martedì alle 18:00** su Teams).
> Metodo: **richiamo attivo** (ti interroghi e *poi* controlli) + **ripasso distribuito** sui 3 giorni. Niente rilettura passiva delle slide: rende molto meno a parità di minuti.

---

## 🎯 La regola d'oro della priorità

Non c'è tempo per tutto. Concentra il tempo dove ci sono **più domande probabili × punti facili**:

| Priorità | Argomento | Perché | Tempo |
|---|---|---|---|
| 🥇 **ALTA** | **Pandas** (loc/iloc, groupby, merge, missing, read_csv) | 14 lezioni su 14 → il blocco più grande dell'esame | ~40% |
| 🥇 **ALTA** | **Python base** (strutture dati, `//` `%`, slicing, range) | Punti facili, sempre presenti | ~25% |
| 🥈 MEDIA | **scikit-learn** (fit solo su train, metriche, over/underfit) | Concetti secchi e molto "da quiz" | ~15% |
| 🥈 MEDIA | **NumPy** (`axis`, creazione array, vettorizzazione) | Poche domande ma facili | ~10% |
| 🥉 BASSA | **Matplotlib** (pyplot vs OOP, tipi grafico) | 2–3 domande | ~7% |
| ⏭️ SKIP* | SQL / API / Web scraping | Poco tempo dedicato a lezione, difficili da fare a quiz | ~3% |

\* *SKIP = solo una scorsa ai termini chiave, non studiare a fondo. Se avanza tempo, recupera qui.*

---

## 🗓️ Il piano, minuto per minuto

### ▶️ OGGI (dom 7/06) — il blocco grosso (punta a 90 min)
1. **(10 min) Diagnostica.** Fai le 15 domande di autoverifica della guida (`GUIDA-ESAME-Data-Analyst.md` §7). Segna quelle sbagliate.
2. **(15 min) Quiz reale.** Apri **`quiz_studente_v2.ipynb`** e fallo: *«somiglia molto»* all'esame → è il miglior predittore. Annota gli errori.
3. **(35 min) Drill PANDAS** ⬇️ (sezione "Banco domande" qui sotto). È la priorità n°1.
4. **(20 min) Drill PYTHON BASE** ⬇️.
5. **(10 min) Scrivi la tua "lista nera":** i 5–8 fatti che continui a sbagliare. Saranno il focus di domani e martedì.

> Se hai solo 60 min: punti 1 (10) + 3 Pandas (35) + 4 Python base (15). Salta il quiz notebook.

### ▶️ DOMANI (lun 8/06) — 30 min, ripasso distribuito
1. **(12 min)** Rifai **solo** le domande che avevi sbagliato ieri (la tua "lista nera"). Questo è l'uso più redditizio del tempo.
2. **(12 min)** Drill **NUMPY (`axis`!) + SCIKIT-LEARN** ⬇️.
3. **(6 min)** Scorsa veloce **Matplotlib** ⬇️ + termini SQL/API/scraping.

### ▶️ MARTEDÌ (9/06) — 30 min, da fare 1–2 ore prima delle 18:00
1. **(15 min)** Leggi a voce la **🚨 Trap Sheet** (sotto): sono i punti che fanno perdere punti stupidi.
2. **(10 min)** Rifai 10 domande a caso del banco, veloce, per "scaldarti".
3. **(5 min)** Setup: **formulario aperto**, Teams pronto, ambiente Python aperto, respira.

> 🧠 **Durante l'esame:** tieni il **formulario aperto** (è consentito). Leggi *tutta* la domanda. Attenzione a 2 trappole: **estremo incluso/escluso** e **`axis`**. Se c'è codice, eseguilo a mente riga per riga.

---

## 🃏 Banco domande (richiamo attivo)

> Copri la riga **R:** con un foglio/mano, rispondi a mente, poi controlla. Le risposte di ogni blocco sono subito sotto al blocco.

### 🐼 PANDAS — priorità 🥇
1. `.loc` lavora per ___ , `.iloc` lavora per ___ ?
2. Con indice 0..9, `df.loc[0:3]` restituisce quante righe? E `df.iloc[0:3]`?
3. `merge(..., how=?)` per tenere **solo le chiavi presenti in entrambi**?
4. `how=?` per tenere **tutte le righe del df di sinistra**?
5. `how=?` per **l'unione completa** di entrambi?
6. Come conti i valori mancanti per ogni colonna?
7. Cosa fa `df.dropna()` di default?
8. `df['col'].fillna(df['col'].mean())` fa cosa?
9. Come imposti il separatore a `;` leggendo un CSV?
10. `df.describe()` mostra statistiche su quali colonne?
11. Differenza tra `df['col']` e `df[['col']]`?
12. `pd.concat([d1,d2])` vs `pd.merge(d1,d2,on='id')`: differenza?
13. Filtro con due condizioni: quali operatori e cosa serve attorno?
14. Cosa fa `df.drop_duplicates()`?

> **R:** 1. etichette / posizione · 2. **4 righe** (loc include l'estremo) / **3 righe** (iloc lo esclude) · 3. `inner` · 4. `left` · 5. `outer` · 6. `df.isnull().sum()` · 7. elimina le righe con **almeno un** NaN · 8. sostituisce i NaN con la **media** della colonna · 9. `pd.read_csv('f.csv', sep=';')` · 10. solo quelle **numeriche** · 11. `df['col']` → **Series**, `df[['col']]` → **DataFrame** · 12. `concat` **impila** righe, `merge` **unisce su una chiave** · 13. `&` e `|` con **parentesi** attorno a ogni condizione (NON `and`/`or`) · 14. rimuove le **righe duplicate**.

### 🐍 PYTHON BASE — priorità 🥇
1. Quale è **immutabile**: list, tuple, set, dict?
2. `7 // 2` = ? · `7 % 2` = ? · `2 ** 3` = ?
3. `len(range(0, 10, 2))` = ?
4. `[10,20,30,40][::2]` = ? · in `lista[i:j]`, `j` è incluso o escluso?
5. Cosa succede a `{1, 2, 2, 3}` ?
6. `d.get('x', 0)` vs `d['x']` se `'x'` non esiste?
7. `lista.append([1,2])` vs `lista.extend([1,2])`?
8. Cosa restituisce `lista.sort()`?
9. `[x**2 for x in range(4)]` = ?
10. `'a' in {'a': 1}` controlla chiavi o valori?
11. Le stringhe sono mutabili?

> **R:** 1. **tuple** · 2. `3` · `1` · `8` · 3. **5** (`[0,2,4,6,8]`) · 4. `[10,30]` · `j` **escluso** · 5. diventa `{1, 2, 3}` (set: no duplicati) · 6. `.get` ritorna `0` (default), `d['x']` solleva **KeyError** · 7. `append` aggiunge la lista come **un solo elemento**, `extend` aggiunge `1` e `2` **singolarmente** · 8. **`None`** (ordina in-place) · 9. `[0, 1, 4, 9]` · 10. **chiavi** · 11. **No**, immutabili.

### 🔢 NUMPY — priorità 🥈
1. `np.sum(A, axis=0)` somma lungo cosa? E `axis=1`?
2. Array 3×4: `.shape`? `.size`? `.ndim`?
3. `np.arange(0, 10, 2)` = ?
4. `np.linspace(0, 1, 5)` produce cosa?
5. Cos'è la "vettorizzazione"?

> **R:** 1. `axis=0` → lungo le **colonne** (un valore per colonna, ↓); `axis=1` → lungo le **righe** (→) · 2. `(3,4)` · `12` · `2` · 3. `[0,2,4,6,8]` · 4. **5 valori equidistanti** tra 0 e 1, **estremi inclusi** (`0, .25, .5, .75, 1`) · 5. operazioni **element-wise** su tutto l'array **senza cicli for**.

### 🤖 SCIKIT-LEARN — priorità 🥈
1. Su quali dati fai `fit` dello scaler? E l'errore da evitare?
2. `train_test_split(X, y, test_size=0.2)`: quanto va in test? A cosa serve `random_state`?
3. Overfitting: come sono train e test accuracy?
4. Underfitting?
5. Cosa misura **R²** e in che intervallo sta?
6. `StandardScaler` cosa produce? `MinMaxScaler`?
7. Precision e Recall: formule?
8. `fit_transform` su quale set, `transform` su quale?

> **R:** 1. `fit` **solo su `X_train`**; farlo sul test = **data leakage** · 2. **20%** in test; `random_state` = **riproducibilità** · 3. train **alta**, test **bassa** · 4. **entrambe basse** · 5. la **varianza spiegata**, in **[0, 1]** · 6. z-score (media 0, dev.std 1) / scala in **[0, 1]** · 7. Precision = TP/(TP+FP), Recall = TP/(TP+FN) · 8. `fit_transform` su **train**, `transform` su **test**.

### 📊 MATPLOTLIB — priorità 🥉
1. Quale riga crea l'interfaccia **OOP**?
2. Istogramma con 20 intervalli?
3. Grafico a dispersione (punti)?
4. Come salvi la figura su file?

> **R:** 1. `fig, ax = plt.subplots()` · 2. `plt.hist(data, bins=20)` (o `ax.hist`) · 3. `plt.scatter(x, y)` · 4. `plt.savefig('nome.png', dpi=150, bbox_inches='tight')`.

---

## 🚨 Trap Sheet (scorrila appena prima dell'esame)

I 13 fatti che fanno perdere punti facili:

1. **tuple = immutabile** · set = niente duplicati, non ordinato · dict = chiavi uniche
2. `/` → float · `//` → divisione intera · `%` → resto · `**` → potenza
3. `range(a, b, s)` → **b ESCLUSO** · slicing `[i:j]` → **j ESCLUSO**
4. **`.loc` = etichette (estremo INCLUSO)** · **`.iloc` = posizione (estremo ESCLUSO)**
5. `merge`: **inner**=solo match · **left**=tutto sx · **right**=tutto dx · **outer**=tutto
6. NumPy/Pandas: **`axis=0` = colonne ↓** · **`axis=1` = righe →**
7. `.sort()`, `.append()`, `.reverse()` modificano in-place e **ritornano `None`**
8. `dict.get(k, default)` **non** dà KeyError · `in` su dict guarda le **chiavi**
9. ML: **`fit` SOLO sul train** · `fit_transform` train, `transform` test
10. **Overfitting** = train alta / test bassa · **Underfitting** = entrambe basse
11. **R² ∈ [0,1]** (varianza spiegata) · Precision = TP/(TP+FP) · Recall = TP/(TP+FN)
12. Filtro Pandas: usa **`&` `|` con parentesi**, mai `and`/`or`
13. `fig, ax = plt.subplots()` = interfaccia **OOP** (consigliata per più grafici)

---

## 📝 Promemoria: la Parte 2 (documento di analisi, consegna 11/06)

Il ripasso qui sopra è per la **Parte 1 (risposta multipla, martedì 9/06)**. Il **documento di analisi** è un lavoro a parte e vale metà della certificazione:

- **Quando farlo:** martedì sera (dopo la Parte 1) + mercoledì 10/06. **Non** togliere tempo al ripasso per farlo ora.
- **Come:** parti da un **capstone** già fatto come template (`capstone__Ferrari.ipynb` o `Financial_EDA.ipynb`) e segui la struttura della guida (`GUIDA-ESAME-Data-Analyst.md` §5): introduzione → pulizia → EDA → grafici commentati → insight → conclusioni.
- Prima di consegnare: **Kernel → Restart & Run All** (deve girare dall'alto al basso senza errori).

---

> 💪 In sintesi: **oggi** Pandas + Python base con le domande qui sopra; **domani** ripassa gli errori + NumPy/sklearn; **martedì** Trap Sheet e via. Tieni il formulario aperto durante l'esame.
