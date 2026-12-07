# ILC Research Methodology

## Σκοπός

Η ILC υιοθετεί μια επαναλήψιμη και τεκμηριωμένη διαδικασία λήψης αποφάσεων.

Κάθε σημαντική απόφαση πρέπει να μπορεί να δικαιολογηθεί μέσω δεδομένων, μετρήσεων και ανάλυσης.

---

# Διαδικασία

Research
↓
Measurement
↓
Analysis
↓
RFC
↓
ADR
↓
Specification

---

# Βήμα 1 - Ορισμός Ερευνητικού Ερωτήματος

Παράδειγμα:

- Πρέπει να επιτρέπεται το Shadowing;
- Πρέπει να χρησιμοποιηθεί ARC ή GC;
- Πρέπει να υποστηρίζονται Generics;

---

# Βήμα 2 - Διατύπωση Υπόθεσης

Παράδειγμα:

"Η απαγόρευση του Shadowing βελτιώνει την αναγνωσιμότητα."

---

# Βήμα 3 - Υποψήφιες Λύσεις

Παράδειγμα:

Option A

Shadowing Allowed

Option B

Shadowing Forbidden

---

# Βήμα 4 - Επιλογή Μετρικών

Οι μετρικές επιλέγονται από το Metrics Framework.

Παραδείγματα:

- Reading Time
- LOC
- Nesting Depth
- Execution Time
- Memory Usage

---

# Βήμα 5 - Συλλογή Δεδομένων

Πηγές:

- Παραδείγματα κώδικα
- Open Source Repositories
- Benchmarks
- Πειράματα χρηστών
- Community Surveys

---

# Βήμα 6 - Ανάλυση

Χρησιμοποιούνται τεχνικές από:

- Computer Science
- Empirical Software Engineering
- Decision Theory
- Operations Research
- Multi-Criteria Analysis

---

# Βήμα 7 - Weighted Score Matrix

Οι λύσεις συγκρίνονται με κοινό σύστημα βαθμολόγησης.

Στόχος είναι η μείωση των υποκειμενικών αποφάσεων.

---

# Βήμα 8 - Συμπέρασμα

Το συμπέρασμα βασίζεται στα δεδομένα και όχι σε προσωπικές προτιμήσεις.

---

# Βήμα 9 - Ενημέρωση RFC

Τα αποτελέσματα ενσωματώνονται στο σχετικό RFC.

---

# Βήμα 10 - ADR

Όταν η απόφαση σταθεροποιηθεί, μετατρέπεται σε ADR.

---

# Αρχές

- Reproducibility
- Transparency
- Measurability
- Traceability
- Documentation First