# RFC-0003: Error Handling Model

## Κατάσταση

Under Discussion

## Συντάκτης

ILC Project

## Ημερομηνία

2026-11-19

---

# Περίληψη

Η ILC χρειάζεται ένα σαφές, συνεπές και εύκολα κατανοητό μοντέλο διαχείρισης σφαλμάτων.

Το παρόν RFC εξετάζει πώς εντοπίζονται, μεταδίδονται και παρουσιάζονται τα σφάλματα στη γλώσσα.

---

# Πρόβλημα

Κάθε πρόγραμμα αντιμετωπίζει σφάλματα.

Παραδείγματα:

```text
File Not Found

Division By Zero

Invalid Index

Network Failure

Invalid User Input

```

Η ILC πρέπει να αποφασίσει:

- Πώς αναπαρίστανται τα σφάλματα.
- Πώς ανακτώνται.
- Πώς εμφανίζονται στον χρήστη.

**Στόχοι**

Το σύστημα διαχείρισης σφαλμάτων πρέπει να είναι:

- σαφές
- προβλέψιμο
- εύκολο για αρχάριους
- κατάλληλο για μεγάλα έργα
- συμβατό με τις αρχές της ILC

## Υποψήφιες Προσεγγίσεις

### Επιλογή Α: Exceptions

- Java
- C#
- Python

```
try

    file.open("data.txt")

catch FileNotFoundError

    print("File not found")

end
```
**Πλεονεκτήματα**
- Γνωστό μοντέλο.
- Καθαρός επιχειρησιακός κώδικας.
- Εύκολη χρήση.
**Μειονεκτήματα**
- Τα σφάλματα μπορεί να είναι "κρυφά".
- Δύσκολη ανάλυση ροής εκτέλεσης.

### Επιλογή Β: Result<T,E>

Rust

```
result = file.open("data.txt")

if result.error

    print(result.message)

    return

end
```

**Πλεονεκτήματα**
- Ρητή διαχείριση σφαλμάτων.
- Καμία κρυφή ροή ελέγχου.
**Μειονεκτήματα**
- Περισσότερος κώδικας.
- Μεγαλύτερη επανάληψη.

### Επιλογή Γ: Υβριδικό Μοντέλο

```
Recoverable Errors
    ↓
Result

Fatal Errors
    ↓
Exception

```

Παρουσίαση Σφαλμάτων

Η ILC θεωρεί την εμπειρία προγραμματιστή εξίσου σημαντική με το μοντέλο σφαλμάτων.

Παράδειγμα Python
```
Traceback (most recent call last):
...
```
Εναλλακτική Προσέγγιση ILC

```
Error: FileNotFound

File:
    data.txt

Location:
    main.il:25

Description:
    The requested file could not be found.
```
========= ή ===========
```
Error: DivisionByZero

Location:
    calculator.il:42

Description:
    Cannot divide by zero.
```

## Open Questions

Ερώτημα 1

Πρέπει η ILC να χρησιμοποιεί:

Plain Text
Exceptions

ως βασικό μηχανισμό;

Ερώτημα 2

Πρέπει η ILC να χρησιμοποιεί:

Plain Text
Result<T,E>

ως βασικό μηχανισμό;

Ερώτημα 3

Πρέπει να υπάρχει υβριδικό μοντέλο;

Ερώτημα 4

Πρέπει τα error messages να είναι:

Plain Text
Technical

ή

Plain Text
Human Friendly

Ερώτημα 5

Πρέπει η ILC να εμφανίζει πλήρες stack trace πάντα;

ή μόνο όταν ζητηθεί;

Παράδειγμα:

Shell
ilc app.il --debug

## Προσωρινές Παρατηρήσεις

Οι μέχρι τώρα συζητήσεις δείχνουν προτίμηση σε:
Exceptions

αλλά με σημαντικά βελτιωμένη παρουσίαση σφαλμάτων σε σχέση με την Python.

## Πιθανή Κατεύθυνση

```
Exceptions
      +
Friendly Error Messages
      +
Optional Debug Stack Trace
```

## Σχετικά Έγγραφα
- specification/ilc-specification-v0.1.md
- docs/runtime/error-handling.md
- RFC-0002-memory-management.md
