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

![Schemat bazy danych](Projekt_PBD_gr_3-2025-01-07_22-24.png)

---

### 2. Opis poszczególnych tabel

### Tabela: Students

- **Kod DDL:**

```sql
CREATE TABLE Students (
    StudentID int NOT NULL,
    Name nvarchar(20) NOT NULL,
    Surname nvarchar(30) NOT NULL,
    Email nvarchar(100) NOT NULL,
    Phone nvarchar(20) NOT NULL,
    Address nvarchar(100) NOT NULL,
    City nvarchar(58) NOT NULL,
    PostalCode varchar(15) NOT NULL,
    Country nvarchar(30) NOT NULL,
    CONSTRAINT Students_pk PRIMARY KEY (StudentID)
);
```

- **Opis**
  Tabela przechowuje informacje o uczestnikach platformy.

### Tabela: Courses

- **Kod DDL:**

```sql
CREATE TABLE Courses (
    CourseID int NOT NULL,
    CourseName nvarchar(30) NOT NULL,
    CourseDescription nvarchar(100) NOT NULL,
    Price money NOT NULL,
    CONSTRAINT Courses_pk PRIMARY KEY (CourseID)
);
```

- **Opis**
  Tabela przechowuje informacje o dostępnych kursach.

### Tabela: Webinars

- **Kod DDL:**

```sql
CREATE TABLE Webinars (
    WebinarID int NOT NULL,
    LecturerID int NOT NULL,
    TranslatorID int NULL,
    WebinarName nvarchar(50) NOT NULL,
    Link nvarchar(60) NOT NULL,
    WebinarDate datetime NOT NULL,
    WebinarDuration time(0) NOT NULL,
    Price money NOT NULL,
    CONSTRAINT Webinars_pk PRIMARY KEY (WebinarID)
);
```

- **Opis**
  Tabela przechowuje informacje o dostępnych webinarach.

### Tabela: Orders

- **Kod DDL:**

```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    StudentID int NOT NULL,
    OrderDate datetime NOT NULL,
    PaymentStatus nvarchar(20) NOT NULL,
    PaymentLink nvarchar(max) NOT NULL,
    CONSTRAINT Orders_pk PRIMARY KEY (OrderID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach użytkowników.

### Tabela: Lecturers

- **Kod DDL:**

```sql
CREATE TABLE Lecturers (
    LecturerID int NOT NULL,
    Name nvarchar(20) NOT NULL,
    Surname nvarchar(30) NOT NULL,
    Email nvarchar(100) NOT NULL,
    Phone nvarchar(20) NOT NULL,
    Address nvarchar(100) NOT NULL,
    City nvarchar(58) NOT NULL,
    PostalCode varchar(15) NOT NULL,
    Country nvarchar(30) NOT NULL,
    CONSTRAINT Lecturers_pk PRIMARY KEY (LecturerID)
);
```

- **Opis**
  Tabela przechowuje informacje o wykładowcach.

  ### Tabela: Translators

- **Kod DDL:**

```sql
CREATE TABLE Translators (
    TranslatorID int NOT NULL,
    Name nvarchar(20) NOT NULL,
    Surname nvarchar(30) NOT NULL,
    Email nvarchar(100) NOT NULL,
    Phone nvarchar(20) NOT NULL,
    Address nvarchar(100) NOT NULL,
    City nvarchar(58) NOT NULL,
    PostalCode varchar(15) NOT NULL,
    Country nvarchar(30) NOT NULL,
    Language nvarchar(30) NOT NULL,
    CONSTRAINT Translators_pk PRIMARY KEY (TranslatorID)
);
```

- **Opis**
  Tabela przechowuje informacje o tłumaczach.

  ### Tabela: CoursesModules

- **Kod DDL:**

```sql
CREATE TABLE CoursesModules (
    ModuleID int NOT NULL,
    CourseID int NOT NULL,
    ModuleName nvarchar(50) NOT NULL,
    ModuleDescription nvarchar(100) NOT NULL,
    LecturerID int NOT NULL,
    TranslatorID int NULL,
    Date datetime NOT NULL,
    CONSTRAINT CoursesModules_pk PRIMARY KEY (ModuleID)
);
```

- **Opis**
  Tabela przechowuje informacje o modułach wchodzących w skład kursów.

  ### Tabela: Studies

- **Kod DDL:**

```sql
CREATE TABLE Studies (
    StudiesID int NOT NULL,
    ProductName nvarchar(max) NOT NULL,
    MaximumParticipants int NOT NULL,
    NumberOfModules int NOT NULL,
    NumberOfReunions int NOT NULL,
    Price money NOT NULL,
    ReleaseDate datetime NOT NULL,
    CONSTRAINT Studies_pk PRIMARY KEY (StudiesID)
);
```

- **Opis**
  Tabela przechowuje informacje o programach studiów.

  ### Tabela: WebinarsDetails

- **Kod DDL:**

```sql
CREATE TABLE WebinarsDetails (
    WebinarID int NOT NULL,
    StudentID int NOT NULL,
    CONSTRAINT WebinarsDetails_pk PRIMARY KEY (WebinarID)
);
```

- **Opis**
  Tabela przechowuje informacje o uczestnikach zapisanych na webinary.

  ### Tabela: StudyMeeting

- **Kod DDL:**

```sql
CREATE TABLE StudyMeeting (
    MeetingID int NOT NULL,
    SubjectID int NOT NULL,
    Room nvarchar(12) NOT NULL,
    Date datetime NOT NULL,
    Price money NOT NULL,
    DurationTime time(0) NOT NULL,
    TypeID int NOT NULL,
    Limit int NULL,
    Link nvarchar(100) NULL,
    CONSTRAINT StudyMeeting_pk PRIMARY KEY (MeetingID)
);
```

- **Opis**
  Tabela przechowuje informacje o spotkaniach w ramach studiów.

  ### Tabela: CourseDetails

- **Kod DDL:**

```sql
CREATE TABLE CourseDetails (
    CourseID int NOT NULL,
    StudentID int NOT NULL,
    CONSTRAINT CourseDetails_pk PRIMARY KEY (CourseID)
);
```

- **Opis**
  Tabela przechowuje informacje o zapisach studentów na kursy.

  ### Tabela: CourseModulesDetails

- **Kod DDL:**

```sql
CREATE TABLE CourseModulesDetails (
    ModuleID int NOT NULL,
    StudentID int NOT NULL,
    Presence bit NOT NULL,
    CONSTRAINT CourseModulesDetails_pk PRIMARY KEY (ModuleID)
);
```

- **Opis**
  Tabela przechowuje informacje o obecności studentów na modułach kursów.

  ### Tabela: CoursesOrderDetails

- **Kod DDL:**

```sql
CREATE TABLE CoursesOrderDetails (
    ConnectionID int NOT NULL,
    CourseID int NOT NULL,
    OrderID int NOT NULL,
    CONSTRAINT CoursesOrderDetails_pk PRIMARY KEY (ConnectionID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach kursów.

  ### Tabela: ExamDetails

- **Kod DDL:**

```sql
CREATE TABLE ExamDetails (
    ExamID int NOT NULL,
    StudentID int NOT NULL,
    Passed bit NOT NULL,
    CONSTRAINT ExamDetails_pk PRIMARY KEY (ExamID)
);
```

- **Opis**
  Tabela przechowuje informacje o wynikach egzaminów studentów..

  ### Tabela: Exams

- **Kod DDL:**

```sql
CREATE TABLE Exams (
    ExamID int NOT NULL,
    StudiesID int NOT NULL,
    ExamDate datetime NOT NULL,
    CONSTRAINT Exams_pk PRIMARY KEY (ExamID)
);
```

- **Opis**
  Tabela przechowuje informacje o egzaminach organizowanych w ramach studiów.

  ### Tabela: InternshipDetails

- **Kod DDL:**

```sql
CREATE TABLE InternshipDetails (
    InternshipID int NOT NULL,
    StudentID int NOT NULL,
    Completed bit NOT NULL,
    CONSTRAINT InternshipDetails_pk PRIMARY KEY (InternshipID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach kursów.

  ### Tabela: Internships

- **Kod DDL:**

```sql
CREATE TABLE Internships (
    InternshipID int NOT NULL,
    StudiesID int NOT NULL,
    StartDate date NOT NULL,
    CONSTRAINT Internships_pk PRIMARY KEY (InternshipID)
);
```

- **Opis**
  Tabela przechowuje informacje o praktykach związanych z programami studiów.

  ### Tabela: MeetingAttendance

- **Kod DDL:**

```sql
CREATE TABLE MeetingAttendance (
    MeetingID int NOT NULL,
    StudentID int NOT NULL,
    Attendance bit NOT NULL,
    CONSTRAINT MeetingAttendance_pk PRIMARY KEY (MeetingID)
);
```

- **Opis**
  Tabela przechowuje informacje o obecności studentów na spotkaniach.

  ### Tabela: MeetingType

- **Kod DDL:**

```sql
CREATE TABLE MeetingType (
    TypeID int NOT NULL,
    TypeName nvarchar(50) NOT NULL,
    CONSTRAINT MeetingType_pk PRIMARY KEY (TypeID)
);
```

- **Opis**
  Tabela przechowuje informacje o typach spotkań.

  ### Tabela: OnlineAsyncModule

- **Kod DDL:**

```sql
CREATE TABLE OnlineAsyncModule (
    ModuleID int NOT NULL,
    Video nvarchar(50) NOT NULL,
    CONSTRAINT OnlineAsyncModule_pk PRIMARY KEY (ModuleID)
);
```

- **Opis**
  Tabela przechowuje informacje o modułach online realizowanych asynchronicznie.

  ### Tabela: OnlineSyncModule

- **Kod DDL:**

```sql
CREATE TABLE OnlineSyncModule (
    ModuleID int NOT NULL,
    Link nvarchar(50) NOT NULL,
    CONSTRAINT OnlineSyncModule_pk PRIMARY KEY (ModuleID)
);
```

- **Opis**
  Tabela przechowuje informacje o modułach online realizowanych synchronicznie.

  ### Tabela: SingleMeetingsOrderDetails

- **Kod DDL:**

```sql
CREATE TABLE SingleMeetingsOrderDetails (
    ConnectionID int NOT NULL,
    OrderID int NOT NULL,
    MeetingID int NOT NULL,
    CONSTRAINT SingleMeetingsOrderDetails_pk PRIMARY KEY (ConnectionID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach na pojedyncze spotkania.

  ### Tabela: StationaryModule

- **Kod DDL:**

```sql
CREATE TABLE StationaryModule (
    ModuleID int NOT NULL,
    Room nvarchar(10) NOT NULL,
    Limit int NOT NULL,
    CONSTRAINT StationaryModule_pk PRIMARY KEY (ModuleID)
);
```

- **Opis**
  Tabela przechowuje informacje o modułach realizowanych stacjonarnie.

  ### Tabela: Subjects

- **Kod DDL:**

```sql
CREATE TABLE Subjects (
    SubjectID int NOT NULL,
    StudiesID int NOT NULL,
    SubjectName nvarchar(50) NOT NULL,
    Language nvarchar(30) NOT NULL,
    LecturerID int NOT NULL,
    TranslatorID int NULL,
    CONSTRAINT Subjects_pk PRIMARY KEY (SubjectID)
);
```

- **Opis**
  Tabela przechowuje informacje o przedmiotach w ramach studiów.

  ### Tabela: SubjectsDetails

- **Kod DDL:**

```sql
CREATE TABLE SubjectsDetails (
    SubjectID int NOT NULL,
    StudentID int NOT NULL,
    CONSTRAINT SubjectsDetails_pk PRIMARY KEY (SubjectID)
);
```

- **Opis**
  Tabela przechowuje informacje o uczestnikach zapisanych na przedmioty.

  ### Tabela: WebinarsOrderDetails

- **Kod DDL:**

```sql
CREATE TABLE WebinarsOrderDetails (
    ConnectionID int NOT NULL,
    WebinarID int NOT NULL,
    OrderID int NOT NULL,
    CONSTRAINT WebinarsOrderDetails_pk PRIMARY KEY (ConnectionID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach na webinary.

  ### Tabela: StudiesOrderDetails

- **Kod DDL:**

```sql
CREATE TABLE StudiesOrderDetails (
    ConnectionID int NOT NULL,
    OrderID int NOT NULL,
    StudiesID int NOT NULL,
    Price money NOT NULL,
    CONSTRAINT StudiesOrderDetails_pk PRIMARY KEY (ConnectionID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach związanych z programami studiów.

  ## 3. Widoki, procedury/funkcje, triggery

  ### 1. Widoki

  #### Widok: FinancialReport

- **Kod widoku:**

```sql
CREATE VIEW FinancialReport AS
SELECT
    'Webinar' AS Type,
    W.WebinarName AS Name,
    SUM(WOD.Price) AS Revenue
FROM
    Webinars W
    INNER JOIN WebinarsOrderDetails WOD ON W.WebinarID = WOD.WebinarID
GROUP BY
    W.WebinarName

UNION ALL

SELECT
    'Course' AS Type,
    C.CourseName AS Name,
    SUM(COD.Price) AS Revenue
FROM
    Courses C
    INNER JOIN CoursesOrderDetails COD ON C.CourseID = COD.CourseID
GROUP BY
    C.CourseName

UNION ALL

SELECT
    'Studies' AS Type,
    S.ProductName AS Name,
    SUM(SOD.Price) AS Revenue
FROM
    Studies S
    INNER JOIN StudiesOrderDetails SOD ON S.StudiesID = SOD.StudiesID
GROUP BY
    S.ProductName;
```

- **Opis**
  Widok pozwala generować raport finansowy, pokazując przychody z webinarów, kursów i studiów.

#### Widok: Debtors

- **Kod widoku:**

```sql
CREATE VIEW Debtors AS
SELECT
    O.OrderID,
    S.StudentID,
    S.Name AS StudentName,
    S.Surname AS StudentSurname,
    O.PaymentStatus
FROM
    Orders O
    INNER JOIN Students S ON O.StudentID = S.StudentID
WHERE
    O.PaymentStatus <> 'Not Completed';
```

- **Opis**
  Widok generuje listę osób, które nie uiściły pełnej opłaty za zamówione usługi.

#### Widok: AttendanceReport

- **Kod widoku:**

```sql
CREATE VIEW AttendanceReport AS
SELECT
    M.MeetingID,
    SM.SubjectID,
    SM.Room,
    COUNT(MA.StudentID) AS PresentStudents,
    (CAST(COUNT(MA.StudentID) AS FLOAT) / (SM.Limit * 1.0)) * 100 AS AttendancePercentage
FROM
    StudyMeeting SM
    LEFT JOIN MeetingAttendance MA ON SM.MeetingID = MA.MeetingID
GROUP BY
    M.MeetingID, SM.SubjectID, SM.Room, SM.Limit;
```

- **Opis**
  Widok generuje raport frekwencji na zakończonych spotkaniach, pokazując procentową obecność studentów.

#### Widok: FutureEvents

- **Kod widoku:**

```sql
CREATE VIEW FutureEvents AS
SELECT
    'Webinar' AS EventType,
    W.WebinarName AS EventName,
    W.WebinarDate AS EventDate,
    'Online' AS Mode
FROM
    Webinars W
WHERE
    W.WebinarDate > GETDATE()

UNION ALL

SELECT
    'Course' AS EventType,
    C.CourseName AS EventName,
    CM.Date AS EventDate,
    CASE
        WHEN SM.Room IS NOT NULL THEN 'Stacjonarne'
        ELSE 'Online'
    END AS Mode
FROM
    CoursesModules CM
    INNER JOIN Courses C ON CM.CourseID = C.CourseID
    LEFT JOIN StationaryModule SM ON CM.ModuleID = SM.ModuleID
WHERE
    CM.Date > GETDATE();
```

- **Opis**
  Widok generuje listę przyszłych wydarzeń (webinary, kursy), wraz z datą i trybem realizacji (online/stacjonarnie).

#### Widok: DoubleBooking

- **Kod widoku:**

```sql
CREATE VIEW DoubleBooking AS
SELECT
    S.StudentID,
    S.Name,
    S.Surname,
    E1.EventName AS Event1,
    E1.EventDate AS Event1Date,
    E2.EventName AS Event2,
    E2.EventDate AS Event2Date
FROM
    (
        SELECT
            'Webinar' AS EventType,
            WD.StudentID,
            W.WebinarName AS EventName,
            W.WebinarDate AS EventDate
        FROM
            WebinarsDetails WD
            INNER JOIN Webinars W ON WD.WebinarID = W.WebinarID

        UNION ALL

        SELECT
            'Course' AS EventType,
            CD.StudentID,
            C.CourseName AS EventName,
            CM.Date AS EventDate
        FROM
            CourseDetails CD
            INNER JOIN CoursesModules CM ON CD.CourseID = CM.CourseID
            INNER JOIN Courses C ON CM.CourseID = C.CourseID
    ) E1
    INNER JOIN (
        SELECT
            'Webinar' AS EventType,
            WD.StudentID,
            W.WebinarName AS EventName,
            W.WebinarDate AS EventDate
        FROM
            WebinarsDetails WD
            INNER JOIN Webinars W ON WD.WebinarID = W.WebinarID

        UNION ALL

        SELECT
            'Course' AS EventType,
            CD.StudentID,
            C.CourseName AS EventName,
            CM.Date AS EventDate
        FROM
            CourseDetails CD
            INNER JOIN CoursesModules CM ON CD.CourseID = CM.CourseID
            INNER JOIN Courses C ON CM.CourseID = C.CourseID
    ) E2 ON E1.StudentID = E2.StudentID
WHERE
    E1.EventDate = E2.EventDate
    AND E1.EventName <> E2.EventName;
```

- **Opis**
  Widok generuje listę osób zapisanych na co najmniej dwa wydarzenia, które czasowo kolidują.
