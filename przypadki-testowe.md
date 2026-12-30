# Przypadki testowe — zamówienia z maila i PDF

1. Mail z 4 pozycjami i załącznikiem PDF: 3 pozycje dopasowane,
   taśma na liście wyjątków, dokument roboczy.
2. Pozycja tylko w PDF, brak w treści maila: system czyta załącznik
   i dodaje pozycję ze źródłem „zalacznik_pdf".
3. Nazwa produktu niejednoznaczna: pewność poniżej 0,8, wyjątek
   do weryfikacji, nic nie zgaduje.
4. Brak ilości przy pozycji: wyjątek, handlowiec uzupełnia.
5. Klient nieznany w katalogu: dokument roboczy z flagą do sprawdzenia.
6. Duplikat forwardu tego samego wątku: system zgłasza możliwe
   powtórzenie zamiast tworzyć drugie zamówienie.
