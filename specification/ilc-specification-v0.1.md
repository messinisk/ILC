# ILC Language Specification v0.1

## 1. Σχεδιαστική Φιλοσοφία

### Στόχοι

- Γλώσσα υψηλού επιπέδου
- Interpreter + Compiler
- Αντικειμενοστρεφής
- Συνέπεια σύνταξης
- Συνέπεια εκτέλεσης
- Αναγνωσιμότητα πάνω από πολυπλοκότητα
- Ελάχιστος συντακτικός θόρυβος

---

## Θεμελιώδεις Αρχές

### Public by default, Private when required

Ο προγραμματιστής δεν πρέπει να δηλώνει πληροφορίες που αποτελούν την προεπιλεγμένη συμπεριφορά.

### One Name = One Meaning

Κάθε όνομα μέσα σε ένα scope αναφέρεται σε ένα και μόνο ένα σύμβολο.

### Documentation belongs to the element it describes

Η τεκμηρίωση βρίσκεται δίπλα στο στοιχείο που περιγράφει.

### Readability over Flexibility

Η αναγνωσιμότητα υπερισχύει των σύνθετων αλλά λιγότερο κατανοητών τεχνικών.

---

# 2. Built-in Types

```text
Int
Float
Bool
String
Char
Byte
List
Map
Set
Tuple
Object
Function
Null

3. Variables
Δήλωση Μεταβλητών
age:Int = 20

name:String = "Kostas"

Lists
profile:List = [
    "Kostas",
    20
]

Maps
profile:Map = {
    name: "Kostas",
    age: 20
}

4. Classes
Σκοπός

Οι κλάσεις ομαδοποιούν δεδομένα και συμπεριφορές.

Σύνταξη
class Person

    name:String
    age:Int

end

Auto Constructor

Κάθε κλάση αποκτά αυτόματα constructor.

person = Person(
    name="Kostas",
    age=40
)


Δεν απαιτείται ειδική μέθοδος constructor.

5. Visibility Model
Σχεδιαστική Αρχή
Public by default
Private when required

Δημόσια Γνωρίσματα
class Person

    name:String
    age:Int

end

Ιδιωτικά Γνωρίσματα
class User

    username:String

    private password:String

end

Παράδειγμα
class Account

    owner:String

    private balance:Float

end

6. Class Documentation
Description

Κάθε κλάση μπορεί να περιέχει ενσωματωμένη περιγραφή.

class Person

    description:
        "Represents a person."

    name:String

end

Πολυγραμμική Περιγραφή
class Account

    description:
        """
        Represents a bank account.

        Stores account owner information.
        """

    owner:String

end

Κανόνες
Η περιγραφή είναι προαιρετική.
Επιτρέπεται μία μόνο περιγραφή ανά κλάση.
Η περιγραφή αποτελεί μεταδεδομένο.
Δεν επηρεάζει τη λειτουργία του προγράμματος.
7. Methods
Δήλωση Μεθόδου
func display()

    print(name)

end

Με Περιγραφή
func display()

    description:
        "Displays customer information."

    print(name)

end

8. Method Parameters
Ορισμός
func transfer(
    amount:Float,
    receiver:Account
)

end

Named Arguments
transfer(
    amount=100,
    receiver=acc2
)

Default Values
func create_user(
    name:String,
    active:Bool = true
)

end

Χρήση
create_user(
    name="Kostas"
)

9. Scope Rules
Symbol Uniqueness Rule

Μέσα στο scope μιας κλάσης κάθε όνομα πρέπει να είναι μοναδικό.

Απαγορεύεται:

Field Shadowing
Parameter Shadowing
Variable Shadowing
Μη Επιτρεπτό
class Customer

    name:String

    func update(name:String)

    end

end

Μη Επιτρεπτό
class Customer

    name:String

    func display()

        name = "Kostas"

    end

end

Επιτρεπτό
class Customer

    name:String

    func update(new_name:String)

        self.name = new_name

    end

end

Επίσημη Αρχή
One Name = One Meaning

10. Enums
Σκοπός

Αναπαράσταση πεπερασμένου συνόλου τιμών.

enum Status

    Open

    Closed

    Pending

end

Χρήση
status = Status.Open

Οφέλη
Αποφυγή Magic Numbers
Αποφυγή Magic Strings
Λιγότερα ορθογραφικά λάθη
Περιορισμένες έγκυρες τιμές
11. Control Flow
If
if score >= 90

    print("Excellent")

elseif score >= 70

    print("Good")

else

    print("Failed")

end

While
while hp > 0

    fight()

end

For
for item in items

    print(item)

end

Switch / Case
switch status

    case Open

        print("Open")

    case Closed

        print("Closed")

    case Pending

        print("Pending")

    else

        print("Unknown")

end

12. Inheritance
Σκοπός

Η κληρονομικότητα χρησιμοποιείται μόνο για σχέσεις:

IS-A


Παραδείγματα:

PremiumCustomer IS-A Customer

Dog IS-A Animal

Manager IS-A Employee

Σύνταξη
class PremiumCustomer

    inherits Customer

end

Κανόνες
Παίρνει γνωρίσματα
class PremiumCustomer

    inherits Customer

end


Η κλάση αποκτά όλα τα δημόσια γνωρίσματα.

Παίρνει μεθόδους

Η κλάση αποκτά όλες τις δημόσιες μεθόδους.

Override
class Customer

    func display()

        print("Customer")

    end

end


class PremiumCustomer

    inherits Customer

    func display()

        print("Premium Customer")

    end

end

Private Μέλη

Τα private μέλη δεν κληρονομούνται.

Μία Γονική Κλάση

Επιτρέπεται:

inherits Customer


Δεν επιτρέπεται:

inherits Customer, User


Η Nova δεν υποστηρίζει πολλαπλή κληρονομικότητα.

13. Traits
Σκοπός

Τα Traits χρησιμοποιούνται για επαναχρησιμοποίηση συμπεριφοράς.

Η σχέση εκφράζει:

CAN-DO

Δήλωση Trait
trait Printable

    func print()

        console.write("Printing")

    end

end

Χρήση Trait
class Customer

    uses Printable

end

Κανόνες
Περιέχουν μόνο συμπεριφορά

Επιτρέπεται:

trait Printable

    func print()

    end

end


Δεν επιτρέπεται:

trait Printable

    name:String

end

Δεν έχουν κατάσταση

Τα Traits δεν αποθηκεύουν δεδομένα.

Πολλαπλά Traits
class Customer

    uses Printable
    uses Exportable
    uses Validatable

end

Override
trait Printable

    func print()

        print("Default")

    end

end


class Customer

    uses Printable

    func print()

        print("Customer")

    end

end


Η υλοποίηση της κλάσης υπερισχύει.

14. Architectural Model

Η Nova διαχωρίζει τρεις διαφορετικές έννοιες.

IS-A
inherits


Παράδειγμα:

PremiumCustomer IS-A Customer

CAN-DO
uses


Παράδειγμα:

Customer CAN Print
Customer CAN Export

HAS-A
account:Account


Παράδειγμα:

Customer HAS-A Account

Παράδειγμα
class PremiumCustomer

    inherits Customer

    uses Printable
    uses Exportable

    account:Account

end

15. Runtime Type System
Int
Float
Bool
String
Char
Byte
List
Map
Set
Tuple
Object
Function
Null

16. Bytecode VM ISA
PUSH_INT
PUSH_FLOAT
PUSH_STRING

LOAD
STORE

CALL
RET

JMP
JMP_IF

ADD
SUB
MUL
DIV
MOD

EQ
NE
LT
GT
LE
GE

NEW_OBJECT

GET_FIELD
SET_FIELD

17. Module Layout
project/

├── src/
│   ├── main.ilc
│   └── user.ilc
│
├── tests/
│
├── ILC.toml
│
└── build/

18. Compiler Architecture
Source
   |
   v
Lexer
   |
   v
Parser
   |
   v
AST
   |
   +------------------+
   |                  |
   v                  v
Interpreter      Bytecode VM
                     |
                     v
                LLVM Backend
                     |
                     v
                Native Code


Αυτή η δομή είναι πιο κοντά σε πραγματικό **Language Specification**, καθώς ξεκινά από τις θεμελιώδεις αρχές και προχωρά σταδιακά σε σύνταξη, αντικειμενοστρέφεια, κανόνες γλώσσας και τέλος στην υλοποίηση του compiler.