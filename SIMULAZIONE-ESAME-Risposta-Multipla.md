# 📝 Simulazione Esame — Parte 1 (Risposta Multipla)

> **30 domande** · tempo consigliato **~30 minuti** · **una sola** risposta per domanda.
> Consiglio: la **prima volta a libro chiuso** (per scoprire le lacune); all'esame vero il formulario è consentito.
>
> ✍️ Compila il **Foglio risposte** in fondo (es. `1.B`), poi mandami la sequenza: **io correggo e vediamo i risultati**.
> *(Le soluzioni non sono in questo file: niente sbirciate 😉)*

---

### 1. In SQL, quale comando si usa per **estrarre** dati da una tabella?
- A) `GET`
- B) `SELECT`
- C) `EXTRACT`
- D) `FETCH`

### 2. Per leggere un CSV in cui le colonne sono separate da `;`, quale è corretto?
- A) `pd.read_csv('f.csv', delim=';')`
- B) `pd.read_csv('f.csv', sep=';')`
- C) `pd.read_csv('f.csv', separator=';')`
- D) `pd.load_csv('f.csv', sep=';')`

### 3. Dato `t = (1, 2, 3)`, quale istruzione genera un **errore**?
- A) `t[0]`
- B) `len(t)`
- C) `t[0] = 5`
- D) `t + (4,)`

### 4. `np.sum(A, axis=0)` su una matrice 2D calcola la somma:
- A) di tutti gli elementi
- B) per ogni riga
- C) per ogni colonna
- D) della diagonale

### 5. Se `df` ha 100 righe, `df.iloc[2:5]` restituisce **quante** righe?
- A) 2
- B) 3
- C) 4
- D) 5

### 6. Quanto vale `17 % 5`?
- A) 3
- B) 2
- C) 3.4
- D) 12

### 7. In `train_test_split(X, y, test_size=0.2)`, quale frazione finisce nel **test set**?
- A) 80%
- B) 20%
- C) 50%
- D) 2%

### 8. Per contare i valori mancanti in **ogni colonna** di un DataFrame:
- A) `df.isnull().sum()`
- B) `df.count(NaN)`
- C) `df.missing()`
- D) `df.na().sum()`

### 9. Quanto vale `len(range(2, 11, 3))`?
- A) 3
- B) 4
- C) 9
- D) 11

### 10. `pd.merge(a, b, on='id', how='inner')` restituisce:
- A) tutte le righe di `a`
- B) tutte le righe di `b`
- C) solo gli `id` presenti in **entrambi**
- D) l'unione di tutti gli `id`

### 11. Nell'interfaccia **OOP** di Matplotlib, quale riga crea figura e assi?
- A) `plt.plot()`
- B) `fig, ax = plt.subplots()`
- C) `plt.show()`
- D) `plt.figure(ax=True)`

### 12. Cosa stampa il seguente codice?
```python
l = [1, 2, 3, 4, 5]
print(l[1:4])
```
- A) `[1, 2, 3, 4]`
- B) `[2, 3, 4]`
- C) `[2, 3, 4, 5]`
- D) `[1, 2, 3]`

### 13. `df.groupby('categoria')['vendite'].sum()` produce:
- A) la somma di tutte le vendite
- B) la somma delle vendite **per ciascuna categoria**
- C) il numero di categorie
- D) le vendite ordinate

### 14. `np.arange(1, 10, 2)` produce:
- A) `[1, 3, 5, 7, 9]`
- B) `[1, 2, 3, ..., 9]`
- C) `[2, 4, 6, 8]`
- D) `[1, 3, 5, 7, 9, 11]`

### 15. Quale struttura dati Python **non** ammette valori duplicati?
- A) `list`
- B) `tuple`
- C) `set`
- D) `str`

### 16. Quale espressione seleziona le righe con `prezzo > 100` **E** `città == 'Roma'`?
- A) `df[df.prezzo > 100 and df.città == 'Roma']`
- B) `df[(df.prezzo > 100) & (df.città == 'Roma')]`
- C) `df[df.prezzo > 100 & df.città == 'Roma']`
- D) `df.filter(prezzo > 100, città='Roma')`

### 17. Per evitare il **data leakage**, dove va chiamato `fit()` dello scaler?
- A) su tutto il dataset
- B) solo su `X_test`
- C) solo su `X_train`
- D) sia su `X_train` che su `X_test`

### 18. Dato `d = {'a': 1, 'b': 2}`, cosa restituisce `d.get('c', 0)`?
- A) `KeyError`
- B) `None`
- C) `0`
- D) `'c'`

### 19. Che differenza c'è tra `df['col']` e `df[['col']]`?
- A) Sono identici
- B) Il primo è una **Series**, il secondo un **DataFrame**
- C) Il primo è un DataFrame, il secondo una Series
- D) Il secondo genera un errore

### 20. I dati restituiti da una **web API** sono comunemente in formato:
- A) JSON
- B) PNG
- C) XLSX
- D) MP3

### 21. Cosa fa `df.dropna()` con le impostazioni di default?
- A) Riempie i NaN con 0
- B) Elimina le **colonne** con NaN
- C) Elimina le **righe** con almeno un NaN
- D) Non fa nulla

### 22. Cosa stampa il seguente codice?
```python
def f(x, y=10):
    return x + y
print(f(5))
```
- A) `5`
- B) `15`
- C) `Errore`
- D) `10`

### 23. Un array NumPy ha `shape = (4, 5)`. Quanto vale `.size`?
- A) 4
- B) 5
- C) 9
- D) 20

### 24. Per sostituire i NaN della colonna `'età'` con la **media** della colonna:
- A) `df['età'].fillna(df['età'].mean())`
- B) `df['età'].dropna(mean)`
- C) `df['età'].mean(fillna=True)`
- D) `df.fill('età', mean)`

### 25. Un modello con accuratezza **alta sul train** e **bassa sul test** è in:
- A) underfitting
- B) overfitting
- C) equilibrio perfetto
- D) cross-validation

### 26. `.loc` e `.iloc` in Pandas differiscono perché:
- A) `.loc` lavora per posizione, `.iloc` per etichette
- B) `.loc` lavora per etichette, `.iloc` per posizione
- C) Sono equivalenti
- D) `.iloc` funziona solo sulle colonne

### 27. Quale libreria Python è tipicamente usata per il **web scraping** (parsing HTML)?
- A) BeautifulSoup
- B) scikit-learn
- C) Seaborn
- D) openpyxl

### 28. Quale comando **impila** due DataFrame uno sotto l'altro?
- A) `pd.merge(d1, d2)`
- B) `pd.join(d1, d2)`
- C) `pd.concat([d1, d2])`
- D) `d1.append_rows(d2)`

### 29. La metrica **R²** indica:
- A) il numero di errori
- B) la **varianza spiegata** dal modello (range 0–1)
- C) la precisione
- D) il numero di feature

### 30. Per disegnare un **istogramma** con Matplotlib:
- A) `plt.scatter(data)`
- B) `plt.bar(data)`
- C) `plt.hist(data, bins=20)`
- D) `plt.plot(data, kind='hist')`

---

## ✍️ Foglio risposte

> Scrivi la lettera scelta accanto a ogni numero, poi mandami la sequenza (es. `1.B 2.B 3.C ...`).

```
 1. B    2. B    3. D    4. B    5. A
 6. C    7. B    8. A   9. B  10. C
11. D   12. B   13. B   14. A   15. B
16. B   17. A   18. B   19. B  20. A
21. C   22. B   23. D   24. A   25. B
26. B   27. A  28. A   29. B   30. B
```

**Punteggio:** ____ / 30   →   **%:** ____   *(soglia indicativa di riferimento KP: 75%)*
