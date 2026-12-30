# Zamówienia z maila i załącznika PDF (prototyp portfolio)

Prototyp procesu i logiki zaprojektowany i testowany przez Oleksandra
Shalyapina z pomocą sztucznej inteligencji. Dane klienta są fikcyjne.

## Problem
Handlowiec dostaje zamówienia mailem: treść wątku, załączniki PDF,
nazwy produktów pisane po ludzku. Ręczne przepisywanie do ERP trwa
i rodzi błędy.

## Co robi
1. Handlowiec forwarduje wątek na dedykowany adres.
2. System odczytuje treść maila i tekst z załącznika PDF.
3. Rozpoznaje klienta, pozycje, ilości i termin dostawy.
4. Dopasowuje pozycje do indeksów towarowych katalogu z progiem
   pewności 0,8. Pozycja poniżej progu trafia na listę wyjątków.
5. Przygotowuje dokument roboczy zamówienia. Nic nie zapisuje się
   na stałe bez zatwierdzenia handlowca (human-in-the-loop).

## Zasady bezpieczeństwa i prywatności
- Dane klientów i ceny nie trenują publicznych modeli; przetwarzanie
  w UE, API z wyłączonym treningiem, umowa powierzenia.
- Klient ma dostęp do kodu i kont: workflow na koncie klienta, jego
  klucze API, eksport i dokumentacja przy odbiorze.
- Opieka po wdrożeniu w abonamencie: monitoring, alerty, poprawki
  dopasowań, miesięczny raport wyjątków.

## Dowód testu
Workflow przetestowany na własnym koncie n8n — wszystkie węzły wykonane
poprawnie:

![Workflow n8n po teście](zrzut-test-n8n.png)

Dokument roboczy: cement 40, klej 15, grunt 10, status do zatwierdzenia
przez handlowca. Pierwszy test wykrył błąd ilości (system brał „25 kg"
z nazwy jako ilość); po poprawce logiki ponowny test dał poprawne ilości.

![Dokument roboczy zamówienia](zrzut-dokument-roboczy.png)

## Test
Przykład: Hurtownia BudMax, 4 pozycje w mailu i PDF. Oczekiwany wynik
w `oczekiwany-wynik.json`: 3 pozycje dopasowane automatycznie,
taśma uszczelniająca na liście wyjątków (pewność 0,62), dokument
roboczy do zatwierdzenia.

## Pliki
- `workflow-zamowienie-mail-pdf.json` — workflow n8n do importu
- `przykladowy-mail-z-pdf.json` — przykładowy mail z tekstem PDF
- `katalog-indeksow.json` — fikcyjny katalog indeksów
- `oczekiwany-wynik.json` — oczekiwany dokument roboczy
- `przypadki-testowe.md` — scenariusze testowe

## Umiejętności pokazane w projekcie
n8n, webhooki i JSON, ekstrakcja danych z maila i PDF, dopasowanie
pozycji do katalogu, próg pewności i lista wyjątków, human-in-the-loop.
Kursy: Genius.Space „Tworzenie AI agentów" (moduły 3 i 6).
