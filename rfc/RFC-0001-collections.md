# RFC-0001: Collections Framework

## Κατάσταση

Under Discussion

## Συντάκτης

ILC Project

## Ημερομηνία

2026-11-19

---

# Περίληψη

Η ILC χρειάζεται ένα συνεπές και εύχρηστο μοντέλο συλλογών δεδομένων (Collections).

Το παρόν RFC εξετάζει ποιοι τύποι συλλογών πρέπει να αποτελούν μέρος της βασικής γλώσσας.

---

# Πρόβλημα

Οι περισσότερες γλώσσες προσφέρουν διαφορετικές δομές δεδομένων για διαφορετικές ανάγκες.

Παραδείγματα:


Στόχοι

Το σύστημα Collections πρέπει να:

- είναι απλό
- είναι προβλέψιμο
- είναι αποδοτικό
- υποστηρίζει εφαρμογές γενικού σκοπού
- υποστηρίζει Data Analysis στο μέλλον
- μην προσθέτει περιττή πολυπλοκότητα

Υποψήφιοι Τύποι

```
Array
```

Σταθερό μέγεθος.

Παράδειγμα:
```
numbers:Array<Int,10>
```

**Πλεονεκτήματα**

- Υψηλή απόδοση
- Συνεχής μνήμη
- Προβλέψιμη συμπεριφορά

**Μειονεκτήματα**
- Σταθερό μέγεθος
- Μικρότερη ευελιξία

```
List
```
Δυναμικό μέγεθος.

```
numbers:List<Int>
```

**Πλεονεκτήματα**
- Απλή χρήση
- Δημοφιλής έννοια

**Μειονεκτήματα**
- Μεγαλύτερο κόστος διαχείρισης

```
Map
```
Ζεύγη κλειδιού-τιμής.

```
user:Map = {
    name:"Kostas",
    age:40
}
```

```
Set
```
Συλλογή μοναδικών στοιχείων.
```
roles:Set<String>
```

```
Tuple
```
Ομάδα σταθερού πλήθους στοιχείων.

```
point = (10, 20)
```

**Προχωρημένοι Τύποι**

Οι παρακάτω τύποι εξετάζονται αλλά δεν έχουν ακόμη αξιολογηθεί.

```
Vector
```
```
prices:Vector<Float>

Υποστήριξη αριθμητικών πράξεων:

prices * 1.24
```

**Matrix**
```
sales:Matrix<Float>
```

**DataFrame**

```
customers:DataFrame
```
Πιθανή χρήση:
- Data Analysis
- Business Intelligence
- Reporting

**Factor**

```
customers:DataFrame
```
Παρόμοιο με το R.

- Statistics
- Analytics

## Ερωτήματα προς Συζήτηση

Ερώτημα 1

Πρέπει η ILC να διαθέτει ως built-in τύπους;

- Array
- List
- Map
- Set
- Tuple

Ερώτημα 2

Οι Vector, Matrix,DataFrame,
Factor . Τι πρέπει να είναι:

Built-in Types ή Standard Library Types

Ερώτημα 3

Πρέπει το Array να είναι:
    Fixed Size ή Dynamic Size

Ερώτημα 4

Πρέπει το List να είναι η προεπιλεγμένη συλλογή της γλώσσας;

## Επιπτώσεις

Η τελική απόφαση θα επηρεάσει:

- Type System
- Memory Management
- Runtime
- Standard Library
- Data Analysis Support

## Σχετικά Έγγραφα
- specification/ilc-specification-v0.1.md
- docs/language/collections.md
- docs/runtime/memory-management.md

