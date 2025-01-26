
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

![Schemat bazy danych](Projekt_PBD_gr_3-2025-01-24_22-38.png)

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
ALTER TABLE Students
ADD CONSTRAINT CK_Students_Email_Valid
    CHECK (Email LIKE '%@%.%');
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
    Price money NOT NULL CHECK (Price>=0),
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
    Price money NOT NULL CHECK (Price>=0),
    CONSTRAINT Webinars_pk PRIMARY KEY (WebinarID),
    CONSTRAINT Webinars_Lecturers FOREIGN KEY (LecturerID)
        REFERENCES Lecturers (LecturerID)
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
    CONSTRAINT Orders_pk PRIMARY KEY (OrderID),
    CONSTRAINT Orders_Students FOREIGN KEY (StudentID)
        REFERENCES Students (StudentID)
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
    Email nvarchar(100) NOT NULL CHECK (Email LIKE '%@%.%'),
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
    Email nvarchar(100) NOT NULL CHECK (Email LIKE '%@%.%'),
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
    CONSTRAINT CoursesModules_pk PRIMARY KEY (ModuleID),

    CONSTRAINT CoursesModules_Courses FOREIGN KEY (CourseID)
        REFERENCES Courses (CourseID),

    CONSTRAINT CoursesModules_Lecturers FOREIGN KEY (LecturerID)
        REFERENCES Lecturers (LecturerID),

    CONSTRAINT CoursesModules_Translators FOREIGN KEY (TranslatorID)
        REFERENCES Translators (TranslatorID)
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
    Price money NOT NULL CHECK (Price>=0),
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
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID),
    FOREIGN KEY (LecturerID) REFERENCES Lecturers (LecturerID)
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
    Price money NOT NULL CHECK (Price>=0),
    DurationTime time(0) NOT NULL,
    TypeID int NOT NULL,
    Limit int NULL,
    Link nvarchar(100) NULL,
    CONSTRAINT StudyMeeting_pk PRIMARY KEY (MeetingID),
    CONSTRAINT StudyMeeting_MeetingType FOREIGN KEY (TypeID)
        REFERENCES MeetingType (TypeID),
    CONSTRAINT StudyMeeting_Subjects FOREIGN KEY (SubjectID)
        REFERENCES Subjects (SubjectID)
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
    FOREIGN KEY (CourseID) REFERENCES Courses (CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)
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
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)z
    FOREIGN KEY (ModuleID) REFERENCES CoursesModules (ModuleID)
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
    CONSTRAINT CoursesOrderDetails_pk PRIMARY KEY (ConnectionID),
    FOREIGN KEY (CourseID) REFERENCES Courses (CourseID),
    FOREIGN KEY (OrderID) REFERENCES Orders (OrderID)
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
    FOREIGN KEY (ExamID) REFERENCES Exams (ExamID),
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)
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
    CONSTRAINT Exams_pk PRIMARY KEY (ExamID),
    FOREIGN KEY (StudiesID) REFERENCES Studies (StudiesID)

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
    FOREIGN KEY (InternshipID) REFERENCES Internships (InternshipID),
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)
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
    CONSTRAINT Internships_pk PRIMARY KEY (InternshipID),
    FOREIGN KEY (StudiesID) REFERENCES Studies (StudiesID)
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
    FOREIGN KEY (MeetingID) REFERENCES StudyMeeting (MeetingID),
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)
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
    CONSTRAINT OnlineAsyncModule_pk PRIMARY KEY (ModuleID),
    FOREIGN KEY (ModuleID) REFERENCES CoursesModules (ModuleID)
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
    CONSTRAINT OnlineSyncModule_pk PRIMARY KEY (ModuleID),
    FOREIGN KEY (ModuleID) REFERENCES CoursesModules (ModuleID)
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
    CONSTRAINT SingleMeetingsOrderDetails_pk PRIMARY KEY (ConnectionID),
    FOREIGN KEY (OrderID) REFERENCES Orders (OrderID),
    FOREIGN KEY (MeetingID) REFERENCES StudyMeeting (MeetingID)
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
    CONSTRAINT StationaryModule_pk PRIMARY KEY (ModuleID),
    FOREIGN KEY (ModuleID) REFERENCES CoursesModules (ModuleID)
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
    CONSTRAINT Subjects_pk PRIMARY KEY (SubjectID),
    FOREIGN KEY (StudiesID) REFERENCES Studies (StudiesID),
    FOREIGN KEY (LecturerID) REFERENCES Lecturers (LecturerID),
    FOREIGN KEY (TranslatorID) REFERENCES Translators (TranslatorID)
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
    FOREIGN KEY (SubjectID) REFERENCES Subjects (SubjectID),
    FOREIGN KEY (StudentID) REFERENCES Students (StudentID)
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
    CONSTRAINT WebinarsOrderDetails_pk PRIMARY KEY (ConnectionID),
    FOREIGN KEY (WebinarID) REFERENCES Webinars (WebinarID),
    FOREIGN KEY (OrderID) REFERENCES Orders (OrderID)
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
    Price money NOT NULL CHECK (Price>=0),
    CONSTRAINT StudiesOrderDetails_pk PRIMARY KEY (ConnectionID),
    FOREIGN KEY (StudiesID) REFERENCES Studies (StudiesID),
    FOREIGN KEY (OrderID) REFERENCES Orders (OrderID)
);
```

- **Opis**
  Tabela przechowuje informacje o zamówieniach związanych z programami studiów.

  ## 3. Widoki, procedury/funkcje, triggery

### 1. Widoki (Autor: Aleksander Domagała)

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

  #### Widok: FinancialReport

- **Kod widoku:**

```sql CREATE VIEW FinancialReport AS
SELECT w.WebinarID    AS ID,
           w.WebinarName  AS Name,
           o.OrderDate,
           'Webinar'      AS Type,
           SUM(wod.Price) AS TotalIncome
    FROM Webinars w
             JOIN WebinarsOrderDetails wod ON w.WebinarID = wod.WebinarID
             JOIN Orders o ON wod.OrderID = o.OrderID
    WHERE o.PaymentStatus = 'Completed'
    GROUP BY w.WebinarID, w.WebinarName, o.OrderDate
    UNION ALL
    SELECT c.CourseID     AS ID,
           c.CourseName   AS Name,
           o.OrderDate,
           'Course'       AS Type,
           SUM(cod.Price) AS TotalIncome
    FROM Courses c
             JOIN CoursesOrderDetails cod ON c.CourseID = cod.CourseID
             JOIN Orders o ON cod.OrderID = o.OrderID
    WHERE o.PaymentStatus = 'Completed'
    GROUP BY c.CourseID, c.CourseName, o.OrderDate
    UNION ALL
    SELECT s.StudiesID                        AS ID,
           s.ProductName                      AS Name,
           o.OrderDate,
           'Study'                            AS Type,
           SUM(sod.Price) +
           (SELECT COALESCE(SUM(sm.Price), 0)
            FROM StudyMeeting sm
                     JOIN Subjects sb ON sm.SubjectID = sb.SubjectID
            WHERE sb.StudiesID = s.StudiesID) AS TotalIncome
    FROM Studies s
             JOIN StudiesOrderDetails sod ON s.StudiesID = sod.StudiesID
             JOIN Orders o ON sod.OrderID = o.OrderID
    WHERE o.PaymentStatus = 'Completed'
    GROUP BY s.StudiesID, s.ProductName, o.OrderDate
```

- **Opis**
  Generuje zestawienie przychodów ze wszystkich produktów

  #### Widok: StudiesFinancialReport

- **Kod widoku:**

```sql
CREATE VIEW StudiesFinancialReport AS
SELECT ID AS 'Study ID', Name,OrderDate, TotalIncome
FROM FINANCIAL_REPORT
WHERE Type = 'Study'
```

- **Opis**
  Generuje zestawienie przychodów ze studiów

  #### Widok: WebinarsFinancialReport

- **Kod widoku:**

```sql
CREATE VIEW WebinarsFinancialReport AS
SELECT ID AS 'Webinar ID', Name,OrderDate, TotalIncome
FROM FINANCIAL_REPORT
WHERE Type = 'Webinar'
```

- **Opis**
  Generuje zestawienie przychodów z webinarów

  #### Widok: CoursesFinancialReport

- **Kod widoku:**

```sql
CREATE VIEW CoursesFinancialReport AS
SELECT ID AS 'Course ID', Name,OrderDate, TotalIncome
FROM FINANCIAL_REPORT
WHERE Type = 'Course'
```

- **Opis**
  Generuje zestawienie przychodów z kursów

  #### Widok: NumberOfPeopleRegisteredForFutureEvents

- **Kod widoku:**

```sql
CREATE VIEW NumberOfPeopleRegisteredForFutureEvents AS
SELECT
    w.WebinarID AS ID,
    w.WebinarName AS Name,
    COUNT(*) AS NumberOfParticipants,
    'Webinar' AS Type,
    'Online' AS Location
FROM
    Webinars w
    JOIN WebinarsDetails wd ON w.WebinarID = wd.WebinarID
WHERE
    w.WebinarDate > GETDATE()
GROUP BY
    w.WebinarID, w.WebinarName
UNION ALL
SELECT
    cm.ModuleID AS ID,
    cm.ModuleName AS Name,
    COUNT(cmd.StudentID) AS NumberOfParticipants,
    'Course Module' AS Type,
    CASE WHEN cm.ModuleID IN
        (SELECT smod.ModuleID FROM StationaryModule smod) THEN 'Stationary' ELSE 'Online' END AS Location
FROM
    CourseModules cm
    JOIN CourseModulesDetails cmd ON cm.ModuleID = cmd.ModuleID
WHERE
    cm.Date > GETDATE()
GROUP BY
    cm.ModuleID, cm.ModuleName
UNION ALL
SELECT
    sm.MeetingID AS ID,
    sm.Room AS Name,
    COUNT(DISTINCT ma.StudentID) AS NumberOfParticipants,
    'Study Meeting' AS Type,
    CASE WHEN sm.MeetingID IN
        (SELECT smeet.MeetingID FROM StudyMeeting smeet WHERE smeet.TypeID = 1) THEN 'Stationary' ELSE 'Online' END AS Location
FROM
    StudyMeeting sm
    JOIN MeetingAttendance ma ON sm.MeetingID = ma.MeetingID
WHERE
    sm.Date > GETDATE()
GROUP BY
    sm.MeetingID, sm.Room;
```

- **Opis**
  Raport o liczbie zapisanych osób na przyszłe wydarzenia

  #### Widok: AttendanceReport

- **Kod widoku:**

```sql
CREATE VIEW AttendanceReport AS
SELECT
    ma.MeetingID AS [Event ID],
    sm.Date AS [Event Date],
    s.Name AS [First Name],
    s.Surname AS [Last Name],
    CASE WHEN ma.Attendance = 1 THEN 'Present' ELSE 'Absent' END AS [Presence Information],
    'Study Meeting' AS [Event Type]
FROM
    MeetingAttendance ma
    INNER JOIN StudyMeeting sm ON ma.MeetingID = sm.MeetingID
    INNER JOIN Students s ON ma.StudentID = s.StudentID
WHERE
    sm.Date < GETDATE()
UNION ALL
SELECT
    cmd.ModuleID AS [Event ID],
    cm.Date AS [Event Date],
    s.Name AS [First Name],
    s.Surname AS [Last Name],
    CASE WHEN cmd.Presence = 1 THEN 'Present' ELSE 'Absent' END AS [Presence Information],
    'Course Module' AS [Event Type]
FROM
    CourseModulesDetails cmd
    INNER JOIN CourseModules cm ON cmd.ModuleID = cm.ModuleID
    INNER JOIN Students s ON cmd.StudentID = s.StudentID
WHERE
    cm.Date < GETDATE()
UNION ALL
SELECT
    wd.WebinarID AS [Event ID],
    w.WebinarDate AS [Event Date],
    s.Name AS [First Name],
    s.Surname AS [Last Name],
    'Present' AS [Presence Information],
    'Webinar' AS [Event Type]
FROM
    WebinarsDetails wd
    INNER JOIN Webinars w ON wd.WebinarID = w.WebinarID
    INNER JOIN Students s ON wd.StudentID = s.StudentID
WHERE
    w.WebinarDate < GETDATE();
```

- **Opis**
  Lista obecności na przeszłych wydarzeniach

  #### Widok: StudyMeetingPresenceList

- **Kod widoku:**

```sql
CREATE VIEW StudyMeetingPresenceList AS
SELECT [Event ID] AS 'Study Meeting ID', Date, [First Name], LastName, [Presence information]
FROM AttendanceReport
WHERE [Event type] = 'Study Meeting'
GROUP BY [Event ID], Date, [First Name], LastName, [Presence Information]
```

#### Widok: CourseModulesPresenceList

- **Kod widoku:**

```sql
CREATE VIEW CourseModulesPresenceList AS
SELECT [Event ID] AS 'Course Module ID', Date, [First Name], LastName, [Presence information]
FROM AttendanceReport
WHERE [Event type] = 'Course Module'
GROUP BY [Event ID], Date, [First Name], LastName, [Presence Information]
```

#### Widok: WebinarsPresenceList

- **Kod widoku:**

```sql
CREATE VIEW WebinarsPresenceList AS
SELECT [Event ID] AS 'Webinar ID', Date, [First Name], LastName, [Presence information]
FROM AttendanceReport
WHERE [Event type] = 'Webinar'
GROUP BY [Event ID], Date, [First Name], LastName, [Presence information]
```

#### Widok: AttendanceSummary

- **Kod widoku:**

```sql
CREATE VIEW AttendanceSummary AS
SELECT
    ma.MeetingID AS [Event ID],
    100 * SUM(CAST(ma.Attendance AS INT)) / COUNT(ma.Attendance) AS [% Frequence],
    'Study Meeting' AS [Event Type]
FROM
    MeetingAttendance ma
    INNER JOIN StudyMeeting sm ON ma.MeetingID = sm.MeetingID
WHERE
    sm.Date < GETDATE()
GROUP BY
    ma.MeetingID
UNION
SELECT
    cmd.ModuleID AS [Event ID],
    100 * SUM(CAST(cmd.Presence AS INT)) / COUNT(cmd.Presence) AS [% Frequence],
    'Course Module' AS [Event Type]
FROM
    CourseModulesDetails cmd
    INNER JOIN CourseModules cm ON cmd.ModuleID = cm.ModuleID
WHERE
    cm.Date < GETDATE()
GROUP BY
    cmd.ModuleID
UNION
SELECT
    wd.WebinarID AS [Event ID],
    100 * COUNT() / (SELECT COUNT() FROM Students) AS [% Frequence],
    'Webinar' AS [Event Type]
FROM
    WebinarsDetails wd
    INNER JOIN Webinars w ON wd.WebinarID = w.WebinarID
WHERE
    w.WebinarDate < GETDATE()
GROUP BY
    wd.WebinarID;
```

- **Opis**
  Frekwencja na zakończonych wydarzeniach

  #### Widok: AttendanceSummaryStudyMeeting

- **Kod widoku:**

```sql
CREATE VIEW AttendanceSummaryStudyMeeting AS
SELECT
    [Event ID],
    [% Frequence],
    [Event Type]
FROM
    AttendanceSummary
WHERE
    [Event Type] = 'Study Meeting';
```

#### Widok: AttendanceSummaryCourseModules

- **Kod widoku:**

```sql
CREATE VIEW AttendanceSummaryCourseModules AS
SELECT
    [Event ID],
    [% Frequence],
    [Event Type]
FROM
    AttendanceSummary
WHERE
    [Event Type] = 'Course Module';
```

#### Widok: AttendanceSummaryWebinars

- **Kod widoku:**

```sql
CREATE VIEW AttendanceSummaryWebinars AS
SELECT
    [Event ID],
    [% Frequence],
    [Event Type]
FROM
    AttendanceSummary
WHERE
    [Event Type] = 'Webinar';
```

#### Widok: StudyMeetingSchedule

- **Kod widoku:**

```sql
CREATE VIEW StudyMeetingSchedule AS
SELECT
    s.StudiesID AS [Studies ID],
    sm.MeetingID AS [Meeting ID],
    sb.SubjectName AS [Subject Name],
    sm.Date AS [Meeting Date],
    sm.DurationTime AS [Duration Time]
FROM
    StudyMeeting sm
    JOIN Subjects sb ON sm.SubjectID = sb.SubjectID
    JOIN Studies s ON sb.StudiesID = s.StudiesID;
```

- **Opis**
  Spis wszystkich spotkań studyjnych z informacjami o kierunku studiów

  #### Widok: CourseModulesSchedule

- **Kod widoku:**

```sql
CREATE VIEW CourseModulesSchedule AS
SELECT
    cm.CourseID AS [Course ID],
    cm.ModuleID AS [Module ID],
    cm.ModuleName AS [Module Name],
    cm.Date AS [Module Date],
FROM
    CoursesModules cm
    JOIN Courses c ON cm.CourseID = c.CourseID;
```

- **Opis**
  Spis wszystkich modułów kursów z informacjami o kursie

  #### Widok: WebinarsSchedule

- **Kod widoku:**

```sql
CREATE VIEW WebinarsSchedule AS
SELECT
    w.WebinarID AS [Webinar ID],
    w.WebinarName AS [Webinar Name],
    w.WebinarDate AS [Webinar Date],
    w.WebinarDuration AS [Webinar Duration]
FROM
    Webinars w;
```

- **Opis**
  Spis wszystkich webinarów wraz z ramami czasowymi

  #### Widok: UpcomingEvents

- **Kod widoku:**

```sql
CREATE VIEW UpcomingEvents AS
SELECT
    sm.MeetingID AS [Event ID],
    sb.SubjectName AS [Event Name],
    sm.Date AS [Event Date],
    'Study Meeting' AS [Event Type]
FROM
    StudyMeeting sm
    JOIN Subjects sb ON sm.SubjectID = sb.SubjectID
WHERE
    sm.Date > GETDATE()
UNION ALL
SELECT
    cm.ModuleID AS [Event ID],
    cm.ModuleName AS [Event Name],
    cm.Date AS [Event Date],
    'Course Module' AS [Event Type]
FROM
    CoursesModules cm
WHERE
    cm.Date > GETDATE()
UNION ALL
SELECT
    w.WebinarID AS [Event ID],
    w.WebinarName AS [Event Name],
    w.WebinarDate AS [Event Date],
    'Webinar' AS [Event Type]
FROM
    Webinars w
WHERE
    w.WebinarDate > GETDATE();
```

- **Opis**
  Lista wszystkich przyszłych wydarzeń

  #### Widok: FutureStudyMeetings

- **Kod widoku:**

```sql
CREATE VIEW FutureStudyMeetings AS
SELECT
    [Event ID],
    [Event Name],
    [Event Date],
FROM
    UpcomingEvents
WHERE
    [Event Type] = 'Study Meeting';
```

#### Widok: FutureCourseModules

- **Kod widoku:**

```sql
CREATE VIEW FutureCourseModules AS
SELECT
    [Event ID],
    [Event Name],
    [Event Date],

FROM
    UpcomingEvents
WHERE
    [Event Type] = 'Course Module';
```

#### Widok: FutureWebinars

- **Kod widoku:**

```sql
CREATE VIEW FutureWebinars AS
SELECT
    [Event ID],
    [Event Name],
    [Event Date]
FROM
    UpcomingEvents
WHERE
    [Event Type] = 'Webinar';
```

#### Widok: StudentRegisteredForCollidingUpcomingEvents

- **Kod widoku:**

```sql
CREATE VIEW StudentRegisteredForCollidingUpcomingEvents AS
SELECT DISTINCT
    s.StudentID,
    CONCAT(s.Name, ' ', s.Surname) AS [Full Name],

    e1.[Event ID] AS [Event1ID],
    e1.[Event Name] AS [Event1Name],
    e1.[Event Date] AS [Event1Date],
    e1.[Event Type] AS [Event1Type],

    e2.[Event ID] AS [Event2ID],
    e2.[Event Name] AS [Event2Name],
    e2.[Event Date] AS [Event2Date],
    e2.[Event Type] AS [Event2Type]
FROM Students s
         JOIN Registrations r1
              ON s.StudentID = r1.StudentID
         JOIN UpcomingEvents e1
              ON r1.EventID = e1.[Event ID]
                  AND (
                     (r1.EventType = 'W' AND e1.[Event Type] = 'Webinar') OR
                     (r1.EventType = 'C' AND e1.[Event Type] = 'Course Module') OR
                     (r1.EventType = 'M' AND e1.[Event Type] = 'Study Meeting')
                     )
         JOIN Registrations r2
              ON s.StudentID = r2.StudentID
         JOIN UpcomingEvents e2
              ON r2.EventID = e2.[Event ID]
                  AND (
                     (r2.EventType = 'W' AND e2.[Event Type] = 'Webinar') OR
                     (r2.EventType = 'C' AND e2.[Event Type] = 'Course Module') OR
                     (r2.EventType = 'M' AND e2.[Event Type] = 'Study Meeting')
                     )
WHERE
  -- Zapobiegamy porównywaniu tego samego wydarzenia
    NOT (r1.EventID = r2.EventID AND r1.EventType = r2.EventType)

  -- Wydarzenia muszą się odbywać tego samego dnia
  AND CAST(e1.[Event Date] AS DATE) = CAST(e2.[Event Date] AS DATE)

  -- Zapobiegamy duplikatom par (A,B) i (B,A)
  AND (
    (e1.[Event Type] < e2.[Event Type]) OR
    (e1.[Event Type] = e2.[Event Type] AND e1.[Event ID] < e2.[Event ID])
    )
```

- **Opis**
  Widok generuje raport bilokacji

#### Widok: Registrations

- **Kod widoku:**

```sql
CREATE VIEW Registrations AS
SELECT
    WebinarID AS EventID,
    'W'       AS EventType,
    StudentID
FROM WebinarsDetails

UNION ALL

SELECT
    ModuleID AS EventID,
    'C'      AS EventType,  -- Course Module
    StudentID
FROM CourseModulesDetails

UNION ALL

SELECT
    MeetingID AS EventID,
    'M'       AS EventType, -- Meeting
    StudentID
FROM MeetingAttendance
```

- **Opis**
  Widok generuje raport rejestracje na wydarzenia(widok pomocniczy dla bilokacji)

### 2.Funkcje (Autor: Szymon Semeńczuk)

#### Funkcja: GetCourseAttendanceForStudent

- **Kod funkcji:**

```sql
CREATE FUNCTION GetCourseAttendanceForStudent(@StudentID INT, @CourseID INT)
RETURNS REAL
AS
BEGIN
    IF NOT EXISTS (SELECT * FROM Students WHERE StudentID = @StudentID)
    BEGIN
        --jeżeli nie znaleziono studenta
        RETURN 0.0;
    END
    IF NOT EXISTS (SELECT * FROM Courses WHERE CourseID = @CourseID)
    BEGIN
        --jeżeli nie znaleziono kursu
        RETURN 0.0;
    END

    IF NOT EXISTS (SELECT * FROM CourseModulesDetails AS cmd
        JOIN CoursesModules AS cm ON cmd.ModuleID = cm.ModuleID
        WHERE StudentID = @StudentID AND CourseID = @CourseID)
    BEGIN
        --jeżeli student nie był zapisany na ten kurs
        RETURN 0.0;
    END
    DECLARE @AttendanceCount INT;
    DECLARE @ModulesCount INT;

    SELECT @AttendanceCount = COUNT(*)
    FROM CourseModulesDetails CMD
    INNER JOIN CoursesModules CM ON CMD.ModuleID = CM.ModuleID
    WHERE CMD.StudentID = @StudentID
      AND CM.CourseID = @CourseID
      AND CMD.Presence = 1;

    RETURN @AttendanceCount / @ModulesCount;
END;
```

- **Opis:**
  Zliczenie frekwencji danego uczestnika na danym kursie

#### Funkcja: GetSubjectAttendanceForStudent

- **Kod funkcji:**

```sql
CREATE FUNCTION GetSubjectAttendanceForStudent(@StudentID INT, @SubjectID INT)
RETURNS REAL
AS
BEGIN
    IF NOT EXISTS (SELECT * FROM Students WHERE StudentID = @StudentID)
    BEGIN
        --jeżeli nie znaleziono studenta
        RETURN 0.0;
    END

    IF NOT EXISTS (SELECT * FROM Subjects WHERE SubjectID = @SubjectID)
    BEGIN
        --jeżeli nie znaleziono przedmiotu
        RETURN 0.0;
    END

    IF NOT EXISTS (SELECT * FROM MeetingAttendance AS ma
        INNER JOIN StudyMeeting AS sm ON ma.MeetingID = sm.MeetingID
        WHERE StudentID = @StudentID AND SubjectID = @SubjectID)
    BEGIN
        --jeżeli student nie był zapisany na zajęcia z tego przedmiotu
        RETURN 0.0;
    END
    DECLARE @AttendanceCount INT;

    SELECT @AttendanceCount = COUNT(*)
    FROM MeetingAttendance MA
    INNER JOIN StudyMeeting SM ON MA.MeetingID = SM.MeetingID
    WHERE MA.StudentID = @StudentID
      AND SM.SubjectID = @SubjectID
      AND MA.Attendance = 1;

    RETURN @AttendanceCount;
END;

```

- **Opis:**
  Zliczenie frekwencji danego uczestnika na danym przedmiocie na studiach

#### Funkcja: GetMaxCourseCapacity

- **Kod funkcji:**

```sql
CREATE FUNCTION GetMaxCourseCapacity(@CourseID int)
RETURNS int
AS
BEGIN
    DECLARE @MaxCapacity int;

    SELECT @MaxCapacity = MIN(StationaryModule.Limit)
    FROM StationaryModule
    INNER JOIN CourseModules ON StationaryModule.ModuleID = CourseModules.ModuleID
    WHERE CourseModules.CourseID = @CourseID;

    RETURN @MaxCapacity -- jesli modul nie jest stacjonarny, nie ma limitu wiec funkcja zwroci NULL
END;
```

- **Opis:**
  Wyliczenie maksymalnej ilości miejsc na kursie

#### Funkcja: GetMaxStudyCapacity

- **Kod funkcji:**

```sql
CREATE FUNCTION GetMaxStudyCapacity(@StudyID INT)
RETURNS INT
AS
BEGIN
    DECLARE @MaxCapacity INT;

    SELECT @MaxCapacity = MaximumParticipants
    FROM Studies
    WHERE StudiesID = @StudyID;

    RETURN ISNULL(@MaxCapacity, 0);
END;
```

- **Opis:**
  Wyliczenie maksymalnej ilości miejsc na studiach

#### Funkcja: CheckInternshipAttendance

- **Kod funkcji:**

```sql
CREATE FUNCTION CheckInternshipAttendance(@StudentID INT)
RETURNS BIT
AS
BEGIN
    DECLARE @HasCompleted BIT = 0;

    IF NOT EXISTS (
        SELECT 1
        FROM InternshipDetails ID
        INNER JOIN Internships I ON ID.InternshipID = I.InternshipID)
        BEGIN
            -- sprawdzam czy student zaliczyl wszystkie praktyki
            IF NOT EXISTS (
                SELECT 1
                FROM InternshipDetails id
                INNER JOIN Internships i ON id.InternshipID = i.InternshipID
                WHERE i.StartDate <= GETDATE() - 14
                AND id.StudentID = @StudentID
                AND id.Completed = 0 -- jezeli istnieje praktyka ktorej student nie zaliczyl
            )
            BEGIN
                SET @HasCompleted = 1 -- zwraca true, jesli student zaliczyl wszystkie praktyki
            END
        END
        RETURN @HasCompleted;
END;
```

- **Opis:**
  Sprawdzenie czy student odbył praktyki i czy miał na nich 100% frekwencji

#### Funkcja: HowManyStudyVacancies

- **Kod funkcji:**

```sql
CREATE FUNCTION HowManyStudyVacancies(@StudiesID int)
RETURNS int
AS
BEGIN
    DECLARE @MaximumCapacity int;
    SELECT @MaximumCapacity = dbo.GetMaxStudyCapacity(@StudiesID);

    IF @MaximumCapacity IS NULL
    BEGIN
        RETURN @MaximumCapacity
    END

    DECLARE @CurrentCapacity int;
    SELECT @CurrentCapacity = COUNT(*)
    FROM Subjects
    INNER JOIN SubjectsDetails SD ON Subjects.SubjectID = SD.SubjectID
    WHERE Subjects.StudiesID = @StudiesID;

    RETURN @MaximumCapacity - @CurrentCapacity
END;
```

- **Opis:**
  Wyliczenie wolnych miejsc na dany kierunek studiów

#### Funkcja: HowManyCourseVacancies

- **Kod funkcji:**

```sql
CREATE FUNCTION HowManyCourseVacancies(@CourseID int)
RETURNS int
AS
BEGIN
    DECLARE @MaximumCapacity int;
    SELECT @MaximumCapacity = dbo.GetMaxCourseCapacity(@CourseID);

    IF @MaximumCapacity IS NULL
    BEGIN
        RETURN @MaximumCapacity
    END

    DECLARE @CurrentCapacity int;
    SELECT @CurrentCapacity = COUNT(*)
        FROM Students
        WHERE StudentID IN (
            SELECT s.StudentID
            FROM Students AS s
            JOIN CourseDetails AS cd
            ON s.StudentID = cd.StudentID
            WHERE cd.CourseID = @CourseID);

    RETURN @MaximumCapacity - @CurrentCapacity
END
```

- **Opis:**
  Wyliczenie wolnych miejsc na dany kurs

#### Funkcja: GetOrderValue

- **Kod funkcji:**

```sql
CREATE FUNCTION GetOrderValue(@OrderID INT)
RETURNS MONEY
AS
BEGIN

    DECLARE @WebinarsSum MONEY = (
        SELECT ISNULL(SUM(Price), 0)
        FROM WebinarsOrderDetails
        WHERE OrderID = @OrderID
    );


    DECLARE @MeetingsSum MONEY = (
        SELECT ISNULL(SUM(Price), 0)
        FROM SingleMeetingsOrderDetails
        WHERE OrderID = @OrderID
    );


    DECLARE @CoursesSum MONEY = (
        SELECT ISNULL(SUM(Price), 0)
        FROM CoursesOrderDetails
        WHERE OrderID = @OrderID
    );

    DECLARE @StudiesSum MONEY = (
        SELECT ISNULL(SUM(Price), 0)
        FROM StudiesOrderDetails
        WHERE OrderID = @OrderID
    );


     RETURN @WebinarsSum + @MeetingsSum + @CoursesSum + @StudiesSum;

END;
```

- **Opis:**
  Obliczenie łącznej wartości zamówienia

#### Funkcja: IsStudentInAnyStudyMeeting

- **Kod funkcji:**

```sql
CREATE FUNCTION IsStudentInAnyStudyMeeting(@StudentID INT, @StudyID INT)
RETURNS BIT
AS
BEGIN
    DECLARE @IsEnrolled BIT = 0;

    IF EXISTS (
        SELECT 1
        FROM StudyMeeting SM
        INNER JOIN MeetingAttendance MA ON SM.MeetingID = MA.MeetingID
        INNER JOIN Subjects S ON SM.SubjectID = S.SubjectID
        WHERE MA.StudentID = @StudentID
          AND S.StudiesID = @StudyID
    )
    BEGIN
        SET @IsEnrolled = 1;
    END

    RETURN @IsEnrolled;
END;

```

- **Opis:**
  Sprawdzamy czy student jest zapisany do jakiegoś spotkania studyjnego z studiów

### 3. Procedury (Autor: Mateusz Nowak)
#### Procedura: AddStudent

- **Kod procedury:**

```sql
CREATE PROCEDURE AddStudent
    @StudentID INT,
    @Name NVARCHAR(30),
    @Surname NVARCHAR(30),
    @Email NVARCHAR(100),
    @Phone NVARCHAR(20),
    @Address NVARCHAR(60),
    @City NVARCHAR(30),
    @PostalCode VARCHAR(15),
    @Country NVARCHAR(30)
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Students WHERE StudentID = @StudentID)
    BEGIN
        INSERT INTO Students (StudentID, Name, Surname, Email, Phone, Address, City, PostalCode, Country)
        VALUES (@StudentID, @Name, @Surname, @Email, @Phone, @Address, @City, @PostalCode, @Country);

        PRINT 'Student został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Student o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje studenta do tabeli Students jeśli go tam jeszcze nie ma

#### Procedura: AddTranslator

- **Kod procedury:**

```sql
CREATE PROCEDURE AddTranslator
    @TranslatorID INT,
    @Name NVARCHAR(30),
    @Surname NVARCHAR(30),
    @Email NVARCHAR(100),
    @Phone NVARCHAR(20),
    @Address NVARCHAR(60),
    @City NVARCHAR(30),
    @PostalCode VARCHAR(15),
    @Country NVARCHAR(30),
    @Language NVARCHAR(30)
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Translators WHERE TranslatorID = @TranslatorID)
    BEGIN
        INSERT INTO Translators (TranslatorID, Name, Surname, Email, Phone, Address, City, PostalCode, Country, Language)
        VALUES (@TranslatorID, @Name, @Surname, @Email, @Phone, @Address, @City, @PostalCode, @Country, @Language);

        PRINT 'Translator został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Translator o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje tłumacza do tabeli Translators jeśli go tam jeszcze nie ma

#### Procedura: AddLecturer

- **Kod procedury:**

```sql
CREATE PROCEDURE AddLecturer
    @LecturerID INT,
    @Name NVARCHAR(30),
    @Surname NVARCHAR(30),
    @Email NVARCHAR(100),
    @Phone NVARCHAR(20),
    @Address NVARCHAR(60),
    @City NVARCHAR(30),
    @PostalCode VARCHAR(15),
    @Country NVARCHAR(30)
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Lecturers WHERE LecturerID = @LecturerID)
    BEGIN
        INSERT INTO Lecturers (LecturerID, Name, Surname, Email, Phone, Address, City, PostalCode, Country)
        VALUES (@LecturerID, @Name, @Surname, @Email, @Phone, @Address, @City, @PostalCode, @Country);

        PRINT 'Lecturer został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Lecturer o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje wykładowcę do tabeli Lecturers jeśli go tam jeszcze nie ma

#### Procedura: AddWebinar

- **Kod procedury:**

```sql
CREATE PROCEDURE AddWebinar
    @WebinarID INT,
    @LecturerID INT,
    @TranslatorID INT,
    @WebinarName NVARCHAR(50),
    @Link NVARCHAR(100),
    @WebinarDate DATETIME,
    @WebinarDuration TIME,
    @Price MONEY
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Webinars WHERE WebinarID = @WebinarID)
    BEGIN
        INSERT INTO Webinars (WebinarID, LecturerID, TranslatorID, WebinarName, Link, WebinarDate, WebinarDuration, Price)
        VALUES (@WebinarID, @LecturerID, @TranslatorID, @WebinarName, @Link, @WebinarDate, @WebinarDuration, @Price);

        PRINT 'Webinar został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Webinar o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje webinar do tabeli Webinars jeśli go tam jeszcze nie ma

#### Procedura: AddCourse

- **Kod procedury:**

```sql
CREATE PROCEDURE AddCourse
    @CourseID INT,
    @CourseName NVARCHAR(30),
    @CourseDescription NVARCHAR(100),
    @Price MONEY
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Courses WHERE CourseID = @CourseID)
    BEGIN
        INSERT INTO Courses (CourseID, CourseName, CourseDescription, Price)
        VALUES (@CourseID, @CourseName, @CourseDescription, @Price);

        PRINT 'Course został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Course o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje kurs do tabeli Courses jeśli go tam jeszcze nie ma

#### Procedura: AddStudy

- **Kod procedury:**

```sql
CREATE PROCEDURE AddStudy
    @StudiesID INT,
    @ProductName NVARCHAR(MAX),
    @MaximumParticipants INT,
    @NumberOfModules INT,
    @NumberOfReunions INT,
    @Price MONEY,
    @ReleaseDate DATETIME
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Studies WHERE StudiesID = @StudiesID)
    BEGIN
        INSERT INTO Studies (StudiesID, ProductName, MaximumParticipants, NumberOfModules, NumberOfReunions, Price, ReleaseDate)
        VALUES (@StudiesID, @ProductName, @MaximumParticipants, @NumberOfModules, @NumberOfReunions, @Price, @ReleaseDate);

        PRINT 'Study został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Study o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje studia do tabeli Studies jeśli go tam jeszcze nie ma

#### Procedura: AddInternship

- **Kod procedury:**

```sql
CREATE PROCEDURE AddInternship
    @InternshipID INT,
    @StudyID INT,
    @StartDate DATE
AS
BEGIN
    SET NOCOUNT ON;

    IF NOT EXISTS (SELECT 1 FROM Internships WHERE InternshipID = @InternshipID)
    BEGIN
        INSERT INTO Internships (InternshipID, StudyID, StartDate)
        VALUES (@InternshipID, @StudyID, @StartDate);

        PRINT 'Staż został dodany pomyślnie.';
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Staż o tym ID już istnieje.';
    END
END;
```

- **Opis**
  Dodaje staż do tabeli Internships jeśli go tam jeszcze nie ma

#### Procedura: AddModuleToCourse

- **Kod procedury:**

```sql
CREATE PROCEDURE AddModuleToCourse
    @ModuleID INT,
    @CourseID INT,
    @ModuleName NVARCHAR(50),
    @ModuleDescription NVARCHAR(100),
    @Date DATETIME
AS
BEGIN
    SET NOCOUNT ON;

    IF EXISTS (SELECT 1 FROM Courses WHERE CourseID = @CourseID)
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM CourseModules WHERE ModuleID = @ModuleID)
        BEGIN
            INSERT INTO CourseModules (ModuleID, CourseID, ModuleName, ModuleDescription, Date)
            VALUES (@ModuleID, @CourseID, @ModuleName, @ModuleDescription, @Date);

            PRINT 'Moduł został dodany do kursu pomyślnie.';
        END
        ELSE
        BEGIN
            PRINT 'Błąd: Moduł o tym ID już istnieje.';
        END
    END
    ELSE
    BEGIN
        PRINT 'Błąd: Kurs o podanym ID nie istnieje.';
    END
END;
```

- **Opis**
  Dodaje moduł do określonego kursu jeśli jeszcze go nie ma, a kurs istnieje

#### Procedura: AddWebinarOrder

- **Kod procedury:**

```sql
CREATE PROCEDURE [dbo].[AddWebinarOrder]
    @StudentID INT,
    @WebinarID INT,
    @Price MONEY,
    @PaymentStatus NVARCHAR(20)
AS
BEGIN
	if not exists (select 1 from Students where StudentID = @StudentID)
	begin
	raiserror('Student o podanym ID nie istnieje.',14,1);
	end

	if not exists (select 1 from Webinars where WebinarID = @WebinarID)
	begin
	raiserror('Webinar o podanym ID nie istnieje.',14,1);
	end
    
	DECLARE @NewOrderID INT;
	SELECT @NewOrderID = ISNULL(MAX(OrderID), 0) + 1
    FROM Orders;
    INSERT INTO Orders (OrderID, StudentID, OrderDate, PaymentStatus)
    VALUES (@NewOrderID, @StudentID, GETDATE(), @PaymentStatus);

    
	DECLARE @NewConnectionID INT;
	SELECT @NewConnectionID = ISNULL(MAX(ConnectionID), 0) + 1
    FROM WebinarsOrderDetails;
    INSERT INTO WebinarsOrderDetails (ConnectionID, OrderID, WebinarID, Price)
    VALUES (@NewConnectionID, @NewOrderID, @WebinarID, @Price);

    
    PRINT 'Webinar purchased successfully';
END;
```

- **Opis**
  Dodaje zamówienie webinaru

#### Procedura: AddCourseOrder

- **Kod procedury:**

```sql
CREATE Procedure [dbo].[AddCourseOrder]
	@StudentID INT,
    @CourseID INT,
    @Price MONEY,
    @PaymentStatus NVARCHAR(20)
As
BEGIN
	if not exists (select 1 from Students where StudentID = @StudentID)
	begin
	raiserror('Student o podanym ID nie istnieje.',14,1);
	end

	if not exists (select 1 from Courses where CourseID = @CourseID)
	begin
	raiserror('Kurs o podanym ID nie istnieje.',14,1);
	end
   
	DECLARE @NewOrderID INT;
	SELECT @NewOrderID = ISNULL(MAX(OrderID), 0) + 1
    FROM Orders;
    INSERT INTO Orders (OrderID, StudentID, OrderDate, PaymentStatus)
    VALUES (@NewOrderID, @StudentID, GETDATE(), @PaymentStatus);

    
	DECLARE @NewConnectionID INT;
	SELECT @NewConnectionID = ISNULL(MAX(ConnectionID), 0) + 1
    FROM CoursesOrderDetails;
    INSERT INTO CoursesOrderDetails (ConnectionID, OrderID, CourseID, Price)
    VALUES (@NewConnectionID, @NewOrderID, @CourseID, @Price);

  
    PRINT 'Kurs purchased successfully';
END;
```

- **Opis**
  Dodaje zamówienie kursu

#### Procedura: AddStudyOrder

- **Kod procedury:**

```sql
CREATE PROCEDURE [dbo].[AddStudyOrder]
    @StudentID INT,
    @StudiesID INT,
    @Price MONEY,
    @PaymentStatus NVARCHAR(20)
AS
BEGIN

    IF NOT EXISTS (SELECT 1 FROM Students WHERE StudentID = @StudentID)
    BEGIN
        RAISERROR('Student o podanym ID nie istnieje.', 14, 1);
        RETURN;
    END


    IF NOT EXISTS (SELECT 1 FROM Studies WHERE StudiesID = @StudiesID)
    BEGIN
        RAISERROR('Kierunek studiów o podanym ID nie istnieje.', 14, 1);
        RETURN;
    END


    DECLARE @NewOrderID INT;
    SELECT @NewOrderID = ISNULL(MAX(OrderID), 0) + 1
    FROM Orders;
    INSERT INTO Orders (OrderID, StudentID, OrderDate, PaymentStatus)
    VALUES (@NewOrderID, @StudentID, GETDATE(), @PaymentStatus);

  
    DECLARE @NewConnectionID INT;
    SELECT @NewConnectionID = ISNULL(MAX(ConnectionID), 0) + 1
    FROM StudiesOrderDetails;
    INSERT INTO StudiesOrderDetails (ConnectionID, OrderID, StudiesID, Price)
    VALUES (@NewConnectionID, @NewOrderID, @StudiesID, @Price);


    PRINT 'Study purchased successfully';
END;
```

- **Opis**
  Dodaje zamówienie studiów

#### Procedura: AddWebinarOrder

- **Kod procedury:**

```sql
CREATE PROCEDURE [dbo].[AddSingleMeetingOrder]
    @StudentID INT,
    @MeetingID INT,
    @Price MONEY,
    @PaymentStatus NVARCHAR(20)
AS
BEGIN

    IF NOT EXISTS (SELECT 1 FROM Students WHERE StudentID = @StudentID)
    BEGIN
        RAISERROR('Student o podanym ID nie istnieje.', 14, 1);
        RETURN;
    END


    IF NOT EXISTS (SELECT 1 FROM StudyMeeting WHERE MeetingID = @MeetingID)
    BEGIN
        RAISERROR('Spotkanie o podanym ID nie istnieje.', 14, 1);
        RETURN;
    END


    DECLARE @NewOrderID INT;
    SELECT @NewOrderID = ISNULL(MAX(OrderID), 0) + 1
    FROM Orders;
    INSERT INTO Orders (OrderID, StudentID, OrderDate, PaymentStatus)
    VALUES (@NewOrderID, @StudentID, GETDATE(), @PaymentStatus);


    DECLARE @NewConnectionID INT;
    SELECT @NewConnectionID = ISNULL(MAX(ConnectionID), 0) + 1
    FROM SingleMeetingsOrderDetails;
    INSERT INTO SingleMeetingsOrderDetails (ConnectionID, OrderID, MeetingID, Price)
    VALUES (@NewConnectionID, @NewOrderID, @MeetingID, @Price);

    PRINT 'Single meeting purchased successfully';
END;
```

- **Opis**
  Dodaje zamówienie pojedynczego spotkania


### 4. Triggery (Autor: Mateusz Nowak)
#### Trigger: AddStudentToWebinar
- **Kod triggera:**

```sql
CREATE TRIGGER [dbo].[trg_AddStudentToWebinar]
ON [dbo].[WebinarsOrderDetails]
AFTER INSERT
AS
BEGIN
    -- Dodanie studenta do webinaru po zakupie
    DECLARE @StudentID INT, @WebinarID INT;

    -- Pobranie danych o studencie i webinarze z tabeli 'Orders' i 'WebinarsOrderDetails'
    SELECT @StudentID = o.StudentID, 
           @WebinarID = w.WebinarID
    FROM Orders o
    JOIN WebinarsOrderDetails w ON o.OrderID = w.OrderID;

    SELECT @WebinarID = WebinarID
    FROM INSERTED;

    -- Dodanie studenta do tabeli StudentsWebinars
    INSERT INTO WebinarsDetails(StudentID, WebinarID)
    VALUES (@StudentID, @WebinarID);
    
    PRINT 'Student added to webinar after purchase.';
END;
```

- **Opis**
  Dodaje studenta do webinaru po zakupie

#### Trigger: AddStudentToCourse
- **Kod triggera:**

```sql
CREATE TRIGGER [dbo].[trg_AddStudentToCourse]
ON [dbo].[CourseDetails]
AFTER INSERT
AS
BEGIN
    -- Dodanie studenta do kursu po zakupie
    DECLARE @StudentID INT, @CourseID INT;

    SELECT @StudentID = o.StudentID, 
           @CourseID = c.CourseID
    FROM Orders o
    JOIN CoursesOrderDetails c ON o.OrderID = c.OrderID;

    SELECT @CourseID = CourseID
    FROM INSERTED;

    -- Dodanie studenta do tabeli StudentsWebinars
    INSERT INTO CourseDetails(StudentID, CourseID)
    VALUES (@StudentID, @CourseID);
    
    PRINT 'Student added to course after purchase.';
END;
```

- **Opis**
  Dodaje studenta do kursu po zakupie

## 4. Indeksy i role

### 1. Indeksy na kluczach obcych

#### Tabela MeetingAttendance

```sql

CREATE INDEX MeetingAttendance_StudentID ON MeetingAttendance (StudentID);
CREATE INDEX MeetingAttendance_MeetingID ON MeetingAttendance (MeetingID);

```

#### Tabela StudyMeeting

```sql

CREATE INDEX StudyMeeting_SubjectID ON StudyMeeting (SubjectID);
CREATE INDEX StudyMeeting_TypeID ON StudyMeeting (TypeID);

```

#### Tabela Subjects

```sql

CREATE INDEX Subjects_StudiesID ON Subjects (StudiesID);
CREATE INDEX Subjects_LecturerID ON Subjects (LecturerID);
CREATE INDEX Subjects_TranslatorID ON Subjects (TranslatorID);

```

#### Tabela CourseDetails

```sql

CREATE INDEX CourseDetails_CourseID ON CourseDetails (CourseID);
CREATE INDEX CourseDetails_StudentID ON CourseDetails (StudentID);

```

#### Tabela CoursesModules

```sql

CREATE INDEX CoursesModules_CourseID ON CoursesModules (CourseID);
CREATE INDEX CoursesModules_ModuleID ON CoursesModules (ModuleID);

```

#### Tabela CourseModulesDetails

```sql

CREATE INDEX CourseModulesDetails_ModuleID ON CourseModulesDetails (ModuleID);
CREATE INDEX CourseModulesDetails_StudentID ON CourseModulesDetails (StudentID);

```

#### Tabela WebinarsDetails

```sql

CREATE INDEX WebinarsDetails_WebinarID ON WebinarsDetails (WebinarID);
CREATE INDEX WebinarsDetails_StudentID ON WebinarsDetails (StudentID);

```

#### Tabela Webinars

```sql

CREATE INDEX Webinars_LecturerID ON Webinars (LecturerID);
CREATE INDEX Webinars_TranslatorID ON Webinars (TranslatorID);

```

#### Tabela InternshipDetails

```sql

CREATE INDEX InternshipDetails_InternshipID ON InternshipDetails (InternshipID);
CREATE INDEX InternshipDetails_StudentID ON InternshipDetails (StudentID);

```

#### Tabela StudiesOrderDetails

```sql

CREATE INDEX StudiesOrderDetails_ConnectionID ON StudiesOrderDetails (ConnectionID);
CREATE INDEX StudiesOrderDetails_OrderID ON StudiesOrderDetails (OrderID);
CREATE INDEX StudiesOrderDetails_StudiesID ON StudiesOrderDetails (StudiesID);

```

#### Tabela SingleMeetingsOrderDetails

```sql

CREATE INDEX SingleMeetingsOrderDetails_ConnectionID ON SingleMeetingsOrderDetails (ConnectionID);
CREATE INDEX SingleMeetingsOrderDetails_OrderID ON SingleMeetingsOrderDetails (OrderID);
CREATE INDEX SingleMeetingsOrderDetails_MeetingID ON SingleMeetingsOrderDetails (MeetingID);

```

#### Tabela WebinarsOrderDetails

```sql

CREATE INDEX WebinarsOrderDetails_ConnectionID ON WebinarsOrderDetails (ConnectionID);
CREATE INDEX WebinarsOrderDetails_WebinarID ON WebinarsOrderDetails (WebinarID);
CREATE INDEX WebinarsOrderDetails_OrderID ON WebinarsOrderDetails (OrderID);

```

#### Tabela CoursesOrderDetails

```sql

CREATE INDEX CoursesOrderDetails_ConnectionID ON CoursesOrderDetails (ConnectionID);
CREATE INDEX CoursesOrderDetails_CourseID ON CoursesOrderDetails (CourseID);
CREATE INDEX CoursesOrderDetails_OrderID ON CoursesOrderDetails (OrderID);

```

#### Tabela Orders

```sql

CREATE INDEX Orders_StudentID ON Orders (StudentID);

```

### 2. Role

#### Admin

```sql

create role Administrator
grant all privileges on u_semenczu.dbo to Administrator

```

#### Dydaktyk

```sql

create role Dydaktyk
grant select on AttendanceReport to Dydaktyk
grant select on StudyMeetingsPresenceList to Dydaktyk
grant select on CourseModulesPresenceList to Dydaktyk
grant update (Attendance) on MeetingAttendance to Dydaktyk
grant update (Presence) on CourseModulesDetails to Dydaktyk
grant execute on AddWebinar to Dydaktyk
grant select, update on Webinars to Dydaktyk
grant execute on AddInternship to Dydaktyk
grant execute on CheckInternshipAttendance to Dydaktyk
grant select, update, insert on Internships to Dydaktyk
grant select, update, insert on InternshipDetails to Dydaktyk

```

#### Księgowy

```sql

create role Ksiegowy
grant select on Debtors to Ksiegowy
grant select on FinancialReport to Ksiegowy
grant select on CoursesFinancialReport to Ksiegowy
grant select on WebinarsFinancialReport to Ksiegowy
grant select on StudiesFinancialReport to Ksiegowy
grant select, insert, update, delete on Orders to Ksiegowy
grant select, insert, update, delete on StudiesOrderDetails to Ksiegowy
grant select, insert, update, delete on SingleMeetingsOrderDetails to Ksiegowy
grant select, insert, update, delete on CoursesOrderDetails to Ksiegowy
grant select, insert, update, delete on WebinarsOrderDetails to Ksiegowy

```

#### Tłumacz

```sql

create role Tlumacz
grant select on UpcomingEvents to Tlumacz
grant select on FutureWebinars to Tlumacz
grant select on FutureStudyMeetings to Tlumacz
grant select on FutureCourseModules to Tlumacz

```

#### Student

```sql

create role Student
grant select on UpcomingEvents to Student
grant select on FutureCourseModules to Student
grant select on FutureWebinars to Student
grant select on FutureStudyMeetings to Student
grant execute on CheckInternshipAttendance to Student
grant execute on GetCourseAttendanceForStudent to Student
grant execute on GetSubjectAttendanceForStudent to Student
grant execute on AddStudyOrder to Student
grant execute on AddWebinarOrder to Student
grant execute on AddSingleMeetingOrder to Student
grant execute on AddStudyOrder to Student

```

