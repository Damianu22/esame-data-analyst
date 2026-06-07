# 📝 Simulazione Esame #2 — Parte 1 (Risposta Multipla)

> **30 domande** · tempo consigliato **~30 minuti** · **una sola** risposta per domanda.
> Più peso su Python base e Matplotlib (le aree da rinforzare). Domande tutte nuove.
>
> ✍️ Compila il **Foglio risposte** in fondo, poi mandami la sequenza (es. `1.C 2.A ...`): io correggo e vediamo i risultati.

---

### 1. Quanto vale `9 // 4`?
- A) `2.25`
- B) `3`
- C) `2`
- D) `1`

### 2. Quale metodo mostra le **prime 5 righe** di un DataFrame?
- A) `df.head()`
- B) `df.top()`
- C) `df.first()`
- D) `df.show()`

### 3. Per un grafico a **dispersione** (nuvola di punti) in Matplotlib:
- A) `plt.plot(x, y)`
- B) `plt.scatter(x, y)`
- C) `plt.points(x, y)`
- D) `plt.dots(x, y)`

### 4. `np.sum(A, axis=1)` su una matrice 2D calcola la somma:
- A) per ogni colonna
- B) di tutti gli elementi
- C) della diagonale
- D) per ogni riga

### 5. Quanto vale `2 ** 5`?
- A) `10`
- B) `25`
- C) `32`
- D) `7`

### 6. Un modello con accuratezza **bassa sia sul train sia sul test** è in:
- A) overfitting
- B) underfitting
- C) data leakage
- D) equilibrio perfetto

### 7. Cosa restituisce `df.shape`?
- A) una tupla `(n_righe, n_colonne)`
- B) il numero totale di celle
- C) i nomi delle colonne
- D) i tipi di dato delle colonne

### 8. Quanto vale `len(range(0, 20, 5))`?
- A) `5`
- B) `20`
- C) `3`
- D) `4`

### 9. In SQL, quale clausola **filtra le righe** in base a una condizione?
- A) `WHERE`
- B) `SELECT`
- C) `ORDER BY`
- D) `GROUP BY`

### 10. Per un grafico a **barre verticali** in Matplotlib:
- A) `plt.hist(x)`
- B) `plt.barh(x, h)`
- C) `plt.bar(x, h)`
- D) `plt.column(x, h)`

### 11. Cosa restituisce `'PYTHON'[1:4]`?
- A) `'PYT'`
- B) `'YTH'`
- C) `'YTHO'`
- D) `'PYTH'`

### 12. Per ordinare un DataFrame per la colonna `'prezzo'` in modo **decrescente**:
- A) `df.sort('prezzo')`
- B) `df.order_by('prezzo')`
- C) `df.sortby('prezzo', desc=True)`
- D) `df.sort_values('prezzo', ascending=False)`

### 13. Cosa crea `np.zeros((2, 3))`?
- A) un array 2×3 di soli zeri
- B) un array di 2 zeri
- C) un array 3×2 di zeri
- D) la matrice identità

### 14. Quale di queste strutture dati è **mutabile**?
- A) `tuple`
- B) `str`
- C) `int`
- D) `list`

### 15. `df['col'].value_counts()` serve a:
- A) sommare i valori della colonna
- B) contare quante volte appare ogni valore unico
- C) contare i valori mancanti
- D) ordinare i valori

### 16. Quale funzione restituisce **figura e assi insieme** (`fig, ax`)?
- A) `plt.subplots()`
- B) `plt.plot()`
- C) `plt.figure()`
- D) `plt.show()`

### 17. Quale funzione divide i dati in **train e test**?
- A) `split_data()`
- B) `divide_set()`
- C) `cross_split()`
- D) `train_test_split()`

### 18. Quanto vale `len({1, 2, 2, 3, 3, 3})`?
- A) `6`
- B) `3`
- C) `1`
- D) `errore`

### 19. Quale metodo rimuove le **righe duplicate** da un DataFrame?
- A) `df.unique()`
- B) `df.distinct()`
- C) `df.drop_duplicates()`
- D) `df.remove_duplicates()`

### 20. Per effettuare una **richiesta HTTP GET** in Python si usa comunemente:
- A) `requests`
- B) `numpy`
- C) `seaborn`
- D) `openpyxl`

### 21. Dato `d = {'x': 10}`, cosa succede eseguendo `d['y']`?
- A) restituisce `None`
- B) restituisce `0`
- C) solleva `KeyError`
- D) restituisce `-1`

### 22. Per disegnare un **istogramma** (distribuzione di valori in intervalli):
- A) `plt.bar(dati)`
- B) `plt.scatter(dati)`
- C) `plt.plot(dati)`
- D) `plt.hist(dati, bins=15)`

### 23. `pd.merge(a, b, on='id', how='left')` tiene:
- A) solo le righe con `id` presente in entrambi
- B) tutte le righe di `a` (sinistra)
- C) tutte le righe di `b` (destra)
- D) solo le righe senza corrispondenza

### 24. Cosa produce `np.array([1, 2, 3]) * 2`?
- A) `[2, 4, 6]`
- B) `[1, 2, 3, 1, 2, 3]`
- C) `errore`
- D) `[1, 2, 3, 2]`

### 25. Cosa restituisce `bool(0)`?
- A) `True`
- B) `False`
- C) `0`
- D) `errore`

### 26. Per selezionare il valore alla riga con **etichetta-indice 3** e colonna `'nome'`:
- A) `df.iloc[3, 'nome']`
- B) `df[3]['nome']`
- C) `df.loc[3, 'nome']`
- D) `df.get(3, 'nome')`

### 27. Dopo `model.fit(X_train, y_train)`, come ottieni le **previsioni** sul test set?
- A) `model.predict(X_test)`
- B) `model.fit(X_test)`
- C) `model.score(X_train)`
- D) `model.transform(X_test)`

### 28. Cosa produce `[n * 2 for n in range(1, 4)]`?
- A) `[1, 2, 3]`
- B) `[0, 2, 4]`
- C) `[2, 4, 6, 8]`
- D) `[2, 4, 6]`

### 29. Quale istruzione crea una nuova colonna `'totale'` = prezzo × quantità?
- A) `df.add_column('totale')`
- B) `df['totale'] = df['prezzo'] * df['quantità']`
- C) `df.new('totale')`
- D) `df.totale = prezzo * quantità`

### 30. Cosa mostra `df.info()`?
- A) solo le prime 5 righe
- B) solo le statistiche numeriche
- C) tipi di dato, valori non-null e uso di memoria
- D) i valori duplicati

---

## ✍️ Foglio risposte

> Scrivi la lettera scelta accanto a ogni numero, poi mandami la sequenza (es. `1.C 2.A 3.B ...`).

```
 1. A    2. A    3. B    4. A    5. C
 6. C   7. A    8. C    9. A  10. C
11. C   12. C   13. A   14. D   15. B
16. B   17. D   18. D   19. C   20. A
21. A   22. A   23. A   24. A   25. D
26. A  27. A   28. A   29. B   30. C
```

**Punteggio:** ____ / 30   →   **%:** ____   *(riferimento KP: 75%)*
