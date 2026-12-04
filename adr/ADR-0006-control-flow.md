# ADR-0006: Control Flow Model

## Κατάσταση

Εγκεκριμένο

## Ημερομηνία

2026-11-19

---

## Πλαίσιο

Η ILC χρειάζεται ένα συνεπές και εύκολα αναγνώσιμο μοντέλο ελέγχου ροής.

Κατά τη σχεδίαση εξετάστηκαν διάφορες προσεγγίσεις που χρησιμοποιούνται σε δημοφιλείς γλώσσες:

- Άγκιστρα (`{ }`)
- Indentation-based blocks
- Λέξεις κλεισίματος μπλοκ

Στόχος της ILC είναι η μέγιστη αναγνωσιμότητα και η ελαχιστοποίηση των αμφισημιών.

---

## Απόφαση

Η ILC χρησιμοποιεί τη λέξη-κλειδί:

για τον τερματισμό όλων των μπλοκ κώδικα.

Η ίδια λέξη χρησιμοποιείται για:

- if
- while
- for
- switch
- func
- class
- trait
- enum

## Παραδείγματα

**If**

```
if score >= 90

    print("Excellent")

end
```

**If / Else**

```
if score >= 50

    print("Pass")

else

    print("Fail")

end
```

**While**

```
while hp > 0

    attack()

end
```

**For**

```
for item in items

    print(item)

end
```

**Switch**

```
switch status

    case Open

        print("Open")

    case Closed

        print("Closed")

    else

        print("Unknown")

end
```

**Function**

```
func display()

    print("Hello")

end
```

**Class**

```
class Customer

    name:String

end
```

## Υποστηριζόμενες Εντολές Ελέγχου Ροής

Η ILC παρέχει ειδικές εντολές για τον έλεγχο της εκτέλεσης μέσα σε επαναληπτικές δομές.

**break**

```
for item in items

    if item == target

        break

    end

end
```

***Για έξοδο από πολλαπλούς βρόχους χρησιμοποιείται:**

Flag Variable

```
stop:Bool = false

for x in xs

    for y in ys

        if found

            stop = true

            break

        end

    end

    if stop

        break

    end

end
```





**continue**

παραλείπει το υπόλοιπο της τρέχουσας επανάληψης και συνεχίζει με την επόμενη.


```
for item in items

    if item < 0

        continue

    end

    print(item)

end

```

**Return**

τερματίζει άμεσα την εκτέλεση της τρέχουσας συνάρτησης.

Return χωρίς τιμή
```
func display()

    print("Hello")

    return

end
```
Μετά το return δεν εκτελείται καμία επόμενη εντολή της συνάρτησης.

Return με τιμή

```
func sum(a:Int, b:Int)

    return a + b

end
```
Πολλαπλά Return
```
func divide(a:Int, b:Int)

    if b == 0

        return null

    end

    return a / b

end
```

Εφόσον ο κώδικας βρίσκεται μέσα σε συνάρτηση: 

```
Αντι για break

func search()

    for x in xs

        for y in ys

            if found

                return

            end

        end

    end

end
```

### Η ILC υποστηρίζει τη φιλοσοφία Early Exit.

```
Αντί:

func process(user:User)

    if user != null

        if user.active

            perform_action()

        end

    end

end
```
```
προτιμάται:
func process(user:User)

    if user == null

        return

    end

    if not user.active

        return

    end

    perform_action()

end
```

Αιτιολόγηση η χρήση Early Exit:

- μειώνει το nesting
- βελτιώνει την αναγνωσιμότητα
- διευκολύνει τη συντήρηση

Η απόφαση ευθυγραμμίζεται με:

    Readability over Flexibility



### Και στις Εναλλακτικές που εξετάστηκαν θα πρόσθετα:


Χρήση αποκλειστικά συνθηκών χωρίς break/continue.

Παράδειγμα:

```ilc
if not finished

    ...

end
```

Απορρίφθηκε επειδή οδηγεί σε βαθύτερη εμφώλευση (nesting) και δυσκολότερη ανάγνωση σε ορισμένα σενάρια.



## Αιτιολόγηση

Η ILC προτιμά μία ενιαία προσέγγιση κλεισίματος μπλοκ.

Ο προγραμματιστής χρειάζεται να θυμάται μόνο έναν κανόνα:

    Κάθε μπλοκ ανοίγει και κλείνει με το end.

Αυτό μειώνει τη γνωστική επιβάρυνση και επιτρέπει μεγαλύτερη συνέπεια σε ολόκληρη τη γλώσσα.

## Συνέπειες

**Θετικές**

- Ενιαία σύνταξη.
- Εύκολη εκμάθηση.
- Ευανάγνωστος κώδικας.
- Μειωμένα συντακτικά λάθη.
- Απλούστερος parser.
- Θετικές για την τεκμηρίωση

Ο αναγνώστης μπορεί εύκολα να εντοπίσει τα όρια ενός μπλοκ χωρίς να μετρά αγκύλες ή επίπεδα εσοχών.

**Αρνητικές**

- Ο κώδικας περιέχει περισσότερες γραμμές από γλώσσες που χρησιμοποιούν άγκιστρα.
- Προγραμματιστές που προέρχονται από C, C++, Java ή JavaScript μπορεί να χρειαστούν χρόνο προσαρμογής.

## Σχεδιαστικές Αρχές

Η απόφαση ευθυγραμμίζεται με:

- Readability over Flexibility
- Simplicity over Boilerplate
- Documentation First

### Επίδραση στη Γλώσσα

Όλες οι δομές της ILC ακολουθούν τον ίδιο κανόνα:

```
Άνοιγμα Μπλοκ
        ↓
Εντολές
        ↓
end
```
Δημιουργώντας ένα συνεπές νοητικό μοντέλο για τον προγραμματιστή.


### Απόφαση

continue  -> επόμενη επανάληψη

break     -> έξοδος από τον πλησιέστερο βρόχο

return    -> έξοδος από τη συνάρτηση

early exit -> συνιστώμενο design pattern

και απορρίπτει στο v0.1:

- break labels
- continue labels
- multi-level break
- goto

επειδή αυξάνουν την πολυπλοκότητα και μειώνουν την αναγνωσιμότητα.

## Σχετικά Έγγραφα
- specification/ilc-specification-v0.1.md
- docs/language/control-flow.md
- docs/architecture/design-principles.md
