# ADR-0002: Public by Default

## Κατάσταση

Εγκεκριμένο

## Ημερομηνία

2026-11-19

---

## Πλαίσιο

Κατά τον σχεδιασμό του μοντέλου ορατότητας της ILC εξετάστηκε το ερώτημα εάν τα γνωρίσματα και οι μέθοδοι πρέπει να δηλώνονται ρητά ως:

αν η δημόσια πρόσβαση θα αποτελεί την προεπιλεγμένη συμπεριφορά της γλώσσας.

Η επαναλαμβανόμενη χρήση του public σε κάθε μέλος κλάσης προσθέτει συντακτικό θόρυβο χωρίς να μεταφέρει ουσιαστική πληροφορία.

### Απόφαση

**Η ILC υιοθετεί την αρχή:**

- Public by Default
- Private when Required

Παράδειγμα

class Person

    name:String
    age:Int

end

Παράδειγμα με ιδιωτικό μέλος:

class User

    username:String

    private password:String

end

### Αιτιολόγηση

Η απόφαση ευθυγραμμίζεται με τις βασικές αρχές της ILC:

Readability over Flexibility
Simplicity over Boilerplate
Documentation First

Η συνηθέστερη περίπτωση δεν πρέπει να απαιτεί επιπλέον σύνταξη.

Η σύνταξη πρέπει να αναδεικνύει τις εξαιρέσεις και όχι τον κανόνα.

### Συνέπειες

**Θετικές**

- Λιγότερος συντακτικός θόρυβος.
- Μικρότερος όγκος κώδικα.
- Ευκολότερη ανάγνωση.
- Τα ιδιωτικά μέλη ξεχωρίζουν άμεσα.

class Customer

    id:Int
    name:String

    private password:String

end


**Αρνητικές**

- Προγραμματιστές που προέρχονται από γλώσσες όπως Java ή C# μπορεί αρχικά να αναμένουν ρητές δηλώσεις public.
- Η τεκμηρίωση πρέπει να εξηγεί σαφώς τον κανόνα.

### Εναλλακτικές που εξετάστηκαν

**Ρητή δήλωση όλων των δημόσιων μελών.**

public name:String
public age:Int

- Απορρίφθηκε λόγω αυξημένου θορύβου και επανάληψης. 

**Private by Default.**

private name:String

- Απορρίφθηκε επειδή η δημόσια πρόσβαση αποτελεί τη συνηθέστερη περίπτωση χρήσης.

### Σχετικές Αρχές
- One Name = One Meaning
- Readability over Flexibility
- Documentation belongs to the element it describes


### Σχετικά Έγγραφα
- specification/ilc-specification-v0.1.md
- docs/architecture/visibility-model.md