# Content Based Recommender

W projekcie [CollaborativeFilteringRecommender](https://github.com/jacekrozwadowski/CollaborativeFilteringRecommender) dowiedzieliśmy się jak przy użyciu Sparka stworzyć system rekomendacji produktów. Warunkiem jednak było posiadanie zebranych informacji na temat preferencji użytkownika. 

Co jednak gdy takich danych nie posiadamy? Czy istnieje sposób na stworzenie systemu rekomendacji? Jest to tzw. “cold start problem” i można go rozwiązać w sposób następujący. Gdy użytkownik wchodzi na pierwszy artykuł system "podpowiada" mu artykuły "podobne", powiązane z tym artykułem. W jaki sposób uzyskać takie powiązane artykuły? Jedną z metod jest tagowanie czyli oznaczanie artykułów ręcznie. Ale istnieje prostsza metoda a mianowicie TFIDF (TF – term frequency, IDF – inverse document frequency). Posiadając dobre opisy posiadanych artykułów możemy zbudować bazę artykułów podobnych opierając się na analizie częstości występowania pojedynczych słów jak i grup słów. 

A jak to wygląda od strony programistycznej? Posiadając środowisko python z biblioteką sci-kit możemy znów stosować gotowe rozwiązania. 