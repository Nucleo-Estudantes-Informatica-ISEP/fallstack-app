# Employees

Describes the employee, a user who represents a company. The `companies` module holds it next to [companies and ranks](companies.md).

- [Glossary](../../architecture/12-glossary.md)
- [Conceptual model](../conceptual-model.md#people-and-companies)

## Model

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
    padding: 16
    nodeSpacing: 80
    rankSpacing: 100
---
classDiagram
  direction TB
  namespace Employee_aggregate {
    class Employee {
      <<aggregate root>>
      +Employee(userId, companyId, linkedin)
      +changeLinkedin(linkedin)
      +moveTo(companyId)
    }
    class LinkedinUrl {
      <<value object>>
      String value
    }
  }
  class User {
    <<external>>
  }
  class Company {
    <<external>>
  }
  class EmployeeRepository {
    <<interface>>
  }
  Employee "0..1" --> "1" User : is a
  Employee "0..*" --> "1" Company : works for
  Employee "1" *-- "0..1" LinkedinUrl : linkedin
  EmployeeRepository ..> Employee : stores
```

## Aggregates

There is one aggregate. An employee is a user with an employee profile. Its identity and its name are the user's (see [users](users.md)), and it refers to its company by identifier.

### Employee

A user who works for a company and represents it at the event.

- **Root.** `Employee`, with the user, the company and an optional LinkedIn link. The constructor validates and creates. `changeLinkedin(linkedin)` replaces or clears the link. `moveTo(companyId)` moves the employee to another company, which only an admin does.
- **Entities.** None.
- **Value objects.**
  - `LinkedinUrl`: an `https` link to a LinkedIn profile, up to 200 characters. An empty value clears it.

## Details

### Repositories

| Interface            | Operations                                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| `EmployeeRepository` | Find an employee by user. Add, save and remove an employee. Listing a company's employees is a query. |

## Invariants

1. An employee belongs to exactly one company and acts only for that company.
2. A user has at most one employee profile.

Invariant 2 holds because the employee is identified by the user.

### Outside rules

- **Joining.** An employee signs up with the company's invite code, which is collected before login, and the company checks it (see [companies](companies.md)). An admin can also create an employee.
- **The role.** Acting as an employee also needs the `employee` role from AuthNEI's FallStack project.
- **Student or employee.** A user cannot be both. The application checks it, because the student profile is in another module.
- **Deleting a company.** It deletes the company's employees. It is a use case that crosses aggregates.
- **Scanning.** An employee may enter at most 5 invalid student codes per minute. What an employee does at the event is in [saved-students](saved-students.md), and the wrap-up emails the saved CVs to the employees (ADR030).

## Observations

None.
