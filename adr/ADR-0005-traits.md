# ADR-0005: Traits

## Κατάσταση

Εγκεκριμένο

## Ημερομηνία

2026-11-19

---

## Πλαίσιο

Κατά τη σχεδίαση του αντικειμενοστρεφούς μοντέλου της ILC προέκυψε η ανάγκη επαναχρησιμοποίησης συμπεριφοράς χωρίς τη χρήση κληρονομικότητας.

Σε πολλές γλώσσες η κληρονομικότητα χρησιμοποιείται για δύο διαφορετικούς σκοπούς:

- Περιγραφή σχέσεων τύπου (IS-A)
- Επαναχρησιμοποίηση κώδικα

Η πρακτική αυτή οδηγεί συχνά σε πολύπλοκες ιεραρχίες κλάσεων και ασαφή μοντέλα αντικειμένων.

Η ILC επιδιώκει να διαχωρίζει πλήρως τις διαφορετικές έννοιες της αρχιτεκτονικής λογισμικού.

---

## Απόφαση

Η ILC εισάγει την έννοια των Traits.

Τα Traits χρησιμοποιούνται αποκλειστικά για επαναχρησιμοποίηση συμπεριφοράς.

Η σύνταξη είναι:

```ilc
trait Printable

    func print()

        console.write("Printing")

    end

end
```

## Σκοπός

Τα Traits εκφράζουν σχέσεις τύπου:
    CAN-DO

Παραδείγματα:

    Customer CAN Print
    Customer CAN Export
    Customer CAN Validate

και όχι:

    Customer IS-A Printable

## Κανόνες

Τα Traits περιέχουν μόνο συμπεριφορά

**Επιτρέπεται**

```
trait Printable

    func print()

    end

end
```

**Δεν επιτρέπεται:**

```
trait Printable

    name:String

end
```

## Τα Traits δεν έχουν κατάσταση

- Τα Traits δεν αποθηκεύουν δεδομένα.
    **Δεν περιέχουν:**
    - Fields
    - Properties
    - Instance State

### Μία κλάση μπορεί να χρησιμοποιεί πολλά Traits

```
class Customer

    uses Printable
    uses Exportable
    uses Validatable

end
```

### Επιτρέπεται Override

```
trait Printable

    func print()

        print("Default")

    end

end
```
===============
```
class Customer

    uses Printable

    func print()

        print("Customer")

    end

end
```
***Η υλοποίηση της κλάσης υπερισχύει.***

## Αιτιολόγηση

Η ILC ακολουθεί το αρχιτεκτονικό μοντέλο:

```
IS-A

CAN-DO

HAS-A
```
Κάθε έννοια αντιπροσωπεύεται από διαφορετικό μηχανισμό.

```
inherits → IS-A

uses → CAN-DO

field:Type → HAS-A
```
Με τον τρόπο αυτό αποφεύγεται η κατάχρηση της κληρονομικότητας.

## Συνέπειες

**Θετικές**

- Επαναχρησιμοποίηση συμπεριφοράς χωρίς περίπλοκες ιεραρχίες.
- Καθαρότερη αρχιτεκτονική.
- Καλύτερη αναγνωσιμότητα.
- Ευκολότερη συντήρηση.
- Απλούστερο μοντέλο σχεδίασης.

**Αρνητικές**

- Απαιτεί επιπλέον γλωσσικό μηχανισμό.
- Ορισμένοι προγραμματιστές μπορεί να προσπαθήσουν να χρησιμοποιήσουν Traits ως υποκατάστατο της κληρονομικότητας.

## Σχέση με το Αρχιτεκτονικό Μοντέλο

Η ILC διαχωρίζει:

**IS-A**
    inherits

**CAN-DO**
    uses

**HAS-A**
    account:Account

Τα Traits αποτελούν τον επίσημο μηχανισμό έκφρασης του μοντέλου:
    CAN-DO

## Σχετικές Αρχές

- Readability over Flexibility
- One Name = One Meaning
- Public by Default

## Σχετικά Έγγραφα
- specification/ilc-specification-v0.1.md
- docs/language/traits.md
- docs/architecture/object-model.md
- ADR-0004-inheritance-model.md


