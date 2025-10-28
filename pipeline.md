Pipeline najczęściej używany w klasyfikacji wieloklasowej (multi-class classification) obejmuje następujące kluczowe kroki i komponenty:

🗂️ Standardowy Pipeline Klasyfikacji Wieloklasowej
Standardowy pipeline składa się z czterech głównych etapów: wstępnego przetwarzania danych, wyboru cech, szkolenia modelu i oceny.

1. Preprocessing Danych (Wstępne Przetwarzanie)
   Celem jest przygotowanie danych do efektywnego wykorzystania przez model.

Kodowanie Danych Kategorycznych (Categorical Encoding):

Cechy nominalne (bez kolejności, np. kolory) są często kodowane metodą One-Hot Encoding (tworzy nowe kolumny binarne).

Cechy porządkowe (z kolejnością, np. rozmiar S/M/L) mogą być kodowane metodą Ordinal Encoding (przypisuje liczby porządkowe).

Skalowanie Danych Numerycznych (Scaling):

Normalizacja (np. MinMaxScaler) lub standaryzacja (np. StandardScaler) jest niezbędna dla wielu algorytmów (jak SVM, k-NN czy sieci neuronowe), aby zapewnić, że cechy o większych zakresach nie dominują w obliczeniach.

Obsługa Brakujących Wartości (Missing Data Imputation):

Uzupełnianie brakujących danych (np. medianą, średnią lub stałą wartością).

2. Wybór i Redukcja Cech (Feature Selection & Reduction)
   Ten krok ma na celu zmniejszenie liczby cech, poprawiając wydajność i redukując ryzyko przetrenowania.

Redukcja Wymiarowości: Najczęściej używana jest Analiza Głównych Składowych (PCA). PCA przekształca zbiór skorelowanych cech w nowy zbiór nieskorelowanych zmiennych (głównych składowych).

3. Modelowanie i Trening (Model Training)
   W klasyfikacji wieloklasowej, do predykcji spośród więcej niż dwóch klas, najczęściej używa się następujących modeli:

Regresja Logistyczna (Logistic Regression): Choć z natury binarna, jest często używana w trybie One-vs-Rest (OvR) do obsługi problemów wieloklasowych.

Drzewa Decyzyjne i Lasy Losowe (Random Forests): Bardzo popularne, ponieważ dobrze radzą sobie z nieliniowościami i nie wymagają tak intensywnego skalowania danych.

Wzmacnianie Gradientowe (Gradient Boosting Machines - GBM): W tym XGBoost, LightGBM, i CatBoost. Są to często najwydajniejsze algorytmy do klasyfikacji na danych tabelarycznych.

Sieci Neuronowe (Neural Networks): W przypadku dużych zbiorów danych lub danych niestrukturalnych (obrazy, tekst) stosuje się głębokie sieci neuronowe, a na wyjściu wykorzystuje się funkcję aktywacji Softmax, aby uzyskać rozkład prawdopodobieństw dla każdej klasy.

4. Ocena i Optymalizacja (Evaluation & Optimization)
   Ocena modelu klasyfikacji wieloklasowej wymaga odpowiednich metryk i strojenia hiperparametrów.

Metryki Oceny: W przeciwieństwie do klasyfikacji binarnej, używa się:

Accuracy (Dokładność): (Dla zbalansowanych zbiorów).

F1-Score, Precision, Recall: Uśrednione dla wszystkich klas (np. macro lub weighted F1-score).

Macierz Pomyłek (Confusion Matrix): Kluczowa do wizualizacji błędów dla każdej klasy.

Strojenie Hiperparametrów:

Metody takie jak Grid Search lub Randomized Search używane są do znalezienia optymalnych hiperparametrów dla wybranego modelu (np. głębokości drzewa, liczby estymatorów, współczynnika uczenia).

Walidacja Krzyżowa (Cross-Validation): Używana do zapewnienia, że model uogólnia się dobrze na nieznane dane i aby uniknąć przetrenowania.

Najczęściej Używany "Łącznik" (Pipeline Tool)
W Pythonie, do budowania całego tego ciągu kroków (od preprocessingu po model) w jedną spójną całość, używa się klasy Pipeline z biblioteki scikit-learn i jej rozszerzenia ColumnTransformer, które pozwalają na stosowanie różnych transformacji do różnych typów kolumn (numerycznych i kategorycznych).
