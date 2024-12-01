# Podstawy Baz Danych Projekt

**Imiona i nazwiska osób:**

- Aleksander Domagała
- Mateusz Nowak
- Szymon Semeńczuk

---

## 1. Wymagania i funkcje systemu

### Aktorzy:

- Uczestnicy
- Dydaktycy
- Księgowy
- Administrator
- Tłumacz
- System płatności

---

### Wymagania funkcjonalne systemu:

- Tworzenie konta na platformie z odpowiednimi uprawnieniami + wszystko z tym związane (zapomnienie hasła, przypomnienie loginu)
- Logowanie się na platformę
- Tworzenie webinarów/kursów/programów studiów
- Harmonogram
- Możliwość zapisania się na webinar/kurs/studia
- Nagrywanie i udostępnianie webinarów/kursów
- Obsługa transakcji (dodawanie produktów do koszyka i płatności, możliwość wpłaty zaliczki, obsługa wyjątków)
- Generowanie raportów: finansowych, listy dłużników, o osobach uczęstniczących w kursach, frekwencji na zakończonych wydarzeniach, lista obecności dla każdego szkolenia, kolizji użytkowników
- Ograniczenie limitu miejsc
- Możliwość kontaktu pomiędzy użytkownikami
- Obsługa dyplomów

---

### Uprawnienia użytkowników:

#### Uczestnik:

- Stworzenie konta
- Zalogowanie się
- Zapisanie się na kurs/webinar/studia
- Płatność
- Dostęp do harmonogramu
- Odrabianie zajęć
- Rezygnacja z uczestnictwa
- Dodawanie wybranych produktów do koszyka
- Wysyłanie/odbieranie wiadomości od innych użytkowników

---

#### Dydaktyk:

- Stworzenie konta
- Zalogowanie się
- Dostęp do harmonogramu
- Otrzymanie przydziału na konkretne zajęcia/webinar
- Generowanie listy obecności
- Możliwość zaznaczenia swojej nieobecności
- Wystawianie ocen/zaliczenia modułu
- Wysyłanie/odbieranie wiadomości od innych użytkowników

---

#### Księgowy:

- Stworzenie konta
- Zalogowanie się
- Obsługa płatności
- Generowanie raportów finansowych
- Obsługa dłużników
- Obsługa wyjątkowych sytuacji związanych z płatnościami

---

#### Administrator:

- Tworzenie/usuwanie kursów/webinarów/studiów
- Stworzenie konta
- Zalogowanie się
- Wysyłanie/odbieranie wiadomości od innych użytkowników
- Obsługa wynagrodzeń dla pracowników
- Usuwanie uczestników z kursów/webinarów/studiów
- Tworzenie i modyfikacja harmonogramu
- Tworzenie syllabusu
- Obsługa sytuacji indywidualnych (np. zgoda na płatność odroczoną dla stałych klientów)
- Wystawianie dyplomów

---

#### Tłumacz:

- Może to być system tłumaczenia, albo osoba
- Stworzenie konta
- Zalogowanie się
- Dostęp do harmonogramu

---

#### System płatności:

- Obsługa płatności za usługi

---

## 2. Baza danych

### 1. Schemat bazy danych

Poniżej znajduje się schemat bazy danych:

![Schemat bazy danych](./Zrzut%20ekranu%202024-12-1%20o%2019.00.39.png)
