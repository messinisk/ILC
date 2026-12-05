# RFC-0005: Generics

## Κατάσταση

Under Discussion

## Συντάκτης

ILC Project

## Ημερομηνία

2026-11-19

---

# Περίληψη

Η ILC χρειάζεται να αποφασίσει εάν θα υποστηρίζει Generics και σε ποιο βαθμό.

Τα Generics επιτρέπουν τη δημιουργία επαναχρησιμοποιήσιμων τύπων και συναρτήσεων χωρίς απώλεια τύπων και χωρίς διπλασιασμό κώδικα.

---

# Πρόβλημα

Χωρίς Generics, η γλώσσα οδηγείται συχνά σε:

```text
Πολλαπλές εκδόσεις της ίδιας συνάρτησης.

Πολλαπλές υλοποιήσεις του ίδιου Collection.

Χρήση γενικών τύπων (Object, Any κλπ).
```
func print_int(value:Int)

end

func print_string(value:String)

end

```
Το πρόβλημα μεγαλώνει όσο αυξάνεται η πολυπλοκότητα της γλώσσας.

Στόχοι

Το σύστημα Generics πρέπει να:

παραμένει απλό
μειώνει την επανάληψη κώδικα
είναι εύκολο στην ανάγνωση
συνεργάζεται με Collections
συνεργάζεται με Traits
μην προσθέτει υπερβολική πολυπλοκότητα

Τι είναι τα Generics ;

```
List<Int>

List<String>

List<Customer>
```
Το ίδιο Collection χρησιμοποιείται για πολλούς διαφορετικούς τύπους.

## Υποψήφιες Προσεγγίσεις
### Επιλογή Α: Καθόλου Generics

```
IntList

StringList

CustomerList

```

Πλεονεκτήματα

Πολύ απλή γλώσσα.
Απλούστερος compiler.

Μειονεκτήματα

Μεγάλη επανάληψη κώδικα.
Δύσκολη συντήρηση.
Περιορισμένη επεκτασιμότητα.


## Επιλογή Β: Απλά Generics
```
List<T>
```

Collections
```
numbers:List<Int>

names:List<String>

```

Methods

```
func print<T>(value:T)

    print(value)

end

```

**Πλεονεκτήματα**

Απλό μοντέλο.
Καλύπτει τις περισσότερες ανάγκες.
Εύκολο στην κατανόηση.

**Μειονεκτήματα**

Περιορισμένες δυνατότητες.


### Επιλογή Γ: Advanced Generics

```
Map<K,V>

ή

func compare<T:Comparable>(a:T,b:T)

```
**Πλεονεκτήματα**

Μεγάλη ευελιξία.
Ισχυρό type system.

**Μειονεκτήματα**

Αυξημένη πολυπλοκότητα.
Δυσκολότερη εκμάθηση.

Σχέση με τα Collections

Το RFC εξαρτάται από:

```
RFC-0001 Collections
```

Εάν η ILC υποστηρίζει:

List
Map
Set
Vector
Matrix

τότε πιθανότατα θα απαιτούνται Generics.

```
List<Int>

Set<String>

Map<String,Customer>

```

## Σχέση με Traits

```
trait Comparable

    func compare(other)

    end

end
```

Πιθανό ερώτημα:

List<T>

where T uses Comparable

Η υποστήριξη constrained generics δεν έχει ακόμη εξεταστεί.


## Ερωτήματα προς Συζήτηση
Ερώτημα 1

Πρέπει η ILC να υποστηρίζει Generics;

Ερώτημα 2

Οι Generics πρέπει να είναι διαθέσιμες μόνο σε Collections;

ή

σε:
```
Collections
Methods
Classes
Traits
```

Ερώτημα 3

Πρέπει να υποστηρίζονται πολλαπλοί τύποι;

Παράδειγμα:
```
Map<K,V>
```

Ερώτημα 4

Πρέπει να υποστηρίζονται περιορισμοί τύπων;

Παράδειγμα:

```
T implements Comparable
```
Ερώτημα 5

Πόσο προτεραιότητα έχουν τα Generics για την έκδοση 1.0 της ILC;

## Επιπτώσεις

Η τελική απόφαση επηρεάζει:

Type System
Collections
Traits
Memory Management
Compiler Architecture

## Εναλλακτικές που Εξετάστηκαν

No Generics
Απλή αλλά περιορισμένη λύση.

Basic Generics

List<T>
Map<K,V>

Full Generic System

Constraints
Bounds
Generic Traits
Generic Methods

Προσωρινές Παρατηρήσεις

Η ILC δίνει προτεραιότητα στην αναγνωσιμότητα.

Εάν υιοθετηθούν Generics, πρέπει να παραμείνουν εύκολα κατανοητές και να μη μετατρέψουν τη γλώσσα σε σύνθετο ακαδημαϊκό σύστημα τύπων.

Πιθανή Κατεύθυνση

Η απλούστερη προσέγγιση φαίνεται να είναι:

Basic Generics

με υποστήριξη για:
```
List<T>

Map<K,V>

Set<T>
```

χωρίς σύνθετους περιορισμούς στην πρώτη έκδοση της γλώσσας.

Ωστόσο δεν έχει ληφθεί τελική απόφαση.

## Εξαρτήσεις

Το RFC εξαρτάται από:

RFC-0001 Collections
RFC-0002 Memory Management

## Σχετικά Έγγραφα
specification/ilc-specification-v0.1.md
docs/language/types.md
docs/language/collections.md
RFC-0001-collections.md




