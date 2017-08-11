# Content Based Recommender

W projekcie [CollaborativeFilteringRecommender](https://github.com/jacekrozwadowski/CollaborativeFilteringRecommender) dowiedzieliśmy się jak przy użyciu Sparka stworzyć system rekomendacji produktów. Warunkiem jednak było posiadanie zebranych informacji na temat preferencji użytkownika. 

Co jednak gdy takich danych nie posiadamy? Czy istnieje sposób na stworzenie systemu rekomendacji? Jest to tzw. “cold start problem” i można go rozwiązać w sposób następujący. Gdy użytkownik wchodzi na pierwszy artykuł system "podpowiada" mu artykuły "podobne", powiązane z tym artykułem. W jaki sposób uzyskać takie powiązane artykuły? Jedną z metod jest tagowanie czyli oznaczanie artykułów ręcznie. Ale istnieje prostsza metoda a mianowicie TFIDF (TF – term frequency, IDF – inverse document frequency). Posiadając dobre opisy posiadanych artykułów możemy zbudować bazę artykułów podobnych opierając się na analizie częstości występowania pojedynczych słów jak i grup słów. 

A jak to wygląda od strony programistycznej? Posiadając środowisko python z biblioteką sci-kit możemy znów stosować gotowe rozwiązania. 

W pierwszej kolejności tworzymy tzw. Wektoryzer. Do wyboru mamy kilka. Jednym z nich jest TfidfVectorizer czyli wektoryzer implementujący transformację TFIDF radzący sobie z problemem słów występujących często w danym języku. Drugi z nich HashingVectorizer dzięki sztuczce “hashing trick” lepiej radzi sobie z dużymi zbiorami danych. W prezentowanym przykładzie można wybrać dzięki opcji 

```--use-hashing```

czy chcemy korzystać z tego typu wektoryzera czy z TfidfVectorizer

```vectorizer = TfidfVectorizer(analyzer='word', ngram_range=(1, 3), min_df=0, stop_words='english')```

Drugim krokiem jest stworzenie macierzy "częstości" występowania poszczególnych słów

```tfidf_matrix = vectorizer.fit_transform(ds['description'].values.astype('U'))```

I w końcu obliczenie podobieństw opisów poszczególnych artykułów

```cosine_similarities = linear_kernel(tfidf_matrix, tfidf_matrix)```

I to wszystko. Reszta to pobranie danych i zapisanie ich w bazie Redis celem szybszego wykorzystania.



### Aby lepiej zrozumieć cykl postępowania przedstawię prosty przykład
1. Posiadamy 4 dokumenty

```
corpus = [
    (1, 'This is the first document.'),
    (2, 'This is the second second document.'),
    (3, 'And the third one.'),
    (4, 'Is this the first document?'),
]
```

2. Tworzymy z niego pandas DataFrame

```
labels = ['id', 'description']
ds = pd.DataFrame.from_records(corpus, columns=labels)
```

3. Tworzymy wektoryzer TFIDF który pozwoli zanalizować nasze dokumenty

```
vectorizer = TfidfVectorizer(analyzer='word', ngram_range=(1, 2), min_df=0, stop_words='english')
```

4. Tworzymy macierz TFIDF która jest niczym innym jak oznaczeniem występowania poszczególnych słów i grup słów w poszczególnych dokumentach

```
tfidf_matrix = vectorizer.fit_transform(ds['description'].values.astype('U'))
```

Po tym kroku mam już słownik słów
```
>>> vectorizer.get_feature_names()
[u'document', u'second', u'second document', u'second second']
```

Czyli będziemy operować na 4 zbiorach słów jak jest to pokazane powyżej. Macierz tfidf_matrix bedzie zawierała rozkład grup słów w poszczególnych dokumentach

```
>>> tfidf_matrix.toarray()
array([[ 1.        ,  0.        ,  0.        ,  0.        ],
       [ 0.25215917,  0.79011212,  0.39505606,  0.39505606],
       [ 0.        ,  0.        ,  0.        ,  0.        ],
       [ 1.        ,  0.        ,  0.        ,  0.        ]])
```

Dokument 1 zawiera jedynie pierwsze słowo z listy dlatego posiada liczbę większą od 0 jedynie na pierwszej pozycji. Dokument 2 zawiera wszystkie 4 grupy dlatego posiada niezerowe wszystkie 4 pozycje. Dokument 3 nie zawiera żadnych wiec posiada zera na wszystkich 4 pozycjach. I w końcu dokument 4 posiada podobnie jak dokument 1 jedynie pierwsze słowo więc można przypuszczać, że dokumenty 1 i 4 będą identyczne.
Aby uzyskać macierz podobieństw należy określić jak odległe od siebie są poszczególne wektory. Do tego celu używamy funkcji linear_kernel

```
cosine_similarities = linear_kernel(tfidf_matrix, tfidf_matrix)
```

która robi nic innego jak oblicza L2-norm w przestrzeni Euklidesowej czyli pierwiastek z sumy kwadratu różnic poszczególnych wektorów

![1/20](http://latex.codecogs.com/gif.latex?%5Cinline%20d%28%5Bx1%2C%20x2%2C%20.%20.%20.%20%2C%20xn%5D%2C%20%5By1%2C%20y2%2C%20.%20.%20.%20%2C%20yn%5D%29%20%3D%20%5Csqrt%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%20%28%20xi-yi%20%5Cright%20%29%5E%7B2%7D%7D)

a tak wygląda to w naszym przypadku

```
>>> cosine_similarities
array([[ 1.        ,  0.25215917,  0.        ,  1.        ],
       [ 0.25215917,  1.        ,  0.        ,  0.25215917],
       [ 0.        ,  0.        ,  0.        ,  0.        ],
       [ 1.        ,  0.25215917,  0.        ,  1.        ]])
```

Czyli dokument 1 i 4 są wg. naszej miary identyczne co wydaje się być jak najbardziej prawdziwe ponieważ pierwszy to 'This is the first document.' a czwarty 'Is this the first document?' Dokument 3 nie jest podobny do żadnego innego ponieważ nie posiada żadnego słowa które występuje również w innych dokumentach (pomijając angielskie "stop words"). Drugi dokument jest podobny w równym stopniu z dokumentem 1 jak i 4.

Posiadając tak obliczone miary podobieństwa reszta zadania jest już jedynie pobraniem miar z poszczególnych kolumn lub wierszy (macierz jest symetryczna), usunięcie wartości z przekątnej (dokument zawsze jest podobny sam do siebie) i posegregowanie dokumentów wg miary podobieństwa. Voilà! Gotowe. 

Pozostaje zapisać dane w bazie i mamy dostęp do artykułów podobnych w naszym oprogramowaniu np. sklepie internetowym
