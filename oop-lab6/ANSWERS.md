# Lab 6 — UML, Part 2: Sequence Diagrams (`ANSWERS.md`)

## Exercise 1

- **(a) Return messages:** Messages **3**, **5**, and **7** (`C-->>S: true`, `C-->>S: 6`, and `S-->>User: "dropped"`).
- **(b) Required operations:**
  - `Course`: `removeStudent(student)` (message **2**) and `getCredits()` (message **4**).
  - `UndergraduateStudent`: `removeCredits(credits)` (message **6**).
- **(c) Effect of `false` return & required fragment:** As drawn without a condition, the service still calls `getCredits()` and subtracts 6 credits from a student who was never enrolled in the course. We should wrap messages **4, 5, and 6** inside an **`opt`** fragment with the guard `[student was removed]` (or `[removed == true]`).

---

## Exercise 2

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant P as printer: Printer
    create participant E as enrollment: Enrollment
    S->>E: new Enrollment(student, course)
    S-)P: printConfirmation(enrollment)
```

- **(a)** The `enrollment` participant box appears lower because the object does not exist at the start of the interaction; it is instantiated partway through when `new Enrollment(...)` is called.
- **(b)** An asynchronous message is drawn as a **solid line** with an **open (stick) arrowhead** (`-)` in Mermaid).

---

## Exercise 3

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant C as course: Course
    participant L as lab: LabSession
    S->>C: hasLab()
    C-->>S: true
    opt course has a lab
        S->>L: reserveBench(student)
    end
```

---

## Exercise 4

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant W as waitlist: Waitlist
    User->>S: enroll(student, course)
    S->>C: hasSeatLeft()
    C-->>S: seatLeft?
    alt seat is left
        S->>C: addStudent(student)
        S-->>User: "enrolled"
    else no seat left
        S->>W: add(student)
        S-->>User: "waitlisted"
    end
```

---

## Exercise 5

```mermaid
sequenceDiagram
    participant T as transcript: Transcript
    participant E as enrollment: Enrollment
    loop for each enrollment
        T->>E: getGrade()
        E-->>T: grade
        T->>E: getCredits()
        E-->>T: credits
    end
```

---

## Exercise 6

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant St as student: UndergraduateStudent
    User->>S: enroll(student, course)
    S->>C: getPrerequisite()
    C-->>S: prereq
    S->>St: hasPassed(prereq)
    St-->>S: passed?
    break student has not passed prerequisite
        S-->>User: "missing prerequisite"
    end
    S->>C: isOpen()
    C-->>S: open?
```

---

## Exercise 7

```mermaid
sequenceDiagram
    participant G as grades: GradeService
    participant St as student: Student
    participant A as advisor: Advisor
    par notify both at the same time
        G-)St: notify(grade)
    and
        G-)A: notify(grade)
    end
```

---

## Exercise 8

| Sentence from the requirements | Fragment |
|---|---|
| "For each course in the student's list, …" | `loop` |
| "If the student asked for a printed timetable, also print it." | `opt` |
| "The student pays the fees either by card or by bank transfer." | `alt` |
| "If registration is closed, refuse and stop." | `break` |
| "Email the student and the advisor at the same time." | `par` |

---

## Exercise 9

```mermaid
sequenceDiagram
    actor Registrar
    participant S as service: WaitlistService
    participant C as course: Course
    participant W as waitlist: Waitlist
    Registrar->>S: promote(course, waitlist)
    S->>C: hasSeatLeft()
    C-->>S: seatLeft?
    break no seat left
        S-->>Registrar: undefined
    end
    S->>W: next()
    W-->>S: next
    alt waitlist is empty (next === undefined)
        S-->>Registrar: undefined
    else student available (next !== undefined)
        S->>C: addStudent(next)
        S-->>Registrar: next
    end
```

---

## Exercise 10

```typescript
enrollAll(student: Student, courses: Course[]): number {
  let acceptedCount = 0;
  for (const course of courses) {
    if (course.isOpen()) {
      const credits = course.getCredits();
      if (student.addCredits(credits)) {
        acceptedCount++;
      }
    }
  }
  return acceptedCount;
}
```

---

## Exercise 11

### 1. Three Mistakes

| # | Line of the diagram | What is wrong | Correction |
|---|---|---|---|
| 1 | `create participant E as enrollment: Enrollment` / `S->>E: new Enrollment(student, course)` | The `Enrollment` object is created **before** checking `course.isOpen()`, so an enrollment is instantiated even when the course is closed. | Move the `create` and `new Enrollment(student, course)` messages inside the `[course is open]` branch of an `alt` fragment after `isOpen()` returns `true`. |
| 2 | `C->>S: true` | A return message must be drawn with a **dashed** arrow (`-->>`), not a solid synchronous call arrow (`->>`). | Replace `C->>S: true` with `C-->>S: open?` (or `C-->>S: true` inside the open branch). |
| 3 | `S->>C: seats = seats - 1` | A sequence diagram sends operation calls (messages), not direct field assignment statements on another object's internal state. | Replace `S->>C: seats = seats - 1` with `S->>C: addStudent(student)`. |

### 2. Corrected Diagram

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    User->>S: enroll(student, course)
    S->>C: isOpen()
    C-->>S: open?
    alt course is open
        S->>C: addStudent(student)
        create participant E as enrollment: Enrollment
        S->>E: new Enrollment(student, course)
        S-->>User: enrollment
    else course is closed
        S-->>User: undefined
    end
```
