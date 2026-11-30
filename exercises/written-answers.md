# Course Notes Written Exercises

## Chapter 3 Relationships between Classes

### Question 1 Account declarations

```java
abstract class Account {
  protected double balance;

  public Account(double balance) {
    this.balance = balance;
  }

  public void deposit(double amount) {
    balance += amount;
  }

  public abstract boolean withdraw(double amount);
}

interface InterestBearing {
  void addInterest();
}

class ChequingAccount extends Account {
  private double overdraftLimit;

  public ChequingAccount(double balance, double overdraftLimit) {
    super(balance);
    this.overdraftLimit = overdraftLimit;
  }

  @Override
  public boolean withdraw(double amount) {
    if (balance - amount < -overdraftLimit) {
      return false;
    }
    balance -= amount;
    return true;
  }
}

class SavingsAccount extends Account implements InterestBearing {
  private double rate;

  public SavingsAccount(double balance, double rate) {
    super(balance);
    this.rate = rate;
  }

  @Override
  public boolean withdraw(double amount) {
    if (amount > balance) {
      return false;
    }
    balance -= amount;
    return true;
  }

  @Override
  public void addInterest() {
    balance += balance * rate;
  }
}
```

### Question 2 Vehicle class diagram

[Vehicle class diagram](../plantuml/exercises/vehicles-uml-starter.puml)

## Chapter 8 Program Specification

### Question 1 Noun–verb analysis and class diagram

A <u>library</u> lets <u>members</u> *borrow* <u>items</u>. Each <u>item</u> *has* a <u>title</u> and a unique <u>catalogue number</u>. <u>Books</u> *can be borrowed* for three <u>weeks</u>, and <u>DVDs</u> *can be borrowed* for one <u>week</u>. Some <u>items</u> are *reference-only* and *cannot be borrowed*. <u>Members</u> *log in* with a <u>member number</u> and can *place* a <u>hold</u> on an <u>item</u> that is *currently on* <u>loan</u>. <u>Librarians</u> *add* new <u>items</u> to the <u>catalogue</u> and *waive* a <u>member</u>'s <u>late fee</u>.

| Noun | Model |
| --- | --- |
| Library, member, librarian | `Library` manages the collection and circulation records. `Member` and `Librarian` have different responsibilities. |
| Item, book, DVD | `Item` holds common catalogue data. `Book` and `DVD` inherit the loan-period field and accessor from `CirculatingItem`. |
| Hold, loan | `Hold` records a member's request. `Loan` records a checkout and its return status. |
| Title, catalogue number, member number | Attributes that describe or identify existing objects. |
| Week | Unit of duration. The common loan-period field stores the duration in days. |
| Catalogue | Collection of items owned by `Library` and indexed by catalogue number. |
| Late fee | Amount stored on `Member`. |

| Verb phrase | Responsibility |
| --- | --- |
| Has a title and unique catalogue number | `Item` stores both values. `Library.addItem` enforces catalogue number uniqueness. |
| Borrow an item | `Member` requests a checkout. `Library` verifies that the item is available, computes the due date using `Borrowable`, and records a `Loan`. |
| Can be borrowed for a set period | `Book` supplies 21 days and `DVD` supplies 7. `CirculatingItem` stores and exposes the period. |
| Is reference-only | `ReferenceOnlyItem` extends `Item`. Checkout accepts a `Borrowable`, which only circulating items implement. |
| Log in with a member number | `Library` checks its registered members and identifies the matching `Member`. |
| Place a hold on an item currently on loan | `Member` requests the hold. `Library` checks the active loan and records a `Hold`. |
| Add an item to the catalogue | `Librarian` requests the addition through `Library.addItem`. |
| Waive a member's late fee | `Librarian` asks `Member` to clear the stored fee. |

`Item` is the common superclass because all items have a title and catalogue number. `Borrowable` defines the loan-period operation used at checkout. The two circulating subclasses supply different values for that same operation. `Member` and `Librarian` are both library users, but the specification gives them separate responsibilities and no shared data that needs a superclass.

[Library class diagram](../plantuml/exercises/library-uml-starter.puml)

### Question 2 Placing a hold

1. `Library.logIn` identifies the `Member` by member number in its registry.
2. `Member.placeHold` passes the member and selected catalogue number to `Library`.
3. `Library.placeHold` uses `findItem` to look up the `Item` and checks that it implements `Borrowable`.
4. `Library.isOnLoan` checks the `Loan` records for that item. A matching `Loan` is active while its return date is unset.
5. `Library.placeHold` creates and stores a `Hold` linking the requesting `Member` and the `Borrowable` item. It returns the saved hold to the caller.

`Library` owns the lookup because it stores the checkout records. Checkout, return, and hold eligibility can use the same records, though the lookup needs an index or a scan. `CirculatingItem` could store a reference to its current `Loan` for direct lookup. That would require every checkout and return to keep the item reference in sync with the loan records.

### Question 3 Reserve a study room

**Primary actor** Student

**Preconditions** The student is signed in and has selected a room, date, and time slot.

**Trigger** The student submits the reservation request.

**Success outcome** The chosen room and time slot have one recorded reservation for the student. The system displays a confirmation with the room, date, and time.

1. The student requests the selected room and time slot.
2. The system checks availability and reserves the slot in a single operation so two overlapping reservations cannot both succeed.
3. The system displays the reservation confirmation.

**Extension 2a** The room has become unavailable. The student sees an availability message and can choose a different slot. The system creates no reservation for this request.

**Extension 2b** The selected time has already started. The student sees a message asking them to select a future time. The system creates no reservation for this request.

## Chapter 9 Design Principles

### Section 9.3 SOLID in Java

- A superclass constructor establishes the state its methods depend on, including when those methods run on a subclass. This helps preserve the superclass invariants required by substitutability.
- Generics let code work with new types through a stable type bound. For instance, a sort using `Comparable<T>` can accept a new comparable type without changes to the sort.
- A `private` field lets its class enforce rules for changing that field. Other classes can depend on the public behaviour while the class revises its representation.
- An interface reference lets high-level code call a contract supplied by different implementations. A small contract also lets each caller depend on only the operations it uses.

### Section 9.4 Report responsibilities

`Report` violates the Single Responsibility Principle. Its formatting, file output, and email delivery can each change independently. `Report` can generate the text, `ReportFileWriter` can write it to disk, and `ReportEmailer` can deliver it. A caller that needs interchangeable output can depend on a `ReportOutput` interface implemented by the two delivery classes.

## Chapter 12 Design Patterns

### Section 12.1.2 Deriving patterns from principles

| Pattern | Design principle |
| --- | --- |
| Simple Factory | Give object selection and construction a single home so a caller can focus on using the result. |
| Abstract Factory | Make the caller depend on the interface for creating related objects. Providing a new factory extends the supported families without changing the caller. |
| Builder | Give the builder responsibility for assembling a complex object and let the product focus on its finished state. |
| Strategy | Put each algorithm behind a common interface so the context is open to new algorithms without edits to its own logic. |
| Observer | Have the publisher depend on a listener interface so subscribers can be added independently. |
| Façade | Give clients one entry point for a common task and keep subsystem coordination in that entry point. |
| Adapter | Give a client the interface it already expects by putting the translation to another interface in one class. |
